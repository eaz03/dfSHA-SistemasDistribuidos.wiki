# 5. Algoritmos de particionamiento y distribución

## Particionamiento

Un archivo de `N` bytes se parte en bloques de tamaño fijo `B` (1 MiB por defecto, configurable).
El último bloque se queda con lo que sobra:

```
bloques(N) = ⌈N / B⌉          tamaño del bloque i = min(B, N − i·B)
byte k del archivo → bloque ⌊k / B⌋, posición k mod B dentro del bloque
```

Ejemplo: 2,5 MiB → `[1 MiB, 1 MiB, 0,5 MiB]`. Un archivo vacío no tiene bloques.

Lo decide el superpeer en `AllocateBlocks`; el cliente solo corta el archivo siguiendo el plan.
Cada bloque recibe un identificador nuevo (uuid4, 32 caracteres hex): **una versión nueva de un
archivo nunca reutiliza bloques**, así que un bloque, una vez escrito, no cambia.

**Por qué 1 MiB:** en desarrollo, hasta un archivo de pocos MB se reparte en varios peers; cabe en un
solo mensaje de gRPC (límite de 4 MB); y la lectura de un fragmento pide solo los bloques que lo
contienen. HDFS usa 128 MiB porque optimiza archivos enormes leídos de corrido.

## Distribución (ubicación de réplicas)

Cada bloque se guarda en `k = 2` peers distintos (configurable). Los candidatos son los peers
**vivos** (con heartbeat reciente) **con espacio para al menos un bloque**. Entre ellos, se reparte
por **round robin** con un cursor que se conserva entre archivos, como quien reparte cartas:

```
función elegir_peers(peers_candidatos, k):
    réplicas = min(k, |peers_candidatos|)          # si hay pocos peers, se usan los que haya
    si réplicas = 0: error ENOSPC
    elegidos = [peers_candidatos[(cursor + i) mod |peers_candidatos|] para i en 0..réplicas−1]
    cursor = (cursor + réplicas) mod |peers_candidatos|
    devolver elegidos
```

Con peers A, B, C y k = 2: bloque 0 → (A, B), bloque 1 → (C, A), bloque 2 → (B, C), bloque 3 → (A, B)...

Propiedades:

- **Sin repetir peer en un bloque**: las posiciones son consecutivas y nunca hay más réplicas que peers.
- **Carga pareja**: cada peer recibe la misma cantidad de réplicas (± 1), y el cursor continúa entre
  archivos, así los archivos pequeños no se acumulan siempre en el primer peer.
- **Una sola foto de los peers por archivo**: la lista se consulta una vez por plan, así una caída a
  mitad del cálculo no desordena el reparto.
- **Disponibilidad antes que réplicas**: con menos de k peers vivos, el bloque se guarda con los que
  haya (subreplicado) y la re-replicación completa las copias después.

## Escritura en dos fases

```
plan   = AllocateBlocks(path, N)                # el registro anota cada bloque como pendiente
para cada bloque del plan (en paralelo):
    escribir el bloque en cada una de sus réplicas (WriteBlock)
    réplicas_escritas = las que respondieron bien (al menos una, o el archivo falla con EIO)
CommitFile(path, N, bloques con réplicas_escritas)
```

`CommitFile` valida contra el plan (mismo usuario y path, sin bloques repetidos, tamaños que encajan,
réplicas dentro de las asignadas) y reemplaza la lista de bloques del archivo de una vez. Los bloques
de la versión anterior pasan al limpiador.

## Re-replicación

Cada 10 segundos, el monitor de réplicas del superpeer:

```
presentes = peers vivos ∪ peers muertos hace menos de (9 s + retardo de 60 s)
para cada bloque con 0 < (réplicas en presentes) < k, hasta 10 por pasada:
    origen  = una réplica viva del bloque
    destino = el peer vivo con más espacio libre que no tenga el bloque y donde quepa
    ordenar al destino: ReplicateBlock(bloque, origen, permiso de lectura)   # copia peer → peer
    si se copió: anotar la réplica en el registro (y en el log)
    si el archivo cambió mientras se copiaba: la copia va al limpiador
```

- El **retardo de 60 s** evita copiar todos los bloques de un peer que solo se está reiniciando.
- Durante los primeros 60 s después de arrancar, el monitor no actúa: la tabla de peers está vacía
  hasta que los peers se vuelven a registrar.
- El límite de **10 copias por pasada** evita saturar la red y los discos.

## Lectura

```
ubicaciones = GetBlockLocations(path)            # réplicas vivas primero
para el bloque que contiene el byte pedido:
    para cada réplica, en orden:
        intentar ReadBlock; si responde con el tamaño esperado, usarlo
    si ninguna respondió: ENODATA
```

El montaje guarda en caché los bloques del archivo abierto. Si detecta una lectura secuencial (2
lecturas seguidas, cada una donde terminó la anterior), baja por adelantado en paralelo: todo el
archivo si mide hasta 64 MiB, o los 8 bloques siguientes si es más grande.

## Limpieza de bloques

```
obsoletos = bloques que devuelven CommitFile (versión anterior), Delete y Rename (archivo reemplazado)
          ∪ bloques de planes sin commit en 30 min
cada uno espera un período de gracia de 2 min (deja terminar lecturas de la versión anterior)
luego DeleteBlock en cada réplica; si el peer está caído, se reintenta; tras 24 h se abandona
```
