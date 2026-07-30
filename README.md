# 🤖 Assistente RAG com Python e LangChain

Aplicação de Inteligência Artificial desenvolvida em Python utilizando a arquitetura **RAG (Retrieval-Augmented Generation)**.

O projeto permite consultar informações armazenadas em arquivos PDF e CSV e gerar respostas contextualizadas com base nos dados recuperados.

![Demonstração do projeto](docs/project-preview.png)

## 🚀 Funcionalidades

- 📄 Carregamento e processamento de arquivos PDF
- 📊 Leitura de dados armazenados em CSV
- 🧩 Divisão dos documentos em trechos menores
- 🔢 Criação de embeddings
- 🗄️ Armazenamento vetorial com ChromaDB
- 🔎 Busca semântica de informações
- 🤖 Geração de respostas contextualizadas com IA

## 🛠️ Tecnologias utilizadas

- Python
- LangChain
- OpenAI API
- ChromaDB
- PyPDF
- Arquitetura RAG

## 🧠 Como funciona

1. O sistema carrega o conteúdo do arquivo PDF ou CSV.
2. O conteúdo é dividido em trechos menores.
3. Cada trecho é transformado em um embedding.
4. Os embeddings são armazenados no ChromaDB.
5. O usuário realiza uma pergunta.
6. O sistema recupera os trechos mais relevantes.
7. O modelo de IA utiliza o contexto recuperado para gerar a resposta.

## 📂 Estrutura do projeto

```text
rag-document-assistant/
├── 01.py
├── 02.py
├── 03.py
├── 04.py
├── 05.py
├── carros.csv
├── laptop_manual.pdf
├── requirements.txt
├── .gitignore
└── README.md
