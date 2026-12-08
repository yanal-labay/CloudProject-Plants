# 🍅 Smart Tomato Greenhouse - Cloud Computing Project

A smart greenhouse system that monitors sensor data, warns about plant disease risk (mainly early blight / *Alternaria*), and answers questions with a RAG chat based on research papers.
Built in a single Google Colab notebook for the *Introduction to Cloud Computing* course (Braude College).

**Open in Colab:** [CloudProject_Plants.ipynb](https://colab.research.google.com/drive/1vhGB91a77KSq4MT9RNPYVcQGhjcKLmOt)

## Features
- **Sensors** - 4 simulated sensors (temperature, air humidity, soil moisture, leaf wetness) stored in Firebase, with a chart, a table of the latest readings and alerts. Thresholds are based on research papers.
- **Research chat (RAG)** - answers questions from 5 research papers using embeddings (`all-MiniLM-L6-v2`) and cosine similarity, with Gemini writing the answer. Every answer cites its sources and can include the current sensor readings.
- **Microservices + KPIs** - 4 services (`SensorService`, `RetrievalService`, `ChatService`, `KPIService`) and 3 KPIs: average chat response time, % of readings out of range, and chat success rate.
- **One Gradio app** - all screens in one cell: Sensors, Research chat and KPIs.

## Tech stack
Google Colab · Firebase Realtime Database (REST) · Gemini API (`gemini-3.5-flash-lite`) · sentence-transformers · scikit-learn · PyMuPDF · Gradio

## Firebase structure
```
greenhouse/   meta, thresholds, readings
rag/          meta, papers, chunks (text + vector)
kpi/          chat_log
```

## How to run
1. Open the notebook in Google Colab.
2. Add a Gemini API key in Colab Secrets (🔑) named `GEMINI_API_KEY`, or paste one when the notebook asks.
3. **Runtime → Run all**. The app opens under the last cell.

The RAG index is already stored in Firebase, so no files need to be uploaded.

## Research papers
1. Shamshiri et al. (2018) - optimum temperature and humidity for greenhouse tomato
2. Salotti et al. (2026) - ALT-tomato: Alternaria infection model
3. Dirlik et al. (2025) - sensor-guided smart irrigation for tomato
4. Jindo et al. (2021) - holistic management of early blight
5. Moreno-Teruel et al. (2026) - ventilation and fungal diseases in a greenhouse

## Files
- `CloudProject_Plants.ipynb` - the full project notebook
- `דוח פרויקט מחשוב ענן.docx` - project report (Hebrew)

---
Yanal Labay · Braude College of Engineering
