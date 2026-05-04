# 📊 Data Warehouse — Salud Mental y Redes Sociales

**UFV · Tecnología Big Data · 2026**  
Luca Piattoni · María Morales · Guillermo Sánchez · Jaime Peñil

---

## Descripción

Repositorio con los archivos CSV del modelo de Data Warehouse en **estrella** para el proyecto de análisis de la relación entre el uso de redes sociales y la salud mental. Los datos provienen del dataset de Kaggle *Social Media Behavior Dataset* (310 respuestas limpias), cruzados con fuentes externas (CDC, Pew Research, IHME, APA).

---

## Modelo en Estrella

```
                    PLATAFORMA
                        |
         TIEMPO ── USO_RRSS ── SALUD
          (Fact Table central)
                        |
              COMPORTAMIENTO
                        |
         USUARIO    GEOGRAFÍA
```

**1 tabla de hechos + 6 dimensiones**

---

## Archivos

| Archivo | Descripción | Filas |
|---|---|---|
| `fact_uso_rrss.csv` | Tabla de hechos central | 310 |
| `dim_usuario.csv` | Perfil del usuario (edad, ocupación, dispositivo) | 310 |
| `dim_plataforma.csv` | Plataformas (YouTube, Instagram, TikTok…) | 13 |
| `dim_tiempo.csv` | Años 2004–2026 con etapas históricas RRSS | 23 |
| `dim_comportamiento.csv` | Horas de uso, distracción, scroll matutino… | 310 |
| `dim_salud.csv` | Indicadores de salud mental derivados | 310 |
| `dim_geografia.csv` | Países con penetración de internet | 10 |

---

## Esquema de tablas

### `fact_uso_rrss`
| Campo | Tipo | Descripción |
|---|---|---|
| id_hecho | INT | Clave primaria |
| id_usuario | INT | FK → dim_usuario |
| id_plataforma | INT | FK → dim_plataforma |
| id_tiempo | INT | FK → dim_tiempo |
| id_comportamiento | INT | FK → dim_comportamiento |
| id_salud | INT | FK → dim_salud |
| id_geografia | INT | FK → dim_geografia |
| horas_uso_diario | DECIMAL | Punto medio del tramo horario |
| score_bienestar | DECIMAL | Índice 0–1 (1 = máximo bienestar) |
| freq_distraccion_num | INT | Escala 1 (Never) – 5 (Very Often) |
| num_plataformas | INT | Número de plataformas usadas regularmente |

### `dim_usuario`
| Campo | Tipo |
|---|---|
| id_usuario | INT PK |
| edad_grupo | VARCHAR |
| ocupacion | VARCHAR |
| dispositivo_principal | VARCHAR |
| scroll_matutino | BOOLEAN |
| suscripcion_premium | BOOLEAN |

### `dim_plataforma`
| Campo | Tipo |
|---|---|
| id_plataforma | INT PK |
| nombre_plataforma | VARCHAR |
| tipo_contenido | VARCHAR |
| formato_principal | VARCHAR |
| anio_lanzamiento | SMALLINT |
| indice_impacto_rsph | DECIMAL |

### `dim_tiempo`
| Campo | Tipo |
|---|---|
| id_tiempo | INT PK |
| anio | SMALLINT |
| trimestre | VARCHAR |
| mes | VARCHAR |
| periodo_etapa_rrss | VARCHAR |
| es_pandemia | BOOLEAN |
| decada | VARCHAR |

### `dim_comportamiento`
| Campo | Tipo |
|---|---|
| id_comportamiento | INT PK |
| horas_uso_label | VARCHAR |
| horas_midpoint | DECIMAL |
| freq_distraccion | VARCHAR |
| week_without_social | VARCHAR |
| morning_scroll | VARCHAR |
| awareness_category | VARCHAR |
| attention_monetized | VARCHAR |
| primary_use | VARCHAR |
| num_plataformas | INT |

### `dim_salud`
| Campo | Tipo |
|---|---|
| id_salud | INT PK |
| nivel_depresion | DECIMAL |
| nivel_ansiedad | DECIMAL |
| calidad_sueño | VARCHAR |
| imagen_corporal_neg | BOOLEAN |
| acoso_online | BOOLEAN |
| fomo_score | DECIMAL |
| bienestar_global | DECIMAL |
| riesgo_salud_mental | VARCHAR |

### `dim_geografia`
| Campo | Tipo |
|---|---|
| id_geografia | INT PK |
| pais | VARCHAR |
| continente | VARCHAR |
| region_oms | VARCHAR |
| nivel_desarrollo | VARCHAR |
| penetracion_internet | DECIMAL |
| adopcion_smartphone | DECIMAL |

---

## Cómo importar en FreeSQL

1. Abre **FreeSQL** y crea una nueva base de datos (por ejemplo: `dw_salud_rrss`)
2. Importa primero las dimensiones (sin dependencias):
   ```
   dim_plataforma → dim_tiempo → dim_geografia →
   dim_usuario → dim_comportamiento → dim_salud
   ```
3. Importa por último la tabla de hechos:
   ```
   fact_uso_rrss
   ```
4. En cada importación: *File → Import CSV* → selecciona el archivo → marca "First row as header"

> ⚠️ Importar en ese orden garantiza que las claves foráneas de `fact_uso_rrss` encuentren sus referencias en las dimensiones.

---

## Fuentes de datos

| Fuente | Uso |
|---|---|
| Kaggle — Social Media Behavior Dataset | Dataset principal (310 respuestas) |
| Pew Research Center (2024–2025) | Estadísticas de uso por edad y género |
| CDC / SAMHSA | Series temporales de depresión adolescente |
| APA | Advisory on Social Media (2023) |
| RSPH | Índice de impacto por plataforma |
| IHME / WHO | Datos geográficos y epidemiológicos |

---

*Proyecto académico — Tecnología Big Data — UFV 2026*
