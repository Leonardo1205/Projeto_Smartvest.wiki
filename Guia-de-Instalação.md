# Guia de Instalação e Execução ⚙️

Siga estes passos para rodar o projeto localmente.

## Pré-requisitos

* Docker Desktop instalado e rodando.
* Python 3.12+
* Node.js (para o frontend)

## 1. Configurando o Banco de Dados (Docker)

O projeto utiliza PostgreSQL. Execute o comando abaixo para subir o contêiner com a senha correta:

```bash
docker run --name smartvest-db -e POSTGRES_PASSWORD=admin123 -e POSTGRES_DB=smartvest_db -p 5432:5432 -d postgres