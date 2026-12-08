# 📊 Análisis del impacto de los shocks geopolíticos y energéticos en los precios del GLP envasado de 10 kg en Lima Metropolitana (2026)

**Área:** Data Analytics | Business Intelligence | Energy Market Intelligence  
**Sector:** Hidrocarburos – GLP – Mercado energético peruano  
**Periodo de análisis:** Febrero – marzo de 2026  
**Enfoque:** Análisis exploratorio, estadística descriptiva y evaluación de shocks de precios.

---

## 1. Introducción

Durante febrero y marzo de 2026, el mercado energético peruano experimentó acontecimientos extraordinarios que pudieron influir en la disponibilidad y los precios de los combustibles.

Entre los principales acontecimientos destacan:

- **28 de febrero de 2026:** escalada del conflicto bélico en Medio Oriente, generando incertidumbre en los mercados internacionales de hidrocarburos.
- **1 de marzo de 2026:** deflagración en el sistema de transporte de gas natural de Camisea, que afectó el transporte de líquidos de gas natural hacia la planta de fraccionamiento de Pisco.
- **Marzo de 2026:** emergencia energética nacional y aplicación de medidas de restricción del suministro de gas natural.

En este contexto, el proyecto desarrolla un **análisis estadístico de los precios minoristas del GLP envasado de 10 kg en Lima Metropolitana**, con el propósito de identificar variaciones, tendencias y posibles relaciones entre los acontecimientos geopolíticos, las restricciones de abastecimiento y el comportamiento comercial del mercado.

## 2. Finalidad del proyecto

**Comprender la dinámica de formación de precios del GLP en el mercado peruano** frente a acontecimientos extraordinarios que afectan las cadenas de suministro energético.

El estudio busca transformar registros históricos de precios en **información cuantitativa y conocimiento económico**, proporcionando evidencia para interpretar el comportamiento del mercado y apoyar la toma de decisiones comerciales.

## 3. Objetivos

### Objetivo general

**Analizar la evolución de los precios minoristas del GLP envasado de 10 kg en Lima Metropolitana durante febrero y marzo de 2026**, evaluando su comportamiento frente a los shocks geopolíticos internacionales y las interrupciones del abastecimiento energético nacional.

### Objetivos específicos

- **Procesamiento de datos:** consolidar, limpiar y estructurar registros históricos de precios.
- **Análisis estadístico:** calcular indicadores semanales de media, mediana, desviación estándar y volumen de registros.
- **Análisis de variaciones:** identificar cambios porcentuales en los precios antes y después de los acontecimientos.
- **Análisis de dispersión:** evaluar la heterogeneidad de precios entre establecimientos comerciales.
- **Interpretación económica:** examinar posibles mecanismos de transmisión de shocks internacionales y nacionales hacia el mercado minorista.
- **Inteligencia comercial:** generar información cuantitativa para el monitoreo de precios y la evaluación del comportamiento del mercado energético.

## 4. Metodología de análisis

El desarrollo del proyecto comprende las siguientes etapas:

| Etapa | Descripción |
|---|---|
| **1. Extracción de datos** | Lectura y consolidación de archivos históricos en formato Excel. |
| **2. Limpieza de datos** | Tratamiento de valores nulos, validación de registros y selección del GLP de 10 kg. |
| **3. Análisis exploratorio (EDA)** | Identificación de tendencias, distribuciones y patrones de comportamiento. |
| **4. Análisis estadístico** | Cálculo de promedios, medianas, desviaciones estándar y variaciones porcentuales. |
| **5. Agregación temporal** | Construcción de indicadores de precios con frecuencia semanal. |
| **6. Análisis comparativo** | Evaluación del comportamiento de precios antes y después de los acontecimientos. |
| **7. Interpretación económica** | Formulación de hipótesis sobre los efectos de los shocks energéticos. |

## 5. Principales resultados

La comparación de los precios promedio semanales evidencia un incremento durante el periodo de estudio.

### Indicadores de precios

| Indicador | Resultado |
|---|---:|
| **Precio promedio inicial (23/02/2026)** | S/ 48.02 |
| **Precio promedio final (09/03/2026)** | S/ 53.83 |
| **Incremento absoluto** | S/ 5.81 |
| **Variación porcentual** | **+12.10%** |

### Hallazgos estadísticos

