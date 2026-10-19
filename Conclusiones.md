# 9. Conclusiones, limitaciones y trabajo futuro

## Conclusiones

- DFSha cumple los tres grupos de requisitos funcionales: gestión del sistema de archivos con los
  comandos normales de Linux, transferencia con `put`/`get`, y acceso con `open`/`read`/`write`
  sobre un montaje FUSE totalmente transparente.
- La **separación entre metadatos y datos** (superpeer frente a peers, como NameNode y DataNodes en
  HDFS) mantiene al superpeer fuera del camino de los bytes: la capacidad y el ancho de banda crecen
  con los peers.
- La **alta disponibilidad** se apoya en piezas que se complementan: réplicas de cada bloque, lectura
  desde la réplica que responda, detección de caídas por heartbeats, re-replicación peer a peer,
  registro persistente y federación de superpeers. Las pruebas de fallas apagan nodos reales y el
  archivo se sigue leyendo completo, incluso con los dos dueños originales de un bloque caídos.
- La **consistencia** sale de decisiones simples: bloques inmutables, escritura en dos fases con
  commit atómico, un solo escritor por usuario y un log determinista.
- La **seguridad** cubre los tres frentes del enunciado (comunicaciones, almacenamiento y acceso) y
  la seguridad entre nodos, con un costo medido de ~10 % (mTLS) y ~28 % al escribir (cifrado).
- Diseñar con **interfaces** (registro, almacenamiento de bloques, usuarios) permitió agregar la
  persistencia y el cifrado envolviendo implementaciones existentes, sin tocar a quien las usa.

## Limitaciones conocidas

- **`lock()` no está implementado.** Si dos clientes escriben el mismo archivo, gana la última
  escritura (sin corromper nada).
- **El orden de los bloques en el commit no se valida.** El registro valida que cada bloque sea del
  plan y que los tamaños encajen, pero acepta dos bloques completos intercambiados. Nuestro cliente
  siempre los envía en orden; un cliente con errores podría desordenar su propio archivo.
- **Bloques huérfanos.** Si el superpeer se reinicia con borrados pendientes o subidas en curso,
  algunos bloques quedan en los peers sin que nadie los use.
- **El rendimiento del registro** está limitado por un `fsync` por modificación (~250 por segundo).
- **Despliegue de prueba en una sola máquina**: las mediciones reflejan un disco y una memoria
  compartidos por todos los nodos.
- **Inscripción manual de nodos**: los certificados se emiten y copian a mano, una vez por nodo.

## Trabajo futuro

| Mejora | Cómo |
|---|---|
| `lock()` | Locks *advisory* compartidos y exclusivos en el superpeer, con arriendos (30 s, renovados cada 10 s) para que un cliente caído no deje un archivo bloqueado, y `AcquireLock` no bloqueante (`EAGAIN`) |
| Orden de los bloques | Exigir en el commit el orden del plan |
| Bloques huérfanos | Reportes de bloques como HDFS: cada peer informa qué bloques tiene y el superpeer borra los que nadie usa; los mismos reportes detectan réplicas faltantes |
| Rendimiento del registro | Agrupar varias modificaciones en un solo `fsync` (*group commit*) |
| Inscripción de nodos | Tokens de inscripción de un solo uso: el nodo genera su clave, el superpeer le firma el certificado y lo renueva solo (como `kubeadm join` o `step-ca`) |
| Cifrado de extremo a extremo | Cifrar en el cliente antes de subir, para que ni los peers vean los datos (exige gestionar claves por usuario) |
| Seguridad adicional | Segundo factor (TOTP), API keys para scripts y grupos/ACL para compartir carpetas |
| Despliegue | Máquinas virtuales separadas conectadas por VPN, siguiendo la guía de despliegue |
