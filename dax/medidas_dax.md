# Medidas DAX — Dashboard de Análise Logística

Este arquivo documenta as principais medidas DAX criadas no projeto de análise logística em Power BI.

As medidas foram desenvolvidas para acompanhar indicadores operacionais relacionados a volume de entregas, cumprimento de prazo, atrasos, entregas antecipadas, tempo médio de entrega, clientes, canais e equipes.

---

## Medidas de Volume

### Total Entregas

Conta o total de registros da tabela fato, representando o total de entregas analisadas.

```DAX
Total Entregas = 
COUNTROWS(Fato_Entregas)
```

---

### Entregas no Prazo

Conta apenas as entregas classificadas com status **No Prazo**.

```DAX
Entregas no Prazo = 
CALCULATE(
    [Total Entregas],
    Fato_Entregas[Status_Entrega] = "No Prazo"
)
```

---

### Entregas Atrasadas

Conta apenas as entregas classificadas com status **Atrasado**.

```DAX
Entregas Atrasadas = 
CALCULATE(
    [Total Entregas],
    Fato_Entregas[Status_Entrega] = "Atrasado"
)
```

---

### Entregas Antecipadas

Conta apenas as entregas classificadas com status **Antecipado**.

```DAX
Entregas Antecipadas = 
CALCULATE(
    [Total Entregas],
    Fato_Entregas[Status_Entrega] = "Antecipado"
)
```

---

## Medidas Percentuais

### % Entregas no Prazo

Calcula a participação das entregas no prazo em relação ao total de entregas.

```DAX
% Entregas no Prazo = 
DIVIDE(
    [Entregas no Prazo],
    [Total Entregas]
)
```

---

### % Entregas Atrasadas

Calcula a participação das entregas atrasadas em relação ao total de entregas.

```DAX
% Entregas Atrasadas = 
DIVIDE(
    [Entregas Atrasadas],
    [Total Entregas]
)
```

---

### % Entregas Antecipadas

Calcula a participação das entregas antecipadas em relação ao total de entregas.

```DAX
% Entregas Antecipadas = 
DIVIDE(
    [Entregas Antecipadas],
    [Total Entregas]
)
```

---

## Medidas de Tempo

### Tempo Médio Entrega Dias

Calcula o tempo médio, em dias, entre a data do pedido e a data de entrega realizada.

```DAX
Tempo Médio Entrega Dias = 
AVERAGE(Fato_Entregas[Dias_Entrega])
```

---

### Atraso Médio

Calcula a média da diferença entre a data de entrega realizada e a data de entrega prevista.

Valores negativos indicam entregas realizadas antes do prazo.  
Valor zero indica entregas realizadas exatamente no prazo.  
Valores positivos indicam entregas realizadas com atraso.

```DAX
Atraso Médio = 
AVERAGE(Fato_Entregas[Dias_Atraso])
```

---

## Medidas de Contagem Distinta

### Clientes Únicos

Conta a quantidade de clientes distintos presentes na base.

```DAX
Clientes Únicos = 
DISTINCTCOUNT(Fato_Entregas[ID_Cliente])
```

---

### Canais de Entrega

Conta a quantidade de canais de entrega distintos utilizados na operação.

```DAX
Canais de Entrega = 
DISTINCTCOUNT(Fato_Entregas[Canal_Entrega])
```

---

### Equipes de Entrega

Conta a quantidade de equipes ou regiões de entrega distintas na base.

```DAX
Equipes de Entrega = 
DISTINCTCOUNT(Fato_Entregas[Equipe_Entrega])
```

---

## Observações

As medidas principais utilizadas na página executiva do dashboard foram:

- `Total Entregas`
- `Entregas no Prazo`
- `% Entregas Antecipadas`
- `% Entregas no Prazo`
- `% Entregas Atrasadas`
- `Tempo Médio Entrega Dias`

As demais medidas foram mantidas no modelo para análises complementares e possíveis evoluções futuras do dashboard.

---

## Interpretação dos Indicadores

O conjunto de medidas permite analisar a operação logística sob diferentes perspectivas:

- Volume total de entregas realizadas
- Cumprimento de prazo
- Percentual de entregas antecipadas
- Percentual de entregas atrasadas
- Tempo médio entre pedido e entrega
- Distribuição por clientes, canais e equipes

Essas medidas ajudam a transformar uma base operacional em indicadores úteis para acompanhamento de desempenho e apoio à tomada de decisão.