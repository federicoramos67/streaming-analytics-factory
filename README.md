![Streaming Analytics · Análisis exploratorio](portada.png)

**Tres análisis en desarrollo para explorar catálogos, reproducciones y audiencias.**

| Caso | Datos que se pueden explorar |
|---|---|
| [Netflix](notebooks/01_netflix_content_analysis.ipynb) | Composición del catálogo |
| [Spotify](notebooks/02_spotify_revenue_analysis.ipynb) | Reproducciones de canciones |
| [Twitch](notebooks/03_twitch_monetization_analysis.ipynb) | Audiencia de canales |

Los notebooks se publican sin ejecutar. Para reproducirlos, prepará los [datos de entrada](DATASETS.md). Las proyecciones económicas dependen de supuestos y no describen los ingresos reales de las plataformas.

## 📂 Estructura del Repositorio

```
streaming-analytics-factory/
├── data/
│   ├── raw/          # Datasets originales de Kaggle (no versionados)
│   └── processed/    # Datos limpios post-ETL
├── notebooks/
│   ├── 01_netflix_content_analysis.ipynb
│   ├── 02_spotify_revenue_analysis.ipynb
│   └── 03_twitch_monetization_analysis.ipynb
├── assets/
│   └── charts/       # Visualizaciones exportadas
├── DATASETS.md
├── requirements.txt
└── README.md
```

---

## 💡 Preguntas que aborda cada análisis

> Los notebooks se publican sin ejecutar: para ver resultados hay que descargar los datasets (ver [DATASETS.md](DATASETS.md)) y correrlos localmente.

### 🎥 Netflix
- Identificación de géneros con mayor densidad de contenido vs rating
- Evolución de producción propia vs adquirida (2015–2023)
- Países con mayor potencial de expansión de catálogo

### 🎵 Spotify
- Top artistas por revenue estimado (streams x $0.004 por stream)
- Correlación entre duración del track y popularidad
- Análisis de características de audio en canciones virales

### 🎮 Twitch
- Revenue estimado por streamer (suscripciones + bits)
- Relación entre horas transmitidas y crecimiento de audiencia
- Categorías con mayor monetización por viewer

---

## 🛠️ Tecnologías Utilizadas

| Herramienta | Uso |
|---|---|
| **Python 3.10+** | Lenguaje principal |
| **Pandas** | Manipulación y limpieza de datos |
| **Matplotlib / Seaborn** | Visualización |
| **NumPy** | Cálculos numéricos |
| **Jupyter Notebook** | Entorno de análisis |

---

## 🚀 Cómo Ejecutar

```bash
# 1. Clonar el repositorio
git clone https://github.com/federicoramos67/streaming-analytics-factory.git
cd streaming-analytics-factory

# 2. Instalar dependencias
pip install -r requirements.txt

# 3. Abrir Jupyter
jupyter notebook notebooks/
```

Antes de ejecutar, descargá los CSV de Kaggle en `data/raw/` (ver [DATASETS.md](DATASETS.md)).

---

## 📊 Datasets

Este proyecto utiliza **3 datasets públicos de Kaggle**.

📝 **Ver guía completa**: [DATASETS.md](https://github.com/federicoramos67/streaming-analytics-factory/blob/main/DATASETS.md)

**Quick Start** (descarga manual desde Kaggle):
- [Netflix Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- [Top Spotify Songs 2023](https://www.kaggle.com/datasets/nelgiriyewithana/top-spotify-songs-2023)
- [Twitch Data](https://www.kaggle.com/datasets/aayushmishra1512/twitchdata)

Colocá los archivos CSV descargados en `data/raw/`.

---

## 👤 Sobre el Autor

**Federico Ramos** — Analista de Datos Jr.

Formado como Analista de Datos Jr. por Fundación Telefónica Movistar en colaboración con la Universidad Católica del Uruguay e INEFOP (300 h). Apasionado por transformar datos en decisiones de negocio.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/federico-ramos-904024281)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/federicoramos67)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:federicoramos6767@gmail.com)

---

> Revisá las condiciones de uso de cada fuente antes de reutilizar o distribuir sus datos.
