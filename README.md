G. README — Documentação do Repositório
# Cryptocurrency Transaction Analytics — BTC & ETH
## M3: Modelagem de Machine Learning

### Resumo do Problema
Classificação binária para prever a moeda de uma transação (BTC ou ETH)
com base em features como valor, taxa, gas price, mining pool e atributos temporais.

### Tabela Comparativa de Resultados
| Modelo         | Acurácia | F1-Score | AUC-ROC | Tempo (ms) |
|----------------|----------|----------|---------|------------|
| Random Forest  | ~0.99    | ~0.99    | ~1.00   | ~variável  |
| KNN (k=11)     | ~0.98    | ~0.98    | ~0.99   | ~variável  |

### Modelo Final
**Random Forest** foi escolhido para produção por apresentar maior AUC-ROC,
melhor generalização e suporte nativo à importância de features.

### Estrutura do Repositório
project_root/ ├── notebooks/ → N1_2.ipynb (ETL + EDA + Modelagem) ├── models/ → modelo_final.joblib, scaler.joblib, label_encoder.joblib ├── requirements.txt └── README.md


### Como Reproduzir
```bash
pip install -r requirements.txt
# Abra o notebook no Google Colab e execute todas as células em ordem
requirements.txt
pandas
numpy
scikit-learn
matplotlib
seaborn
joblib
