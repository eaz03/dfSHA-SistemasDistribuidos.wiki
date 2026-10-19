# 2. Definición del servicio

## Problema

Un solo servidor de archivos tiene límites claros: su disco limita cuánto se puede guardar, su red
limita cuántos usuarios atiende a la vez, y si se cae, nadie accede a nada y los datos pueden
perderse. DFSha reparte los archivos entre muchos nodos para que la capacidad y el rendimiento
crezcan con ellos, y replica datos y metadatos para que la caída de un nodo no interrumpa el servicio
ni haga perder archivos. Como los nodos pueden pertenecer a organizaciones distintas y comunicarse
sobre redes compartidas, todo debe ir autenticado y cifrado.

## Descripción del servicio

DFSha es un **DFS basado en bloques** con tres tipos de nodo:

- **Cliente**: el programa del usuario. Monta DFSha como una carpeta (`/mnt/dfsha`) o usa el CLI.
- **Superpeer**: guarda los metadatos (archivos, directorios, bloques y su ubicación), los usuarios y
  la tabla de peers; decide dónde va cada bloque. Nunca ve el contenido de los archivos. Varios
  superpeers forman una federación.
- **Peer**: guarda los bloques, cifrados, y los entrega a quien tenga permiso.

Cada usuario tiene su propio espacio de nombres: solo ve y modifica sus archivos.

## Requisitos funcionales

| Requisito | Operaciones | Cómo se cubre |
|---|---|---|
| **RF1** Gestión del sistema de archivos | `ls`, `cd`, `stat`, `find`, `mkdir`, `rmdir`, `rm`, `mv`, `touch` | Comandos normales de Linux sobre el montaje FUSE; cada uno se traduce a un RPC del superpeer (`ListDir`, `Stat`, `MakeDir`, `RemoveDir`, `Delete`, `Rename`, `CreateFile`) |
| **RF2** Transferencia de archivos | `send` → `put`, `receive` → `get` | CLI `dfs_cli put/get`, y `cp` hacia y desde el montaje |
| **RF3** Acceso a archivos | `open`, `read`, `write`, `close`, `truncate` | Montaje FUSE: lectura por bloques con caché y lectura anticipada; escritura sobre una copia local que se sube al cerrar |
| Autenticación | `login` | Usuario y contraseña al montar o al usar el CLI; token de sesión en cada llamada |
| Administración | Usuarios, certificados, estado de los peers | `tools/manage_users`, `tools/make_certs`, `tools/peers_status` |

`lock()` (mencionado en RF3) no se implementó; su diseño está en [Conclusiones](Conclusiones).

## Requisitos no funcionales

| Requisito del enunciado | Cómo lo cumple DFSha | Detalle |
|---|---|---|
| **Escalabilidad** (usuarios, archivos, tamaño) | El superpeer solo maneja metadatos; los bytes van directo entre cliente y peers; más peers suman capacidad y ancho de banda; archivos de cualquier tamaño se parten en bloques | [Atributos de calidad](Atributos-de-calidad#escalabilidad) |
| **Alta disponibilidad** | Cada bloque en 2 peers; lectura desde la otra réplica; detección de caídas por heartbeats; re-replicación; registro persistente; federación de superpeers con failover | [Atributos de calidad](Atributos-de-calidad#alta-disponibilidad) |
| **Consistencia de datos** | Escritura en dos fases con commit atómico; bloques inmutables; un escritor por usuario; log determinista | [Atributos de calidad](Atributos-de-calidad#replicación-y-consistencia) |
| **Particionamiento** | Bloques de 1 MiB repartidos por *round robin* entre peers vivos con espacio | [Algoritmos](Algoritmos-de-particionamiento-y-distribucion) |
| **Rendimiento** con concurrencia | Varios bloques en paralelo; servidores multihilo; operaciones atómicas bajo lock | [Pruebas y resultados](Pruebas-y-resultados) |
| **Seguridad**: cifrado en tránsito y en reposo, control de acceso, seguridad entre nodos | mTLS en todo; AES-256-GCM en los peers; login con scrypt + JWT; un espacio de nombres por usuario; roles de nodo en los certificados; permisos firmados por bloque | [Atributos de calidad](Atributos-de-calidad#seguridad) |
| **Transparencia** (de total a dinámica) | Total con el montaje FUSE; acceso dinámico con el CLI | [Atributos de calidad](Atributos-de-calidad#transparencia) |

## Alcance y supuestos

- **Despliegue**: Docker Compose en una máquina (1 superpeer de base, 3 peers y 1 cliente), acordado
  con el profesor. El diseño, los certificados por IP y la [guía de despliegue](https://github.com/eaz03/dfSHA-SistemasDistribuidos/blob/main/docs/DESPLIEGUE.md)
  permiten llevarlo a máquinas separadas sin cambiar el código.
- Usuarios creados por un administrador (no hay registro abierto).
- Bloques de 1 MiB y 2 réplicas por bloque, configurables.
- Concurrencia sobre un mismo archivo: la última escritura gana (no hay `lock()`).
