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

## 💻 Como executar localmente

Siga os passos abaixo para rodar o projeto no seu próprio computador.

1. Faça o clone deste repositório ou baixe os arquivos.
2. Abra o terminal na pasta do projeto.
3. Instale as dependências usando o comando:
4. bash: pip install -r requirements.txt
