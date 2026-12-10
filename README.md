# Market Basket Analysis: Regras de Associação

Este projeto aplica técnicas de análise de cesta de compras para identificar produtos comprados juntos em transações comerciais, buscando padrões que apoiem ações como cross-selling e ofertas combinadas.

## Dados e Ferramentas

A análise foi feita em Python (usando Pandas, NumPy, Matplotlib, pyECLAT e mlxtend) a partir da base `Example2` da biblioteca `pyECLAT`. O conjunto reúne 3.001 transações e 119 produtos distintos, que foram convertidos em uma matriz binária para a modelagem.

## Metodologia e Resultados

Foram utilizados dois algoritmos complementares com suporte mínimo de 2%:

* **ECLAT:** Focado na frequência de pares de produtos. Identificou 33 combinações frequentes, com destaque para **Spaghetti + Mineral Water** (presente em 6,06% das transações), seguida por **Milk + Mineral Water** (4,83%) e **Eggs + Mineral Water** (4,80%).
* **Apriori:** Focado na força e direção das regras (com lift mínimo de 1,0). O maior destaque foi **Ground Beef → Spaghetti** (lift de 2,10 e confiança de 38,43%), indicando que a compra conjunta ocorre mais que o dobro do esperado ao acaso. Outras relações fortes incluíram **Soup → Mineral Water** (lift de 1,99) e **Tomatoes → Spaghetti** (lift de 1,88).

Enquanto o ECLAT mostra os itens mais populares juntos, o Apriori revela a intensidade da associação. Na prática, esses padrões servem como base para testar promoções e reorganizar produtos, lembrando que associação estatística não comprova relação de causa e efeito.

## Como executar e visualizar

1. Clone o repositório e instale as bibliotecas: `pip install pandas numpy matplotlib pyECLAT mlxtend`
2. Abra o arquivo `associacao-projeto.ipynb` e execute as células em ordem.
3. Para ver o resumo visual dos indicadores, abra o arquivo [`dashboard_associacao.html`](dashboard_associacao.html) no navegador.

