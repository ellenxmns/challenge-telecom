# 📊 Análise de Evasão de Clientes - Telecom X
### Challenge – Curso de Data Science | Alura

## 📌 Contexto do Projeto

Este projeto foi desenvolvido como parte do Challenge do curso de Data Science da Alura, através do programa Oracle Next Education.

O objetivo principal do projeto era compreender a evasão de clientes de uma empresa de Telecom que fornece serviços de tecnologia, como serviços de internet, telefone, streaming e relacionados. 
Para isso foi necessário identificar padrões associados ao cancelamento e propor ações estratégicas baseadas em dados para redução da evasão.

A análise foi conduzida utilizando Python no Google Colab, aplicando técnicas de tratamento de dados, análise exploratória e visualização estratégica.

---

## 🎯 Objetivo

Investigar os fatores que influenciam a evasão de clientes e transformar dados em insights acionáveis para apoiar decisões estratégicas de retenção.

---

## 📂 Base de Dados

A base de dados contém informações sobre os clientes, incluindo:

- Indicador de cancelamento (evasão)
- Tempo de contrato
- Dados de identificação e perfil do cliente (ID do cliente, possui parceiro e/ou dependentes e se é idoso)
- Serviços contratados
- Valor mensal pago

As variáveis categóricas binárias foram tratadas como variáveis numéricas (0 e 1) para facilitar a análise.

---

## 🛠️ Etapas do Projeto

### 1️⃣ Tratamento de Dados
- Verificação e ajuste de tipos de dados
- Conversão de variáveis binárias
- Criação de variáveis auxiliares (ex: faixa de tempo de contrato)
- Tratamento de dados vazios e nulos
- Validação de consistência e integridade da base

### 2️⃣ Análise Exploratória de Dados (EDA)
- Cálculo da taxa geral de evasão
- Taxa de evasão por perfis de cliente
- Análise da evasão por presença de suporte técnico
- Avaliação da evasão por periodos (0 até 72 meses)
- Cálculo do impacto financeiro associado à evasão

### 3️⃣ Visualizações Estratégicas
Foram desenvolvidos gráficos para comunicar os principais insights:

- Proporção geral de clientes ativos vs. cancelados
- Comparação da taxa de evasão com e sem suporte técnico
- Evasão por tempo de contrato
- Impacto financeiro anual estimado da evasão

---

## 📈 Principais Insights

- Clientes sem suporte técnico apresentam maior taxa de evasão
- O risco de evasão é mais elevado nos primeiros 12 meses de contrato
- A evasão representa um impacto financeiro relevante na receita anual da empresa, cerca de 1 milhão.
- Estratégias de retenção podem gerar ganhos financeiros superiores aos custos de aquisição de novos clientes

---

## 💡 Recomendações

Com base na análise realizada, recomenda-se:

- Oferecer suporte técnico nos primeiros 12 meses como estratégia preventiva
- Criar campanhas direcionadas para clientes sem suporte
- Implementar monitoramento de clientes com maior risco de evasão
- Desenvolver ações estratégicas focadas em retenção e experiência do cliente

---

## 🧰 Tecnologias Utilizadas

- Python
- Pandas
- Numpy
- Matplotlib
- Google Colab

---

## 🚀 Conclusão

Este projeto permitiu aplicar conceitos fundamentais de Data Science, incluindo tratamento de dados, análise exploratória e geração de insights estratégicos.

A análise demonstrou como dados podem apoiar decisões de negócio e contribuir para a redução da evasão de clientes por meio de estratégias baseadas em evidências.

---
