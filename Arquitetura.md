# Arquitetura do Sistema 🏗️

O SmartVest segue o padrão de **Clean Architecture** e **Microservices (Modular Monolith)**, garantindo a separação clara de responsabilidades entre o Frontend (interface), o Backend (lógica) e os serviços de Inteligência Artificial.

## Visão Geral (Contexto)

O sistema é composto por três grandes blocos:
1.  **Single Page Application (SPA):** Onde o usuário interage (React).
2.  **API RESTful:** Onde a lógica acontece (FastAPI).
3.  **Pipeline RAG:** O sistema de IA que busca informações e gera respostas.

## Diagrama C4 (Nível de Contêiner)
