# 🌾 Classificação de Grãos com Machine Learning

Atividade prática da disciplina **CTWP** — Fase 04, Capítulo 3.

## Objetivo

Aplicar a metodologia **CRISP-DM** para desenvolver um modelo de aprendizado de máquina que classifique variedades de grãos de trigo com base em suas características físicas.

## Dataset

**Seeds Dataset** — UCI Machine Learning Repository  
210 amostras de grãos de trigo pertencentes a 3 variedades:
- Kama
- Rosa
- Canadian

### Atributos
| Atributo | Descrição |
|---|---|
| Área | Medida da área do grão |
| Perímetro | Comprimento do contorno |
| Compacidade | 4π × área / perímetro² |
| Comprimento do Núcleo | Eixo principal da elipse equivalente |
| Largura do Núcleo | Eixo secundário da elipse |
| Coeficiente de Assimetria | Medida de assimetria do grão |
| Comprimento do Sulco | Comprimento do sulco central |

## Etapas Realizadas

1. **Análise e Pré-processamento** — estatísticas descritivas, histogramas, boxplots, correlações, normalização
2. **Modelagem** — comparação de 5 algoritmos: KNN, SVM, Random Forest, Naive Bayes, Regressão Logística
3. **Otimização** — Grid Search com validação cruzada (5-fold)
4. **Interpretação** — importância de features, matrizes de confusão, insights

## Tecnologias

- Python 3
- scikit-learn
- pandas / numpy
- matplotlib / seaborn
- Google Colab

## Como Executar

1. Abra o arquivo `classificacao_graos_seeds.ipynb` no Google Colab
2. Execute as células em ordem
3. O dataset é carregado automaticamente
