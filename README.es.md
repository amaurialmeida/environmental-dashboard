# 🌱 Greenlog — Centro de Inteligencia Ambiental

[![Streamlit App](https://img.shields.io/badge/Streamlit-Live_App-FF4B4B?logo=streamlit&logoColor=white)](https://environmental-dashboard-portfolio.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Languages](https://img.shields.io/badge/Languages-10-2ea44f)](#)
[![License: Academic](https://img.shields.io/badge/License-Academic-blue.svg)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

🌐 **Idiomas:** [English](README.md) | [Português](README.pt-BR.md) | Español — la app habla 10 idiomas (ver abajo).

**Agregación de datos ambientales — carrusel de KPIs, Signal Router y centro de proyectos**
**Autor:** Amauri Almeida de Souza Junior · Actualizado en nov. 2026

---

## ❓ Pregunta del proyecto

> "¿Puede un único centro resumir una década de investigación ambiental de campo — clima, energía, biodiversidad, agua y geopeligros — en un formato que un no especialista absorbe en segundos, manteniendo el vínculo con los proyectos de origen y con señales en tiempo real?"

**Respuesta:** la app combina tres capas: (1) un **carrusel de KPIs** con 8 temas que gira solo; (2) el **Environmental Signal Router**, una vista en vivo de eventos y titulares ambientales reales; y (3) páginas de los **12 proyectos del portafolio** y de 4 herramientas del portafolio, todo en 10 idiomas.

---

## 🧭 Qué hay dentro (barra lateral)

| Sección | Contenido |
|---|---|
| **Inicio** | Carrusel animado de KPIs (8 temas) sobre un mapa de viento Windy en vivo; cada KPI cuenta desde cero hasta el valor y los números siguen el formato del idioma |
| **Environmental Signal Router** | Señales en tiempo real: terremotos (USGS), incendios, tormentas, volcanes e inundaciones (NASA EONET), alertas de tsunami/tornado (NOAA/NWS) y reportes de tornado (NOAA/SPC), más titulares ambientales de redacciones confiables (RSS: BBC, Guardian, NYT, NPR, Nature, Al Jazeera, DW) — sin claves de API |
| **Herramientas del portafolio** (4) | Monitor Ambiental, Amauri Virtual, Observatorio Ambiental Urbano y Red de Conocimiento, incrustadas desde el portafolio |
| **Proyectos** (12) | Temperaturas · Solar · Colapso de las Abejas · Abejas sin Aguijón · Eólico · Agua · Sísmico · Especies Invasoras · El Niño · Road to Patagonia · Carbono · Santa Rita, cada uno con KPIs, vista previa y enlace a la app completa |

### Temas del carrusel (8)
🌍 Temperaturas Globales · ☀️ Energía Solar · 🐝 Abejas sin Aguijón · 🌬️ Potencial Eólico · 💧 Calidad del Agua · 🌋 Monitoreo Sísmico · 🌿 Especies Invasoras · 🌊 El Niño 2026 — cada uno con 2–4 KPIs y una leyenda "cómo leer los números" (MWh, VU, ha, MW, CO₂ evitado, réplicas, GBIF, IQA).

---

## 🔬 Metodología

```
Datos de KPIs  →  Cifras destacadas de los proyectos del autor y de fuentes públicas citadas
Señales        →  Endpoints públicos, sin clave: USGS (día/semana), NASA EONET (7 días), alertas NOAA/NWS, NOAA/SPC
Titulares      →  RSS de una lista permitida de redacciones (ONG excluidas por regla); recogidos cada hora en news.json
                  y traducidos a los 9 idiomas distintos del inglés
Índice         →  Indicador propio de 0–100 de "intensidad ambiental por región" con las señales de las últimas 24 h
                  (no es un índice oficial; la flecha compara con el promedio de los 6 días previos)
Herramientas incrustadas →  Generadas desde el index.html del portafolio con tools/build_widgets.py
```

---

## 🖥️ Resumen

La navegación es el multipágina nativo de Streamlit (`st.navigation`). Cuando la app se muestra dentro del portafolio (`?pf=1`), la barra lateral se oculta. El idioma viene de `?lang=xx`, del idioma del navegador o, por defecto, del portugués.

---

## 🌐 10 idiomas nativos

Português (`pt`) · English (`en`) · Italiano (`it`) · Español (`es`) · Français (`fr`) · Deutsch (`de`) · 中文 (`zh`) · العربية (`ar`) · Ελληνικά (`el`) · Afrikaans (`af`)

El selector de idioma está en la barra lateral; la elección también se lee de `?lang=xx`. Los textos de la interfaz y los nombres de los proyectos están en `ui_text.py`, los del Signal Router en `router/i18n.py`, los del carrusel en `data/greenlog.json` y las leyendas en `data/legends.json`. El árabe se muestra de derecha a izquierda. El afrikáans se añadió el 26/nov/2026, completando 10 idiomas en todos los proyectos del portafolio.

---

## ⚠️ Limitaciones conocidas / Transparencia

- **Los valores de los KPIs están curados a mano** a partir de los proyectos del autor (`data/greenlog.json`); no se actualizan solos y heredan las limitaciones de cada proyecto (ver sus README: varios usan series simuladas o ilustrativas).
- **Signal Router:** terremotos (USGS), eventos NASA EONET, alertas NOAA/NWS y reportes SPC de tornados son fuentes reales, pero la cobertura se limita a ellas (las alertas de tornado/tsunami están centradas en EE. UU.). El índice regional de intensidad es un indicador propio, no oficial.
- **Los titulares** se traducen automáticamente; para decisiones críticas, lea el enlace original.
- **Las herramientas incrustadas** en `widgets/` son versiones estáticas del portafolio; deben regenerarse con `tools/build_widgets.py` cada vez que cambie `index.html`.
- **Workflow de capturas:** `.github/workflows/screens.yml` ejecuta `scripts/capture_screens.py`, que no está en el repositorio; el job programado fallaría hasta agregar ese script.
- El README anterior describía un Greenlog de una sola página, con "nueve temas" y tres idiomas; hoy la app tiene 8 temas en el carrusel, el Signal Router, 12 páginas de proyecto y 10 idiomas.

---

## 🛠️ Tecnologías

Python 3.11 · Streamlit (`st.navigation`) · Plotly · Pandas · Requests · HTML/CSS/vanilla JS (home carousel) · Windy embed (backdrop) · GitHub Actions

---

## 📁 Estructura del repositorio

```
environmental-dashboard/
├── app.py                 # Streamlit entry point: navigation (Home · Signal Router · portfolio tools · 12 projects)
├── ui_text.py             # Sidebar/UI texts and project names in 10 languages
├── compat.py
├── greenlog_home.html     # Home: auto-rotating KPI carousel (HTML/CSS/JS) over a live wind map
├── data/                  # greenlog.json (8 themes), legends.json, projects.json (12 projects)
├── views/                 # home.py · signal.py · project.py · portfolio.py
├── router/                # signals.py (USGS/EONET/NOAA) · fetch_news.py (RSS) · i18n.py
├── widgets/               # 4 portfolio tools embedded (generated by tools/build_widgets.py)
├── tools/build_widgets.py
├── assets/screens/        # project screenshots
└── .github/workflows/screens.yml
(README.md · README.pt-BR.md · README.es.md)
```

---

## 🚀 Ejecutar localmente

```bash
git clone https://github.com/amaurialmeida/environmental-dashboard.git
cd environmental-dashboard
pip install -r requirements.txt
streamlit run app.py
```

🔗 **App en vivo:** [environmental-dashboard-portfolio.streamlit.app](https://environmental-dashboard-portfolio.streamlit.app/)

---

## 📚 Referencias

- USGS Earthquake Hazards Program · NASA EONET · NOAA/NWS · NOAA/SPC · mapa Windy.com · RSS de BBC, The Guardian, NYT, NPR, Nature, Al Jazeera y DW · GBIF (registros de biodiversidad citados en los KPIs).

## 🔗 Enlaces académicos / profesionales

| Plataforma | Enlace |
|---|---|
| Lattes | http://lattes.cnpq.br/9545242042800090 |
| Escavador | https://www.escavador.com/sobre/8577779/amauri-almeida-de-souza-junior |

## 🌿 Portafolio ambiental

Parte del portafolio de investigación ambiental del autor: 🔗 [amaurialmeida.github.io/environmental-portfolio](https://amaurialmeida.github.io/environmental-portfolio)

---

© 2025–2026 · Amauri Almeida de Souza Junior · Proyecto de portafolio
