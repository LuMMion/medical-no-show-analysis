
# 🏥 Análise de No-Show em Consultas Médicas

## 📌 Objetivo
Este projeto tem como objetivo analisar o comportamento de pacientes e identificar fatores associados ao não comparecimento (no-show) em consultas médicas, utilizando técnicas de análise de dados e um modelo de machine learning.

---
## 📊 Dataset
O conjunto de dados utilizado foi o "Medical Appointment No Shows", contendo informações sobre agendamentos médicos e presença dos pacientes.

Principais variáveis analisadas:
- Idade
- Gênero
- Data de agendamento e consulta
- Recebimento de SMS
- Condições de saúde (hipertensão, diabetes, etc.)
- Comparecimento (No-show)

---

## 🔍 Etapas da Análise

### 1. Limpeza e preparação dos dados
- Tratamento de valores inconsistentes
- Conversão de variáveis
- Criação da variável "dias de espera"

### 2. Análise exploratória (EDA)
- Taxa geral de no-show
- Análise por idade e gênero
- Impacto do tempo de espera
- Influência do envio de SMS

### 3. 🤖 Modelagem
- Aplicação de modelo de classificação utilizando Regressão Logística
- Avaliação de desempenho

---

## 📈 Principais Insights

- Pacientes com maior tempo de espera apresentam maior probabilidade de não comparecimento  
- O envio de SMS apresentou relação relevante com o comparecimento dos pacientes.
- Determinados perfis de pacientes apresentam maior risco de ausência  

---

## 💡 Conclusão

Os resultados indicam que ações como redução do tempo de espera e estratégias de comunicação ativa podem contribuir para a diminuição do no-show, otimizando recursos e melhorando a eficiência no atendimento em saúde.

---

## 🛠️ Tecnologias utilizadas

- Python
- Pandas
- Matplotlib / Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 🚀 Próximos passos

- Testar modelos mais avançados
- Incluir novas variáveis comportamentais
- Explorar técnicas de clusterização para segmentação de pacientes

## 📂 Estrutura do Projeto

- README.md
- Análise_No_Show.ipynb
- dataset.csv
