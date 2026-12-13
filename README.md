# 📊 Dashboard Executivo de Vendas, Lucratividade & Data Storytelling | Power BI

Projeto desenvolvido como desafio prático de Business Intelligence, Data Visualization e **Data Storytelling** na **DIO**, focado na aplicação de conceitos de **UI/UX Design**, **Proporção Áurea (Grid)**, **Hierarquia Visual**, **Indicadores (Bookmarks)**, **Parâmetros de Campos (Field Parameters)** e **Navegabilidade** sobre a base *Financial Sample*.

---

## 🎯 Objetivo de Negócio

Fornecer à diretoria executiva uma visão clara, dinâmica e interativa do desempenho comercial e financeiro multinacional (Estados Unidos, Canadá, França, Alemanha e México), permitindo responder a perguntas estratégicas:

* Qual é a evolução mensal do faturamento, lucro líquido, descontos e volume de unidades?
* Quais produtos e segmentos lideram a receita e a geração de margem?
* Como as faixas de desconto (*Discount Band*) impactam a rentabilidade de cada segmento de cliente?

---

## 🎨 Decisões de Design e UX

* **Arquitetura em 4 Camadas (Páginas):**
  1. **`Sales` (Visão Comercial):** Foco em faturamento líquido ($118,73 Mi), volume de unidades vendidas (1,13 Mi), descontos aplicados ($9,21 Mi) e ticket médio ($105,46).
  2. **`Profit` (Análise de Rentabilidade):** Consistência visual com transição cromática para o verde esmeralda, destacando lucro total ($16,89 Mi), margem de lucro (14,2%), vendas brutas e custo de produção (COGS).
  3. **`Report` (Relatório Analítico):** Tabela detalhada com filtros granulares e formatação condicional automática para auditoria de margens positivas e negativas.
  4. **`Storytelling` (Visão Executiva & Parâmetros Dinâmicos):** Página dedicada à tomada de decisão que combina **Parâmetros de Campos** (alternando métricas e categorias simultaneamente) com uma narrativa executiva guiada sobre os resultados.
* **Parâmetros de Campos (*Field Parameters*):** Na guia *Storytelling*, o usuário pode alternar dinamicamente os indicadores analisados (**Total Vendas**, **Total Lucro**, **Total Descontos** e **Unidades Vendidas**) e cruzar com diferentes dimensões (**Produto** e **Segmento**), mantendo a mesma identidade visual do relatório.
* **Alternância Dinâmica com Bookmarks (Indicadores):** Na guia *Sales*, o usuário pode alternar dinamicamente o gráfico de barras horizontais entre **Vendas por Produto** e **Vendas por Segmento** sem ocupar espaço adicional na tela.
* **Identidade Cromática e Contraste:** Paleta executiva construída sobre fundo neutro claro (`#F1F5F9`) para reduzir a fadiga visual, utilizando Azul Marinho (`#1E3A8A`) para indicadores comerciais e Verde Esmeralda (`#059669`) para lucratividade.
* **Navegabilidade e Feedback Visual:** Menu lateral fixo com estados visuais distintos para página ativa (selecionada) e efeito *hover* (ao focalizar), além de segmentações de dados sincronizadas entre as guias.
* **Minimalismo de Dados:** Redução de poluição visual através da remoção de rótulos redundantes em séries temporais, priorizando *tooltips* interativos e barras com leitura direta.

---

## 💡 Principais Insights Extraídos (Data Storytelling)

* **Liderança de Portfólio:** O produto **Paseo** representa o maior volume financeiro da operação, liderando tanto em vendas líquidas ($33,0 Mi) quanto em lucro ($4,8 Mi).
* **Força do Setor Público (*Government*):** É o segmento mais representativo e lucrativo da empresa ($52,5 Mi em vendas líquidas), sustentando a maior fatia da margem positiva.
* **Sazonalidade Comercial:** O último trimestre apresenta forte aceleração, com pico expressivo de faturamento e lucro no mês de **Outubro**, seguido por **Dezembro**.
* **Alerta de Rentabilidade no Segmento *Enterprise*:** Ao alternar o parâmetro de métricas para *Total Lucro* e *Total Descontos*, evidencia-se que o segmento *Enterprise* apresenta margens negativas em transações com descontos médios e altos, exigindo revisão da política comercial.

---

## 🛠️ Tecnologias e Técnicas Utilizadas

* **Power BI Desktop** (`dashboard_financeiro.pbix`)
* **DAX (Data Analysis Expressions):** Criação de tabela dedicada de medidas (`_Medidas`) utilizando `SUM` e `DIVIDE` para cálculo seguro de margem e ticket médio.
* **Parâmetros de Campos (*Field Parameters*):** Modelagem dinâmica via função `NAMEOF` para alternância interativa entre métricas e dimensões na visão de *Storytelling*.
* **Modelagem e Ordenação:** Classificação cronológica de dimensões temporais (`Month Name` ordenado por `Month Number`).
* **UI/UX Design:** Grid alinhado, botões de navegação com estados personalizados, indicadores (*Bookmarks*) para alternância de visuais, sincronização de filtros e formatação condicional baseada em regras.

---

## 📸 Preview do Dashboard

### 1. Visão Executiva — Data Storytelling & Parâmetros Dinâmicos (`Storytelling`)
![Dashboard Storytelling](05-storytelling.png)

### 2. Visão Geral de Vendas — Por Produto (`Sales`)
![Dashboard Sales Produto](01-sales-produto.png)

### 3. Visão Geral de Vendas — Por Segmento (`Sales`)
![Dashboard Sales Segmento](02-sales-segmento.png)

### 4. Análise de Lucratividade (`Profit`)
![Dashboard Profit](03-profit-analysis.png)

### 5. Relatório Analítico (`Report`)
![Dashboard Report](04-analytical-report.png)

---

## 👤 Autor

Desenvolvido por **Fábio Martins**

* 🔗 **LinkedIn:** https://linkedin.com
* 💻 **GitHub:** https://github.com
