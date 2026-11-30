# Classificação de dígitos manuscritos utilizando DCT e SVM

**Equipe:** Filipe Antonio de Lima Nogueira

## Metodologia
Abordagem clássica: classificação de 10 classes de dígitos (0–9), utilizando 1.797 imagens em escala de cinza de 8 × 8 pixels. Normalização das intensidades e extração de 16 coeficientes de baixa frequência da DCT bidimensional ortonormal, reduzindo a dimensionalidade em 75%. Classificador SVM com kernel RBF e StandardScaler em pipeline. Divisão estratificada de 75% para treino e 25% para teste, semente 42. Seleção de hiperparâmetros por GridSearchCV com validação cruzada estratificada de cinco dobras, exclusivamente no treino.

## Links
- Repositório: https://github.com/filipelimma/projeto-processamento-imagens
- Dataset: https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_digits.html
- Notebook: https://colab.research.google.com/github/filipelimma/projeto-processamento-imagens/blob/main/classificacao_dct_svm.ipynb
- Vídeo: pendente de gravação e inclusão no repositório.

## Resultados
Execução de referência em Python (NumPy 2.3.5, SciPy 1.17.0, scikit-learn 1.8.0).

| Métrica | Resultado |
|---|---:|
| Acurácia de teste | 97,33% |
| Precisão macro | 97,35% |
| Recall macro | 97,32% |
| F1-score macro | 97,33% |
| Acurácia média na validação cruzada | 96,66% |

438 acertos em 450 imagens de teste. Melhores hiperparâmetros: C=10, gamma=scale. O notebook gera matriz de confusão, relatório por classe e visualização dos erros. A classe 8 apresentou o menor recall (93,02%). Resultados podem variar ligeiramente conforme as versões das bibliotecas.

## Como executar
Abra o notebook no Google Colab, utilize Python 3 com CPU e selecione Ambiente de execução > Executar tudo (Ctrl+F9). Confira as métricas na seção 5 e os erros na seção 6.

Bibliotecas: NumPy, SciPy, Matplotlib e scikit-learn. O dataset é carregado diretamente pela biblioteca, sem armazenar imagens no repositório.
