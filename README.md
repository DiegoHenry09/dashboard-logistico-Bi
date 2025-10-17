# dashboard-logistico-Bi
# 🚛 Dashboard Logística - Power BI

### 📘 Sobre o Projeto
Dashboard desenvolvido em **Power BI** com foco em **análise logística e performance operacional**, inspirado em experiências reais de gestão de frota e entregas.

O projeto apresenta indicadores de **receita bruta, pedidos, entregas atrasadas e devoluções**, permitindo análises detalhadas por **ano e tipo de baú (refrigerado, resfriado e seco)**.

### 🎯 Objetivo
Transformar dados de fretes e veículos em **insights estratégicos** que auxiliam na **tomada de decisão logística**, com base em métricas de desempenho e análises geográficas.

### 📊 Indicadores Principais
- Receita Bruta Total
- Total de Pedidos
- Entregas Atrasadas
- Devoluções por Motivo
- Pedidos por Status (No Prazo / Atrasado)
- Pedidos por Tipo de Baú
- Mapa de Devoluções por Cidade/UF

### 🔍 Filtros Disponíveis
- **Ano**
- **Tipo de Baú** (Refrigerado, Resfriado, Seco)

### 🧩 Estrutura de Dados
O modelo é composto por duas tabelas:
- **Fretes:** informações operacionais (datas, valores, devoluções, status)
- **CadastroVeículo:** dados cadastrais da frota (tipo, marca, baú, ano)

Relacionamento:  
`Fretes[idVeículo] → CadastroVeículo[Código Veículo]`

### 🗺️ Visualizações
- Gráfico de Receita Bruta por Ano e Trimestre  
- Gráfico de Pedidos por Status  
- Gráfico de Devoluções por Motivo  
- Gráfico de Pedidos por Tipo de Baú  
- Mapa Interativo de Devoluções por Cidade/UF  

### 💡 História
Este projeto foi criado como um **exercício analítico pessoal**, inspirado na minha vivência na **Localiza**, onde compreendi o impacto da análise de dados para otimizar a gestão logística e de frotas.

O dashboard busca traduzir essa experiência em uma **visão visual e estratégica**, utilizando dados simulados para representar desafios reais de uma operação logística.

### 🛠️ Tecnologias
- Power BI Desktop  
- Power Query  
- DAX  
- Modelagem Relacional  
- Visualizações Avançadas  

### 📸 Preview
![Dashboard Logística](./16007974-5284-4600-a26e-075a440b6988.png)

---

📍 **Autor:** [Diego Henrique](https://www.linkedin.com/in/diego-henrique-8048aa174)  
📅 **Ano:** 2025  
💼 **Tema:** Logística, Power BI, Análise de Dados
