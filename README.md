# **Market Basket Analysis: Regras de Associação**

Este repositório apresenta uma análise exploratória de cesta de compras voltada à identificação de padrões de coocorrência em transações comerciais. O foco é gerar **inteligência de negócio acionável** para estratégias de **cross-selling**, **bundle de produtos** e **otimização de layout de vendas**.

## **Arquitetura e Dados**

Desenvolvido em **Python** (`pandas`, `numpy`, `matplotlib`, `pyECLAT`, `mlxtend`), o pipeline processa a base **`Example2`** (**3.001 transações** e **119 SKUs distintos**), convertendo os registros transacionais em uma **matriz esparsa binária** para mineração de padrões não supervisionada.

## **Abordagem Analítica e Principais Achados**

A modelagem combinou dois algoritmos com **suporte mínimo estabelecido em 2%** para capturar tanto o volume quanto a relevância estatística das associações:

* **Frequência de Pares (ECLAT):** Mapeou **33 combinações recorrentes**. O par **Spaghetti + Mineral Water** liderou em volume absoluto (**6,06% das transações**), seguido pelas combinações de **Mineral Water** com **Milk (4,83%)** e **Eggs (4,80%)**.
* **Força e Direcionalidade (Apriori):** Filtrado por **lift mínimo de 1,0**, destacou a regra **Ground Beef → Spaghetti** (**lift de 2,10** e **confiança de 38,43%**), apontando uma propensão de compra conjunta mais que duas vezes superior à independência estatística. Relações como **Soup → Mineral Water (lift 1,99)** e **Tomatoes → Spaghetti (lift 1,88)** também apresentaram forte aderência.

**Conclusão de Negócio:** Enquanto o **ECLAT** orienta ações de alto giro e visibilidade de gôndola, o **Apriori** fundamenta gatilhos direcionados de recomendação. Ressalta-se que os achados refletem **coocorrência estatística**, exigindo validação via **testes A/B** antes da implementação em produção.

## **Reprodução e Entregáveis**

* **Notebook:** Execute **`associacao-projeto.ipynb`** após instalar as dependências (`pip install pandas numpy matplotlib pyECLAT mlxtend`).
* **Visualização:** Os KPIs e métricas consolidados estão disponíveis no arquivo [**`dashboard_associacao.html`**](dashboard_associacao.html).


