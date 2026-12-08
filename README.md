# 📊 Cloud Data Analytics: Análisis del impacto de los shocks geopolíticos y energéticos en los precios del GLP de 10 kg en Lima Metropolitana (2026)

**Sector:** Hidrocarburos – Energía – GLP  
**Periodo de análisis:** Febrero – marzo de 2026  
**Especialidad:** Cloud Data Analytics | Business Analytics | Energy Market Intelligence  
**Tecnologías:** AWS | Python | Pandas | NumPy | Amazon S3 | AWS CloudShell | Google Colab

---

## 1. Introducción

Durante febrero y marzo de 2026, el mercado energético peruano experimentó acontecimientos extraordinarios que pudieron influir en la disponibilidad y los precios de los combustibles.

Entre los principales acontecimientos destacan:

- **28 de febrero de 2026:** escalada del conflicto bélico en Medio Oriente, generando incertidumbre en los mercados internacionales de hidrocarburos.
- **1 de marzo de 2026:** deflagración en el sistema de transporte de gas natural de Camisea, que afectó el transporte de líquidos de gas natural hacia la planta de fraccionamiento de Pisco.
- **Marzo de 2026:** emergencia energética nacional y aplicación de medidas de restricción del suministro de gas natural.

En este contexto, el proyecto desarrolla un **análisis de datos de los precios minoristas del GLP envasado de 10 kg en Lima Metropolitana**, utilizando herramientas de programación, estadística y computación en la nube.

El propósito es identificar variaciones en los precios, analizar tendencias temporales y evaluar posibles mecanismos de transmisión de los shocks geopolíticos y de abastecimiento hacia el mercado minorista peruano.

## 2. Finalidad del proyecto

**Transformar registros históricos de precios en información estratégica para la inteligencia del mercado energético.**

El proyecto busca comprender cómo los acontecimientos internacionales y las interrupciones de infraestructura energética nacional pueden afectar la disponibilidad de combustibles y trasladarse a los precios que pagan los consumidores.

Asimismo, incorpora herramientas de **Cloud Computing y Data Analytics**, demostrando la aplicación de tecnologías AWS en el almacenamiento y procesamiento de información.

## 3. Objetivos

### Objetivo general

Analizar la evolución de los precios minoristas del GLP envasado de 10 kg en Lima Metropolitana durante febrero y marzo de 2026, evaluando su comportamiento frente a los shocks geopolíticos internacionales y las interrupciones del abastecimiento energético nacional.

### Objetivos específicos

- **Procesamiento de datos:** consolidar, limpiar y estructurar registros históricos de precios.
- **Infraestructura cloud:** utilizar servicios de AWS para almacenar y administrar datasets.
- **Análisis estadístico:** calcular indicadores semanales de media, mediana, desviación estándar y cantidad de registros.
- **Análisis de variaciones:** identificar cambios porcentuales antes y después de los acontecimientos.
- **Análisis de dispersión:** evaluar la heterogeneidad de precios entre establecimientos comerciales.
- **Interpretación económica:** examinar posibles mecanismos de transmisión de shocks internacionales y nacionales.
- **Inteligencia comercial:** generar información cuantitativa para el monitoreo y la toma de decisiones en el mercado energético.

## 4. Gráfico principal: Evolución de precios del GLP

El siguiente gráfico representa la comparación de los precios promedio semanales en dos fechas relevantes del periodo de estudio.

![Evolución de precios del GLP](assets/evolucion_precios_glp.png)

**Principal hallazgo:** el precio promedio semanal pasó de S/ 48.02 a S/ 53.83, registrando un incremento de **12.10%** entre el 23 de febrero y el 9 de marzo de 2026.

*Nota: incorporar en esta imagen la serie semanal completa para mostrar la evolución temporal y los acontecimientos de referencia.*

## 5. Metodología de análisis

El desarrollo del proyecto comprende las siguientes etapas:

