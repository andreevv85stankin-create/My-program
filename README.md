# ❤️ Прогнозирование сердечно-сосудистых заболеваний

Веб-приложение на основе классического машинного обучения для раннего выявления риска сердечно-сосудистых заболеваний.

## 🎯 Управленческая задача
Снижение нагрузки на первичное звено здравоохранения за счёт автоматизированного триажа пациентов и выделения групп риска.

## 📊 Датасет
**Heart Disease UCI (Cleveland Database)** — 303 пациента, 14 признаков.
Источник: https://www.kaggle.com/datasets/ronitf/heart-disease-uci

## 🛠 Стек технологий
- **Обработка данных:** Pandas, NumPy
- **Машинное обучение:** Scikit-Learn (Logistic Regression, Random Forest, Gradient Boosting)
- **Визуализация:** Matplotlib, Seaborn
- **Веб-интерфейс:** Streamlit
- **Контейнеризация:** Docker

## 🚀 Запуск

### Локально
```bash
pip install -r requirements.txt
# Сначала обучите модель: откройте heart_disease_ml.ipynb и выполните все ячейки
streamlit run app.py
```

### Через Docker
```bash
docker-compose up --build
```
Откройте http://localhost:8501

## 📁 Структура проекта
- `heart_disease_ml.ipynb` — полный пайплайн ML (EDA, обучение, метрики)
- `app.py` — Streamlit веб-приложение
- `best_model.pkl`, `scaler.pkl` — артефакты обучения
- `Dockerfile`, `docker-compose.yml` — контейнеризация

## 📈 Метрики качества
Главная метрика — **Recall**, так как в медицине цена пропущенного заболевания (False Negative) критична.

## 👤 Автор
ФИО студента  
Университет «Иннополис», 2026
