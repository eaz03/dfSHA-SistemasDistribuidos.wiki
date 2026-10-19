# 3. Arquitectura

## Tipo de arquitectura

DFSha es una red **P2P híbrida con superpeers federados** (opción 2 del enunciado):

| Componente | Rol | Equivalente en HDFS |
|---|---|---|
| **Superpeer** | Metadatos: registro de archivos y bloques, ubicación de los bloques, tabla de peers, usuarios, re-replicación y limpieza | NameNode |
| **Peer** | Guarda y entrega bloques cifrados, y copia bloques de otros peers | DataNode |
| **Cliente** | Monta el sistema de archivos (FUSE) o usa el CLI; transfiere los bloques directamente con los peers | Cliente HDFS |

**Por qué es P2P y no cliente/servidor.** No hay un servidor central del que dependa todo:

- **Autonomía:** cada superpeer es **dueño** de los usuarios de su organización y es el único que
  aplica sus operaciones.
- **Simetría:** todos los superpeers están activos a la vez; ninguno es el jefe de los demás.
- **Federación:** comparten protocolo y autoridad certificadora, cada uno envía su log de operaciones
  a los demás (que guardan una copia completa del registro) y, si uno cae, el siguiente toma a sus
  usuarios.
- Los peers sirven a cualquier superpeer y se comunican entre ellos para copiar bloques.

Un NameNode con un respaldo pasivo, todo de una sola organización, sería cliente/servidor replicado.

**Principios de diseño:** separación de planos (los metadatos pasan por el superpeer; los bytes nunca),
un espacio de nombres por usuario, seguridad por defecto (toda llamada exige identidad) e interfaces
intercambiables (`Registry`, `BlockStorage`, `UserStore`).

## Diagramas

