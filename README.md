# Exercício 4.1 — API REST de uma TODO list

**Aluna:** Deborah Lima Hirle

API REST mínima (FastAPI) que gerencia tarefas em memória, com os verbos POST, GET e PUT.

## Como rodar

    pip install -r requirements.txt
    uvicorn app.main:app --port 8000

## Rotas

| Método | Rota | Descrição |
|---|---|---|
| GET | `/health` | `{"status":"ok"}` |
| POST | `/tarefas` | cria uma tarefa (201) |
| GET | `/tarefas` | lista as tarefas |
| GET | `/tarefas/{id}` | devolve uma tarefa (404 se não existe) |
| PUT | `/tarefas/{id}` | atualiza titulo e concluida (404 se não existe) |

## Arquivos

- [app/main.py](app/main.py)
- [requirements.txt](requirements.txt)