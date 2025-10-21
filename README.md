# 🛍️ Análise de Desempenho das Lojas — Projeto de Data Science

## 📖 **Descrição do Projeto**

Este projeto tem como objetivo realizar uma análise exploratória e visual das vendas de **quatro lojas diferentes**, avaliando seu desempenho em **faturamento, categorias de produtos, avaliações de clientes, frete médio e produtos mais vendidos**.

A proposta é fornecer uma **base analítica sólida** para apoiar a decisão de qual loja deve ser vendida, considerando fatores estratégicos e operacionais.

---

## 🧠 **Objetivos Principais**

* Comparar o **faturamento total** entre as quatro lojas.
* Identificar as **categorias de produtos mais vendidas**.
* Avaliar o **nível de satisfação dos clientes** (média de avaliações).
* Analisar a **relação entre preço e frete** em cada loja.
* Apoiar uma **decisão estratégica de venda** baseada em dados.

---

## ⚙️ **Etapas do Projeto**

### **1. Importação e Configuração**

Importação das bibliotecas necessárias:

```python
import pandas as pd
import matplotlib.pyplot as plt
```

### **2. Carregamento dos Dados**

Os dados foram obtidos diretamente de arquivos CSV hospedados no GitHub, representando quatro lojas distintas:

* loja_1.csv
* loja_2.csv
* loja_3.csv
* loja_4.csv

### **3. Cálculos e Análises**

Foram realizadas análises quantitativas e estatísticas, como:

* Faturamento total (`sum()`)
* Contagem de vendas por categoria (`value_counts()`)
* Média das avaliações (`mean()`)
* Cálculo do frete médio

### **4. Visualizações (Gráficos)**

Foram criadas visualizações com `matplotlib` para representar os principais indicadores:

* 📊 **Faturamento Total por Loja** (gráfico de barras)
* 🥧 **Distribuição de Categorias** (gráficos de pizza)
* 💸 **Relação Preço vs. Frete** (gráficos de dispersão)

Esses gráficos tornam a análise mais intuitiva e visualmente compreensível.

---

## 📈 **Principais Resultados**

* **Loja 1** obteve o **maior faturamento total**.
* As categorias **“móveis”** e **“eletrônicos”** foram as mais vendidas em todas as lojas.
* **Lojas 2 e 3** tiveram as **melhores médias de avaliação** dos clientes.
* **Loja 4** apresentou o **menor frete médio**, indicando eficiência logística.

---

## 💡 **Conclusão e Recomendação**

Com base na análise dos dados:

> 🔹 **Recomendação principal:** vender a **Loja 1**, que apresentou o **maior faturamento total**, demonstrando maior potencial financeiro.
> 🔹 **Alternativa:** a **Loja 4** pode ser considerada caso o foco seja **reduzir custos logísticos**, já que possui o menor frete médio.

A decisão final deve equilibrar **faturamento, custo e satisfação do cliente**, conforme a estratégia de negócio.

---

## 🧰 **Tecnologias Utilizadas**

| Ferramenta            | Finalidade                          |
| --------------------- | ----------------------------------- |
| **Python**            | Linguagem principal                 |
| **Pandas**            | Manipulação e análise de dados      |
| **Matplotlib**        | Criação de gráficos e visualizações |


