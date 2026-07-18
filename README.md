# Analisador de Sentimentos Simples

Uma aplicação básica desenvolvida em Python para analisar o sentimento de textos em português. Este projeto foi criado com foco na simplicidade, sendo ideal para iniciantes em Processamento de Linguagem Natural (NLP) que desejam ver a teoria funcionando na prática.

## 🚀 O que o projeto faz

* Recebe textos em português através de uma interface web.
* Traduz o texto para o inglês nos bastidores (para compatibilidade com o modelo).
* Analisa a polaridade do texto utilizando o léxico VADER do NLTK.
* Classifica o sentimento como **Positivo**, **Negativo** ou **Neutro**.
* Exibe a pontuação exata (*Compound Score*) gerada pelo modelo.

---

## 🛠️ Tecnologias Utilizadas

* **Python 3**
* **Streamlit:** Para a criação rápida da interface web.
* **NLTK (VADER):** Biblioteca padrão de NLP usada para a análise de sentimentos.
* **Deep Translator:** Para traduzir o texto de português para inglês antes da análise.

---

## 💻 Site (Em testes !)
[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://analisador-de-sentimentos-gysr.onrender.com/)
