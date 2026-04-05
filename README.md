# 🌦️ SENAMHI Data Scraper - Minería de Datos
**Sistema automatizado para la extracción y gestión de series históricas meteorológicas.**

Este proyecto implementa una solución de ingeniería para la descarga masiva de datos hidrometeorológicos del portal oficial del SENAMHI (Perú). Utiliza tecnologías de automatización web para superar las capas de seguridad perimetral y facilitar el análisis de datos masivos.

---

## 🚀 Guía de Instalación

### 1. Preparación del Entorno
```bash
# Crear entorno virtual
python -m venv .venv

# Activar entorno (Windows)
.venv\Scripts\activate

2. Instalación de Dependencias

pip install -r requirements.txt

⚡ Uso del Sistema
Ejecución Interactiva

python run_scraper.py


Modos de Extracción
Mensual: Datos diarios de un mes específico.

Anual: Ciclo completo de 12 meses.

Periodo: Rango de años históricos (Ideal para análisis de tendencias).

📁 Estructura del Proyecto
main.py: Núcleo de ejecución del scraper.

src/: Lógica modular y modelos de validación de datos.

data/: Diccionario de estaciones meteorológicas.

output/: Repositorio local de archivos CSV generados.