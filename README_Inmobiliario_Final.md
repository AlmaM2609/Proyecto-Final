# 🏠 Análisis del Mercado Inmobiliario en España (2015–2018)

> Proyecto Final · Máster en Análisis de Datos  
> EDA + Dashboard · Python · Power BI

---

## 📋 Índice

1. [Descripción del proyecto](#descripción-del-proyecto)
2. [Objetivo del análisis](#objetivo-del-análisis)
3. [Estructura del repositorio](#estructura-del-repositorio)
4. [Fuentes de datos](#fuentes-de-datos)
5. [Metodología](#metodología)
6. [Principales hallazgos](#principales-hallazgos)
7. [Dashboard](#dashboard)
8. [Requisitos técnicos](#requisitos-técnicos)
9. [Cómo ejecutar el proyecto](#cómo-ejecutar-el-proyecto)
10. [Conclusiones](#conclusiones)

---

## Descripción del proyecto

Este proyecto analiza la evolución de los **precios de alquiler en España** a nivel de sección censal durante el período 2015–2018 y su relación con la **renta media de los hogares** por municipio. Se integran dos fuentes de datos independientes — precios de alquiler de Kaggle y datos oficiales de renta del INE — para construir un dataset enriquecido de más de 121.000 registros sobre el que se realiza un análisis exploratorio exhaustivo y un dashboard interactivo en Power BI.

---

## Objetivo del análisis

**Hipótesis principal:** las provincias con mayor renta media por persona presentan precios de alquiler significativamente más elevados, existiendo una correlación positiva y estadísticamente significativa entre ambas variables.

**Preguntas de análisis:**
- ¿Qué provincias tienen el precio de alquiler más alto por m²?
- ¿Cómo ha evolucionado el precio del alquiler entre 2015 y 2018?
- ¿Existe correlación entre la renta media y el precio del alquiler?
- ¿Qué provincias han experimentado mayor subida de precios?
- ¿Qué diferencias existen entre las provincias más caras y más baratas?

---

## Estructura del repositorio

```
proyecto-inmobiliario-espana/
│
├── data/
│   ├── raw/
│   │   ├── census_sections.csv             ← Dataset 1a (original sin modificar)
│   │   ├── Municipalities.csv              ← Dataset 1b (original sin modificar)
│   │   ├── Provinces.csv                   ← Dataset 1c (original sin modificar)
│   │   └── ine_renta_municipios.csv        ← Dataset 2 (original sin modificar)
│   └── processed/
│       ├── inmobiliario_final_v3.csv       ← Dataset final unificado
│       └── provincias_clean.csv            ← Tabla auxiliar de nombres de provincia
│
├── notebooks/
│   └── EDA_Inmobiliario_Espana_v2.ipynb   ← Análisis exploratorio completo
│
├── dashboard/
│   └── dashboard_inmobiliario.pbix         ← Dashboard Power BI
│
├── reports/
│   ├── informe_analisis.docx
│   ├── fig1_distribuciones.png
│   ├── fig2_top_provincias.png
│   ├── fig3_evolucion_temporal.png
│   ├── fig4_boxplot_provincias.png
│   ├── fig5_renta_vs_alquiler.png
│   ├── fig6_heatmap_correlaciones.png
│   └── fig7_variacion.png
│
└── README.md
```

---

## Fuentes de datos

### Dataset 1 — Rent Prices Spain (Kaggle)
| Campo | Detalle |
|---|---|
| **Fuente** | Kaggle — alelafe |
| **URL** | https://www.kaggle.com/datasets/alelafe/rent-prices-spain |
| **Descripción** | Precios de alquiler (€/m²/mes) por sección censal, municipio y provincia |
| **Archivos** | `census_sections.csv`, `Municipalities.csv`, `Provinces.csv` |
| **Formato** | CSV separado por `;` |
| **Clave de unión** | Código de municipio (`cod_mun`) + año |

### Dataset 2 — Atlas de Distribución de Renta de los Hogares (INE)
| Campo | Detalle |
|---|---|
| **Fuente** | Instituto Nacional de Estadística (INE) |
| **URL** | https://www.ine.es — Atlas distribución renta hogares |
| **Descripción** | Renta neta media por persona, por hogar y otros indicadores a nivel municipal (2015–2023) |
| **Formato** | CSV separado por `;`, encoding latin1 |
| **Clave de unión** | Código de municipio (`cod_mun`) + año |

### Dataset final unificado
- **Método de unión:** `INNER JOIN` por código de municipio + año
- **Filas:** 121.657 registros
- **Columnas:** 21 variables
- **Período:** 2015–2018
- **Archivo:** `data/processed/inmobiliario_final_v3.csv`

---

## Metodología

### 1. Carga y exploración inicial
- Revisión de dimensiones, tipos de datos, valores nulos y duplicados en los 4 archivos.
- Identificación de la estructura de columnas y años disponibles.

### 2. Limpieza y transformación
- Estandarización de nombres de columnas.
- Transformación del dataset de Kaggle de formato ancho (años como columnas) a formato largo con `melt`.
- Pivotado de indicadores para tener una columna por variable.
- Limpieza del INE: pivotado de los 6 indicadores de renta como columnas independientes.
- Extracción del código de municipio a partir del código de sección censal.
- Conversión de tipos y tratamiento de separadores decimales.

### 3. Integración de datasets
- Normalización de códigos de municipio (formato 5 dígitos con cero inicial).
- JOIN por `cod_mun + año` entre secciones censales y datos del INE.
- Resultado: 121.657 filas × 21 columnas.

### 4. Análisis exploratorio (EDA)
- Distribución de variables numéricas: histogramas.
- Top 15 provincias por precio de alquiler medio.
- Evolución temporal del precio de alquiler (2015–2018).
- Boxplot de precios por las 10 provincias más caras.
- Scatter plot: renta media vs. precio de alquiler con línea de tendencia.
- Heatmap de correlaciones entre todas las variables numéricas.
- Variación porcentual del precio 2015 → 2018 por provincia.

### 5. Análisis estadístico
- **Correlación de Pearson:** r = 0,644 (p < 0,0001)
- **Correlación de Spearman:** ρ = 0,582 (p < 0,0001)

---

## Principales hallazgos

### Precios por provincia
- **Provincia más cara:** Madrid con 9,92 €/m²/mes de media
- **Segunda y tercera:** Ceuta (8,98 €) y Barcelona (8,37 €)
- **Provincia más barata:** Lugo con ~3,5 €/m²/mes

### Evolución temporal
- El precio medio nacional subió de **6,21 €/m²/mes en 2015** a **6,79 €/m²/mes en 2018**
- Incremento medio nacional: **+9,44%** en 3 años

### Variación por provincia
- **Mayor subida:** Baleares con un +19,40% entre 2015 y 2018
- **Única bajada:** Cuenca con un -4,18%
- Barcelona (+14,87%) y Málaga (+14,75%) también destacan por su fuerte subida

### Correlación renta–alquiler
- **r = 0,644** — correlación positiva fuerte y estadísticamente significativa (p < 0,0001)
- **ρ = 0,582** — confirmado con Spearman
- ✅ **Hipótesis principal confirmada:** las provincias con mayor renta media tienen precios de alquiler significativamente más altos

---

## Dashboard

El dashboard de Power BI (`dashboard/dashboard_inmobiliario.pbix`) está estructurado en 3 páginas:

**Página 1 — Visión General**
- 4 KPIs: precio medio nacional, renta media, total municipios, total secciones
- Gráfico de barras: precio medio por provincia ordenado descendente.
-  Gráfico de barras: % de variación 2018 vs 2015 por provincia descendente.
-  Gráfico de línea: Precio medio por año de 2015 a 2018.
-  Segmentador interactivo por provincia y año.
-  Botón para ir a siguiente página


**Página 2 — Renta vs Alquiler**
- Tabla resumen: precio 2015, precio 2018, precio medio y variación % por provincia.
-  Scatter plot Renta media vs. Precio medio por provincias.
-  Segmentador año
-  Marcadores para aparezca la segmentación de año


---

## Requisitos técnicos

### Python
```
python >= 3.9
pandas
numpy
matplotlib
seaborn
scipy
```

Instalar dependencias:
```bash
pip install pandas numpy matplotlib seaborn scipy
```

### Herramientas adicionales
- **Visual Studio Code** — entorno de desarrollo
- **Jupyter Notebook** — ejecución del EDA
- **Power BI Desktop** — visualización del dashboard (gratuito)

---

## Cómo ejecutar el proyecto

```bash
# 1. Clona el repositorio
git clone https://github.com/tu-usuario/proyecto-inmobiliario-espana.git
cd proyecto-inmobiliario-espana

# 2. Coloca los datasets en data/raw/
#    - census_sections.csv  (Kaggle)
#    - Municipalities.csv   (Kaggle)
#    - Provinces.csv        (Kaggle)
#    - ine_renta_municipios.csv  (INE)

# 3. Instala las dependencias
pip install pandas numpy matplotlib seaborn scipy

# 4. Abre el notebook
jupyter notebook notebooks/EDA_Inmobiliario_Espana_v2.ipynb

# 5. Ejecuta todas las celdas (Kernel → Restart & Run All)
#    El dataset final se guardará en data/processed/
#    Las figuras se guardarán en reports/

# 6. Abre el dashboard en Power BI Desktop
#    Conecta la fuente a data/processed/inmobiliario_final_v3.csv
```

---

## Conclusiones

El análisis del mercado inmobiliario español entre 2015 y 2018 revela importantes desigualdades territoriales en el precio del alquiler. La integración de datos de precios de Kaggle con los indicadores de renta del INE ha permitido contextualizar estas diferencias en términos socioeconómicos.

La hipótesis principal queda **confirmada**: existe una correlación positiva fuerte (r = 0,644, p < 0,0001) entre la renta media por persona y el precio del alquiler por provincia. Las zonas con mayor renta — Madrid, Barcelona, Baleares — concentran también los precios de alquiler más elevados.

El período analizado (2015–2018) refleja el inicio de la recuperación económica post-crisis, con una subida media del 9,44% en el precio del alquiler a nivel nacional. Baleares (+19,40%), Barcelona (+14,87%) y Málaga (+14,75%) lideran este incremento, mientras que Cuenca es la única provincia que registra una bajada (-4,18%).

Estos resultados tienen implicaciones relevantes en el debate sobre el acceso a la vivienda en España, especialmente en las grandes ciudades y zonas turísticas, donde la presión sobre el mercado del alquiler es más intensa.

---

*Máster en Análisis de Datos · Proyecto Final*  
*Herramientas: Python · Pandas · Matplotlib · Seaborn · Power BI*  
*Fuentes: Kaggle · Instituto Nacional de Estadística (INE)*

