# 8. Pruebas y análisis de resultados

## Pruebas

Todas las pruebas están en el repositorio y se ejecutan con un comando (ver la sección *Pruebas* del
[README](https://github.com/eaz03/dfSHA-SistemasDistribuidos#readme)).

| Conjunto | Qué comprueba | Casos | Resultado |
|---|---|---|---|
| **Unitarias** (`tests/unit`, pytest, sin red) | Registro (POSIX, plan, commit, ABA, planes vencidos, re-replicación), persistencia (reinicio, caída a mitad de escritura, log dañado, concurrencia), registro replicado (dueño único, épocas, ponerse al día), almacenamiento y cifrado (atómico, *path traversal*, manipulación), usuarios y tokens, limpiador y monitor de réplicas | 56 | 56/56 |
| `test_security` | Login, tokens, mTLS (sin certificado, otra CA, nombre equivocado), roles de nodo, aislamiento entre usuarios, ataques a los permisos de bloque | 7 | 7/7 |
| `test_peer_blocks` | API de bloques de los peers: escribir, leer, reintentar, borrar, IDs inválidos, límite de mensaje | 8 | 8/8 |
| `test_superpeer_blocks` | Plan, commit (también con réplicas parciales), ubicaciones, errores | 11 | 11/11 |
| `test_mount` | Montaje FUSE: `cat`, `head`/`tail`, `dd` entre bloques, `cp`, `>`/`>>`, `truncate`, `sed -i`, archivos abiertos durante `mv`/`rm`, peers caídos | 13 | 13/13 |
| `test_peers` | Registro, apagado ordenado, detección de caída, regreso, re-registro tras reiniciar el superpeer | 5 | 5/5 |
| `test_failures` | Reinicio del superpeer, lectura con un peer caído, re-replicación (y lectura con los dos dueños originales caídos), borrado de bloques obsoletos | 4 | 4/4 |
| `test_superpeers` | Federación: los dos superpeers atienden a la vez, sus copias del log coinciden, failover con el montaje en uso, regreso del superpeer caído, caída del respaldo | 5 | 5/5 |

Las pruebas de integración se ejecutan contra el sistema completo en Docker, con login, mTLS,
permisos de bloque y cifrado activos. Las de fallas apagan y reinician contenedores de verdad.

## Mediciones

Entorno: laptop AMD Ryzen 5 5625U, 5,8 GB de RAM, SSD NVMe; Docker Desktop sobre WSL2 con **2,8 GB
de RAM** para todos los contenedores; 1 superpeer, 3 peers y 1 cliente en la misma máquina; bloques de
1 MiB, k = 2, mTLS y cifrado en reposo activos. Los resultados completos están en
[`benchmarks/RESULTADOS.md`](https://github.com/eaz03/dfSHA-SistemasDistribuidos/blob/main/benchmarks/RESULTADOS.md).

> Todos los nodos comparten **una CPU, un disco y poca memoria**, y la red es virtual. No hay
> latencia de red real, pero los tres peers compiten por el mismo disco al escribir réplicas con
> `fsync`. En máquinas separadas cada peer tendría su propio disco.

### Transferencia según el tamaño

Mediana de 5 repeticiones (entre paréntesis, mínimo y máximo), 4 bloques en paralelo:

| Tamaño | put: s (mín–máx) | put (MiB/s) | get: s (mín–máx) | get (MiB/s) |
|---|---|---|---|---|
| 1 MiB | 0.24 (0.15–0.70) | 4.1 | 0.06 (0.02–0.15) | 16.1 |
| 10 MiB | 0.34 (0.28–0.59) | 29.4 | 0.14 (0.12–0.25) | 73.5 |
| 50 MiB | 2.27 (2.11–19.42) | 22.0 | 1.33 (0.73–2.90) | 37.7 |
| 100 MiB | 12.33 (7.04–21.38) | 8.1 | 5.41 (3.12–11.23) | 18.5 |

- Los archivos pequeños pagan un **costo fijo** (crear, plan, 2 réplicas con `fsync`, commit con
  `fsync`): por eso el throughput crece mucho de 1 a 10 MiB.
- **Leer es 2 a 4 veces más rápido** que escribir: se lee una sola réplica, sin `fsync`.
- En archivos grandes la **variación es grande** y el throughput baja: con 2,8 GB de RAM y un solo
  disco virtual, escribir 200 MiB con `fsync` satura la caché y el disco. Es un límite del entorno de
  prueba, no del diseño.

### Efecto del paralelismo (archivo de 50 MiB)

| Bloques en paralelo | put (MiB/s) | get (MiB/s) |
|---|---|---|
| 1 | 5.0 | 21.0 |
| 2 | 6.5 | 23.3 |
| 4 | 11.7 | 25.2 |
| 8 | 16.8 | 26.4 |

Transferir varios bloques a la vez **más que triplica la escritura**: mientras un peer hace `fsync`,
el cliente envía otros bloques a otros peers. En lectura la mejora es menor porque leer ya es rápido
y el límite pasa a ser la CPU compartida (descifrar, TLS).

### Operaciones de metadatos (un cliente)

| Operación | ops/s | mediana (ms) | p95 (ms) |
|---|---|---|---|
| mkdir | 192 | 4.7 | 9.8 |
| create | 238 | 3.9 | 5.8 |
| stat | 688 | 1.4 | 1.7 |
| ls | 604 | 1.6 | 2.0 |
| rm | 235 | 4.0 | 5.9 |

Una consulta cuesta ~1,5 ms (gRPC con mTLS y token). Una modificación cuesta ~2,5 ms más: el `fsync`
del log, que garantiza que "ok" signifique "ya está en disco".

### Costo de la seguridad y de la persistencia

| Medición | Sin | Con | Costo |
|---|---|---|---|
| Canal gRPC, bloques de 1 MiB | 206 MiB/s (sin TLS) | 186 MiB/s (mTLS) | ~10 % |
| Escritura de bloques con `fsync` | 75 MiB/s (sin cifrar) | 54 MiB/s (AES-256-GCM) | ~28 % |

| Archivos en el registro | snapshot (ms) | tamaño (MB) |
|---|---|---|
| 1 000 | 12 | 0.07 |
| 10 000 | 102 | 0.72 |
| 50 000 | 168 | 3.70 |

La seguridad cuesta poco frente a lo que protege, y ni TLS ni el cifrado son el cuello de botella
(el disco lo es). Un snapshot cada 1 000 modificaciones cuesta ~0,1 ms por modificación repartido,
frente a ~2,8 ms del `fsync`, lo que justifica ese valor.

### Alta disponibilidad (tiempos reales del sistema)

| Medición | Resultado |
|---|---|
| Detección de un peer caído | 6,5 s (muerto 9 s después de su último heartbeat) |
| Re-replicación completa de sus bloques | 78,6 s desde la caída (60 s son el retardo intencional) |
| Superpeer atendiendo tras un reinicio | 1,8 s |
| Archivo legible e idéntico tras el reinicio | 7,7 s (espera a que los peers se vuelvan a registrar) |

Mientras un peer está caído **las lecturas no se interrumpen**. La ventana con una sola réplica la
fija el retardo de re-replicación, que es configurable: más corto reduce el riesgo, a cambio de copiar
bloques de peers que solo se estaban reiniciando.

### Federación de superpeers

| Medición | Resultado |
|---|---|
| Superpeer caído dado por muerto | 4 s sin heartbeats |
| Operación del montaje en curso al caer el superpeer | espera ~6,5 s y sigue con el otro |
| Archivo que se estaba leyendo justo en la caída | `Input/output error` durante unos 15 s |
| Superpeer que vuelve: ponerse al día | ~5,6 s |
| Usuario nuevo visible en el otro superpeer | 2 a 4 s |

El failover no pierde operaciones confirmadas (la replicación es sincrónica) y las operaciones nuevas
no fallan: esperan unos segundos y siguen. La ventana de errores al leer un archivo ya abierto es una
limitación conocida.
