# Evaluación de migración a Databricks — Caso VuelosDMC (5 drivers)

> **Referencia:** `sessions/sesion-1-fundamentos-databricks.html` — Slide 24 (*Los 5 drivers para migrar un proyecto de ML a Databricks*) y Slide 38 (*Paso 10. Evalúa la migración del caso con los 5 drivers*).  
> **Destino sugerido:** Copiar en una celda de texto (Markdown) del notebook `99_bitacora`.

---

## Matriz de evaluación (VuelosDMC)

| Driver | Puntaje (1–5) | Evidencia en el caso |
| :--- | :---: | :--- |
| **1. Escalamiento y datos voluminosos** | **4** | 3 M de filas, 614 MB (`flights_sample_3m.csv`, 2019–agosto 2023); pandas usa varias veces el tamaño del archivo en RAM. Al agregar variables históricas/ventanas (o escalar al historial completo de vuelos), el procesamiento y entrenamiento en una laptop se vuelven lentos o fuerzan a muestrear por necesidad. |
| **2. Integración con el ecosistema de datos** | **3** | En el caso base el insumo es un único archivo CSV estático descargado de Kaggle; sin embargo, al ingestar y persistir en Unity Catalog (`workspace.vuelos.vuelos_bronze`), queda listo en el lakehouse (Delta) para encadenar capas *silver*/*gold*, SQL y entrenamiento sin copias manuales ni archivos sueltos. |
| **3. MLOps: integración con producción** | **4** | El objetivo del negocio es avisar a los pasajeros **antes de despegar** si el vuelo tendrá ≥ 15 min de retraso. Operar esto con un `.pkl` enviado manualmente o sin registro de versiones, métricas y umbral de decisión no es sostenible; MLflow y el registro de modelos en Unity Catalog resuelven versionado, trazabilidad y despliegue. |
| **4. Gobierno: seguridad, linaje y auditoría** | **3** | El dataset público de vuelos no tiene PII crítica de clientes, pero en un entorno real de aerolínea sí se requiere control de acceso, historial de cambios (Delta) y trazabilidad de qué datos y versión de código generaron cada modelo. Unity Catalog centraliza permisos, esquema explícito y linaje. |
| **5. Productividad y estandarización** | **4** | Hoy el flujo típico en una laptop genera notebooks sueltos, rutas locales y resultados no reproducibles. Estandarizar en Databricks (notebooks ordenados `00_configuracion` → `01_ingesta_bronze` → *silver* → *MLlib* → *MLflow* en cómputo serverless) permite que otro equipo reutilice y re-ejecute el pipeline de principio a fin. |

---

## Recomendación

**Migrar solo una parte / migrar de forma gradual (recomendado: migrar el pipeline si el modelo se va a operar y escalar).**  
Aunque el archivo actual (`614 MB`, 3 M de filas) podría explorarse con una muestra en una máquina local, el volumen de datos al crecer el histórico y, sobre todo, la necesidad de pasar el modelo a operación (avisar retrasos antes del despegue con reproducibilidad, versionado y linaje) justifican migrar a Databricks. Conviene mantener la exploración rápida con muestras pequeñas cuando aplique, pero construir en el lakehouse el flujo productivo sobre Delta, Spark/MLlib, Unity Catalog y MLflow.

---

## Resumen de criterios del marco (Slide 24)

| Driver | Pregunta clave | Señal de que conviene migrar |
| :--- | :--- | :--- |
| **1. Escalamiento y datos voluminosos** | ¿Los datos o el entrenamiento ya no caben o tardan demasiado? | Muestreas por necesidad, no por diseño; el reentrenamiento tarda horas. |
| **2. Integración con el ecosistema de datos** | ¿Dónde viven hoy los datos de entrada? | Ya están en el lakehouse; hoy los copias a mano a otro lado. |
| **3. MLOps: integración con producción** | ¿Cómo pasa el modelo a quien lo opera? | Modelos enviados por correo, sin versión ni métricas registradas. |
| **4. Gobierno: seguridad, linaje y auditoría** | ¿Sabes quién usó qué datos para qué modelo? | Datos sensibles en laptops; nadie puede reconstruir un entrenamiento. |
| **5. Productividad y estandarización** | ¿Cada persona trabaja con su propia herramienta y proceso? | Procesos manuales repetidos, notebooks sueltos, resultados no reproducibles. |
