# 7. Entorno de ejecución

## Despliegue

DFSha se ejecuta en **contenedores Docker** orquestados con **Docker Compose**, todos en una misma
máquina, como se acordó con el profesor. Cada nodo es un contenedor y expone su API gRPC:

| Servicio | Rol | Puerto | Volúmenes |
|---|---|---|---|
| `sp1`, `sp2` | Superpeers federados | 7000 | `spN-data` (usuarios y registro persistente), `spN-keys` (clave de los tokens) |
| `peer1`, `peer2`, `peer3` | Peers | 7100 | `peerN-data` (bloques cifrados), `peerN-keys` (clave de cifrado) |
| `client` | Cliente con el montaje FUSE en `/mnt/dfsha` | — | — |

Todos usan la **misma imagen** (Ubuntu 24.04, Python 3, gRPC, FUSE, `cryptography`, PyJWT) y montan la
carpeta del proyecto en `/app`. Las claves van en volúmenes separados de los datos que protegen, y
los volúmenes sobreviven a reinicios y a `docker compose down`. El diagrama 6 de
[Arquitectura](Arquitectura) muestra esta topología.

El código no depende de que los nodos estén en la misma máquina: cada nodo recibe por parámetros
las direcciones de los demás y su propio certificado. La
[guía de despliegue](https://github.com/eaz03/dfSHA-SistemasDistribuidos/blob/main/docs/DESPLIEGUE.md)
describe cómo llevarlo a máquinas virtuales conectadas por VPN (certificados emitidos para la IP de
cada nodo, qué archivos copiar a cada máquina, renovación y qué hacer si una clave se compromete).

## Cómo ejecutarlo

Requisitos: Linux o Windows con WSL 2, Docker Engine con Compose y FUSE disponible en el host.

```bash
docker compose build                                                  # 1. imagen
docker compose run --rm sp1 python -m grpc_tools.protoc -I. \
    --python_out=. --grpc_python_out=. dfsha/proto/dfsha.proto         # 2. código gRPC
docker compose run --rm sp1 python -m tools.make_certs dev             # 3. CA y certificados
docker compose run --rm sp1 python -m tools.manage_users add demo      # 4. un usuario
cp .env.example .env                                                  #    y sus credenciales para el montaje
docker compose up -d                                                  # 5. todos los nodos
docker compose exec client ls /mnt/dfsha                              # 6. usarlo
```

Las instrucciones completas, la administración de usuarios y certificados y los problemas comunes
están en el [README](https://github.com/eaz03/dfSHA-SistemasDistribuidos#readme).

## Estructura del código

```
dfsha/proto/        contrato gRPC (dfsha.proto)
dfsha/common/       errores, TLS, tokens, claves, interceptores
dfsha/superpeer/    registro, persistencia, tabla de peers, usuarios, limpiador, monitor de réplicas
dfsha/peer/         almacenamiento de bloques (disco y cifrado)
dfsha/client/       DFSClient, montaje FUSE, CLI
tools/              certificados, usuarios, estado de los peers
tests/              pruebas unitarias y de integración
benchmarks/         mediciones y resultados
docs/               arquitectura, plan y guía de despliegue
```

Todo se ejecuta desde la raíz del repositorio con `python -m` (por ejemplo `python -m dfsha.superpeer`).

## Parámetros principales

| Parámetro | Valor | Dónde |
|---|---|---|
| Tamaño de bloque | 1 MiB | superpeer |
| Réplicas por bloque (k) | 2 | registro |
| Heartbeat / peer muerto | cada 3 s / tras 9 s | superpeer y peers |
| Retardo antes de re-replicar | 60 s (`--replication-delay`) | superpeer |
| Período de gracia antes de borrar | 2 min (`--deletion-grace`) | superpeer |
| Vida de un plan sin commit | 30 min (`--pending-plan-ttl`) | superpeer |
| Snapshot del registro | cada 1 000 modificaciones (`--snapshot-every`) | superpeer |
| Token de sesión / permiso de bloque | 1 h / 30 min | superpeer |
| Certificados de nodo / CA | 90 días / 1 año | `tools/make_certs` |
| Bloques en paralelo en el cliente | 4 | cliente |
