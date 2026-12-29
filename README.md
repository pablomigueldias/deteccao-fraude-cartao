# Detecção de fraude em cartão de crédito

Modelo que **reduz em 83% o custo com fraude** no teste: pega 85 de 107 fraudes, com 70 alarmes falsos em 85.118 compras.

![Custo por limiar](imagens/custo_por_limiar.png)

*Custo total para cada limiar, calculado na validação. A linha vermelha marca o mais barato.*

## O problema

Só 0,17% das compras da base são fraude. Um modelo que sempre diz "não é fraude" tem mais de 99,8% de acurácia e não pega nenhuma. Por isso não usei a acurácia. Comparei os modelos pela PR-AUC, pelo recall e pela precisão, e escolhi o ponto de decisão pelo **custo do erro**:

- **Fraude que passa:** custa o valor da compra.
- **Alarme falso:** custa 5, uma suposição minha para o atendimento e o incômodo ao cliente.

## Os dados

São 284.807 compras de cartões europeus, feitas em dois dias de setembro de 2013, com 492 fraudes. As variáveis `V1` a `V28` são anônimas. O notebook lê a base [por este link](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv), e ela não fica no repositório.

## O que eu fiz

1. Removi 1.081 linhas repetidas, para a mesma compra não cair no treino e na validação.
2. Apliquei o logaritmo no valor da compra.
3. Separei por tempo: 70% mais antigas para treinar e 30% mais novas para testar.
4. Comparei os modelos com validação cruzada, só no treino.
5. Escolhi o limiar pelo custo e usei o teste uma única vez, no fim.

## Comparação dos modelos

Média ± desvio de 5 rodadas de validação cruzada, com o limiar padrão de 0,5:

| Modelo | PR-AUC | Recall | Precisão | F1 |
|---|---|---|---|---|
| Regressão logística | 0,747 ± 0,050 | 0,596 | 0,828 | 0,692 |
| Random Forest | 0,843 ± 0,041 | 0,787 | 0,926 | 0,849 |
| XGBoost | 0,759 ± 0,082 | 0,773 | 0,870 | 0,818 |
| **XGBoost com peso na fraude** | **0,854 ± 0,040** | **0,820** | **0,885** | **0,851** |

O Random Forest e o XGBoost com peso ficaram praticamente empatados. Segui com o XGBoost, que é mais rápido de treinar. Também testei 8 combinações de parâmetros, mas o ganho foi menor que o desvio, então fiquei com os de fábrica.

## Resultado no teste

| | Sem modelo | Limiar 0,5 | **Limiar 0,0134** |
|---|---|---|---|
| Custo | 14.565 | 2.821 | **2.489** |
| Recall | 0 | 0,766 | **0,794** |
| Precisão | não se aplica | 0,901 | **0,548** |
| F1 | não se aplica | 0,828 | **0,649** |
| Alarmes falsos | 0 | 9 | **70** |

A PR-AUC no teste foi de 0,798, menor que na validação. Era esperado, porque prever o futuro é mais difícil.

**Como cheguei nesses números**

- Redução do custo: 1 − 2.489 ÷ 14.565 = **83%**
- Fraudes pegas (recall): 85 ÷ 107 = **79%**
- Alertas que eram fraude (precisão): 85 ÷ (85 + 70) = **55%**
- Economia em relação ao limiar 0,5: 1 − 2.489 ÷ 2.821 = **12%**

O limiar escolhido tem F1 menor que o de 0,5, mas custa menos, porque o F1 não considera o valor de cada compra.

## O que o SHAP mostrou

A `V14` é a variável que mais pesa, seguida da `V4` e da `V12`. Abri três casos: uma fraude pega, uma que passou e um alarme falso. Nos dois erros, a compra se parecia com a do outro grupo. A fraude mais cara que passou, de 1.096,99, tinha valores típicos de compra honesta.

![Variáveis que mais pesam no modelo](imagens/shap_geral.png)

*Cada ponto é uma compra do teste. À direita, a variável empurrou para fraude; à esquerda, para honesta. A cor mostra se o valor da variável é alto (vermelho) ou baixo (azul).*

## Limitações

- São só dois dias de dados e 107 fraudes no teste. A vantagem do limiar escolhido sobre o de 0,5 veio de apenas 3 fraudes.
- O custo de 5 por alarme falso é uma suposição. Se ele fosse 20, o melhor limiar na validação seria 0,9453.
- As variáveis são anônimas, então não dá para explicar o motivo real de cada fraude.
- Faltam dados do cliente, da loja e do local, que ajudariam a saber se uma compra foge do normal.

## Como rodar

Com o [uv](https://docs.astral.sh/uv/) instalado:

```bash
git clone https://github.com/pablomigueldias/deteccao-fraude-cartao.git
cd deteccao-fraude-cartao
uv sync
```

Abra `notebooks/deteccao_fraude.ipynb` no VS Code, escolha o ambiente `.venv` e clique em **Run All**. Leva alguns minutos.

## Fonte dos dados

[Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud), do Machine Learning Group da ULB (Université Libre de Bruxelles). Andrea Dal Pozzolo, Olivier Caelen, Reid A. Johnson e Gianluca Bontempi. *Calibrating Probability with Undersampling for Unbalanced Classification*. IEEE CIDM, 2015.
