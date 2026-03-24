# Taller Módulo 1 — Análisis de Salud Mundial

**Autor:** JAIDER ENRIQUE MONRROY DIAZ
**Máster:** IA & Data Science — DevSeniorCode

---

## Descripción

Este proyecto realiza un análisis exploratorio de indicadores de salud pública a nivel mundial. Se aplican técnicas de Python fundamentales y análisis con la librería Pandas para extraer estadísticas descriptivas, detectar patrones por región y nivel de ingresos, y responder preguntas concretas sobre los datos.

---

## Dataset

El archivo `salud_mundial.csv` contiene datos de **159 países** con **13 indicadores de salud pública**, incluyendo:

- Esperanza de vida al nacer
- Gasto per cápita en salud (USD/año)
- Mortalidad infantil (por 1,000 nacidos vivos)
- Número de médicos por 1,000 habitantes
- Porcentaje de población urbana, obesidad, diabetes, tabaquismo
- Camas hospitalarias por 1,000 habitantes
- Cobertura de vacunación

Las regiones incluidas son: **Africa, Americas, Asia, Europe y Oceania**. Los niveles de ingresos son: Low, Medium, High y Very High. El dataset incluye valores nulos intencionalmente para practicar limpieza de datos.

---

## Cómo ejecutar

1. Clona el repositorio:
   ```bash
   git clone https://github.com/JMONRROYDIAZ/taller-integrador.git
   cd taller-modulo1
   ```

2. Instala las dependencias necesarias:
   ```bash
   pip install pandas jupyter
   ```

3. Asegúrate de que `salud_mundial.csv` está en la misma carpeta que el notebook.

4. Lanza Jupyter Notebook:
   ```bash
   jupyter notebook taller_modulo1.ipynb
   ```

5. Ejecuta todas las celdas en orden: **Kernel → Restart & Run All**

---

## Hallazgos principales

- **Europa lidera la esperanza de vida** con un promedio de ~77.7 años, mientras que África se ubica en el extremo opuesto con ~63.5 años, una diferencia de más de 14 años entre regiones.

- **El gasto en salud varía drásticamente según el nivel de ingresos:** los países con ingresos "Very High" gastan en promedio más de 6,500 USD/año por persona, mientras que los países "Low" apenas alcanzan 127 USD/año — una brecha de más de 50 veces.

- **La disponibilidad de médicos tiene correlación negativa con la mortalidad infantil** (r ≈ -0.75): los países del cuartil con menos médicos registran una mortalidad infantil promedio varias veces mayor que los países con mayor densidad médica, lo que evidencia el impacto directo del acceso a atención sanitaria en la supervivencia infantil.

---

## Tecnologías

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Pandas](https://img.shields.io/badge/Pandas-latest-green)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)
![Git](https://img.shields.io/badge/Git-GitHub-black)

- **Python 3.10** — Lenguaje de programación principal
- **Pandas** — Manipulación y análisis de datos
- **Jupyter Notebook** — Entorno interactivo de desarrollo
- **Git & GitHub** — Control de versiones y repositorio remoto
