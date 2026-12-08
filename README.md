# Desafio 02 — Análise de Desempenho e Chamados: Provedor de Internet

> Análise exploratória desenvolvida em Python para avaliar o tempo de resposta, o volume de problemas por região e a eficiência das equipes de suporte de um provedor de internet.

[![Abrir no Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1KVBKxJRi7DaSbGuWZp4BoD-LjCBE3zQE?usp=sharing) 
[![Acessar Google Sheets](https://img.shields.io/badge/Google_Sheets-MediumSeaGreen?style=flat&logo=googlesheets&logoColor=white)](https://docs.google.com/spreadsheets/d/1UJtkBhO8jlAJ9qLwHlqQeHK_xF_Ns7XepPC6M14oTGU/edit?usp=sharing)

**Membros da Equipe:**
- MARCOS VINICIUS GUEDES DOS SANTOS
- BARBARA MORAIS DOS SANTOS
- JOÃO VÍTOR DA SILVA SOUSA

## ❓ Perguntas de Investigação
1. **Qual equipe é a mais eficiente em tempo de resposta e qual possui mais gargalos?**
2. **Quais tipos de chamados demoram mais tempo para serem solucionados e onde se concentram?**
3. **Existe relação entre o local (cidade) do cliente e o tempo que ele espera pelo reparo?**

## 💡 Principais Conclusões
- **Eficiência Operacional:** O tempo médio geral para resolver um chamado no provedor é de **0,89 dias**. A **Equipe Omega** se destacou como a mais rápida (média de **0,67 dias**), enquanto a **Equipe Beta** apresentou o pior desempenho médio (**1,02 dias**).
- **Gargalos por Tipo de Atividade:** Os chamados por **"SEM CONEXÃO"** são os mais recorrentes e também os que demoram mais para serem fechados, com uma média de **0,95 dias** de duração.
- **Gargalos Geográficos:** A cidade de **São José de Ribamar** registrou o maior tempo médio de espera para conclusão dos reparos (**0,96 dias**), seguida de perto por **São Luís** (**0,91 dias**).
- **Análise de Status:** A **Equipe Alfa** possui a maior taxa de chamados ainda pendentes (**17,65%**), necessitando de uma readequação de processos, enquanto a **Equipe Delta** obteve a menor taxa de pendência (**2,17%**).

## 📁 Estrutura do Projeto
- `analise_suporte_provedor.ipynb`: Jupyter Notebook com o fluxo completo de extração, tratamento de dados (conversão de datas e tratamento de nulos), análise descritiva e gráficos.

## 🛠️ Tecnologias Utilizadas
- **Python 3**
- **Pandas & NumPy** (Limpeza, tratamento de NaT/NaN e agregação de dados)
- **Matplotlib & Seaborn** (Criação de gráficos de barras, contagem e séries empilhadas)
- **gspread & google-auth** (Autenticação e importação direta dos dados a partir do Google Sheets)
