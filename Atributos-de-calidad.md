# 6. Atributos de calidad

Cómo cumple DFSha cada requisito no funcional del enunciado. Las mediciones citadas están en
[Pruebas y resultados](Pruebas-y-resultados) y el detalle técnico en
[`docs/Arquitectura.md`](https://github.com/eaz03/dfSHA-SistemasDistribuidos/blob/main/docs/Arquitectura.md).

## Escalabilidad

- **Separación de planos.** El superpeer solo maneja metadatos (unos cientos de bytes por archivo);
  los bytes de los archivos van directo entre el cliente y los peers. El superpeer no es un cuello de
  botella para los datos, igual que el NameNode de HDFS.
- **Capacidad y ancho de banda crecen con los peers.** Los bloques se reparten por *round robin*
  entre todos los peers vivos, así que cada peer nuevo agrega disco y capacidad de transferencia, y
  la carga queda pareja. Agregar un peer no requiere reconfigurar ni reiniciar a los demás: basta con
  emitirle un certificado y arrancarlo.
- **Archivos de cualquier tamaño.** Un archivo grande se parte en muchos bloques; el cliente nunca
  lo carga completo en memoria (lee y escribe bloque a bloque).
- **Muchos usuarios.** Cada usuario tiene su espacio de nombres; con la federación, cada superpeer
  atiende a los usuarios de su organización, así que agregar superpeers reparte la carga de
  metadatos.
- **Transferencias en paralelo.** El cliente sube y baja varios bloques a la vez, en general a peers
  distintos: con 8 bloques en paralelo la escritura es 3,4 veces más rápida que con 1.

## Alta disponibilidad

| Falla | Qué pasa | Cómo se sabe que funciona |
|---|---|---|
| Cae un peer | Las lecturas usan la otra réplica sin interrupción; las escrituras nuevas no lo eligen | `test_failures` caso 2, `test_mount` caso 12 |
| El peer no vuelve | A los 60 s, sus bloques se copian a otro peer (peer a peer) | `test_failures` caso 3: con los dos dueños originales de un bloque caídos, el archivo se sigue leyendo. Re-replicación completa en 78,6 s |
| Cae y vuelve un peer | Se vuelve a registrar solo y sus bloques vuelven a contar | `test_peers` casos 3 y 4 |
| Se reinicia el superpeer | Reconstruye el registro desde el snapshot y el log: no pierde nada | `test_failures` caso 1. Atiende de nuevo en 1,8 s |
| Cae un superpeer | El siguiente de la federación toma a sus usuarios con su copia del registro; el cliente cambia de superpeer y vuelve a hacer login | `test_superpeers` caso 3: el montaje sigue leyendo y escribiendo; la operación en curso espera ~6,5 s |
| Vuelve un superpeer | Se pone al día antes de atender y recupera a sus usuarios | `test_superpeers` casos 4 y 5 (~5,6 s) |
| Cae el cliente a mitad de una subida | El archivo conserva su versión anterior; el plan vence y sus bloques se borran | `test_registry`, `test_failures` caso 4 |
| Se llena un peer | Deja de recibir bloques nuevos (solo se planifica en peers con espacio) | Política de ubicación |

## Replicación y consistencia

- **Replicación de datos:** cada bloque en `k = 2` peers distintos. Los bloques son **inmutables**
  (cada versión de un archivo usa bloques nuevos), así que las réplicas no pueden divergir.
- **Commit atómico:** una versión nueva se vuelve visible de una vez; antes del commit se ve la
  anterior completa. Nadie ve una mezcla de bloques viejos y nuevos.
- **Validación contra el plan:** un commit solo acepta bloques asignados a ese usuario y archivo,
  sin repetir, con tamaños que encajan y réplicas dentro de las asignadas.
- **Sin ABA:** si un archivo se borra o se mueve, sus planes pendientes se descartan, para que un
  commit tardío no caiga sobre un archivo nuevo con el mismo nombre.
- **Integridad:** el cifrado autenticado detecta un bloque corrupto o manipulado (`EIO`); el cliente
  lee de otra réplica.
- **Replicación de metadatos:** el dueño de cada usuario envía cada operación a los demás
  superpeers **antes de responder** (replicación sincrónica), y ellos la repiten en el mismo orden.
  Como las operaciones son deterministas (la hora llega como argumento, los bloques llegan completos)
  todas las copias llegan al mismo estado, y como hay un solo escritor por usuario no hay conflictos.
  Las **épocas** rechazan las operaciones de un dueño anterior que no se enteró del cambio.
- **Durabilidad:** cada modificación del registro está en disco (`fsync`) antes de responder "ok".
- **Concurrencia sobre un archivo:** la última escritura gana, sin corromper nada (los bloques de la
  anterior quedan obsoletos). No hay `lock()` para coordinarse explícitamente.

## Seguridad

| Requisito | Mecanismo |
|---|---|
| Cifrado en las comunicaciones | TLS en todos los canales gRPC |
| Cifrado en el almacenamiento | Cada peer cifra sus bloques con AES-256-GCM; el `block_id` va como dato asociado, así un bloque copiado sobre otro se detecta |
| Control de acceso por usuario (user/password) | Login con contraseña (hash scrypt con sal, comparación en tiempo constante) y un **espacio de nombres por usuario** |
| Sesiones | JWT firmado con EdDSA (1 hora), verificado por un interceptor en cada llamada; el cliente lo renueva solo |
| Seguridad entre nodos de datos y control | mTLS con una CA propia: cada nodo prueba quién es; el **rol** del certificado limita qué puede hacer (solo un peer se registra como peer; solo un superpeer borra o copia bloques) |
| Acceso a los bloques en los peers | **Permiso de bloque**: JWT por bloque y operación, firmado por el superpeer y verificado por el peer con la clave pública (que no permite fabricarlos) |

Ataques probados (`test_security`): contraseña incorrecta, token ausente o alterado, máquina sin
certificado o de otra CA, cliente haciéndose pasar por nodo, usuario leyendo o sobrescribiendo
bloques ajenos, permiso de lectura usado para escribir. Todos rechazados. Costo medido: ~10 % del
throughput por mTLS y ~28 % al escribir por el cifrado en reposo.

El procedimiento de claves y certificados está en la
[guía de despliegue](https://github.com/eaz03/dfSHA-SistemasDistribuidos/blob/main/docs/DESPLIEGUE.md).

## Rendimiento

- Servidores gRPC multihilo; operaciones del registro atómicas bajo un lock.
- Transferencias en paralelo (4 bloques por defecto) y lectura anticipada en el montaje.
- Consultas de metadatos en ~1,5 ms; modificaciones en ~4 ms (incluido el `fsync`).

## Transparencia

| Nivel | Cómo |
|---|---|
| Total (acceso y ubicación) | **Montaje FUSE**: `cp`, `cat`, editores y cualquier programa usan `/mnt/dfsha` como una carpeta local, sin saber en qué peers están los bloques |
| Dinámica | **CLI** (`dfs_cli put/get/blocks`): transferencia explícita, y permite ver en qué peers quedó cada bloque |

Los errores también son transparentes: el errno exacto llega del superpeer a la terminal ("No such
file or directory", "Directory not empty", "Permission denied").
