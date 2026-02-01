# 📊 Dashboard de Salários na Área de Dados

Este projeto consiste em um dashboard interativo desenvolvido em Python para análise de salários na área de dados (Data Science, Data Engineering, Data Analysis, etc.). O projeto foi desenvolvido no contexto da **Imersão Dados com Python** da Alura.

## 🎯 Objetivo

O objetivo principal é explorar e visualizar dados salariais históricos, permitindo identificar tendências baseadas em:
- Nível de senioridade (Junior, Pleno, Senior, Executivo).
- Tipo de contrato (Integral, Freelancer, etc.).
- Tamanho da empresa.
- Localização geográfica.

## 🛠 Tecnologias Utilizadas

*   **Python 3**: Linguagem principal.
*   **Pandas**: Para manipulação, limpeza e análise de dados.
*   **Streamlit**: Framework para criação do dashboard web interativo.
*   **Plotly Express**: Para criação de gráficos interativos (barras, histogramas, mapas, pizza).
*   **Seaborn / Matplotlib**: Utilizados na etapa de análise exploratória (`dados_python.py`).

## 📂 Estrutura do Projeto

*   **`Dashboard.py` / `app.py`**: Código fonte da aplicação Streamlit. Contém a lógica da interface, filtros laterais e renderização dos gráficos.
*   **`dados_python.py`**: Script contendo a Análise Exploratória de Dados (EDA) e pré-processamento. Este arquivo reflete o conteúdo das aulas (limpeza de dados, renomeação de colunas, tratamento de valores nulos e primeiros gráficos).
*   **`dados-imersao-final.csv`**: Fonte de dados utilizada pelo dashboard (carregada via URL no código).

## 🚀 Como Executar

### 1. Pré-requisitos
Certifique-se de ter o Python instalado. Em seguida, instale as bibliotecas necessárias:

```bash
pip install pandas streamlit plotly seaborn matplotlib
```

### 2. Executando o Dashboard
Navegue até a pasta do projeto no seu terminal e execute o comando do Streamlit apontando para o arquivo principal:

```bash
streamlit run app.py
```

O dashboard será aberto automaticamente no seu navegador padrão `https://dados-py-alura.streamlit.app/`.

## 📈 Funcionalidades do Dashboard

1.  **Filtros Laterais**: Permite filtrar os dados por Ano, Senioridade, Tipo de Contrato e Tamanho da Empresa.
2.  **KPIs (Métricas)**: Exibe Salário Médio, Salário Máximo, Total de Registros e Cargo mais frequente.
3.  **Gráficos**:
    *   Top 10 cargos por salário médio.
    *   Distribuição de salários anuais (Histograma).
    *   Proporção de tipos de trabalho (Remoto, Híbrido, Presencial).
    *   Mapa coroplético com salário médio por país.
4.  **Tabela de Dados**: Visualização detalhada dos dados filtrados.

---
Desenvolvido durante a Imersão Dados com Python - Alura.

