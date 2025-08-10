# 📊 Análise de Sentimentos em Aplicativos Móveis

Este repositório apresenta os dados, scripts e resultados da pesquisa **"Nem todo comentário negativo é ruim! – Identificação de problemas em aplicativos móveis a partir da análise de sentimentos das avaliações dos usuários reais"**.  
O estudo combina técnicas de **Processamento de Linguagem Natural (PLN)**, **modelos de linguagem de grande porte (LLMs)** e **modelagem de tópicos** para identificar problemas, tendências e oportunidades de melhoria em aplicativos móveis a partir de feedbacks públicos.

---

## 🔍 Objetivo da Pesquisa
O objetivo principal é analisar avaliações de usuários de aplicativos móveis para:
- Identificar problemas recorrentes e pontos de melhoria.
- Avaliar a influência de versões desatualizadas na experiência do usuário.
- Explorar padrões de tópicos e sentimentos ao longo do tempo.
- Comparar desempenho e limitações de diferentes tecnologias aplicadas.

---

## 🛠 Tecnologias Utilizadas

### 📌 **Análise de Sentimentos**
- **LLMs via API** (ChatGPT e NLP Town) para classificação dos comentários.
- Benefício: alta precisão e contextualização.
- Limitações: custo por uso e dependência de terceiros.

### 📌 **Modelagem de Tópicos**
- **BERTopic** para detecção de padrões e temas emergentes.
- Benefício: organização e interpretação automática dos dados textuais.
- Limitações: demanda computacional e necessidade de ajustes finos.

### 📌 **Visualização e Análise**
- **Python (Pandas, Matplotlib, Plotly)** para processamento e visualização.
- Benefício: flexibilidade e controle na análise.
- Limitações: curva de aprendizado para usuários iniciantes.

---

## 📈 Principais Descobertas
- A maioria dos comentários concentra-se entre **2020 e 2025**, correspondendo a mais de 87% do total.
- Em 2024, **18,93%** dos usuários avaliadores ainda utilizavam versões desatualizadas, potencialmente impactando a experiência de uso.
- O uso combinado de **LLMs** e **modelagem de tópicos** permitiu detectar não apenas falhas técnicas, mas também percepções subjetivas importantes para a melhoria contínua do produto.

---

## ⚖ Pontos Fortes e Limitações

| Tecnologia / Método | Pontos Fortes | Limitações |
|---------------------|--------------|------------|
| LLMs via API | Alta precisão e contextualização | Custo, dependência externa |
| BERTopic | Identificação automática de tópicos | Alta demanda computacional |
| Python (Análise e Visualização) | Flexibilidade e personalização | Necessita conhecimento técnico |

---

## 📂 Estrutura do Repositório
```plaintext
📦 analise-sentimentos-apps
 ┣ 📜 README.md            # Documentação do projeto
 ┣ 📂 data                 # Base de dados utilizada
 ┣ 📂 notebooks            # Notebooks de análise e modelagem
 ┣ 📂 results              # Gráficos e tabelas gerados
 ┗ 📂 scripts              # Scripts Python para processamento
