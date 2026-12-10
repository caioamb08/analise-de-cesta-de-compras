Market Basket Analysis: Regras de Associação
Visão geral
Este projeto aplica técnicas de análise de cesta de compras (Market Basket Analysis) para identificar produtos que aparecem juntos em transações. O objetivo é descobrir padrões de consumo que possam apoiar decisões comerciais, como estratégias de cross-selling, organização de produtos e criação de ofertas combinadas.

Foram explorados dois algoritmos:
- ECLAT: identificação de combinações frequentes de produtos com base no suporte.
- Apriori: identificação de conjuntos frequentes e geração de regras de associação avaliadas por suporte, confiança e lift.
Base de dados
A base foi carregada por meio do conjunto Example2 disponibilizado pela biblioteca pyECLAT.
- Transações: 3.001
- Colunas originais: 7 posições possíveis de produtos por transação
- Itens distintos identificados: 119, conforme eclat.uniq_
- Representação para análise: matriz binária, em que 1 indica presença do item na transação e 0 indica ausência.
Tecnologias e bibliotecas
- Python
- Pandas
- NumPy
- Matplotlib
- pyECLAT
- mlxtend
Etapas do projeto
1. Importação e exploração inicial da base.
2. Conversão das transações para uma matriz binária com ECLAT.
3. Aplicação do ECLAT com suporte mínimo de 2%, buscando combinações de exatamente dois itens.
4. Organização dos resultados por suporte e visualização das dez combinações mais frequentes.
5. Aplicação do Apriori com suporte mínimo de 2%.
6. Geração de regras de associação com lift mínimo de 1,0.
7. Ordenação e visualização das dez regras com maior lift.
8. Interpretação dos resultados e possíveis aplicações no contexto comercial.
Resultados
ECLAT — combinações mais frequentes
O ECLAT identificou 33 pares frequentes com suporte mínimo de 2%.
Combinação	Suporte
Spaghetti + Mineral Water	6,06%
Milk + Mineral Water	4,83%
Eggs + Mineral Water	4,80%
Chocolate + Mineral Water	4,77%
Milk + Spaghetti	3,87%
Spaghetti + Chocolate	3,73%
Mineral Water + Ground Beef	3,70%
Frozen Vegetables + Mineral Water	3,70%
Spaghetti + Ground Beef	3,60%
Eggs + French Fries	3,43%


A combinação spaghetti + mineral water apresentou o maior suporte, indicando que os dois produtos apareceram juntos em aproximadamente 6,06% das transações analisadas.
Apriori — regras com maior lift
Regra	Suporte	Confiança	Lift
Ground Beef → Spaghetti	3,60%	38,43%	2,10
Spaghetti → Ground Beef	3,60%	19,67%	2,10
Soup → Mineral Water	2,57%	47,24%	1,99
Mineral Water → Soup	2,57%	10,83%	1,99
Tomatoes → Spaghetti	2,37%	34,47%	1,88
Spaghetti → Tomatoes	2,37%	12,93%	1,88
Spaghetti → Frozen Vegetables	3,10%	16,94%	1,84
Frozen Vegetables → Spaghetti	3,10%	33,70%	1,84
Milk → Ground Beef	2,17%	17,06%	1,82
Ground Beef → Milk	2,17%	23,13%	1,82


A regra ground beef → spaghetti apresentou lift de aproximadamente 2,10. Isso indica que a ocorrência conjunta desses produtos foi cerca de 2,10 vezes a esperada caso fossem independentes, dentro da base analisada.
Interpretação
Os algoritmos oferecem perspectivas complementares:
- ECLAT destaca quais pares aparecem juntos com maior frequência.
- Apriori, junto às métricas das regras, permite avaliar a direção da regra e a intensidade da associação.
Os resultados podem orientar hipóteses de ações comerciais, como testar ofertas combinadas ou avaliar o posicionamento de produtos. Essas ações precisariam ser validadas com dados adicionais e experimentos; associação não demonstra causalidade.
Como executar
1. Clone este repositório.
2. Instale as dependências:
pip install pandas numpy matplotlib pyECLAT mlxtend
3. Abra associação-projeto.ipynb no Jupyter Notebook ou VS Code.
4. Execute as células em ordem.
Dashboard
O arquivo [dashboard_associacao.html](dashboard_associacao.html) apresenta os principais indicadores, as combinações frequentes do ECLAT e as regras do Apriori em uma visualização resumida.
Limitações
- A análise considera os registros disponíveis na base Example2.
- O ECLAT foi configurado para combinações de dois itens (min_combination=2 e max_combination=2).
- Os resultados dependem dos limites de suporte e lift escolhidos.
- Regras de associação indicam coocorrência estatística, não causa e efeito.
- A base utilizada no notebook não foi dividida em treino e teste, pois o objetivo é mineração exploratória de padrões, e não previsão supervisionada.
Conclusão
O projeto demonstra a aplicação de algoritmos de mineração de padrões para descobrir relações entre produtos em transações. A comparação entre ECLAT e Apriori evidencia como frequência e força de associação podem responder a perguntas diferentes e apoiar análises exploratórias voltadas a decisões de negócio.