| Etapa | Descripción |
|---|---|
| **1. Data Acquisition** | Lectura y consolidación de archivos históricos Excel. |
| **2. Cloud Storage** | Almacenamiento de datasets mediante Amazon S3. |
| **3. Data Cleaning** | Tratamiento de valores nulos y validación de registros. |
| **4. Exploratory Data Analysis (EDA)** | Identificación de tendencias, distribuciones y patrones. |
| **5. Statistical Analysis** | Cálculo de indicadores estadísticos y variaciones porcentuales. |
| **6. Time Series Analysis** | Agregación y comparación de precios semanales. |
| **7. Business Interpretation** | Evaluación de posibles efectos económicos de los acontecimientos. |

## 6. Principales resultados

### Indicadores de precios

| Indicador | Resultado |
|---|---:|
| **Precio promedio inicial (23/02/2026)** | S/ 48.02 |
| **Precio promedio final (09/03/2026)** | S/ 53.83 |
| **Incremento absoluto** | S/ 5.81 |
| **Variación porcentual** | **+12.10%** |

### Hallazgos estadísticos

- **Incremento del precio promedio:** aumento de aproximadamente 12.10% entre las semanas comparadas.
- **Correlación de variaciones:** 0.226 para los precios promedio y 0.172 para los precios medianos.
- **Heterogeneidad comercial:** los cambios de precios no necesariamente ocurrieron de manera sincronizada entre establecimientos.
- **Comportamiento del mercado:** los resultados muestran una alteración de la dinámica de precios durante el periodo analizado.

## 7. Conclusiones

El análisis identifica un **incremento del 12.10% en el precio promedio semanal del GLP envasado de 10 kg**, pasando de S/ 48.02 a S/ 53.83 entre el 23 de febrero y el 9 de marzo de 2026.

Este comportamiento coincide temporalmente con dos acontecimientos extraordinarios:

**1. Shock geopolítico internacional**

La escalada del conflicto bélico en Medio Oriente pudo generar incertidumbre sobre el suministro internacional de hidrocarburos y presiones sobre los costos de importación y abastecimiento.

**2. Shock de abastecimiento energético nacional**

La deflagración del sistema de transporte de Camisea afectó el transporte de líquidos de gas natural, materia prima utilizada en la producción nacional de GLP.

La hipótesis económica es que **ambos acontecimientos pudieron ejercer presiones simultáneas sobre el mercado peruano**, combinando incertidumbre internacional con restricciones nacionales de abastecimiento.

El incidente de Camisea representa un mecanismo de transmisión particularmente directo sobre la disponibilidad de GLP, mientras que el conflicto geopolítico pudo contribuir a las presiones sobre los mercados internacionales y los costos de suministro.

Sin embargo, **la evidencia descriptiva identifica una coincidencia temporal, pero no demuestra causalidad ni permite cuantificar la contribución individual de cada acontecimiento**.

Para profundizar la investigación se requiere incorporar variables adicionales como precios internacionales de referencia (Mont Belvieu), tipo de cambio, costos logísticos, importaciones e inventarios, utilizando modelos econométricos y técnicas de análisis de series temporales.

**Conclusión central:** el periodo estudiado constituye un caso relevante para comprender cómo la combinación de shocks geopolíticos e interrupciones de infraestructura energética puede trasladarse a los precios minoristas de los combustibles y afectar directamente al consumidor peruano.

## 8. Arquitectura tecnológica y herramientas utilizadas

El proyecto integra herramientas de **Cloud Computing, procesamiento de datos y análisis estadístico**, utilizando servicios de Amazon Web Services como infraestructura de almacenamiento y administración de datasets.

| Tecnología | Características y aplicación |
|---|---|
| **Amazon Web Services (AWS)** | Infraestructura cloud para almacenamiento y administración de información. |
| **Amazon S3** | Almacenamiento de archivos Excel y datasets en la nube. |
| **AWS CloudShell** | Entorno de terminal para administrar recursos y ejecutar comandos en AWS. |
| **Python** | Lenguaje de programación para procesamiento y análisis estadístico. |
| **Pandas** | Limpieza, transformación, manipulación y agregación de datos. |
| **NumPy** | Operaciones numéricas y cálculos estadísticos. |
| **Google Colab** | Entorno de desarrollo y ejecución de notebooks Python. |
| **Microsoft Excel** | Fuente de datos, revisión y preparación de registros históricos. |

