# 📊 Cloud Data Analytics | Análisis de precios del GLP de 10 kg en Perú (2026)

**Sector:** Hidrocarburos – Energía – GLP  
**Periodo de análisis:** Enero – octubre de 2026  
**Especialidad:** Cloud Data Analytics | Business Analytics | Energy Market Intelligence  
**Tecnologías:** AWS | Amazon S3 | Python | Pandas | NumPy | Matplotlib | Seaborn | Google Colab

---

## 1. Introducción

El presente proyecto desarrolla un análisis de datos del mercado minorista de GLP envasado en cilindros de 10 kg en Perú durante 2026.

El estudio utiliza registros de precios de venta de establecimientos comerciales, con el propósito de identificar patrones geográficos, variaciones temporales y posibles alteraciones del comportamiento del mercado energético.

Se consideran dos acontecimientos extraordinarios de especial interés:

- **28 de febrero de 2026:** escalada del conflicto geopolítico en Medio Oriente.
- **1 de marzo de 2026:** deflagración en el sistema de transporte de gas natural de Camisea, que afectó el transporte de líquidos de gas natural hacia la planta de fraccionamiento de Pisco.

Estos acontecimientos permiten examinar posibles mecanismos de transmisión de shocks internacionales y restricciones nacionales de abastecimiento hacia los precios minoristas.

## 2. Objetivos del proyecto

### Objetivo general

Analizar el comportamiento de los precios minoristas del GLP envasado de 10 kg en Perú durante 2026, utilizando herramientas de procesamiento de datos, análisis estadístico y computación en la nube.

### Objetivos específicos

- Procesar y consolidar registros históricos de precios.
- Utilizar Amazon S3 como infraestructura de almacenamiento de datos.
- Identificar diferencias de precios entre departamentos y distritos.
- Analizar la evolución mensual y semanal de los precios.
- Calcular indicadores estadísticos de media, mediana, desviación estándar y variación porcentual.
- Evaluar la dispersión y sincronización de los cambios de precios entre establecimientos.
- Examinar posibles efectos de los acontecimientos geopolíticos y energéticos.
- Generar información para inteligencia comercial y toma de decisiones.

## 3. Fuente y procesamiento de datos

**Fuente de información:** registros de precios de venta del GLP publicados en el sistema de información de precios de combustibles.

**Archivo de origen:** `GLP-Registro-precios-PIC-PE-V-2026 (3).xlsx`

El archivo se almacena en Amazon S3 y se recupera mediante Python utilizando la biblioteca Boto3.

### Características del conjunto de datos

| Característica | Descripción |
|---|---|
| Producto | GLP en cilindros de 10 kg |
| Cobertura | Perú |
| Periodo | Enero – octubre de 2026 |
| Registros identificados | 379,873 |
| Variables | 14 columnas |
| Formato original | Excel (.xlsx) |
| Almacenamiento | Amazon S3 |

Entre las principales variables se encuentran:

- Departamento, provincia y distrito.
- Fecha de registro.
- Razón social y RUC.
- Marca comercial.
- Producto.
- Precio de venta en soles.

**Criterio de depuración:** se consideran registros correspondientes al producto GLP en cilindros de 10 kg y se aplica el filtro de precios superior a S/ 30, según el procesamiento del notebook.

## 4. Análisis exploratorio y visualización de datos

Esta sección presenta las principales visualizaciones obtenidas mediante Python, Pandas, Matplotlib y Seaborn.

### 4.1. Precio promedio por departamento

Compara los precios promedio del GLP en cilindros de 10 kg entre los departamentos del Perú.

![Precio promedio por departamento](assets/precio_promedio_departamentos.png)

**Objetivo analítico:** identificar diferencias geográficas y posibles brechas de precios entre mercados regionales.

### 4.2. Comparación de precios por distritos de Lima Metropolitana

Identifica los diez distritos con los precios promedio más elevados y los diez con los precios más económicos.

![Comparación de precios por distritos](assets/precios_distritos_lima.png)

**Objetivo analítico:** identificar diferencias comerciales dentro del mercado de Lima Metropolitana.

