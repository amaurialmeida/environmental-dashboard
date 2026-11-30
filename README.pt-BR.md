# 🌱 Greenlog — Central de Inteligência Ambiental

[![Streamlit App](https://img.shields.io/badge/Streamlit-Live_App-FF4B4B?logo=streamlit&logoColor=white)](https://environmental-dashboard-portfolio.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Languages](https://img.shields.io/badge/Languages-10-2ea44f)](#)
[![License: Academic](https://img.shields.io/badge/License-Academic-blue.svg)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

🌐 **Idiomas:** [English](README.md) | Português | [Español](README.es.md) — o app em si fala 10 idiomas (veja abaixo).

**Agregação de dados ambientais — carrossel de KPIs, Signal Router e central de projetos**
**Autor:** Amauri Almeida de Souza Junior · Atualizado em nov/2026

---

## ❓ Pergunta do projeto

> "Uma única central consegue resumir uma década de pesquisa ambiental de campo — clima, energia, biodiversidade, água e geoperigos — em um formato que um não especialista absorve em segundos, mantendo o vínculo com os projetos de origem e com sinais em tempo real?"

**Resposta:** o app combina três camadas: (1) um **carrossel de KPIs** com 8 temas, que gira sozinho; (2) o **Environmental Signal Router**, uma visão ao vivo de eventos e manchetes ambientais reais; e (3) páginas dos **12 projetos do portfólio** e de 4 ferramentas do portfólio, tudo em 10 idiomas.

---

## 🧭 O que há dentro (barra lateral)

| Seção | Conteúdo |
|---|---|
| **Início** | Carrossel animado de KPIs (8 temas) sobre um mapa de vento Windy ao vivo; cada KPI conta de zero até o valor e os números seguem o formato do idioma |
| **Environmental Signal Router** | Sinais em tempo real: terremotos (USGS), incêndios, tempestades, vulcões e enchentes (NASA EONET), alertas de tsunami/tornado (NOAA/NWS) e relatos de tornado (NOAA/SPC), mais manchetes ambientais de redações confiáveis (RSS: BBC, Guardian, NYT, NPR, Nature, Al Jazeera, DW) — sem chaves de API |
| **Ferramentas do portfólio** (4) | Monitor Ambiental, Amauri Virtual, Observatório Ambiental Urbano e Rede de Conhecimento, incorporados do portfólio |
| **Projetos** (12) | Temperaturas · Solar · Colapso das Abelhas · Abelhas sem Ferrão · Eólico · Água · Sísmico · Espécies Invasoras · El Niño · Road to Patagonia · Carbono · Santa Rita, cada um com KPIs, prévia e link para o app completo |

### Temas do carrossel (8)
🌍 Temperaturas Globais · ☀️ Energia Solar · 🐝 Abelhas sem Ferrão · 🌬️ Potencial Eólico · 💧 Qualidade da Água · 🌋 Monitoramento Sísmico · 🌿 Espécies Invasoras · 🌊 El Niño 2026 — cada um com 2–4 KPIs e uma legenda "como ler os números" (MWh, VU, ha, MW, CO₂ evitado, réplicas, GBIF, IQA).

---

## 🔬 Metodologia

```
Dados dos KPIs →  Números de destaque dos projetos do autor e de fontes públicas citadas
Sinais         →  Endpoints públicos, sem chave: USGS (dia/semana), NASA EONET (7 dias), alertas NOAA/NWS, NOAA/SPC
Manchetes      →  RSS de uma lista permitida de redações (ONGs excluídas por regra); coletadas de hora em hora em news.json
                  e traduzidas para os 9 idiomas diferentes do inglês
Índice         →  Indicador próprio de 0–100 de "intensidade ambiental por região" com os sinais das últimas 24 h
                  (não é um índice oficial; a seta compara com a média dos 6 dias anteriores)
Ferramentas incorporadas →  Geradas a partir do index.html do portfólio por tools/build_widgets.py
```

---

## 🖥️ Visão geral

A navegação é o multipágina nativo do Streamlit (`st.navigation`). Quando o app aparece dentro do portfólio (`?pf=1`), a barra lateral fica escondida. O idioma vem de `?lang=xx`, do idioma do navegador ou, por padrão, do português.

---

## 🌐 10 idiomas nativos

Português (`pt`) · English (`en`) · Italiano (`it`) · Español (`es`) · Français (`fr`) · Deutsch (`de`) · 中文 (`zh`) · العربية (`ar`) · Ελληνικά (`el`) · Afrikaans (`af`)

O seletor de idioma fica na barra lateral; a escolha também é lida de `?lang=xx`. Os textos da interface e os nomes dos projetos ficam em `ui_text.py`, os do Signal Router em `router/i18n.py`, os do carrossel em `data/greenlog.json` e as legendas em `data/legends.json`. O árabe é exibido da direita para a esquerda. O Afrikaans foi adicionado em 26/nov/2026, completando 10 idiomas em todos os projetos do portfólio.

---

## ⚠️ Limitações conhecidas / Transparência

- **Os valores dos KPIs são curados à mão** a partir dos projetos do autor (`data/greenlog.json`); não se atualizam sozinhos e herdam as limitações de cada projeto (veja os READMEs: vários usam séries simuladas ou ilustrativas).
- **Signal Router:** terremotos (USGS), eventos NASA EONET, alertas NOAA/NWS e relatos SPC de tornado são fontes reais, mas a cobertura se limita a elas (os alertas de tornado/tsunami são centrados nos EUA). O índice regional de intensidade é um indicador próprio, não oficial.
- **As manchetes** são traduzidas automaticamente; para decisões críticas, leia o link original.
- **As ferramentas incorporadas** em `widgets/` são versões estáticas do portfólio; precisam ser regeneradas com `tools/build_widgets.py` sempre que o `index.html` mudar.
- **Workflow de prints:** `.github/workflows/screens.yml` executa `scripts/capture_screens.py`, que não está no repositório; o job agendado falharia até esse script ser adicionado.
- O README anterior descrevia um Greenlog de página única, com "nove temas" e três idiomas; hoje o app tem 8 temas no carrossel, o Signal Router, 12 páginas de projeto e 10 idiomas.

---

## 🛠️ Tecnologias

Python 3.11 · Streamlit (`st.navigation`) · Plotly · Pandas · Requests · HTML/CSS/vanilla JS (home carousel) · Windy embed (backdrop) · GitHub Actions

---

## 📁 Estrutura do repositório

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

## 🚀 Executar localmente

```bash
git clone https://github.com/amaurialmeida/environmental-dashboard.git
cd environmental-dashboard
pip install -r requirements.txt
streamlit run app.py
```

🔗 **App ao vivo:** [environmental-dashboard-portfolio.streamlit.app](https://environmental-dashboard-portfolio.streamlit.app/)

---

## 📚 Referências

- USGS Earthquake Hazards Program · NASA EONET · NOAA/NWS · NOAA/SPC · mapa Windy.com · RSS de BBC, The Guardian, NYT, NPR, Nature, Al Jazeera e DW · GBIF (registros de biodiversidade citados nos KPIs).

## 🔗 Links acadêmicos / profissionais

| Plataforma | Link |
|---|---|
| Lattes | http://lattes.cnpq.br/9545242042800090 |
| Escavador | https://www.escavador.com/sobre/8577779/amauri-almeida-de-souza-junior |

## 🌿 Portfólio ambiental

Parte do portfólio de pesquisa ambiental do autor: 🔗 [amaurialmeida.github.io/environmental-portfolio](https://amaurialmeida.github.io/environmental-portfolio)

---

© 2025–2026 · Amauri Almeida de Souza Junior · Projeto de portfólio
