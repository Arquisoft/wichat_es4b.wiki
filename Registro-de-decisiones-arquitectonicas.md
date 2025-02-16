# Introducción
Este documento recoge las decisiones arquitectónicas clave tomadas durante el desarrollo del proyecto, clasificadas por importancia y documentadas según la plantilla de Arq42. Se incluyen justificaciones, impactos y alternativas evaluadas.

## Participantes activos en la toma de decisiones
* Alfredo Jirout Cid -- UO288443
* Nicolas Guerbartchouk Pérez -- UO293912
* Miguel Olamendi de Yaxte Alonso -- UO285022
* Manuel García Baldó -- UO295497

# Tabla de decisiones - Indice

| ID  | Título | Fecha | Importancia | Enlace |
|-----|--------|--------|-------------|--------|
| 001 | Elección de base de datos | 2025-02-16 | Alta | [ADR-001](##ADR-001) |
| 002 | Arquitectura de microservicios | 2025-02-18 | Alta | [ADR-002](##ADR-002) |

# Registro de decisiones
Según la plantilla:
## ADR-001: Elección de base de datos  
**Fecha:** 2025-02-16  
**Estado:** Aprobada  
**Contexto:** Se requiere una base de datos que permita manejar grandes volúmenes de datos y consultas flexibles.    
**Decisión:** Se elige MongoDB por su capacidad de escalar horizontalmente y su compatibilidad con el modelo de datos del proyecto.  
**Justificación:** MongoDB ofrece flexibilidad en el esquema y un buen soporte para consultas complejas.  
**Consecuencias:** Mayor facilidad de desarrollo, pero requiere una estrategia de indexación eficiente.  
**Alternativas consideradas:** PostgreSQL, Neo4j.

## Anotaciones
* Salvo que se indique lo contrario todos los participantes han participado en la toma de decisiones.
* El registro de decisiones arquitectónicas se introducirá en la documentación de [GitHub Pages del proyecto] (https://arquisoft.github.io/wichat_es4b/#section-design-decisions)
* Se establece la estructura para el registro arquitectónico. Las decisiones se documentarán en Issues con la etiqueta ADR, en la [Wiki del proyecto] (https://github.com/Arquisoft/wichat_es4b/wiki/Registro-de-decisiones-arquitectonicas) y en la [documentación (Arq42 - Punto 9)](https://arquisoft.github.io/wichat_es4b/#section-design-decisions).