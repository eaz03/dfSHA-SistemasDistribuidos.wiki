# 4. Especificación de protocolos y APIs

Todos los nodos se comunican con **gRPC** sobre **HTTP/2**, cifrado con **mTLS**. La API se define en
Protocol Buffers en [`dfsha/proto/dfsha.proto`](https://github.com/eaz03/dfSHA-SistemasDistribuidos/blob/main/dfsha/proto/dfsha.proto),
que es la especificación de referencia: de ese archivo se genera el código de cliente (*stub*) y de
servidor (*servicer*) de cada nodo. Cada nodo expone su API como un servicio gRPC: `Superpeer`, `Peer` y `Federation`.

Todas las llamadas son unarias (un mensaje de ida y uno de vuelta). Un bloque de 1 MiB cabe en el
límite de 4 MB por mensaje de gRPC, así que no hace falta *streaming*.

## Comunicación entre componentes

| Enlace | Para qué | RPCs | Cómo se protege |
|---|---|---|---|
| **Cliente → Superpeer** | Login, espacio de nombres, plan y ubicación de bloques | `Login`, `Stat`, `ListDir`, `MakeDir`, `RemoveDir`, `CreateFile`, `Delete`, `Rename`, `AllocateBlocks`, `CommitFile`, `GetBlockLocations`, `ListPeers` | mTLS (certificado de rol `client`) + token de sesión, salvo `Login` |
| **Cliente → Peer** | Subir y bajar bloques | `WriteBlock`, `ReadBlock` | mTLS + permiso de bloque firmado por el superpeer |
| **Superpeer ↔ Superpeer** | Heartbeats, envío del log de operaciones, ponerse al día, fusionar usuarios | `Heartbeat`, `AppendLog`, `FetchUser`, `FetchUserRecords` (servicio `Federation`) | mTLS, solo rol `superpeer` |
| **Peer → Superpeer** | Registrarse y avisar que sigue vivo | `RegisterPeer`, `Heartbeat` | mTLS, solo rol `peer` |
| **Superpeer → Peer** | Verificar la dirección de un peer, borrar bloques obsoletos, ordenar copias | `Ping`, `DeleteBlock`, `ReplicateBlock` | mTLS, solo rol `superpeer` |
| **Peer → Peer** | Copiar un bloque al re-replicar | `ReadBlock` | mTLS + permiso de lectura incluido en la orden `ReplicateBlock` |

## Servicio `Superpeer`

| RPC | Recibe | Devuelve | Lo llama | Errores (errno) |
|---|---|---|---|---|
| `Login` | `username`, `password` | `token` (JWT), su duración y `owner_address` (el superpeer que atiende a ese usuario) | Cliente | `UNAUTHENTICATED`: usuario o contraseña inválidos (mismo mensaje en los dos casos) |
| `Stat` | `path` | `is_dir`, `size`, `mtime` | Cliente (`getattr`) | `ENOENT` |
| `ListDir` | `path` | Nombres de los hijos | Cliente (`readdir`) | `ENOENT`, `ENOTDIR` |
| `MakeDir` | `path` | — | Cliente (`mkdir`) | `ENOENT` (padre), `ENOTDIR`, `EEXIST` |
| `RemoveDir` | `path` | — | Cliente (`rmdir`) | `ENOENT`, `ENOTDIR`, `ENOTEMPTY`, `EBUSY` (raíz) |
| `CreateFile` | `path` | — | Cliente (`create`) | `ENOENT` (padre), `ENOTDIR`, `EEXIST` |
| `Delete` | `path` | — | Cliente (`unlink`) | `ENOENT`, `EISDIR` |
| `Rename` | `source_path`, `destination_path` | — | Cliente (`rename`) | `ENOENT`, `EBUSY`, `EINVAL` (directorio dentro de sí mismo), `ENOTDIR`, `EISDIR`, `ENOTEMPTY` |
| `AllocateBlocks` | `path`, `size` | Plan: bloques (`block_id`, `size`, réplicas con dirección, permiso de **escritura**) y `block_size` | Cliente, al cerrar un archivo escrito | `ENOENT`, `EISDIR`, `EINVAL`, `ENOSPC` (sin peers) |
| `CommitFile` | `path`, `size`, bloques con las réplicas que sí se escribieron | — | Cliente, después de subir | `ENOENT`, `EISDIR`, `EINVAL` (bloques fuera del plan, tamaños que no encajan) |
| `GetBlockLocations` | `path` | Bloques en orden, réplicas (vivas primero) y permiso de **lectura** por bloque | Cliente (`open`) | `ENOENT`, `EISDIR` |
| `ListPeers` | — | Estado de cada peer: dirección, capacidad, espacio libre, último heartbeat, vivo | Herramientas (`peers_status`) | — |
| `ListSuperpeers` | — | Superpeers vivos y listos, a qué usuarios atiende cada uno y la posición del log de cada usuario | Herramientas (`superpeers_status`) | — |
| `RegisterPeer` | `peer_id`, `address`, `capacity_bytes` | Intervalo de heartbeat y clave pública para verificar permisos | Peer, al arrancar | `INVALID_ARGUMENT`, `UNAVAILABLE` (no responde `Ping` en esa dirección) |
| `Heartbeat` | `peer_id`, `free_bytes` | `known` (si es `false`, el peer se vuelve a registrar) | Peer, cada 3 s | — |

## Servicio `Peer`

| RPC | Recibe | Devuelve | Lo llama | Errores |
|---|---|---|---|---|
| `WriteBlock` | `block_id`, `data`, permiso de escritura | — (reintentar es seguro) | Cliente | `EINVAL` (ID inválido), `ENOSPC`, `UNAUTHENTICATED`/`PERMISSION_DENIED` (permiso) |
| `ReadBlock` | `block_id`, permiso de lectura | `data` | Cliente; otro peer al re-replicar | `ENOENT`, `EIO` (bloque corrupto o manipulado), errores de permiso |
| `DeleteBlock` | `block_id` | — (idempotente) | Superpeer (limpiador) | `PERMISSION_DENIED` si no es un superpeer |
| `ReplicateBlock` | `block_id`, `source_address`, permiso de lectura, `size` | — | Superpeer (monitor de réplicas) | `UNAVAILABLE` (origen inaccesible), `DATA_LOSS` (tamaño distinto), `PERMISSION_DENIED` |
| `Ping` | — | — | Superpeer, al registrar un peer | `PERMISSION_DENIED` si no es un superpeer |

## Servicio `Federation` (superpeer ↔ superpeer)

Solo lo puede llamar un nodo con certificado de rol `superpeer`.

| RPC | Recibe | Devuelve | Para qué |
|---|---|---|---|
| `Heartbeat` | `FederationStatus`: id, si está listo, posición del log de cada usuario, huella de los usuarios | El mismo estado de quien responde | Cada segundo, en ambos sentidos: saber quién está vivo y quién va más adelante |
| `AppendLog` | `LogRecord`: usuario y la línea JSON del log, con su posición (época, dueño, número) | `applied`, `stale_epoch` y la posición de quien responde | El dueño envía cada operación nueva **antes de responderle al cliente** (replicación sincrónica) |
| `FetchUser` | Usuario | `UserState`: posición y espacio de nombres completo | Un superpeer atrasado reemplaza su copia de ese usuario |
| `FetchUserRecords` | — | Usuarios (hashes de contraseña, home, fecha de cambio) | Fusionar los usuarios cuando las huellas difieren |

Si quien recibe un `AppendLog` conoce una época más nueva de ese usuario, responde `stale_epoch`: el
remitente era un dueño anterior que no se enteró del cambio, y deja de atender a ese usuario.

## Metadatos de cada llamada

- **Token de sesión:** el cliente lo adjunta en la metadata de gRPC como
  `authorization: Bearer <token>`. Un interceptor del superpeer lo verifica antes de cualquier
  handler; solo `Login`, `RegisterPeer` y `Heartbeat` no lo piden.
- **Identidad del nodo:** el certificado mTLS de quien llama trae su rol (campo OU: `superpeer`,
  `peer` o `client`); otro interceptor restringe ciertos RPCs a un rol.
- **Permisos de bloque:** van en el campo `access_token` de `WriteBlockRequest`, `BlockRequest` y
  `ReplicateBlockRequest`: son JWT por bloque y operación, firmados por el superpeer.

## Errores

Un mismo error pasa por tres representaciones:

1. **`FileSystemError(errno, path)`** en el superpeer o el peer, al violarse una regla (p. ej. `ENOTEMPTY`).
2. **Error gRPC**: un código equivalente (`NOT_FOUND`, `ALREADY_EXISTS`, `PERMISSION_DENIED`,
   `RESOURCE_EXHAUSTED`...) más el **errno exacto en la metadata** (`errno`).
3. **`FuseOSError(errno)`** en el montaje: el usuario ve el mensaje de siempre ("Directory not empty").

El código gRPC sirve a clientes que no leen la metadata (scripts, registros); el montaje usa el
errno exacto. Sin metadata (p. ej. si el superpeer no responde) se deduce del código o se usa `EIO`.

## Ejemplo: escribir un archivo

```
1. Cliente   → Superpeer  CreateFile("/tesis/cap1.pdf")
2. Cliente   → Superpeer  AllocateBlocks("/tesis/cap1.pdf", 2621440)
               ← plan: [b1 → peer1, peer2 + permiso], [b2 → peer3, peer1 + permiso], [b3 → peer2, peer3 + permiso]
3. Cliente   → peer1      WriteBlock(b1, 1 MiB, permiso)        (en paralelo con los demás bloques y réplicas)
   Cliente   → peer2      WriteBlock(b1, 1 MiB, permiso) ...
4. Cliente   → Superpeer  CommitFile("/tesis/cap1.pdf", 2621440, [b1: peer1, peer2], [b2: ...], [b3: ...])
```

El diagrama de secuencia de este flujo y de los demás está en [Arquitectura](Arquitectura).
