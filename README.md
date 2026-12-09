# Cloud Data Analytics | Análisis de precios del GLP de 10 kg en Perú (2026)

## 1. Descripción del proyecto

Este proyecto desarrolla un análisis exploratorio y estadístico de los precios de venta del balón de Gas Licuado de Petróleo (GLP) de 10 kg en el Perú durante 2026.

El objetivo es identificar diferencias de precios entre departamentos y distritos, analizar su evolución temporal y explorar posibles variaciones asociadas a acontecimientos nacionales e internacionales que afectan al mercado energético.

El análisis utiliza Python y servicios de Amazon Web Services (AWS) para trabajar con información almacenada en la nube, procesar grandes volúmenes de registros y generar visualizaciones orientadas a la toma de decisiones.

## 2. Objetivos

- Analizar el comportamiento de los precios del GLP de 10 kg a nivel nacional.
- Identificar los departamentos con mayores y menores precios promedio.
- Comparar los precios de venta entre distritos de Lima.
- Evaluar la evolución mensual y semanal de los precios.
- Aplicar herramientas estadísticas para identificar patrones y relaciones entre variables.
- Explorar la relación temporal entre acontecimientos del mercado energético y las variaciones de precios.

## 3. Fuente de datos y alcance

La información utilizada corresponde al registro de precios del GLP publicado para el análisis.

**Características del conjunto de datos:**

| Característica | Descripción |
|---|---|
| Año analizado | 2026 |
| Producto | GLP en cilindros de 10 kg |
| Registros procesados | 379,873 |
| Periodo | 01/01/2026 – 22/10/2026 |
| Variables originales | 14 columnas |
| Cobertura geográfica | Departamentos del Perú y Provincia Constitucional del Callao |
| Formato de origen | Excel (.xlsx) |

**Archivo de origen:**

`GLP-Registro-precios-PIC-PE-V-2026 (3).xlsx`

**Preparación de datos:**

Se realizó un proceso de revisión y filtrado de los registros, considerando precios de venta superiores a S/ 30 para el análisis principal, con el propósito de reducir valores que podrían distorsionar las estadísticas descriptivas.

## 4. Tecnologías y herramientas

| Tecnología | Aplicación |
|---|---|
| Python | Lenguaje principal |
| Pandas | Manipulación y transformación de datos |
| NumPy | Operaciones numéricas |
| Matplotlib | Visualización de datos |
| Seaborn | Análisis gráfico y estadístico |
| Boto3 | Conexión e interacción con AWS |
| Amazon S3 | Almacenamiento de archivos en la nube |
| AWS CloudShell | Entorno de trabajo en AWS |
| Google Colab | Desarrollo y ejecución del notebook |

## 5. Arquitectura de trabajo

El proyecto sigue un flujo de procesamiento de datos orientado al análisis en la nube:

```text
        FUENTE DE DATOS
               |
               v
       ARCHIVO EXCEL (.xlsx)
               |
               v
          AMAZON S3
               |
               v
       AWS CLOUDSHELL
               |
               v
       PYTHON + BOTO3
               |
               v
       GOOGLE COLAB
               |
               v
      PANDAS + NUMPY
               |
               v
       LIMPIEZA Y TRANSFORMACIÓN
               |
               v
       ANÁLISIS EXPLORATORIO
               |
               v
       ANÁLISIS ESTADÍSTICO
               |
               v
       VISUALIZACIONES
               |
               v
       RESULTADOS E INSIGHTS
```

*Nota: esta arquitectura representa el flujo de trabajo del proyecto. No implica que exista una automatización programada de extremo a extremo.*

## 6. Análisis y visualizaciones

### 6.1. Precio promedio del GLP por departamento

Se comparan los precios promedio, mínimos y máximos registrados en los departamentos del Perú y el Callao.

![Precio promedio del GLP por departamento](assets/precio_promedio_departamentos.png)

**Hallazgo destacado:** Loreto registra el mayor precio promedio, con S/ 72.34, mientras que Huánuco presenta el menor promedio, con S/ 46.00.

### 6.2. Comparación de precios en distritos de Lima

Se identifican los diez distritos con mayores y menores precios promedio del GLP de 10 kg en Lima.

![Comparación de precios por distritos de Lima](assets/precios_distritos_lima.png)

Este análisis permite observar diferencias territoriales en los precios de comercialización y explorar posibles oportunidades de comparación competitiva.

### 6.3. Evolución mensual del precio del GLP

