Entrega del proyecto final del curso de Databricks

# Proyecto Final - Databricks

Proyecto final del curso de Ingeniería de Datos e Inteligencia Artificial con Databricks.

## Objetivo

Implementar dos productos de datos utilizando la arquitectura Medallón (Bronce, Plata y Oro), aplicando técnicas de procesamiento Batch y Structured Streaming.

## Productos de datos

### 1. Comercial (Batch)

- Ingesta incremental de archivos CSV mediante COPY INTO.
- Limpieza, transformación y validación de datos.
- Gestión de datos históricos mediante SCD Tipo 2.
- Construcción de indicadores comerciales.
- Orquestación mediante un Job programado cada 24 horas.

### 2. Telemetría (Real Time)

- Ingesta incremental de lecturas de sensores mediante Structured Streaming.
- Limpieza y eliminación de registros duplicados.
- Gestión de checkpoints e idempotencia.
- Clasificación de alertas e indicadores de temperatura.
- Orquestación mediante un Job con trigger File Arrival.

## Arquitectura Medallón

- **Bronce:** almacenamiento de datos originales.
- **Plata:** limpieza, transformación y validación de datos.
- **Oro:** construcción de indicadores para análisis de información.

## Tecnologías utilizadas

- Databricks Free Edition
- Python y PySpark
- Spark SQL
- Delta Lake
- Unity Catalog
- Structured Streaming
- Databricks Jobs
- Git y GitHub

## Autor

Larry Tijaro  
Ingeniero Electrónico | Magíster en Analítica de Datos
