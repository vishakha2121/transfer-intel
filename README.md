<div align="center">

# 🧠 Transfer-Intel

**AI Transfer Learning Intelligence System**

> Smart advisor that predicts which pretrained model, layers & fine-tuning technique will transfer best to your new domain.

[![Status](https://img.shields.io/badge/Status-In%20Development-blue?style=for-the-badge)](#)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](#)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](#)
[![React](https://img.shields.io/badge/React-18+-61DAFB?style=for-the-badge&logo=react&logoColor=black)](#)
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)](#)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](#)
[![Gemini](https://img.shields.io/badge/Gemini%20API-8E75B2?style=for-the-badge&logo=google&logoColor=white)](#)

</div>

---

## 📖 About the Project

**Transfer-Intel** is an end-to-end Machine Learning system designed to solve a critical problem in deep learning: *"How do I apply transfer learning to a completely new domain?"*

Instead of manually guessing, practitioners input their target domain (e.g., *Medical X-Rays*, *Satellite Imagery*, *Food Classification*). The system analyzes the domain's meta-features and recommends:
- 🧠 **The Best Pretrained Model** (ResNet18, MobileNetV2, EfficientNet, etc.)
- ❄️ **Optimal Layer Configuration** (Feature Extraction, Partial Fine-tune, Full Fine-tune, LoRA)
- 🎯 **Expected Accuracy & Confidence Score**
- 💡 **Reasoning & Insights** generated via Google Gemini API

Built as a **practice-level, CPU-friendly** project, it implements clean separation of concerns and mirrors enterprise-grade architecture without enterprise-level complexity.

---

## ✨ Core Features

| Feature | Description |
|---------|-------------|
| **Domain Analyzer** | Extracts meta-features (size, classes, similarity) from user input. |
| **Experiment Tracker** | Runs real transfer learning experiments on subset datasets and logs them in DB. |
| **ML Recommender** | RandomForest model trained on experiment data to predict optimal configs. |
| **Gemini Integration** | Uses Gemini API to generate human-readable reasoning and handle edge cases. |
| **Interactive Dashboard** | Beautiful React UI with charts, animations, and glassmorphism design. |
| **Full CRUD APIs** | FastAPI backend for managing models, domains, experiments, and history. |

---

## 🏗️ System Architecture

1. **Frontend (React):** User enters domain details and views recommendations.
2. **Backend (FastAPI):** Receives request, extracts features, and queries the ML Recommender.
3. **ML Core (PyTorch):** Houses pretrained models, training loops, and fine-tuning techniques.
4. **Database (SQLite):** Stores domains, models, experiments, recommendations, and Gemini logs.
5. **Gemini API:** Generates natural language explanations for the recommendations.

---

## 📁 Repository Structure

```text
transfer-intel/
│
├── backend/                  # FastAPI Application
│   ├── app/
│   │   ├── api/              # Routes & Pydantic Schemas
│   │   ├── core/             # Config, DB Session, Security
│   │   ├── ml/               # PyTorch Models, Trainers, Recommender
│   │   ├── db/               # SQLAlchemy Models & Repositories
│   │   ├── services/         # Business Logic & Gemini Integration
│   │   └── main.py           # App Entry Point
│   ├── tests/                # Pytest scripts
│   ├── requirements.txt
│   └── .env
│
├── frontend/                 # React Application (Vite)
│   ├── src/
│   │   ├── components/       # Reusable UI (Cards, Buttons, Charts)
│   │   ├── pages/            # Dashboard, Predict, Models, History
│   │   ├── services/         # Axios API Calls
│   │   ├── hooks/            # Custom React Hooks
│   │   └── App.jsx
│   ├── package.json
│   └── tailwind.config.js    # Styling config
│
├── database/                 # SQL Schema & Seed Data
│   ├── schema/
│   ├── seeds/
│   └── transfer_learning.db
│
├── ml_artifacts/             # Trained Models & Caches (gitignored)
│   ├── pretrained_cache/
│   └── recommender/
│
├── notebooks/                # Jupyter Notebooks for Data Exploration
│
└── docs/                     # Architecture & API Documentation

cd backend
python -m venv venv
# Windows: venv\Scripts\activate
# Mac/Linux: source venv/bin/activate
pip install -r requirements.txt

cd ../frontend
npm install