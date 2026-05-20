# Dashboard de Análise Logística no Power BI

Projeto desenvolvido no Power BI com foco em análise de desempenho logístico, acompanhamento de entregas, eficiência operacional e indicadores de prazo.

O objetivo do dashboard é simular um cenário real de negócio, permitindo acompanhar o volume de entregas, entregas no prazo, entregas antecipadas, atrasos, canais de entrega, equipes responsáveis e evolução mensal da operação.

## Visão Geral do Dashboard

![Dashboard Logística](images/dashboard_logistica.png)

## Objetivo do Projeto

Criar um dashboard executivo de logística para responder perguntas como:

- Quantas entregas foram realizadas?
- Qual o percentual de entregas antecipadas, no prazo e atrasadas?
- Qual o tempo médio de entrega?
- Como as entregas evoluem ao longo dos meses?
- Quais equipes concentram maior volume de entregas?
- Quais canais de entrega possuem maior participação?
- Qual é a distribuição das entregas por status?

## Ferramentas Utilizadas

- Power BI Desktop
- Power Query
- DAX
- Excel
- Modelagem de dados
- Visualização de dados

## Base de Dados

A base utilizada está no arquivo:

```text
data/dataset.xlsx
```

Principais campos utilizados:

- `ID_Pedido`
- `ID_Vendedor`
- `ID_Cliente`
- `Equipe_Entrega`
- `Cliente`
- `Canal_Entrega`
- `ID_Cidade`
- `Data_Pedido`
- `Data_Entrega_Prevista`
- `Data_Entrega_Realizada`
- `Status_Entrega`

## Tratamento de Dados no Power Query

Foram aplicadas etapas de preparação e tratamento dos dados, incluindo:

- Correção do caminho da fonte de dados
- Renomeação da tabela principal para `Fato_Entregas`
- Ajuste dos tipos de dados
- Conversão de IDs para número inteiro
- Conversão de datas para tipo data
- Conversão de campos categóricos para texto
- Verificação de valores nulos
- Criação da coluna `Dias_Entrega`
- Criação da coluna `Dias_Atraso`

Colunas criadas no Power Query:

```powerquery
Dias_Entrega = Duration.Days([Data_Entrega_Realizada] - [Data_Pedido])
```

```powerquery
Dias_Atraso = Duration.Days([Data_Entrega_Realizada] - [Data_Entrega_Prevista])
```

## Medidas DAX Criadas

```DAX
Total Entregas = 
COUNTROWS(Fato_Entregas)
```

```DAX
Entregas no Prazo = 
CALCULATE(
    [Total Entregas],
    Fato_Entregas[Status_Entrega] = "No Prazo"
)
```

```DAX
Entregas Atrasadas = 
CALCULATE(
    [Total Entregas],
    Fato_Entregas[Status_Entrega] = "Atrasado"
)
```

```DAX
Entregas Antecipadas = 
CALCULATE(
    [Total Entregas],
    Fato_Entregas[Status_Entrega] = "Antecipado"
)
```

```DAX
% Entregas no Prazo = 
DIVIDE(
    [Entregas no Prazo],
    [Total Entregas]
)
```

```DAX
% Entregas Atrasadas = 
DIVIDE(
    [Entregas Atrasadas],
    [Total Entregas]
)
```

```DAX
% Entregas Antecipadas = 
DIVIDE(
    [Entregas Antecipadas],
    [Total Entregas]
)
```

```DAX
Tempo Médio Entrega Dias = 
AVERAGE(Fato_Entregas[Dias_Entrega])
```

```DAX
Atraso Médio = 
AVERAGE(Fato_Entregas[Dias_Atraso])
```

```DAX
Clientes Únicos = 
DISTINCTCOUNT(Fato_Entregas[ID_Cliente])
```

```DAX
Canais de Entrega = 
DISTINCTCOUNT(Fato_Entregas[Canal_Entrega])
```

```DAX
Equipes de Entrega = 
DISTINCTCOUNT(Fato_Entregas[Equipe_Entrega])
```

## Principais Indicadores

O dashboard apresenta os seguintes KPIs:

- Total de Entregas
- Total de Entregas no Prazo
- Percentual de Entregas Antecipadas
- Percentual de Entregas no Prazo
- Percentual de Entregas Atrasadas
- Tempo Médio de Entrega em dias

## Principais Insights

Com base no dashboard, é possível observar:

- A maior parte das entregas foi realizada de forma antecipada.
- O percentual de entregas no prazo ficou abaixo do volume de entregas antecipadas.
- As entregas atrasadas representam uma parcela menor da operação, mas ainda são um ponto de atenção.
- O tempo médio de entrega ficou em aproximadamente 2,8 dias.
- Algumas equipes concentram maior volume de entregas.
- A evolução mensal permite identificar variações no volume operacional ao longo do período.
- A análise por canal permite identificar quais meios concentram maior volume de entregas.

## Estrutura do Projeto

```text
Dashboard_Logistica_PowerBI
│
├── data
│   └── dataset.xlsx
│
├── powerbi
│   └── Analise_Logistica.pbix
│
├── images
│   └── dashboard_logistica.png
│
├── docs
│   └── dashboard_atual.pdf
│
├── dax
│   └── medidas_dax.md
│
└── README.md
```

## Como Executar o Projeto

1. Baixe ou clone este repositório.
2. Abra o arquivo Power BI:

```text
powerbi/Analise_Logistica.pbix
```

3. Caso necessário, atualize a fonte de dados para o arquivo:

```text
data/dataset.xlsx
```

4. Clique em atualizar no Power BI Desktop.

## Como Explicar este Projeto em Entrevista

Este projeto simula uma análise logística no Power BI, com foco em acompanhamento de entregas e eficiência operacional.

Durante o desenvolvimento, realizei o tratamento dos dados no Power Query, ajustei tipos de dados, corrigi a fonte de dados, criei colunas para medir tempo de entrega e atraso, e desenvolvi medidas DAX para acompanhar indicadores como total de entregas, percentual de entregas no prazo, entregas atrasadas, entregas antecipadas e tempo médio de entrega.

O dashboard foi organizado com uma visão executiva, destacando os principais KPIs no topo e gráficos de apoio para análise por equipe, canal, status e evolução mensal.

O objetivo foi transformar uma base operacional em uma visão clara para tomada de decisão, permitindo identificar desempenho logístico, padrões de entrega e pontos de atenção na operação.

## Aprendizados do Projeto

Neste projeto pratiquei:

- Organização de projeto de Power BI para portfólio
- Tratamento de dados no Power Query
- Criação de colunas calculadas no Power Query
- Criação de medidas DAX
- Construção de KPIs operacionais
- Organização visual de dashboard
- Análise de indicadores logísticos
- Preparação de projeto para GitHub e LinkedIn

## Autor

André Lutes  
Analista de Dados / BI  
Power BI | SQL | Python | ETL | KPIs | Analytics