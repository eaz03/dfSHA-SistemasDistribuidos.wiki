# DFSha

**Sistema de archivos distribuido con alta disponibilidad, rendimiento y seguridad.**

Proyecto 1 de Sistemas Distribuidos (ST0263 / SI3007), Universidad EAFIT, 2026-2.

**Equipo:** Ana Sofia Alfonso Moncada · Esteban Alvarez

## Resumen

DFSha es un sistema de archivos distribuido basado en bloques, organizado como una red **P2P híbrida
con superpeers federados**. Los archivos se parten en bloques de 1 MiB que se reparten y replican
(2 copias) entre varios peers; los superpeers guardan solo los metadatos y nunca ven el contenido.
El usuario lo usa como una carpeta local (montaje FUSE) o con un CLI. El sistema tolera la caída de
peers y de superpeers sin perder datos, y protege las comunicaciones (mTLS), el almacenamiento
(AES-256-GCM) y el acceso (usuarios, tokens y permisos firmados por bloque). Está implementado en
Python con gRPC y se ejecuta en contenedores Docker.

## Informe técnico

1. [Objetivo y marco teórico](Objetivo-y-marco-teorico)
2. [Definición del servicio](Definicion-del-servicio): problema, requisitos funcionales y no funcionales
3. [Arquitectura](Arquitectura): tipo de arquitectura y diagramas
4. [Protocolos y APIs](Protocolos-y-APIs)
5. [Algoritmos de particionamiento y distribución](Algoritmos-de-particionamiento-y-distribucion)
6. [Atributos de calidad](Atributos-de-calidad): escalabilidad, alta disponibilidad, consistencia, seguridad
7. [Entorno de ejecución](Entorno-de-ejecucion)
8. [Pruebas y análisis de resultados](Pruebas-y-resultados)
9. [Conclusiones, limitaciones y trabajo futuro](Conclusiones)
10. [Referencias](Referencias)

## En el repositorio

- [Código y cómo ejecutarlo (README)](https://github.com/eaz03/dfSHA-SistemasDistribuidos#readme)
- [Referencia técnica de la arquitectura (`docs/Arquitectura.md`)](https://github.com/eaz03/dfSHA-SistemasDistribuidos/blob/main/docs/Arquitectura.md)
- [Especificación de la API (`dfsha/proto/dfsha.proto`)](https://github.com/eaz03/dfSHA-SistemasDistribuidos/blob/main/dfsha/proto/dfsha.proto)
- [Guía de despliegue y seguridad (`docs/DESPLIEGUE.md`)](https://github.com/eaz03/dfSHA-SistemasDistribuidos/blob/main/docs/DESPLIEGUE.md)
- [Resultados de las mediciones (`benchmarks/RESULTADOS.md`)](https://github.com/eaz03/dfSHA-SistemasDistribuidos/blob/main/benchmarks/RESULTADOS.md)
