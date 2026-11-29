# AV3 – Análises de Negócios com Uso de Big Data

## Análise da evolução dos preços dos jogos na Steam

Integrantes: Vinícius Ramos Rios dos Reis, Lucas Melo de Jesus, Robert Filipe Miranda Costa e Davi Santana dos Santos.

O objetivo é analisar os menores preços mensais e os descontos dos jogos, identificando períodos de redução que possam ajudar nas decisões de compra e no planejamento de promoções.

## Dados

- Dataset: Steam price history (Nov 2023 - Oct 2025), de andrii222.
- Fonte: https://www.kaggle.com/datasets/andrii222/steam-price-history-nov-2023-oct-2025
- Data de acesso ao Kaggle: **[preencher com a data em que o grupo acessou a base]**.
- Arquivo/versão utilizada: `steam_price_history.csv` do ZIP fornecido pelo grupo (não foi informada uma versão numérica do Kaggle).
- Base original: 13.119 registros, 14 variáveis, 660 nomes de jogos e 25 meses.
- ZIP original: 275.386 bytes. CSV descompactado: 1.720.080 bytes (1,72 MB decimal).
- Processamento: 13.119 registros explorados e preparados; 12.796 no período selecionado; 12.672 utilizados nas análises de preços e descontos (24 meses).

A base contém avaliações e datas ausentes, números de avaliações em texto, IDs repetidos por edição e preços inconsistentes. O notebook mantém o arquivo original, trata os tipos, verifica duplicatas e usa um recorte válido para os cálculos. Não foi necessário aplicar Min-Max ou Z-score, pois os preços devem continuar interpretáveis em dólares e os descontos em porcentagem. A conversão para reais usa cotação fixa apenas para referência.

O volume é inferior a 50 mil registros. Confirmar a aprovação prévia do professor e a autorização de reaproveitamento do projeto de Sistemas Especialistas antes da entrega.

## Estrutura

- `AV3-BigData.ipynb`: importação, exploração, preparação, análise, gráficos e conclusão.
- `requirements.txt`: dependências do ambiente testado.
- `graficos/`: quatro figuras geradas pelo notebook.
- `resultados/`: tabelas CSV de volume, dados ausentes, estatísticas, descontos, comparações e séries de preços.

## Execução

1. Baixe o ZIP original no link do Kaggle. Use a versão com as dimensões acima; não duplique registros.
2. Abra o notebook no Google Colab e envie o ZIP quando solicitado. Se estiver executando localmente, coloque o arquivo `archive.zip`, `archive(2).zip` ou `steam_price_history.csv` na pasta do notebook.
3. No Colab, execute as células em ordem, do início ao fim (Ambiente de execução > Executar tudo). Localmente, instale as dependências com `pip install -r requirements.txt` e abra o notebook com Jupyter.
4. As pastas `graficos` e `resultados` serão criadas automaticamente. No Colab, podem ser obtidas pela aba de arquivos.

Ambiente testado localmente: Python 3.13.5, pandas 2.2.3, NumPy 2.3.5, Matplotlib 3.10.8. O notebook informa as versões do ambiente em execução; no Colab, elas podem ser diferentes.

## Resultados

- `descontos_mensais.csv` → gráfico 1: desconto médio mensal.
- `comparacao_outubro.csv` e `contagem_comparacao.csv` → gráfico 2: comparação dos mesmos jogos em outubro de 2024 e 2025.
- `maiores_descontos.csv` → gráfico 3: dez maiores descontos.
- `precos_cinco_jogos.csv` → gráfico 4: cinco exemplos de evolução dos preços em reais.
- `estatisticas_gerais.csv` e `evolucao_mensal.csv` → estatísticas descritivas e evolução dos menores preços.

A comparação de 532 jogos mostrou 352 reduções, 39 aumentos e 141 preços iguais. Dezembro de 2024 teve o maior desconto médio (55,72%). Os resultados descrevem o conjunto analisado, sem representar todos os jogos da Steam ou demonstrar efeitos sobre a receita.