### 4.3. Evolución mensual del precio promedio nacional

Visualiza el comportamiento mensual del precio promedio del GLP de 10 kg durante 2026.

![Evolución mensual del precio del GLP](assets/evolucion_mensual_glp.png)

**Objetivo analítico:** reconocer tendencias, fluctuaciones y cambios en el comportamiento del mercado energético.

### 4.4. Evolución semanal y acontecimientos extraordinarios

Presenta la evolución del precio promedio semanal del GLP de 10 kg, incorporando una referencia temporal al inicio del conflicto geopolítico del 28 de febrero de 2026.

![Evolución semanal y shocks energéticos](assets/evolucion_semanal_shocks.png)

**Objetivo analítico:** examinar el comportamiento de los precios antes y después de los acontecimientos extraordinarios.

## 5. Análisis estadístico

Se desarrollan indicadores estadísticos para comprender la evolución y dispersión de los precios.

### Indicadores semanales

| Indicador | Descripción |
|---|---|
| Precio promedio | Media semanal de los precios registrados |
| Precio mediano | Valor central de los registros |
| Registros | Cantidad de observaciones semanales |
| Desviación estándar | Dispersión de los precios |
| Variación porcentual | Cambio relativo respecto a la semana anterior |

### Análisis de correlaciones

Se aplican dos métodos:

- **Pearson:** identifica relaciones lineales entre variables numéricas.
- **Spearman:** evalúa relaciones monotónicas mediante rangos.

También se construye un panel de precios por establecimiento, distrito y marca para estudiar la correlación entre sus variaciones porcentuales semanales.

### Análisis de variaciones comerciales

Se calcula el porcentaje de establecimientos cuyos precios aumentaron en cada semana, con el propósito de evaluar si los movimientos del mercado fueron generalizados o heterogéneos.

## 6. Principales resultados

### Evolución de precios durante el periodo de acontecimientos extraordinarios

| Indicador | Resultado |
|---|---:|
| Precio promedio semanal (23/02/2026) | S/ 48.02 |
| Precio promedio semanal (09/03/2026) | S/ 53.83 |
| Incremento absoluto | S/ 5.81 |
| Variación porcentual | +12.10% |

El incremento se observa entre dos semanas de referencia y coincide temporalmente con acontecimientos extraordinarios en los mercados energéticos internacionales y nacionales.

### Interpretación económica

Los resultados permiten plantear dos posibles mecanismos:

1. **Shock internacional:** la escalada geopolítica pudo incrementar la incertidumbre sobre los mercados internacionales de hidrocarburos.
2. **Shock nacional:** las restricciones vinculadas al sistema de transporte de Camisea pudieron generar presiones sobre la disponibilidad de líquidos de gas natural y el abastecimiento de GLP.

Es importante señalar que la coincidencia temporal no demuestra causalidad. Para identificar los efectos individuales se requiere incorporar variables adicionales y desarrollar modelos econométricos.

## 7. Metodología y flujo de procesamiento

El proyecto comprende las siguientes etapas:

| Etapa | Proceso | Herramientas |
|---|---|---|
| 1 | Data Acquisition | Excel |
| 2 | Cloud Storage | Amazon S3 |
| 3 | Data Extraction | Boto3 |
| 4 | Data Cleaning | Pandas |
| 5 | Data Transformation | Pandas / NumPy |
| 6 | Exploratory Data Analysis | Python |
| 7 | Statistical Analysis | Pandas / NumPy |
| 8 | Data Visualization | Matplotlib / Seaborn |
| 9 | Business Interpretation | Energy Analytics |

### Arquitectura lógica

```text
             DATA SOURCE
             Excel / XLSX
                  |
                  v
             AMAZON S3
           Cloud Storage
                  |
                  v
          AWS CLOUDSHELL
       Gestión de recursos
                  |
                  v
          PYTHON / BOTO3
          Extracción de datos
                  |
                  v
          PANDAS / NUMPY
        Limpieza y transformación
                  |
                  v
        EXPLORATORY DATA ANALYSIS
                  |
          +-------+-------+
          |               |
          v               v
    STATISTICAL       TIME SERIES
     ANALYSIS          ANALYSIS
          |               |
          +-------+-------+
                  |
                  v
          DATA VISUALIZATION
          Matplotlib / Seaborn
                  |
                  v
         ENERGY MARKET INTELLIGENCE
          Indicadores y hallazgos
```

