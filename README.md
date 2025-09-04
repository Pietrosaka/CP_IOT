# 📊 Household Power Consumption - Análise Exploratória

Este repositório contém um **notebook em Python** voltado para a análise exploratória do dataset `household_power_consumption.txt`, utilizando bibliotecas de ciência de dados como **pandas**, **matplotlib** e **seaborn**.

O objetivo é compreender o comportamento do consumo de energia elétrica domiciliar, explorando variáveis como potência ativa, potência reativa, tensão, intensidade de corrente e sub-medidores de energia.

---

## 📂 Estrutura do Projeto

* `CP_IOT_03_09.ipynb` → Notebook principal contendo todo o fluxo de análise.
* `household_power_consumption.txt` → Dataset utilizado na análise (consumo de energia doméstica).

---

## 📦 Bibliotecas Utilizadas

* **pandas** → Manipulação e tratamento de dados.
* **matplotlib** → Visualizações gráficas.
* **seaborn** → Visualizações estatísticas e exploratórias.
* **numpy** → Operações matemáticas e numéricas.
* **plotly.express** (se aplicável) → Visualizações interativas.

---

## 📑 Fluxo da Análise

### 1. Importação de Pacotes

Carregamento das bibliotecas necessárias para manipulação, análise e visualização dos dados.

### 2. Criação do DataFrame

* Leitura do arquivo `household_power_consumption.txt`.
* Definição do separador `;`.
* Carregamento inicial em um DataFrame `pandas`.

### 3. Análise Exploratória Inicial

* Verificação do **shape** (dimensões do dataset).
* Exibição das primeiras linhas com `.head()`.
* Inspeção dos tipos de dados e contagem de valores nulos.

### 4. Tratamento dos Dados

* Conversão das colunas numéricas para tipo `float`.
* Conversão das colunas `Date` e `Time` para `datetime` e `timedelta`.
* Criação da coluna `Dia_Semana` a partir da data.
* Exclusão de registros nulos.

### 5. Entendimento das Variáveis

Explicação sobre conceitos fundamentais:

* **Global\_active\_power** → Potência efetivamente consumida e transformada em trabalho (ex.: lâmpadas, motores, aquecedores).
* **Global\_reactive\_power** → Potência que oscila entre a fonte e a carga (capacitores, indutores), necessária para manter o funcionamento de aparelhos eletromagnéticos.

### 6. Estatísticas Descritivas

* Uso de `.describe()` para analisar medidas como média, desvio padrão, mínimo e máximo.
* Cálculo de percentuais de valores ausentes.

### 7. Visualizações Gráficas

* **Histogramas** → Distribuição de variáveis como `Global_active_power`.
* **Boxplots** → Detecção de outliers.
* **Gráficos de linha** → Evolução temporal das variáveis de potência.
* **Heatmap (correlação)** → Relações entre variáveis numéricas.

### 8. Insights Obtidos

* Identificação de padrões de consumo durante dias da semana.
* Distribuição de consumo ativo e reativo.
* Relações entre tensão, corrente e potência.
* Impacto de outliers e comportamento em diferentes períodos.

---

## ▶️ Como Executar

1. Clone o repositório:

   ```bash
   git clone https://github.com/usuario/repositorio.git
   ```

2. Acesse o diretório:

   ```bash
   cd repositorio
   ```

3. Instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

4. Abra o notebook no Jupyter ou Google Colab:

   ```bash
   jupyter notebook CP_IOT_03_09.ipynb
   ```

---

## 📌 Observações

* O dataset possui valores ausentes (\~25.979 registros), tratados no processo de limpeza.
* As análises podem ser estendidas com modelos preditivos de consumo de energia.
* Visualizações podem ser adaptadas para dashboards interativos (ex.: Power BI, Plotly Dash).

---

## 📖 Conclusão

Este projeto oferece uma visão inicial do consumo de energia domiciliar, permitindo:

* Compreensão dos padrões de uso.
* Análise das variáveis de potência.
* Identificação de correlações relevantes.

É uma base sólida para estudos em **IoT, Eficiência Energética e Machine Learning** aplicados ao consumo elétrico.
