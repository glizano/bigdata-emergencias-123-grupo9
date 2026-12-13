# Sistema end-to-end de emergencias de la Línea 123 de Bogotá

Proyecto final (Unidad 5) de Herramientas de Big Data, Maestría en Inteligencia Artificial, Universidad de La Sabana.
Grupo 9: Valerin Correa Garzón, Gabriel Lizano Alvarado, Alejandro Galvis Pulido, Wendy Lorena Correa Zamudio, Laura Rojas Pérez.

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/glizano/bigdata-emergencias-123-grupo9/blob/main/code/Sistema_EndToEnd_Emergencias123_Grupo9.ipynb)

El sistema descarga del portal de datos abiertos de Bogotá **24 meses consecutivos** de llamadas a la Línea 123 (noviembre de 2024 a octubre de 2026), los procesa con **PySpark** en zonas raw, bronze, processed y gold, y alimenta con los cubos de la capa gold el **tablero interactivo** diseñado en la Unidad 4. El mismo cuaderno corre en Google Colab y en Databricks Free Edition.

## Video de la sustentación

[Ver en YouTube](https://youtu.be/OIeWB1uakM0). El mismo video está en `docs/Video_Sustentacion_U5_Grupo9.mp4` y las diapositivas en `docs/Presentacion_U5_Grupo9.pdf`.

## Arquitectura

```mermaid
flowchart TD
    P["Portal de datos abiertos de Bogotá"] -->|"descarga con reintentos"| R["<b>raw/</b><br/>CSV original"]
    R -->|"Pandas: estandarizar"| B["<b>bronze/</b><br/>Parquet UTF-8"]
    B -->|"PySpark: limpieza, calidad,<br/>broadcast joins"| PR["<b>processed/</b><br/>esquema estrella"]
    B -.->|"no cumple reglas"| Q["<b>_rechazados/</b><br/>cuarentena"]
    PR -->|"PySpark: cubos y estadísticas"| G["<b>gold/</b><br/>cubos agregados"]
    G -->|"Arrow → Polars"| T["<b>Tablero</b><br/>Plotly + ipywidgets"]
```

| Zona | Formato y partición | Qué se hace para llegar a ella |
|---|---|---|
| `raw/` | CSV tal como los entrega el portal, `year=AAAA/month=MM/` | Descarga con requests, BeautifulSoup y la API CKAN; reintentos (máx. 4), segunda pasada y validación por archivo |
| `bronze/` | Parquet UTF-8 con 10 columnas estándar, `year=AAAA/month=MM/` | Pandas: codificación, separador y nombres de columna estándar |
| `processed/` | Parquet snappy, 1 archivo por mes, `year=AAAA/month=MM/` (+ `_rechazados/`) | PySpark: esquema explícito, proyección, limpieza, broadcast joins con 3 catálogos, reglas de calidad, cuarentena y caché del DataFrame reutilizado. Es la tabla de hechos del esquema estrella (dimensiones: localidad, tipo, prioridad) |
| `gold/` | `cubo_dia`, `cubo_hora`, `muestra_edad`, `estadisticas` (Parquet) | PySpark: cubos diario y horario, muestra estratificada y estadísticas con dispersión |
| Tablero | Plotly + ipywidgets | Arrow (`toPandas`) a Polars; 9 visualizaciones con filtros de fechas, localidad y tipos |

**Orquestación:** el mismo pipeline corre como flujo de Prefect (`@task` extraer, estandarizar, transformar, cargar, analizar; `@flow`).

## Contenido del repositorio

| Ruta | Contenido |
|---|---|
| `README.md` | Este archivo: despliegue, justificación técnica y evidencia de Databricks |
| `code/Sistema_EndToEnd_Emergencias123_Grupo9.ipynb` | Cuaderno principal, ejecutado (corrida de referencia en Colab). El mismo archivo corre en Databricks |
| `data/raw_para_databricks.zip` | Zona raw: los 24 CSV mensuales tal como los publica el portal (para el *Volume* de Databricks o como respaldo en Colab) |
| `data/gold/` | Capa gold de la corrida de referencia: `cubo_dia`, `cubo_hora`, `muestra_edad` y `estadisticas` (Parquet) |
| `data/reportes/` | Métricas del sistema (`metricas_sistema.xlsx`) y bitácora de la corrida (`sistema_emergencias123.log`) |
| `docs/` | Reporte final y diapositivas (PDF), video de la sustentación (MP4), vista estática del tablero (HTML), diagrama de arquitectura y captura de la ejecución en Databricks |
| `requirements.txt` | Librerías de Python para ejecutar el cuaderno fuera de Colab |

El repositorio guarda el código, la zona raw, las salidas de la corrida de referencia (capa gold, métricas, bitácora y tablero) y la documentación. Las zonas bronze y processed no se versionan: el cuaderno las genera en cada ejecución dentro de `BigData_Emergencias_123/` (todas las escrituras usan `overwrite`, así que repetir la corrida da los mismos datos) y al final empaqueta las salidas en `BigData_Emergencias_123/paquetes/salidas_corrida.zip`.

Datos: conjunto de llamadas a la Línea 123 del Portal de Datos Abiertos de Bogotá (https://datosabiertos.bogota.gov.co). La zona raw se incluye sin modificaciones, solo para reproducir la corrida.

## Instrucciones de despliegue

### Google Colab (entorno de referencia)

1. Abrir el cuaderno en Colab con el botón *Abrir en Colab* de arriba, o descargar `code/Sistema_EndToEnd_Emergencias123_Grupo9.ipynb` y subirlo (*Archivo > Subir cuaderno*).
2. *Entorno de ejecución > Ejecutar todas*. La primera celda instala lo que falte (Colab ya trae PySpark, Pandas, Polars y Plotly; se agregan kaleido y Prefect) y Java si no está.
3. No usa Google Drive ni pide ninguna autorización: el cuaderno descarga los 24 meses del portal (unos minutos) y deja todas las salidas en la sesión. Para no depender del portal, se puede subir `data/raw_para_databricks.zip` al panel de archivos de Colab antes de ejecutar: el cuaderno lo detecta y lo usa.

Tiempo aproximado: 28 minutos en Colab gratuito (2 núcleos, 12 GB), incluida la sección de evaluación de desempeño.

Al terminar, el cuaderno deja en `BigData_Emergencias_123/paquetes/` (panel de archivos de Colab) dos zip: la zona raw (`raw_para_databricks.zip`) y las salidas de la corrida (`salidas_corrida.zip`: gold, reportes, log y tablero). La corrida de referencia de esta entrega se hizo exactamente así, con el mismo cuaderno y sin Drive.

### Databricks Free Edition (validación de portabilidad)

> **Nota sobre la edición de Databricks:** la guía de la actividad menciona Databricks Community Edition. Esa edición fue retirada en 2025 y Databricks la reemplazó por **Databricks Free Edition** (gratuita, con cómputo *serverless*), que es la que usamos para validar la portabilidad ([documentación de Databricks](https://docs.databricks.com/aws/en/getting-started/ce-migration)).

1. Crear una cuenta en Databricks (Free Edition, cómputo *serverless*) e iniciar sesión.
2. En *Catalog*, dentro de `workspace > default`, crear el *Volume* `sies123` (el cuaderno también intenta crearlo).
3. Subir al *Volume* el archivo `data/raw_para_databricks.zip`. Free Edition solo permite salida a internet hacia dominios de confianza, así que el portal de Bogotá normalmente no responde desde allí; el cuaderno lo detecta y usa los archivos del *Volume*.
4. *Workspace > Import*: importar `code/Sistema_EndToEnd_Emergencias123_Grupo9.ipynb`.
5. Conectar el cuaderno al cómputo *serverless* y ejecutar todo (*Run all*). La sección 9 muestra el resumen de la ejecución.

Diferencias que el cuaderno maneja solo: no hay `SparkContext` ni RDD (Spark Connect), algunas configuraciones de Spark no se pueden cambiar, la caché depende de la versión del entorno *serverless* y las rutas deben ser absolutas dentro del *Volume*. Cada una está dentro de un `try/except` que registra la advertencia y continúa. En Databricks se omiten la escalabilidad (para no agotar la cuota diaria gratuita) y la orquestación con Prefect (el cómputo *serverless* no permite su servidor local).

### Local (opcional)

Requiere Python 3.10 o superior y Java 17 (lo necesita PySpark).

```bash
git clone https://github.com/glizano/bigdata-emergencias-123-grupo9.git
cd bigdata-emergencias-123-grupo9
pip install -r requirements.txt
jupyter notebook code/Sistema_EndToEnd_Emergencias123_Grupo9.ipynb
```

La primera celda del cuaderno revisa las librerías e instala las que falten.

## Justificación técnica de las optimizaciones

| Técnica | Qué se hizo | Por qué | Evidencia medida |
|---|---|---|---|
| *Broadcast joins* | Los 3 catálogos (tipos 23 filas, localidades 20, prioridades 8) se difunden a cada ejecutor. `unir_dimension` mide el tamaño y aplica el límite de 200 MB de la guía | La tabla de hechos no se reparte por la red; solo viaja el catálogo | 2,2 a 4,2 veces más lento sin broadcast; 3 frente a 5 intercambios (Exchange) en el plan |
| Particiones de *shuffle* | `spark.sql.shuffle.partitions` = 3 × núcleos (6 en Colab) | Con el valor por defecto (200) el costo de coordinar tareas diminutas supera al cálculo | x1: 1,06 s con 6 frente a 2,25 s con 200; x16: 11,76 s con 6 frente a 15,07 s con 200 |
| Partición física | processed particionado por `year/month` con `repartition` previo: 1 archivo por mes | Evita el problema de archivos pequeños de la U3 (231 archivos de 20 KB) y conserva la poda por periodo | 24 archivos, 5,9 MB |
| Caché | `persist(MEMORY_AND_DISK)` solo en el DataFrame transformado (4 usos) y en la base de la capa gold (4 productos), con `unpersist` explícito | Evita repetir lectura, conversión de fechas y *joins* en cada acción | 65,7 s sin caché frente a 37,0 s con caché (3 consultas) |
| Proyección de columnas | Lectura con esquema explícito y solo las columnas necesarias | Parquet es columnar: lo que no se pide no se lee ni viaja al *driver* | 180,7 MB (21 columnas) frente a 70,1 MB (6 columnas) en el driver |
| Formatos e idempotencia | Parquet snappy en todas las zonas desde bronze; todas las escrituras con `mode("overwrite")` | Lectura columnar y compresión; repetir la corrida no duplica datos | raw 27,0 MB, processed 5,9 MB |
| Sesgo de datos (*skew*) | Se miden los registros de cada partición después de escribir; AQE activo | Una partición desbalanceada deja núcleos ociosos; si apareciera, se usaría *salting* o *bucketing* | 24 particiones de 8.951 a 11.906 registros (CV 8,7 %; la mayor, 1,18 veces el promedio) |
| Manejo de errores y observabilidad | Cada etapa en un bloque `try/except` que registra inicio, fin y duración; decorador de reintentos de red con espera creciente; reglas de calidad que detienen el sistema antes de escribir datos incorrectos; conteo de registros conservados, duplicados y en cuarentena; pico de memoria con `psutil` | Un fallo queda localizado y explicado en el log | 18 etapas, 0 con error |
| Orquestación | Flujo de Prefect (`@flow`) con una tarea (`@task`) por etapa y reintentos en la extracción | Permite programar la corrida mensual con estados y bitácora; reutiliza las mismas funciones | 5 tareas en estado Completed, 99,3 s; mismos conteos que la ejecución celda por celda |

## Resultados de la corrida de referencia

| Indicador | Valor |
|---|---|
| Ventana | noviembre de 2024 a octubre de 2026 (24 meses) |
| Registros leídos / duplicados / en cuarentena / válidos | 243.924 / 724 / 786 / 242.414 |
| Reglas de calidad | 9 de 9 OK |
| raw (CSV) frente a processed (Parquet) | 27,0 MB frente a 5,9 MB |
| Cubos gold | 139.738 filas (diario) y 212.927 (horario) |
| Etapas | 18 etapas, 0 con error, 27,5 minutos |

Benchmark de la construcción del cubo diario (segundos; memoria pico en MB):

| Volumen | Registros | Pandas | Polars | PySpark | Pandas MB | Polars MB |
|---|---|---|---|---|---|---|
| x1 | 242.414 | 0,29 | 0,27 | 0,93 | 120 | 160 |
| x2 | 484.828 | 0,57 | 0,34 | 1,70 | 200 | 286 |
| x4 | 969.656 | 1,45 | 0,61 | 3,15 | 394 | 609 |
| x8 | 1.939.312 | 2,40 | 1,76 | 6,16 | 650 | 1.131 |
| x16 | 3.878.624 | 5,01 | 2,94 | 12,94 | 1.300 | 1.998 |

Indicadores con tendencia central y dispersión:

| Indicador | Promedio ± DE | Mediana (Q1 a Q3) |
|---|---|---|
| Incidentes por día (Bogotá) | 332,1 ± 38,0 | 330,0 (303,0 a 359,8) |
| Incidentes por mes (Bogotá) | 10.100,6 ± 881,9 | 10.009,5 (9.266,5 a 10.732,5) |
| Participación mensual de salud mental | 18,0 ± 3,1 | 17,6 (15,3 a 20,6) |
| Minutos despacho a recepción (registro) | 196,4 ± 88,6 | 192,0 (137,8 a 247,1) |
| Edad (años) (registro) | 46,5 ± 25,5 | 41,0 (25,0 a 70,0) |

Con el volumen real gana una sola máquina (Polars): el costo fijo de Spark pesa más que el cálculo. Al multiplicar los datos por 16, el tiempo de PySpark creció 13,9 veces, el de Pandas 17,0 y el de Polars 11,0. Pandas dejaría de caber en el 70 % de la memoria de Colab hacia 30 millones de registros y Polars hacia 19 millones; Spark procesa por particiones y no tiene ese techo. El detalle está en el reporte final (sección 6).

## Evidencia de ejecución en Databricks

![Ejecución en Databricks Free Edition](docs/ejecucion_databricks.png)

Ejecución en Databricks Free Edition el 11 de diciembre de 2026 (cómputo *serverless*, Spark 4.2.0, 4 núcleos, 12 particiones de *shuffle*): los mismos 24 meses, 243.924 registros leídos y 242.414 válidos que en Colab; las 34 celdas de código terminaron sin errores y ninguna etapa del sistema quedó con error.
