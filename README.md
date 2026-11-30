# 🌱 Greenlog — Environmental Intelligence Hub

[![Streamlit App](https://img.shields.io/badge/Streamlit-Live_App-FF4B4B?logo=streamlit&logoColor=white)](https://environmental-dashboard-portfolio.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Languages](https://img.shields.io/badge/Languages-10-2ea44f)](#)
[![License: Academic](https://img.shields.io/badge/License-Academic-blue.svg)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

🌐 **Languages:** English | [Português](README.pt-BR.md) | [Español](README.es.md) — the app itself speaks 10 languages (see below).

**Environmental Data Aggregation — KPI carousel, Signal Router and project hub**
**Author:** Amauri Almeida de Souza Junior · Updated Nov 2026

---

## ❓ Project Question

> "Can a single hub summarize a decade of environmental field research — climate, energy, biodiversity, water and geohazards — in a format a non-specialist can absorb in seconds, while keeping the link to the underlying projects and to real-time signals?"

**Answer:** The app combines three layers: (1) an auto-rotating **KPI carousel** with 8 themes; (2) the **Environmental Signal Router**, a live view of real environmental events and headlines; and (3) pages for the **12 portfolio projects** plus 4 portfolio tools, all in 10 languages.

---

## 🧭 What is inside (sidebar)

| Section | Content |
|---|---|
| **Home** | Animated KPI carousel (8 themes) over a live Windy wind map; each KPI counts up and numbers follow the language's format |
| **Environmental Signal Router** | Real-time signals: earthquakes (USGS), wildfires, storms, volcanoes and floods (NASA EONET), tsunami/tornado alerts (NOAA/NWS) and tornado reports (NOAA/SPC), plus environmental headlines from trusted newsrooms (RSS: BBC, Guardian, NYT, NPR, Nature, Al Jazeera, DW) — no API keys |
| **Portfolio tools** (4) | Environmental Monitor, Amauri Virtual, Urban Environmental Observatory and Knowledge Network, embedded from the portfolio |
| **Projects** (12) | Temperatures · Solar · Bee Colony Collapse · Stingless Bees · Wind · Water · Seismic · Invasive Species · El Niño · Road to Patagonia · Carbon · Santa Rita, each with KPIs, a preview and a link to the full app |

### Carousel themes (8)
🌍 Global Temperatures · ☀️ Solar Energy · 🐝 Stingless Bees · 🌬️ Wind Potential · 💧 Water Quality · 🌋 Seismic Monitoring · 🌿 Invasive Species · 🌊 El Niño 2026 — each with 2–4 headline KPIs and a "how to read the numbers" legend (MWh, VU, ha, MW, CO₂ avoided, aftershocks, GBIF, IQA).

---

## 🔬 Methodology

```
KPI data       →  Headline numbers taken from the author's own projects and cited public sources
Signals        →  Public endpoints, no keys: USGS (day/week), NASA EONET (7 days), NOAA/NWS alerts, NOAA/SPC
Headlines      →  RSS from an allow-list of newsrooms (NGOs excluded by rule); collected hourly into news.json
                  and translated for the 9 non-English languages
Index          →  A custom 0–100 "environmental intensity by region" indicator from the last 24 h of signals
                  (not an official index; the arrow compares with the previous 6-day average)
Embedded tools →  Generated from the portfolio's index.html by tools/build_widgets.py
```

---

## 🖥️ Dashboard Overview

Navigation is native Streamlit multipage (`st.navigation`). When the app is shown inside the portfolio (`?pf=1`) the sidebar is hidden. The language is chosen from `?lang=xx`, the browser locale, or Portuguese by default.

---

## 🌐 10 native languages

Português (`pt`) · English (`en`) · Italiano (`it`) · Español (`es`) · Français (`fr`) · Deutsch (`de`) · 中文 (`zh`) · العربية (`ar`) · Ελληνικά (`el`) · Afrikaans (`af`)

A language selector sits in the sidebar; the choice is also read from `?lang=xx`. Interface texts and project names live in `ui_text.py`, Signal Router texts in `router/i18n.py`, carousel texts in `data/greenlog.json` and legends in `data/legends.json`. Arabic is rendered right-to-left. Afrikaans was added on 26 Nov 2026, completing 10 languages in every portfolio project.

---

## ⚠️ Known Limitations / Transparency

- **KPI values are curated by hand** from the author's projects (`data/greenlog.json`); they do not update automatically, and inherit each project's limitations (see their READMEs: several use simulated or illustrative series).
- **Signal Router:** earthquakes (USGS), NASA EONET events, NOAA/NWS alerts and SPC tornado reports are real feeds, but coverage is limited to those sources (the tornado/tsunami alert feeds are US-centric). The regional intensity index is a custom indicator, not an official one.
- **Headlines** are machine-translated; read the original link for critical decisions.
- **Embedded tools** in `widgets/` are static builds of the portfolio; they must be regenerated with `tools/build_widgets.py` whenever `index.html` changes.
- **Screenshots workflow:** `.github/workflows/screens.yml` runs `scripts/capture_screens.py`, which is not present in the repository, so the scheduled job would fail until that script is added.
- The previous README described a single-page, "nine-theme" Greenlog in three languages; the app now has 8 carousel themes, the Signal Router, 12 project pages and 10 languages.

---

## 🛠️ Tech Stack

Python 3.11 · Streamlit (`st.navigation`) · Plotly · Pandas · Requests · HTML/CSS/vanilla JS (home carousel) · Windy embed (backdrop) · GitHub Actions

---

## 📁 Repository Structure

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

## 🚀 Run Locally

```bash
git clone https://github.com/amaurialmeida/environmental-dashboard.git
cd environmental-dashboard
pip install -r requirements.txt
streamlit run app.py
```

🔗 **Live app:** [environmental-dashboard-portfolio.streamlit.app](https://environmental-dashboard-portfolio.streamlit.app/)

---

## 📚 References

- USGS Earthquake Hazards Program · NASA EONET · NOAA/NWS · NOAA/SPC · Windy.com embed · RSS feeds of BBC, The Guardian, NYT, NPR, Nature, Al Jazeera and DW · GBIF (biodiversity records cited in the KPIs).

## 🔗 Academic / Professional Links

| Platform | Link |
|---|---|
| Lattes | http://lattes.cnpq.br/9545242042800090 |
| Escavador | https://www.escavador.com/sobre/8577779/amauri-almeida-de-souza-junior |

## 🌿 Environmental Portfolio

Part of the author's environmental research portfolio: 🔗 [amaurialmeida.github.io/environmental-portfolio](https://amaurialmeida.github.io/environmental-portfolio)

---

© 2025–2026 · Amauri Almeida de Souza Junior · Portfolio Project
