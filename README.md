# SQL Data Quality & Operational SLAs Analysis

Este repositorio contiene un proyecto analítico enfocado en la **auditoría de calidad de datos (Data Quality & Governance)** y la **evaluación de acuerdos de nivel de servicio (SLAs) e indicadores de satisfacción (CSAT)** en una operación de soporte técnico y gestión de clientes mediante consultas SQL nativas en Python (SQLite).

## 1. Objetivo del Negocio
El propósito principal de este análisis es evaluar la integridad funcional de los datos registrados en el sistema de gestión de tickets/CRM, identificar anomalías en los registros operativos (duplicados, inconsistencias temporales, nulos críticos) y generar métricas consolidadas sobre el tiempo de resolución y cumplimiento de SLAs por nivel de prioridad.

## 2. Caso de Uso & Reglas de Negocio
* **Regla de Calidad 1:** No deben existir tickets con registros de clientes vacíos (`NULL`).
* **Regla de Calidad 2:** La fecha de resolución debe ser estrictamente posterior a la fecha de creación del ticket.
* **Regla de Calidad 3:** Un ticket en estado 'Cerrado' debe incluir obligatoriamente la fecha de resolución.
* **Regla de SLA:**
  * Prioridad Alta: Resolución ≤ 4 horas.
  * Prioridad Media: Resolución ≤ 24 horas.
  * Prioridad Baja: Resolución ≤ 48 horas.

## 3. Estructura de la Base de Datos
| Campo | Tipo de Dato | Descripción |
| :--- | :--- | :--- |
| `ticket_id` | INTEGER | Identificador único del caso / ticket |
| `cliente_id` | TEXT | Código identificador del cliente B2B/B2C |
| `fecha_creacion` | DATETIME / TEXT | Sello de tiempo al momento del registro |
| `fecha_resolucion` | DATETIME / TEXT | Sello de tiempo al cierre del caso |
| `categoria` | TEXT | Soporte Técnico, Facturación, Consultoría |
| `prioridad` | TEXT | Alta, Media, Baja |
| `estado` | TEXT | Cerrado, En Proceso |
| `satisfaccion_csat` | INTEGER | Puntuación de satisfacción del cliente (1 a 5) |
| `agente_asignado` | TEXT | Nombre del agente de operaciones responsable |

## 4. Estructura del Proyecto & Consultas SQL
El análisis incluye:
1. **Poblado de base de datosSQLite** con casos de prueba y anomalías operativas.
2. **Auditoría de Data Quality:** Diagnóstico automático de registros faltantes e inconsistencias de fechas.
3. **Métricas de SLAs & CSAT:** Cálculo del porcentaje de cumplimiento de SLA y tiempo promedio de atención por prioridad usando expresiones CTE y agregaciones en SQL.

## 5. Hallazgos y Conclusiones
* **Calidad de Datos:** Se identificó un porcentaje de anomalías en los registros crudos (tickets duplicados y fechas de resolución invertidas), resolviendo la limpieza mediante un filtro de saneamiento en SQL.
* **Desempeño de SLA:** Los casos de prioridad Alta mostraron un cumplimiento óptimo bajo la regla de negocio de menos de 4 horas.
* **Impacto en CSAT:** Existe una relación directa entre los tiempos prolongados de resolución y la reducción en el indicador de satisfacción.

## 6. Tecnologías Utilizadas
* **Lenguaje:** Python 3 / SQL Nativo (SQLite)
* **Entorno:** Google Colab / Jupyter Notebook
* **Librerías de Soporte:** Pandas