Se analiza el comportamiento del precio promedio mensual para identificar tendencias y variaciones durante el periodo estudiado.

![Evolución mensual del precio del GLP](assets/evolucion_mensual_glp.png)

### 6.4. Evolución semanal y acontecimientos del mercado

Se estudia la evolución semanal del precio promedio, incorporando referencias temporales a acontecimientos que pudieron influir en el contexto del mercado energético.

![Evolución semanal y acontecimientos del mercado](assets/evolucion_semanal_shocks.png)

**Contexto de mercado considerado:**

- **28 de febrero de 2026:** escalada del conflicto bélico en Medio Oriente, generando incertidumbre en los mercados internacionales de hidrocarburos.
- **1 de marzo de 2026:** deflagración en el sistema de transporte de gas natural de Camisea, con afectación al transporte de líquidos de gas natural hacia la planta de fraccionamiento de Pisco.

En el análisis semanal se identificó un incremento del precio promedio de S/ 48.02 a S/ 53.83 entre el 23 de febrero y el 9 de marzo de 2026, equivalente a una variación de aproximadamente 12.10%.

**Consideración metodológica:** la coincidencia temporal entre estos acontecimientos y las variaciones de precios no demuestra por sí sola una relación causal. Se requiere incorporar variables adicionales para evaluar su impacto.

## 7. Análisis estadístico

El proyecto contempla herramientas de estadística descriptiva y análisis de relaciones entre variables.

Entre las métricas consideradas:

- Media aritmética.
- Mediana.
- Precio mínimo y máximo.
- Desviación estándar.
- Número de registros.
- Variación porcentual.
- Correlación de Pearson.
- Correlación de Spearman.

Estas herramientas permiten estudiar la distribución de precios, su dispersión y las posibles relaciones entre variables del conjunto de datos.

## 8. Aplicaciones de negocio

Los resultados pueden servir como punto de partida para desarrollar soluciones de inteligencia comercial y análisis del mercado energético.

**Posibles aplicaciones:**

- Monitoreo de precios de GLP por ubicación geográfica.
- Identificación de diferencias competitivas entre zonas.
- Seguimiento de variaciones de precios.
- Generación de indicadores para la toma de decisiones comerciales.
- Desarrollo de sistemas de alertas ante variaciones relevantes.
- Incorporación de variables externas para el análisis del mercado energético.

## 9. Oportunidades de evolución del proyecto

El análisis puede evolucionar hacia una solución de procesamiento y monitoreo periódico de información energética.

**Líneas de desarrollo futuras:**

1. Automatización de la descarga y procesamiento de archivos.
2. Implementación de pipelines de datos con AWS.
3. Incorporación de almacenamiento histórico y actualización periódica.
4. Integración de indicadores internacionales de hidrocarburos, tipo de cambio y variables logísticas.
5. Desarrollo de modelos de series temporales y pronóstico de precios.
6. Construcción de dashboards interactivos en Power BI.
7. Implementación de alertas automatizadas para detectar variaciones significativas.

## 10. Estructura del repositorio

```text
GLP_precio_S3_analisis_2026/
│
├── README.md
│
├── assets/
│   ├── precio_promedio_departamentos.png
│   ├── precios_distritos_lima.png
│   ├── evolucion_mensual_glp.png
│   └── evolucion_semanal_shocks.png
│
└── [Notebook de análisis en Google Colab]
```

## 11. Ejecución del proyecto

Para reproducir el análisis:

1. Acceder al notebook desarrollado en Google Colab.
2. Instalar e importar las librerías necesarias.
3. Configurar las credenciales y el acceso al almacenamiento de AWS S3.
4. Leer el archivo de origen.
5. Ejecutar los procesos de limpieza y transformación.
6. Desarrollar el análisis exploratorio y estadístico.
7. Generar las visualizaciones y exportarlas a la carpeta `assets`.

**Instalación de dependencias principales:**

```python
!pip install -q boto3 pandas numpy matplotlib seaborn
```

## 12. Perfil técnico y enfoque profesional

Proyecto desarrollado como ejercicio aplicado de Cloud Data Analytics, integrando procesamiento de datos, análisis estadístico y servicios de computación en la nube.

**Áreas de aplicación:**

- Data Analytics.
- Business Intelligence.
- Cloud Data Analytics.
- Exploratory Data Analysis (EDA).
- Energy Market Analytics.
- Statistical Analysis.
- Python Data Processing.


