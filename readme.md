# 🧠 Demand Forecasting with LSTM and XGBoost  
*Projeto de previsão de demanda baseado em séries temporais – Dataset M5 Forecasting (Walmart)*

---

## 📦 Visão Geral
Este projeto compara o desempenho de **modelos LSTM e XGBoost** na previsão de demanda diária de produtos do dataset **M5 Forecasting – Walmart**.  
O objetivo é avaliar o impacto de técnicas de **engenharia de variáveis temporais** (lags, médias móveis, eventos e preços) na melhoria das previsões.

---

## ⚙️ Modelos testados
| Modelo | MAE | RMSE | Observação |
|-------|-----|------|------------|
| LSTM Simples | 0.739 | 0.948 | Capturou tendências médias, mas suavizou picos de vendas. |
| LSTM + Huber | 4.396 | 5.853 | Perdeu estabilidade devido à alta variância da série. |
| XGBoost Base | 0.865 | 1.165 | Reagiu melhor aos picos e à variabilidade. |
| **XGBoost Tunado (Final)** | **0.831** | **1.112** | 🏆 Melhor desempenho geral e estabilidade. |

---

## 🧠 Principais Insights
- O **XGBoost** superou as redes neurais em todos os cenários, mostrando-se mais robusto para **séries esparsas e ruidosas**.  
- Features mais importantes: `lag_1`, `lag_7`, `roll_mean_7`, `price_chg`, `has_event`.  
- Aprendizado supervisionado com janela deslizante e **divisão temporal sem vazamento** (train/val/test por data).  
- Resultado alinhado a benchmarks do **Kaggle M5 Forecasting**, onde métodos baseados em árvores dominaram o top leaderboard.

---

## 🧩 Tecnologias Utilizadas
- Python 3.12  
- Pandas, NumPy, Matplotlib  
- TensorFlow (LSTM)  
- XGBoost 3.1.1  
- Scikit-Learn

---


## 🚀 Como Executar
```bash
git clone https://github.com/CesarRonai/forecasting-demand-m5
cd forecasting-demand-m5
pip install -r requirements.txt
jupyter notebook notebooks/01_xgboost_vs_lstm.ipynb

## 📚 Dataset

Fonte: M5 Forecasting - Accuracy (Kaggle)

Arquivos: calendar.csv, sell_prices.csv, sales_train_validation.csv, sample_submission.csv


✨ Autor

Cesar Ronai
Engenheiro Mecânico & Cientista de Dados