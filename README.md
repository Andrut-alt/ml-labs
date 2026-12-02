# Лабораторні роботи з машинного навчання

Виконані лабораторні роботи з курсу машинного навчання. Кожна лаба лежить в окремій папці разом із датасетом, тому ноутбук можна запускати прямо з неї.

| Лаба | Тема | Датасет |
|------|------|---------|
| [lab-1](lab-1/machine_learning_1_practice.ipynb) | Лінійна регресія з нуля, три варіанти градієнтного спуску, перевірка статистичних припущень | Ames Housing (`ames_housing.csv`) |
| [lab-2](lab-2/machine_learning_2_practice.ipynb) | Softmax-регресія на NumPy і федеративне навчання (FedAvg), вплив Non-IID даних | Dry Bean (`dry_bean.csv`) |
| [lab-3](lab-3/machine_learning_3_practice.ipynb) | TF-IDF зважені FastText-ембеддинги для детекції текстів, згенерованих LLM; SVM, LogReg, KNN, t-SNE | AI vs Human Text 2026 (`ai_vs_human_text_2026.csv`) |
| [lab-4](lab-4/machine_learning_5_practice.ipynb) | Decision Tree, Random Forest і XGBoost на даних із пропусками; Optuna, вкладена крос-валідація, SHAP | Annealing (завантажується з OpenML) |
| [lab-5-6](lab-5-6/machine_learning_8_practice.ipynb) | MLP на NumPy з нуля (backprop, SGD, перевірка градієнтів) і регуляризація: L1, L2, Dropout, clipping | FashionMNIST (завантажується з OpenML) |

У `lab-5-6/mlp_baseline.npz` збережені ваги базової мережі, які ноутбук завантажує замість повторного навчання.

## Запуск

```bash
pip install numpy pandas scipy scikit-learn matplotlib seaborn gensim spacy xgboost optuna shap jupyter
jupyter notebook
```

Точні версії пакетів, на яких перевірялась lab-4, є в [lab-4/requirements.txt](lab-4/requirements.txt) (Python 3.10).