Diagramas de la arquitectura de DFSha. Cada uno tiene una explicación corta; el detalle técnico
completo está en [`docs/Arquitectura.md`](https://github.com/eaz03/dfSHA-SistemasDistribuidos/blob/main/docs/Arquitectura.md)
(se indica la sección) y la especificación de la API en
[`dfsha/proto/dfsha.proto`](https://github.com/eaz03/dfSHA-SistemasDistribuidos/blob/main/dfsha/proto/dfsha.proto).

### 1. Vista general

```mermaid
flowchart LR
    C["Cliente<br/>montaje FUSE o CLI"]

    subgraph F["Federación de superpeers · solo metadatos"]
        direction TB
        SP1["sp1<br/>dueño de los usuarios de la org. A"]
        SP2["sp2<br/>dueño de los usuarios de la org. B"]
        SP1 <-->|"heartbeats + log"| SP2
    end

    subgraph P["Peers · bloques cifrados"]
        direction TB
        P1["peer1"]
        P2["peer2"]
        P3["peer3"]
        P1 ==>|"copia"| P3
    end

    C -->|"metadatos"| F
    C ==>|"bloques"| P
    P -->|"registro + heartbeats"| F
    F -->|"borrar / copiar"| P
```

- **Flechas delgadas:** metadatos y control. **Flechas gruesas:** bytes de los bloques. Los bytes
  nunca pasan por un superpeer: van directo entre el cliente y los peers, o de peer a peer al
  re-replicar.
- Todos los enlaces son gRPC con **mTLS**; el cliente además presenta un token de sesión al
  superpeer y un permiso firmado por bloque a los peers.
- Cada superpeer es **dueño** de los usuarios de su organización y tiene una copia completa del
  registro de los demás: si uno cae, otro toma a sus usuarios.

Detalle: secciones 1 (vista general) y 2 (comunicación) de `docs/Arquitectura.md`.

### 2. Escritura de un archivo

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuario
    participant C as Cliente
    participant S as Superpeer
    participant A as peer1
    participant B as peer2

    U->>C: cp foto.jpg /mnt/dfsha/
    C->>S: CreateFile
    loop cada write
        U->>C: bytes
        Note over C: se guardan en un temporal local
    end
    U->>C: close
    C->>S: AllocateBlocks(path, tamaño)
    S-->>C: plan: bloques, réplicas y permisos de escritura
    par réplica 1
        C->>A: WriteBlock(bloque, permiso)
    and réplica 2
        C->>B: WriteBlock(bloque, permiso)
    end
    C->>S: CommitFile(bloques y réplicas escritas)
    Note over S: valida contra el plan y cambia de versión de una vez
    S-->>C: ok
```

Escritura en **dos fases**: el superpeer entrega un plan, el cliente sube los bloques directo a
los peers (varios en paralelo) y el commit hace visible la versión nueva de una vez. Hasta el
commit, quien lea el archivo ve la versión anterior completa. Los bloques de la versión anterior
quedan obsoletos y el limpiador los borra después de un período de gracia.

Detalle: secciones 4.6, 4.7 y 6.1 de `docs/Arquitectura.md`.

### 3. Lectura de un archivo

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuario
    participant C as Cliente
    participant S as Superpeer
    participant A as peer1
    participant B as peer2

    U->>C: cat /mnt/dfsha/foto.jpg
    C->>S: GetBlockLocations(path)
    S-->>C: bloques, réplicas (vivas primero) y permisos de lectura
    C->>A: ReadBlock(bloque, permiso)
    alt peer1 responde
        A-->>C: bytes
    else peer1 caído o sin el bloque
        C->>B: ReadBlock(bloque, permiso)
        B-->>C: bytes
    end
    C-->>U: contenido
```

El cliente pide las ubicaciones una vez y baja los bloques de los peers, varios en paralelo. Si una
réplica falla, prueba la siguiente; si fallan todas, el error es `ENODATA` ("No data available").

Detalle: sección 6.2 de `docs/Arquitectura.md`.

### 4. Caída de un peer y re-replicación

```mermaid
sequenceDiagram
    autonumber
    participant A as peer1
    participant S as Superpeer
    participant B as peer2
    participant D as peer3

    loop cada 3 s
        A->>S: Heartbeat
    end
    Note over A: se cae
    Note over S: 9 s sin heartbeat: peer1 muerto
    Note over S: 60 s después: sus bloques perdieron una réplica
    S->>D: ReplicateBlock(bloque, origen peer2, permiso)
    D->>B: ReadBlock(bloque, permiso)
    B-->>D: bytes
    Note over D: lo guarda cifrado con su propia clave
    D-->>S: ok
    Note over S: anota la réplica nueva en el registro (y en el log)
```

Cada bloque vive en 2 peers. Cuando uno muere, el monitor de réplicas espera 60 segundos (un peer
que se reinicia vuelve en segundos) y le ordena a otro peer copiar los bloques desde la réplica que
queda. La copia va de peer a peer: el superpeer nunca ve el contenido. Así, una segunda caída no
hace perder el archivo.

Detalle: secciones 4.5, 4.6 y 6.4 de `docs/Arquitectura.md`.

### 5. Caída de un superpeer (federación)

```mermaid
sequenceDiagram
    autonumber
    participant C as Cliente (usuario de A)
    participant S1 as sp1 (dueño de A)
    participant S2 as sp2
    participant P as peer1

    S1->>S2: log de operaciones de los usuarios de A
    S1->>S2: heartbeat
    P->>S1: heartbeat
    P->>S2: heartbeat
    Note over S1: se cae
    Note over S2: sin heartbeats de sp1: toma a los usuarios de A con su copia del registro
    C-xS1: Stat (sin respuesta)
    C->>S2: Login (failover)
    S2-->>C: token
    C->>S2: Stat
    S2-->>C: resultado
```

El dueño de cada usuario (su *home*) aplica sus operaciones y las envía a los demás superpeers
(`AppendLog`) **antes de responder**, así que una operación confirmada ya está en todas las copias.
Si el dueño cae (4 s sin heartbeats), el siguiente de la lista toma a sus usuarios y abre una época
nueva; una operación tardía del dueño anterior se rechaza por tener una época vieja. El cliente
reintenta con el siguiente superpeer y vuelve a hacer login: con el montaje en uso, la operación en
curso espera unos 6,5 s y sigue. Al volver, el caído se pone al día (`FetchUser`) y recupera a sus
usuarios.

Detalle: secciones 4.4 y 6.6 de `docs/Arquitectura.md`.

### 6. Entorno local con Docker Compose

```mermaid
flowchart LR
    subgraph H["Docker Compose · una máquina"]
        direction LR
        CL["client<br/>montaje FUSE en /mnt/dfsha"]
        SP["sp1<br/>superpeer :7000"]
        PS["peer1 · peer2 · peer3<br/>peers :7100"]
        D1[("sp1-data<br/>usuarios + registro")]
        K1[("sp1-keys<br/>clave de tokens")]
        D2[("peerN-data<br/>bloques cifrados")]
        K2[("peerN-keys<br/>clave de bloques")]
        CL -->|"metadatos"| SP
        CL ==>|"bloques"| PS
        PS -->|"registro + heartbeats"| SP
        SP --- D1
        SP --- K1
        PS --- D2
        PS --- K2
    end
```

Cada nodo es un contenedor con la misma imagen y el código del proyecto montado en `/app`. Los
volúmenes guardan lo que debe sobrevivir a un reinicio; las claves van en volúmenes separados de
los datos que protegen. Los certificados de cada nodo están en `certs/<nodo>/`. Cómo levantarlo:
[README](https://github.com/eaz03/dfSHA-SistemasDistribuidos#readme).