- **Incremento del precio promedio:** se observa un aumento de aproximadamente 12.10% entre las semanas comparadas.
- **Correlación de variaciones:** 0.226 para los precios promedio y 0.172 para los precios medianos.
- **Heterogeneidad comercial:** los cambios de precios no necesariamente ocurrieron de manera sincronizada entre los establecimientos.
- **Comportamiento del mercado:** los resultados sugieren una alteración de la dinámica de precios durante el periodo analizado.

## 6. Conclusiones

El análisis identifica un **incremento del 12.10% en el precio promedio semanal del GLP envasado de 10 kg**, pasando de S/ 48.02 a S/ 53.83 entre el 23 de febrero y el 9 de marzo de 2026.

Este comportamiento coincide temporalmente con dos acontecimientos extraordinarios:

1. **Shock geopolítico internacional:** el conflicto bélico en Medio Oriente pudo generar incertidumbre sobre el suministro internacional de hidrocarburos y presiones sobre los costos de importación.
2. **Shock de abastecimiento nacional:** la deflagración del sistema de transporte de Camisea afectó el transporte de líquidos de gas natural, materia prima utilizada en la producción nacional de GLP.

La hipótesis económica es que **ambos acontecimientos pudieron ejercer presiones simultáneas sobre el mercado peruano**, combinando incertidumbre internacional con restricciones nacionales de abastecimiento.

El incidente de Camisea representa un mecanismo de transmisión particularmente directo sobre la disponibilidad de GLP, mientras que el conflicto geopolítico pudo contribuir a las presiones sobre los mercados internacionales y los costos de suministro.

No obstante, **la evidencia descriptiva permite identificar una coincidencia temporal, pero no demostrar causalidad ni cuantificar la contribución individual de cada acontecimiento**.

Para profundizar la investigación se requiere incorporar variables adicionales como precios internacionales de referencia (Mont Belvieu), tipo de cambio, costos logísticos, importaciones e inventarios, utilizando modelos econométricos y técnicas de análisis de series temporales.

**Conclusión central:** el periodo estudiado constituye un caso relevante para comprender cómo la combinación de shocks geopolíticos e interrupciones de infraestructura energética puede trasladarse a los precios minoristas de los combustibles y afectar directamente al consumidor peruano.

## 7. Tecnologías y herramientas utilizadas

| Tecnología | Características y aplicación |
|---|---|
| **Python** | Lenguaje de programación para procesamiento, análisis y automatización de datos. |
| **Pandas** | Manipulación, limpieza, transformación y agregación de grandes conjuntos de datos. |
| **NumPy** | Operaciones numéricas y cálculos estadísticos. |
| **Google Colab** | Entorno de desarrollo basado en notebooks para ejecutar código Python. |
| **Microsoft Excel** | Almacenamiento, revisión y preparación de información histórica. |

### Técnicas analíticas aplicadas

- **Data Cleaning:** limpieza y validación de registros.
- **Exploratory Data Analysis (EDA):** exploración de patrones y tendencias.
- **Descriptive Statistics:** cálculo de indicadores estadísticos.
- **Time Series Analysis:** análisis de evolución temporal de precios.
- **Correlation Analysis:** evaluación de relaciones entre variaciones de indicadores.

## 8. Líneas de investigación futuras

- **Análisis de intervención (Interrupted Time Series):** identificar cambios de nivel y tendencia asociados a los acontecimientos.
- **Modelos de regresión:** estimar la influencia de variables internacionales y nacionales sobre los precios minoristas.
- **Price Transmission:** evaluar la transmisión de precios internacionales hacia el mercado peruano.
- **Forecasting:** desarrollar modelos predictivos de precios del GLP.
- **Market Intelligence:** implementar sistemas de monitoreo y alertas tempranas sobre variaciones de precios.

## 9. Aplicación empresarial

El proyecto demuestra cómo la **analítica de datos aplicada al sector energético** puede convertirse en una herramienta de inteligencia comercial y gestión estratégica.

Sus principales aplicaciones potenciales son:

- **Monitoreo de precios:** seguimiento de las variaciones del mercado minorista.
- **Gestión de riesgos:** identificación de posibles alteraciones en las cadenas de abastecimiento.
- **Inteligencia de mercado:** identificación de patrones comerciales y dispersión de precios.
- **Soporte a decisiones:** generación de indicadores para planificación de abastecimiento y estrategias comerciales.
- **Análisis predictivo:** desarrollo futuro de modelos para anticipar cambios en los precios de los combustibles.

---

**Desarrollado con:** Python · Pandas · NumPy · Google Colab · Microsoft Excel

**Especialidad:** Data Analytics | Business Analytics | Energy Market Intelligence

**Sector de aplicación:** Hidrocarburos y energía – Perú
