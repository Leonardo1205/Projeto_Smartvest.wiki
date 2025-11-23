# Arquitetura do Sistema 🏗️

O SmartVest segue o padrão de **Clean Architecture** e **Microservices (Modular Monolith)**, garantindo a separação clara de responsabilidades entre o Frontend (interface), o Backend (lógica) e os serviços de Inteligência Artificial.

## Visão Geral (Contexto)

O sistema é composto por três grandes blocos:
1.  **Single Page Application (SPA):** Onde o usuário interage (React).
2.  **API RESTful:** Onde a lógica acontece (FastAPI).
3.  **Pipeline RAG:** O sistema de IA que busca informações e gera respostas.

## Diagrama de arquitetura (C4)

![Diagrama de Arquitetura](https://github.com/Leonardo1205/Projeto_Smartvest/blob/dev/src/docs/arquitetura_smartvest.png)

## Padrões de Projeto

### Backend (Python/FastAPI)

O código foi estruturado em camadas para facilitar testes e manutenção:

- Routes (/api): Controladores que recebem requisições HTTP.
- Services (/services): Regras de negócio puras (ex: autenticação, chamada à LLM).
- Repositories (/repositories): Acesso ao banco de dados (SQLAlchemy).
- Models (/domain): Definição das entidades do sistema.

### Inteligência Artificial (RAG)

Foi utilizada a arquitetura Retrieval-Augmented Generation (RAG):

- Ingestão: Textos oficiais (Gov.br) são processados e vetorizados (ingest_all.py).
- Recuperação: Quando o usuário pergunta, buscamos os trechos mais relevantes no índice FAISS.
- Geração: Enviamos apenas esses trechos confiáveis para o Gemini responder.