**Nota:** representa el flujo lógico de trabajo del proyecto. Google Colab se utiliza como entorno de ejecución y análisis complementario. No se afirma que el procesamiento esté completamente automatizado mediante AWS.

## 8. Tecnologías utilizadas

| Tecnología | Aplicación |
|---|---|
| Amazon Web Services | Infraestructura cloud |
| Amazon S3 | Almacenamiento de archivos |
| AWS CloudShell | Administración de recursos AWS |
| Python | Procesamiento y análisis |
| Boto3 | Conexión con servicios AWS |
| Pandas | Manipulación y transformación |
| NumPy | Cálculos numéricos |
| Matplotlib | Visualización estadística |
| Seaborn | Gráficos analíticos |
| Google Colab | Desarrollo y ejecución del notebook |
| Microsoft Excel | Fuente de datos |

## 9. Líneas de investigación futuras

- Interrupted Time Series: evaluar cambios de nivel y tendencia asociados a acontecimientos extraordinarios.
- Regression Analysis: estudiar la relación entre variables internacionales y precios minoristas.
- Price Transmission: analizar la transmisión de precios internacionales hacia el mercado peruano.
- Forecasting: desarrollar modelos predictivos de precios del GLP.
- Cloud Data Engineering: automatizar la ingesta y transformación de datos.
- Energy Market Intelligence: implementar alertas tempranas ante variaciones significativas.

## 10. Aplicación empresarial

El proyecto tiene aplicaciones potenciales en:

- **Inteligencia comercial:** monitoreo de precios y competencia.
- **Gestión de abastecimiento:** identificación de alteraciones en los mercados regionales.
- **Gestión de riesgos:** evaluación de escenarios de volatilidad energética.
- **Pricing Analytics:** análisis de diferencias y dispersión de precios.
- **Business Intelligence:** generación de indicadores para decisiones comerciales.
- **Análisis predictivo:** anticipación de posibles cambios en el mercado energético.

## 11. Estructura del repositorio

```text
GLP_precio_S3_analisis_2026/
│
├── README.md
│
├── GLP_precio_s3_analisis (1).ipynb
│
├── assets/
│   ├── precio_promedio_departamentos.png
│   ├── precios_distritos_lima.png
│   ├── evolucion_mensual_glp.png
│   └── evolucion_semanal_shocks.png
│
└── requirements.txt
```

## 12. Ejecución del proyecto

1. Acceder al notebook de Google Colab.
2. Configurar las credenciales AWS mediante Google Colab Secrets.
3. Conectarse al bucket de Amazon S3.
4. Descargar el archivo histórico de precios.
5. Ejecutar las etapas de limpieza y transformación.
6. Ejecutar los análisis estadísticos y gráficos.
7. Exportar las visualizaciones en formato PNG.
8. Incorporar las imágenes en la carpeta `assets/` del repositorio.

### Notebook de análisis

[GLP_precio_s3_analisis (1).ipynb](GLP_precio_s3_analisis%20%281%29.ipynb)

## 13. Perfil técnico del proyecto

**Cloud Computing:** Amazon Web Services  
**Cloud Storage:** Amazon S3  
**Cloud Environment:** AWS CloudShell  
**Programming:** Python  
**Data Engineering:** Boto3 | Data Processing  
**Data Analytics:** Pandas | NumPy  
**Visualization:** Matplotlib | Seaborn  
**Statistical Analysis:** Descriptive Statistics | Correlation Analysis  
**Time Series:** Weekly and Monthly Analysis  
**Business Domain:** Energy | Hydrocarbons | GLP Market Intelligence

---

**Proyecto de Cloud Data Analytics aplicado al mercado energético peruano.**

*Data Analytics | Business Intelligence | Energy Market Intelligence.*
