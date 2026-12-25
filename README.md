# 🚚 RotaExpress | Monitoramento de Entregas e Fretes (Power BI)

Dashboard interativo desenvolvido no **Power BI** para analisar a performance de entregas, custos de frete e ocorrências logísticas da **RotaExpress** (cenário simulado de uma distribuidora de eletrônicos em São Paulo).

---

## 🎯 Problema de Negócio

Nos últimos 6 meses, a diretoria da RotaExpress levantou duas preocupações principais:
1. **Aumento no custo de frete**, sem visibilidade clara de qual região ou parceiro estava pressionando o orçamento.
2. **Reclamações por atrasos**, sem um acompanhamento estruturado do índice de entregas no prazo (*On-Time Delivery*) e das principais causas de falha.

Este projeto transforma duas bases brutas em Excel em um painel executivo focado em **responder perguntas de negócio** de forma direta e interativa.

---

## 📂 Estrutura do Repositório

* `dados_rotaexpress.xlsx` — Base de dados fictícia com as abas `fEntregas` (300 pedidos) e `dTransportadoras` (4 transportadoras).
* `dashboard_rotaexpress.pbix` — Arquivo completo do projeto no Power BI Desktop.
* `print-dashboard.png` — Captura de tela da visão geral do painel.

---

## 🛠️ Etapas do Projeto

### 1. ETL e Limpeza (Power Query)
* Importação das tabelas `fEntregas` e `dTransportadoras` a partir do Excel.
* Promoção da primeira linha como cabeçalho e ajuste de tipagem (`Data`, `Número Decimal`, `Moeda` e `Texto`).
* Criação da coluna condicional **`Status_Prazo`** para classificar cada pedido automaticamente:
  * `Pendente/Extravio` → quando `Data_Entrega_Real` é nula (`null`).
  * `No Prazo` → quando `Data_Entrega_Real` ≤ `Data_Prometida`.
  * `Atrasada` → demais casos.

### 2. Modelagem de Dados
Relacionamento **um para muitos (`1:*`)** com direção de filtro cruzado **Único** entre:
* `dTransportadoras[ID_Transportadora]` → `fEntregas[ID_Transportadora]`

### 3. Principais Medidas (DAX)
```dax
Total Pedidos = COUNTROWS(fEntregas)

Frete Total = SUM(fEntregas[Custo_Frete])

% Frete s/ Receita = DIVIDE(SUM(fEntregas[Custo_Frete]), SUM(fEntregas[Valor_Pedido]), 0)

OTD % = 
DIVIDE(
    CALCULATE(COUNTROWS(fEntregas), fEntregas[Status_Prazo] = "No Prazo"),
    CALCULATE(COUNTROWS(fEntregas), fEntregas[Status_Prazo] <> "Pendente/Extravio"),
    0
)
