# 1. Objetivo y marco teórico

## Objetivo

Diseñar e implementar **DFSha**, un sistema de archivos distribuido que permite almacenar y acceder a
archivos grandes repartidos en varios nodos, tanto al escribir como al leer, con **alta
disponibilidad, rendimiento, transparencia y seguridad**, siguiendo la opción 2 del enunciado: una
red **P2P con superpeers** federados.

Objetivos específicos:

- Ofrecer al cliente un sistema de archivos jerárquico tipo Linux, con operaciones de gestión
  (`ls`, `mkdir`, `rm`, `mv`...), transferencia (`put`, `get`) y acceso (`open`, `read`, `write`).
- Partir cada archivo en bloques repartidos y replicados entre varios nodos.
- Mantener el servicio y los datos disponibles ante la caída de nodos.
- Mantener los datos y los metadatos consistentes entre réplicas.
- Proteger las comunicaciones, el almacenamiento y el acceso a los archivos.

## Marco teórico

### Sistemas de archivos distribuidos

Un sistema de archivos distribuido (DFS) permite compartir y acceder de forma concurrente a un
conjunto de archivos almacenados en distintos nodos, ofreciendo al usuario una vista unificada.
Ejemplos clásicos son **NFS** (Sun Microsystems), **AFS** (Andrew File System) y **SMB/CIFS**, que se
integran con el sistema operativo para que los archivos remotos se usen como locales.

### DFS basados en bloques y basados en objetos

El enunciado distingue dos enfoques:

| | Basado en bloques | Basado en objetos (p. ej. AWS S3) |
|---|---|---|
| Unidad de distribución | El bloque: los bloques de un archivo se reparten en varios nodos | El archivo completo (aunque internamente pueda partirse) |
| Acceso | Aleatorio: se lee o escribe por partes | Secuencial: se lee o reemplaza el archivo entero (WORM) |
| Integración con el cliente | El sistema operativo lo ve como un sistema de archivos más (transparencia) | Un SDK, API o CLI propio |

**DFSha es un DFS basado en bloques**: cada archivo se parte en bloques de tamaño fijo repartidos y
replicados entre los peers, y el cliente lo monta como una carpeta local. Además ofrece un CLI con
`put`/`get` para el acceso explícito.

### GFS y HDFS

**Google File System (GFS)** y su versión abierta, **Hadoop Distributed File System (HDFS)**, son las
referencias de este proyecto. Ambos separan:

- un nodo de **metadatos** (GFS *master*, HDFS *NameNode*) que sabe qué bloques forman cada archivo y
  dónde están;
- varios nodos de **datos** (GFS *chunkservers*, HDFS *DataNodes*) que guardan los bloques;
- los **clientes**, que piden metadatos al nodo central y transfieren los datos **directamente** con
  los nodos de datos, para que el nodo central no sea un cuello de botella.

Otras ideas de HDFS que DFSha adopta: bloques replicados (por defecto 3 réplicas en HDFS; 2 en
DFSha), detección de nodos caídos por *heartbeats*, re-replicación de los bloques que perdieron
copias, y persistencia de los metadatos con un **log de operaciones** (*edit log*) más una **foto
periódica** (*fsimage*).

### Redes P2P y superpeers

En una red **P2P** (*peer-to-peer*) los nodos son pares: no hay un servidor central del que todo
dependa. Las redes **P2P híbridas o con superpeers** (Kazaa, Gnutella 0.6, los primeros años de
Skype) combinan las dos ideas: algunos nodos con más recursos (los **superpeers**) asumen tareas de
coordinación y forman entre ellos una red P2P, mientras los peers comunes se conectan a ellos.

El enunciado describe la opción 2 como superpeers "que pertenecen a **organizaciones diferentes**
(sistema **federado** e integración de sistemas **autónomos**)": cada organización administra lo
suyo y todas cooperan para formar un solo sistema, sin una autoridad central, como el correo
electrónico entre Gmail, Outlook y el correo institucional. DFSha sigue ese modelo: cada superpeer
es dueño de los usuarios de su organización y respalda a los demás.

### Comunicación: RPC y gRPC

Una **llamada a procedimiento remoto** (RPC) permite que un programa llame funciones de otro que
corre en otra máquina como si fueran locales. **gRPC** es un sistema de RPC sobre HTTP/2 en el que la
API se define en un archivo de **Protocol Buffers** (`.proto`): de ese contrato se genera el código
del cliente y del servidor, y los mensajes viajan en un formato binario compacto. Soporta TLS,
plazos (*timeouts*), códigos de error estándar y metadatos por llamada.

### Seguridad

- **TLS / mTLS**: TLS cifra el canal y autentica al servidor con un certificado; en **TLS mutuo**
  (mTLS) las dos puntas presentan certificado, firmado por una autoridad certificadora (CA) en la que
  todos confían.
- **Hash de contraseñas**: las contraseñas no se guardan; se guarda un hash lento (scrypt) con sal,
  del que no se puede volver a la contraseña.
- **JWT** (*JSON Web Token*): credencial firmada que identifica a un usuario por un tiempo limitado;
  con una firma asimétrica (EdDSA) cualquiera puede verificarla sin poder fabricarla.
- **Cifrado autenticado** (AES-GCM): cifra los datos y detecta cualquier modificación.
