<img src="assets/banner.webp" width="100%" alt="ETL for Fisheries Engineers — a hands-on guide that teaches fisheries engineers to extract, clean and load fisheries data with Python"/>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-GPL--3.0-22d3ee?style=for-the-badge&labelColor=0b1120" alt="GPL-3.0 license"/></a>
  <img src="https://img.shields.io/badge/Python-3.10+-22d3ee?style=for-the-badge&logo=python&logoColor=white&labelColor=0b1120" alt="Python 3.10+"/>
  <img src="https://img.shields.io/badge/Notebooks-5-22d3ee?style=for-the-badge&logo=jupyter&logoColor=white&labelColor=0b1120" alt="5 notebooks"/>
  <a href="https://www.youtube.com/watch?v=L4bOael2awM"><img src="https://img.shields.io/badge/Video-ETL_%26_APIs-22d3ee?style=for-the-badge&logo=youtube&logoColor=white&labelColor=0b1120" alt="Video tutorial"/></a>
  <a href="https://github.com/PesquerosEnIA"><img src="https://img.shields.io/badge/Community-Pesqueros_en_IA-22d3ee?style=for-the-badge&labelColor=0b1120" alt="Pesqueros en IA"/></a>
</p>

<p align="center"><a href="#english"><b>English</b></a> · <a href="#español"><b>Español</b></a></p>

---

## English

Are you a **fisheries engineer** taking your first steps in data science and AI? This guide starts where every data project starts: **ETL (Extract, Transform, Load)**. It uses metaphors from the fishing world you already know and five step-by-step notebooks with fisheries data: landings by port and species, ocean conditions and the fleet registry.

<img src="assets/etl-flow.webp" width="100%" alt="ETL flow: extract landings, ocean and fleet data; transform dates, productivity and vessel features and join them; load into clean CSV, a SQLite database, Excel and charts"/>

| Phase | Technical concept | Fishing analogy |
|---|---|---|
| **E**xtract | Getting data from several sources | Casting nets on different fishing grounds |
| **T**ransform | Cleaning, normalising and enriching | Sorting and processing the catch |
| **L**oad | Structured storage | Getting ready for the market or the lab |

### Quick start

```bash
git clone https://github.com/arielgiamportone/ETL_for_Fisheries_Engineers.git
cd ETL_for_Fisheries_Engineers
python -m venv env
source env/bin/activate        # Windows: env\Scripts\activate
pip install -r requirements.txt
python test_project.py         # generates the sample data and runs the whole pipeline
jupyter lab                    # then open notebooks/00_Configuracion_Entorno.ipynb
```

### Notebooks

| # | Notebook | What you do | Time | Level |
|---|---|---|---|---|
| 0 | [Environment set-up](notebooks/00_Configuracion_Entorno.ipynb) | Get your “boat” ready | 15 min | Beginner |
| 1 | [Extraction](notebooks/01_Extracción_Tesoros_Datos.ipynb) | Cast your nets and capture data | 30 min | Beginner |
| 2 | [Transformation](notebooks/02_Transformacion_Pulido_Gemas.ipynb) | Clean and process the catch | 45 min | Beginner |
| 3 | [Loading](notebooks/03_Carga_Exhibicion_Hallazgos.ipynb) | Store it in CSV, SQLite and Excel | 30 min | Beginner |
| 4 | [Exploratory visualisation](notebooks/04_Visualizacion_Exploratoria.ipynb) | Find hidden patterns | 45 min | Intermediate |

### What the sample data look like

`test_project.py` generates realistic **simulated** data: 2,880 landing records (6 species, 5 Patagonian and Buenos Aires ports, 2015–2022), 480 ocean records and 200 vessels. The charts below come straight from that output.

<img src="assets/sample-landings.webp" width="100%" alt="Quarterly landings by species and a seasonality heat map by species and month, from the simulated data"/>

> These are teaching data, not official statistics. For real data, see the open sources below.

### Project structure

```
ETL_for_Fisheries_Engineers/
├── data/raw/            source data (landings, ocean, fleet)
├── data/processed/      clean data and pesquerias.db (SQLite)
├── notebooks/           the five notebooks, in order
├── src/data_utils.py    extraction and sample-data generation
├── src/processing.py    transformations and enrichment
├── test_project.py      end-to-end check of the pipeline
└── requirements.txt
```

### Why ETL for fisheries?

Fisheries data come from satellite monitoring, landing records, oceanographic buoys, vessel monitoring systems (VMS) and scientific surveys. ETL brings them together, cleans them and makes them ready to manage fisheries better, find productive grounds, optimise fleet operations and support sustainability.

