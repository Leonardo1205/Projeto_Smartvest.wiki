# Estratégia de Testes e Qualidade 🧪

Para garantir a robustez do sistema, foi adotado uma estratégia de testes automatizados focada no Backend, onde residem as regras de negócio críticas e a segurança.

## Ferramentas Utilizadas
* **Framework:** `pytest`
* **Cliente HTTP:** `httpx` (TestClient do FastAPI)
* **Mocking:** `unittest.mock`

## Cobertura de Testes

A suíte de testes valida os três pilares principais da aplicação:

### 1. Segurança (`test_security.py`)
Testes unitários que verificam o módulo de criptografia.
* **Objetivo:** Garantir que senhas nunca sejam salvas em texto puro e que o algoritmo de *hash* (Bcrypt) esteja funcionando.

### 2. Chatbot e IA (`test_chat.py`)
Testes de integração com *Mocking*.
* **Objetivo:** Validar o fluxo da rota `/chat` sem gastar créditos da API do Google. Simulamos uma resposta do banco vetorial e da LLM para garantir que a API processe e devolva os dados corretamente ao frontend.

### 3. Autenticação (`test_auth.py`)
Testes de integração das rotas de usuário.
* **Objetivo:** Garantir que o registro de novos usuários funcione e que o login gere tokens JWT válidos.

### 4. Como Rodar os Testes

No terminal do backend (com o ambiente virtual ativo):

```bash
pytest
```

## Evidência de Execução

Resultado da última execução da suíte de testes:

```console
$ pytest
================ test session starts =================
tests/test_auth.py ..                          [ 50%]
tests/test_chat.py .                           [ 75%]
tests/test_security.py .                       [100%]

================ 4 passed in 0.45s =================