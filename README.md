# Análisis de datos AEP Powerlifting

# 📌 Descripción del proyecto

El powerlifting es un deporte de fuerza que consiste en levantar el máximo peso posible en tres movimientos: **Sentadilla**, **Press de Banca** y **Peso Muerto**, con tres intentos por movimiento. Desde 2022, la Federación Internacional de Powerlifting (IPF) utiliza los **GL Points** como sistema oficial de puntuación, permitiendo comparar rendimientos entre categorías de peso y género.

Este proyecto recopila, limpia y analiza los resultados de todas las competiciones celebradas en **España durante 2025**, incluyendo los récords conseguidos durante la temporada.

---

## 📂 Estructura del repositorio

```
├── AEP_DATASET/
│   ├── competiciones_2025.csv      # Resultados de todas las competiciones nacionales
│   └── records_2025.csv            # Récords conseguidos durante la temporada
├── NOTEBOOK/
│   └── analisis_powerlifting.ipynb # Notebook con limpieza de datos y EDA
├── README.md
└── LICENSE
```

---

## 📊 Descripción del dataset

El CSV de competiciones incluye los siguientes datos:

| Campo | Descripción |
|---|---|
| Atleta | Nombre completo del competidor/a |
| Categoría | Categoría de peso y género |
| Club | Club al que pertenece el atleta |
| Provincia | Provincia del club |
| Comunidad Autónoma | CCAA del club |
| Sentadilla | Mejor intento válido (kg) |
| Press Banca | Mejor intento válido (kg) |
| Peso Muerto | Mejor intento válido (kg) |
| Total | Suma de los tres mejores levantamientos (kg) |
| GL Points | Puntuación GL para comparación entre categorías |
| Competición | Nombre del campeonato |
| Fecha | Fecha de la competición |

> ⚠️ **Nota:** No se incluyen competiciones continentales ni internacionales. Edición futura prevista.

---

## 🛠️ Tecnologías utilizadas

| Herramienta | Uso |
|---|---|
| **Excel** | Recopilación y estructuración inicial de datos |
| **Python (Pandas)** | Limpieza y transformación de datos |
| **Python (Matplotlib / Seaborn)** | Visualizaciones exploratorias |
| **Jupyter Notebook (VS Code)** | Entorno de análisis |
| **Power BI** | Dashboard interactivo final |

---

## 📈 Pipeline del proyecto

```
Datos AEP (web) → Excel → Python (limpieza + EDA) → Power BI (dashboard)
```

---

## 📊 Dashboard Power BI

El dashboard incluye cuatro vistas principales:

**Resumen general** — métricas clave de la temporada española

<img width="1281" height="721" alt="image" src="https://github.com/user-attachments/assets/447bf673-9078-4ace-952d-1a82965ed901" />

**Clubes** — análisis por club, provincia y comunidad autónoma

<img width="1280" height="719" alt="image" src="https://github.com/user-attachments/assets/12eb2ef2-0a0c-4029-96ce-7314b2aa2159" />

**Atletas** — ranking individual y evolución por GL Points

<img width="1277" height="720" alt="image" src="https://github.com/user-attachments/assets/a736053f-bb94-49f6-b165-4f9766ddc222" />

**Campeonatos** — resultados por competición y categoría

<img width="1279" height="716" alt="image" src="https://github.com/user-attachments/assets/8b9fa2d5-20b2-4c3b-be59-1f9d71a71e70" />

---

## ⚠️ Aviso legal

Este proyecto tiene **fines exclusivamente didácticos y de análisis personal**. Los datos utilizados son de carácter público y proceden de los resultados oficiales publicados por la AEP. Este proyecto no tiene ninguna relación laboral ni comercial con la Asociación Española de Powerlifting.

---
