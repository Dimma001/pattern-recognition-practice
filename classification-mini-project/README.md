# Порівняння класичних моделей класифікації

## Постановка задачі
Бінарна класифікація: наявність ознак серцевого захворювання (позитивний клас 1).

## Набір даних
UCI Heart Disease (Cleveland): 303 об’єкти, 13 ознак, цільова змінна `target` (значення num 1–4 об’єднано в 1).

## Методика експерименту
- фіксований train/test split 80/20;
- підбір лише на train;
- StratifiedKFold (5 фолдів);
- одноразове фінальне оцінювання на test.

## Підготовка даних
SimpleImputer, StandardScaler, OneHotEncoder, ColumnTransformer, Pipeline.

## Порівняння за крос-валідацією
| Модель | CV F1 | CV ROC AUC |
|---|---:|---:|
| Logistic Regression | 0.836 | 0.900 |
| SVM (RBF) | 0.827 | 0.897 |
| k-NN | 0.818 | 0.877 |
| LDA | 0.813 | 0.899 |
| QDA | 0.799 | 0.888 |
| GaussianNB | 0.749 | 0.877 |

## Фінальна модель і test-результат
Logistic Regression (L2, C=10), обрана за найбільшим CV F1. Test F1 = 0.862, Test ROC AUC = 0.962.

## Запуск
Відкрити Notebook у Google Colab і послідовно виконати всі комірки.

[Відкрити Notebook](notebooks/PR04_Brechka_Dmytro.ipynb)