**Open data to practise with:** [Datos Argentina](https://datos.gob.ar/) · [INIDEP](https://www.inidep.edu.ar/) · [Global Fishing Watch](https://globalfishingwatch.org/) · [FAO Fisheries and Aquaculture](https://www.fao.org/fishery/en)

### Keep learning

This guide is part of the open courses of **[Pesqueros en IA](https://github.com/PesquerosEnIA)**. Next steps: [Data science and AI literacy](https://github.com/PesquerosEnIA/curso_alfabetizacion_CONIPE25) · [ML and DL for fisheries engineering](https://github.com/PesquerosEnIA/ML_DL_FisheriesEngineers) · [Deep learning and Bayesian networks](https://github.com/PesquerosEnIA/curso-dl-bayesiano-pesquerias). Watch the [ETL and APIs tutorial](https://www.youtube.com/watch?v=L4bOael2awM) on YouTube.

### Contributing

Contributions are welcome: documentation, bug reports, new fisheries examples, translations or new notebooks. See [CONTRIBUTING.md](CONTRIBUTING.md) and the [code of conduct](CODE_OF_CONDUCT.md).

---

## Español

¿Eres **ingeniero pesquero** y estás dando tus primeros pasos en ciencia de datos e IA? Esta guía empieza por donde empieza todo proyecto de datos: el **ETL (extraer, transformar y cargar)**. Usa metáforas del mundo pesquero que ya conoces y cinco notebooks paso a paso con datos del sector: desembarques por puerto y especie, condiciones oceanográficas y el registro de la flota.

El diagrama del flujo es el de la sección en inglés.

| Fase | Concepto técnico | Analogía pesquera |
|---|---|---|
| **E**xtraer | Obtener datos de varias fuentes | Lanzar las redes en distintos caladeros |
| **T**ransformar | Limpiar, normalizar y enriquecer | Clasificar y procesar la captura |
| **C**argar | Almacenar de forma estructurada | Preparar para el mercado o el laboratorio |

### Inicio rápido

```bash
git clone https://github.com/arielgiamportone/ETL_for_Fisheries_Engineers.git
cd ETL_for_Fisheries_Engineers
python -m venv env
source env/bin/activate        # Windows: env\Scripts\activate
pip install -r requirements.txt
python test_project.py         # genera los datos de ejemplo y ejecuta todo el pipeline
jupyter lab                    # luego abre notebooks/00_Configuracion_Entorno.ipynb
```

### Notebooks

| # | Notebook | Qué haces | Tiempo | Nivel |
|---|---|---|---|---|
| 0 | [Configuración del entorno](notebooks/00_Configuracion_Entorno.ipynb) | Preparas tu «barco» para zarpar | 15 min | Principiante |
| 1 | [Extracción de datos](notebooks/01_Extracción_Tesoros_Datos.ipynb) | Lanzas las redes y capturas datos | 30 min | Principiante |
| 2 | [Transformación de datos](notebooks/02_Transformacion_Pulido_Gemas.ipynb) | Limpias y procesas la captura | 45 min | Principiante |
| 3 | [Carga de datos](notebooks/03_Carga_Exhibicion_Hallazgos.ipynb) | La guardas en CSV, SQLite y Excel | 30 min | Principiante |
| 4 | [Visualización exploratoria](notebooks/04_Visualizacion_Exploratoria.ipynb) | Descubres patrones ocultos | 45 min | Intermedio |

### Cómo son los datos de ejemplo

`test_project.py` genera datos **simulados** realistas: 2.880 registros de desembarques (6 especies, 5 puertos patagónicos y bonaerenses, 2015–2022), 480 registros oceanográficos y 200 embarcaciones. Las gráficas de la sección en inglés salen directamente de esa salida.

> Son datos para aprender, no estadísticas oficiales. Para datos reales, usa las fuentes abiertas de abajo.

### Estructura del proyecto

```
ETL_for_Fisheries_Engineers/
├── data/raw/            datos de origen (desembarques, océano, flota)
├── data/processed/      datos limpios y pesquerias.db (SQLite)
├── notebooks/           los cinco notebooks, en orden
├── src/data_utils.py    extracción y generación de datos de ejemplo
├── src/processing.py    transformaciones y enriquecimiento
├── test_project.py      prueba completa del pipeline
└── requirements.txt
```

### ¿Por qué ETL para pesquerías?

Los datos pesqueros llegan del monitoreo satelital, los registros de desembarques, las boyas oceanográficas, los sistemas de seguimiento de flota (VMS) y los estudios científicos. El ETL los une, los limpia y los deja listos para gestionar mejor las pesquerías, encontrar caladeros productivos, optimizar la operación de la flota y apoyar la sostenibilidad.

**Datos abiertos para practicar:** [Datos Argentina](https://datos.gob.ar/) · [INIDEP](https://www.inidep.edu.ar/) · [Global Fishing Watch](https://globalfishingwatch.org/) · [FAO Pesca y Acuicultura](https://www.fao.org/fishery/es)

### Sigue aprendiendo

Esta guía forma parte de los cursos abiertos de **[Pesqueros en IA](https://github.com/PesquerosEnIA)**. Siguientes pasos: [Alfabetización en datos e IA](https://github.com/PesquerosEnIA/curso_alfabetizacion_CONIPE25) · [ML y DL para la ingeniería pesquera](https://github.com/PesquerosEnIA/ML_DL_FisheriesEngineers) · [Deep learning y redes bayesianas](https://github.com/PesquerosEnIA/curso-dl-bayesiano-pesquerias). Mira el [tutorial de ETL y APIs](https://www.youtube.com/watch?v=L4bOael2awM) en YouTube.

### Contribuir

Las contribuciones son bienvenidas: documentación, reporte de errores, nuevos ejemplos pesqueros, traducciones o nuevos notebooks. Mira [CONTRIBUTING.md](CONTRIBUTING.md) y el [código de conducta](CODE_OF_CONDUCT.md).

---

<p align="center"><sub>GPL-3.0 · Ariel Luján Giamportone, founder of <a href="https://github.com/PesquerosEnIA">Pesqueros en IA</a> · <a href="https://arielgiamportone.github.io">arielgiamportone.github.io</a> · <a href="https://www.linkedin.com/company/pesqueros-en-ia/">LinkedIn</a> · <a href="https://www.youtube.com/@pesquerosenIA">YouTube</a></sub></p>
