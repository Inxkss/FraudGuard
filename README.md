# FraudGuard 🛡️
Detecção de Fraudes em Cartões de Crédito com Machine Learning

Projeto desenvolvido como parte do desafio prático do curso Santander – Dados com Python e IA.

Sobre o Projeto

O FraudGuard surgiu com o objetivo de explorar como técnicas de Machine Learning podem ajudar a identificar transações fraudulentas em cartões de crédito.

Durante o desenvolvimento, trabalhei com um conjunto de dados público disponibilizado pelo TensorFlow, que contém milhares de transações reais anonimizadas. Um dos principais desafios encontrados foi o grande desequilíbrio entre as classes: apenas 0,17% das transações são classificadas como fraudes.

Isso significa que um modelo poderia simplesmente classificar todas as transações como legítimas e ainda alcançar aproximadamente 99,83% de acurácia, fazendo com que fraudes passassem despercebidas.

Por esse motivo, ao longo do projeto, priorizei métricas como Recall, Precision e F1-Score, que permitem avaliar melhor o desempenho dos modelos nesse tipo de problema.

1. Entendendo o Problema

Antes de treinar os modelos, foi necessário entender como o desbalanceamento dos dados poderia afetar os resultados.
Utilizei três métricas principais para avaliar a capacidade de identificação de fraudes:

- Recall: indica quantas das fraudes existentes foram identificadas pelo modelo. É importante para evitar que transações fraudulentas passem despercebidas.
- Precision: mostra quantas das transações sinalizadas como suspeitas realmente eram fraudes. Ajuda a evitar alertas desnecessários.
- F1-Score: combina Precision e Recall em uma única métrica, permitindo avaliar o equilíbrio entre as duas.

2. Preparação dos Dados

Antes de iniciar os treinamentos, realizei algumas etapas de preparação para melhorar a qualidade dos dados e facilitar o aprendizado dos modelos.

As principais etapas foram:

- Transformação Logarítmica: utilizei `np.log1p` na variável `Amount` para reduzir sua assimetria e tornar sua distribuição mais adequada para a análise.
- Padronização: apliquei `StandardScaler` por meio de um `Pipeline`, garantindo que as variáveis utilizadas pelo modelo estivessem em escalas comparáveis.
- Divisão dos Dados: separei os dados em 80% para treinamento e 20% para teste, utilizando `stratify=y` para preservar a proporção de fraudes e transações legítimas nos dois conjuntos.

3. Treinamento e Comparação dos Modelos

Com os dados preparados, comecei a testar diferentes algoritmos para entender qual deles apresentaria os melhores resultados na identificação de fraudes.

Foram utilizados três modelos principais:

- Regressão Logística;
- Random Forest com balanceamento de classes;
- XGBoost com pesos ajustados.

Os resultados obtidos para a classe de fraude foram:

| Modelo | Precisão | Recall | F1-Score |
| :--- | :---: | :---: | :---: |
| Regressão Logística | 0.83 | 0.65 | 0.73 |
| Random Forest (Balanced) | 0.96 | 0.74 | 0.84 |
| XGBoost (Weighted) | 0.87 | 0.83 | 0.85 |
| Regressão Logística Otimizada | 0.06 | 0.92 | 0.11 |

Entre os resultados iniciais, o XGBoost apresentou o melhor equilíbrio entre Precision e Recall.

Já a Regressão Logística otimizada conseguiu identificar uma quantidade maior de fraudes, mas apresentou uma queda significativa na precisão, gerando mais falsos positivos.

4. Ajuste do Limiar e Otimização dos Modelos

Uma das etapas mais interessantes do projeto foi perceber que o resultado de um modelo não depende apenas do algoritmo utilizado, mas também do limiar escolhido para classificar uma transação como fraude.

Inicialmente, a Regressão Logística utilizava o limiar padrão de `0.5`. Ao reduzi-lo para `0.3`, consegui aumentar o Recall de 0.65 para 0.69, embora a Precision tenha caído de 0.83 para 0.76.

Também utilizei o `GridSearchCV` para testar diferentes combinações de hiperparâmetros e encontrar uma configuração que priorizasse a identificação de fraudes.

Com essa otimização, a Regressão Logística alcançou um Recall de 0.92, o maior resultado obtido nessa métrica durante o projeto.

Esse resultado mostra uma escolha importante: o modelo passou a identificar mais fraudes, mas também classificou mais transações legítimas incorretamente. Essa configuração pode ser interessante em cenários nos quais as transações suspeitas passam por uma análise posterior.

5. Entendendo as Decisões do Modelo com SHAP

Além de avaliar os resultados, também busquei entender quais variáveis mais influenciaram as previsões.

Para isso, utilizei a biblioteca SHAP, que ajuda a interpretar as decisões de modelos de Machine Learning.

Por meio do Summary Plot, foi possível observar a importância das variáveis utilizadas nas previsões. Entre as que apresentaram maior influência estão V14, V10 e V12, variáveis resultantes da transformação PCA aplicada ao conjunto de dados original.

Essa etapa foi importante para ir além dos números e entender melhor quais informações estavam contribuindo para a identificação de possíveis fraudes.

Conclusão

O desenvolvimento do FraudGuard foi uma oportunidade de colocar em prática conceitos importantes de Ciência de Dados e Machine Learning.

Durante o projeto, pude trabalhar com preparação de dados, treinamento de modelos, comparação de métricas, otimização de hiperparâmetros e interpretação de resultados.

Um dos principais aprendizados foi entender que, em problemas com classes extremamente desbalanceadas, alcançar uma alta acurácia não significa necessariamente construir um bom modelo.

Também ficou evidente que não existe uma configuração perfeita para todos os cenários: aumentar a identificação de fraudes pode significar gerar mais falsos positivos. Por isso, a escolha do modelo e do limiar precisa considerar o objetivo da aplicação.

Como Executar o Projeto

1. Clone este repositório:

 [ git clone https://github.com/Inxkss/FraudGuard.git](https://github.com/Inxkss/FraudGuard)

Tecnologias utilizadas: Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, XGBoost e SHAP.