### Arquitectura del flujo de datos

```text
             DATA SOURCE
             Excel / CSV
                  |
                  v
        AMAZON WEB SERVICES
                  |
          +-------+-------+
          |               |
          v               v
      Amazon S3       AWS CloudShell
    Cloud Storage    Gestión de recursos
          |               |
          +-------+-------+
                  |
                  v
           PYTHON ANALYTICS
                  |
          +-------+-------+
          |               |
          v               v
        Pandas           NumPy
          |               |
          +-------+-------+
                  |
                  v
         STATISTICAL ANALYSIS
                  |
          +-------+-------+
          |               |
          v               v
       EDA / KPI      Time Series
          |               |
          +-------+-------+
                  |
                  v
          BUSINESS INTELLIGENCE
          Evolución de precios
          Indicadores estadísticos
          Variaciones y hallazgos
```

*Nota: el diagrama representa la arquitectura lógica del proyecto. Google Colab se utiliza como entorno de análisis complementario; no implica que todos los procesos estén automatizados en AWS.*

## 9. Técnicas analíticas aplicadas

- **Data Cleaning:** limpieza y validación de registros.
- **Data Transformation:** transformación y estructuración de datasets.
- **Exploratory Data Analysis (EDA):** exploración de patrones y tendencias.
- **Descriptive Statistics:** cálculo de indicadores estadísticos.
- **Time Series Analysis:** análisis de evolución temporal de precios.
- **Correlation Analysis:** evaluación de relaciones entre variaciones de indicadores.
- **Business Analytics:** interpretación económica de los resultados.

## 10. Líneas de investigación futuras

- **Interrupted Time Series:** identificar cambios de nivel y tendencia asociados a los acontecimientos.
- **Regression Analysis:** estimar la influencia de variables internacionales y nacionales sobre los precios minoristas.
- **Price Transmission:** evaluar la transmisión de precios internacionales hacia el mercado peruano.
- **Forecasting:** desarrollar modelos predictivos de precios del GLP.
- **Cloud Data Engineering:** automatizar la ingesta, transformación y almacenamiento de datos mediante servicios AWS.
- **Energy Market Intelligence:** implementar sistemas de monitoreo y alertas tempranas sobre variaciones de precios.

## 11. Aplicación empresarial

El proyecto demuestra cómo la **analítica de datos aplicada al sector energético** puede convertirse en una herramienta de inteligencia comercial y gestión estratégica.

Sus principales aplicaciones potenciales son:

- **Monitoreo de precios:** seguimiento de las variaciones del mercado minorista.
- **Gestión de riesgos:** identificación de posibles alteraciones en las cadenas de abastecimiento.
- **Inteligencia de mercado:** identificación de patrones comerciales y dispersión de precios.
- **Soporte a decisiones:** generación de indicadores para planificación de abastecimiento y estrategias comerciales.
- **Análisis predictivo:** desarrollo futuro de modelos para anticipar cambios en los precios de los combustibles.

---

## 12. Estructura del repositorio

```text
GLP-Price-Analytics/
│
├── README.md
│
├── assets/
│   └── evolucion_precios_glp.png
│
├── data/
│   └── precios_semanales.csv
│
├── notebooks/
│   └── analisis_precios_glp.ipynb
│
├── scripts/
│   └── procesamiento_datos.py
│
├── aws/
│   └── configuracion_s3.md
│
└── requirements.txt
```

## 13. Perfil técnico del proyecto

**Cloud Computing:** Amazon Web Services (AWS)  
**Cloud Storage:** Amazon S3  
**Cloud Environment:** AWS CloudShell  
**Programming:** Python  
**Data Manipulation:** Pandas | NumPy  
**Analytics:** EDA | Statistical Analysis | Time Series  
**Business Domain:** Energy | Hydrocarbons | GLP Market Intelligence

---

**Proyecto de analítica de datos aplicado al mercado energético peruano.**

**Enfoque profesional:** Cloud Data Analytics | Business Intelligence
