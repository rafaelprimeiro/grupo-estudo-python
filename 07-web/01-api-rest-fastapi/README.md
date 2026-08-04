# Projeto 01 — Primeira API REST com FastAPI

**Dificuldade:** ⭐⭐⭐☆☆
**Arquivo sugerido:** `main.py`

---

## Objetivo

Sua primeira API. Nada de banco de dados ainda — os dados ficam numa lista em memória,
para você focar no que é novo: **rotas, verbos HTTP, validação e respostas**.

Tema sugerido: uma API de tarefas (o [to-do do Módulo 02](../../02-manipulacao-de-dados/02-lista-de-tarefas/)
virando serviço web).

---

## Requisitos

- [ ] `GET /` devolvendo uma mensagem de boas-vindas e a versão da API
- [ ] `GET /tarefas` listando todas
- [ ] `GET /tarefas/{id}` buscando uma, com `404` quando não existir
- [ ] `POST /tarefas` criando, com status `201`
- [ ] `PUT /tarefas/{id}` atualizando por completo
- [ ] `PATCH /tarefas/{id}` atualizando só os campos enviados
- [ ] `DELETE /tarefas/{id}` removendo, com status `204`
- [ ] Filtro por query param: `GET /tarefas?concluida=true&prioridade=alta`
- [ ] Schemas Pydantic separados para entrada e saída
- [ ] Validação: título entre 3 e 100 caracteres, prioridade só entre valores permitidos
- [ ] Testar tudo pelo `/docs`

---

## Passo a passo sugerido

1. `GET /` devolvendo `{"mensagem": "olá"}`. Rode e abra o `/docs`. **Comemore.**
2. `GET /tarefas` devolvendo uma lista fixa no código.
3. `POST /tarefas` com o schema Pydantic. Repare que a validação vem de graça.
4. `GET /tarefas/{id}` com o `404`.
5. `DELETE` e `PUT`.
6. `PATCH` (é o mais chato: só altera o que veio).
7. Filtros por query param.

---

## Código inicial

```python
from enum import Enum
from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel, Field

app = FastAPI(
    title="API de Tarefas",
    description="Minha primeira API REST",
    version="1.0.0",
)


class Prioridade(str, Enum):
    baixa = "baixa"
    media = "media"
    alta = "alta"


class TarefaEntrada(BaseModel):
    titulo: str = Field(min_length=3, max_length=100)
    descricao: str | None = None
    prioridade: Prioridade = Prioridade.media


class TarefaSaida(TarefaEntrada):
    id: int
    concluida: bool = False


# "banco de dados" em memória
tarefas: list[dict] = []
proximo_id = 1


@app.get("/")
def raiz():
    return {"mensagem": "API de Tarefas", "versao": "1.0.0", "docs": "/docs"}


@app.get("/tarefas", response_model=list[TarefaSaida])
def listar(concluida: bool | None = None, prioridade: Prioridade | None = None):
    resultado = tarefas
    if concluida is not None:
        resultado = [t for t in resultado if t["concluida"] == concluida]
    if prioridade is not None:
        resultado = [t for t in resultado if t["prioridade"] == prioridade]
    return resultado


@app.post("/tarefas", response_model=TarefaSaida, status_code=status.HTTP_201_CREATED)
def criar(dados: TarefaEntrada):
    global proximo_id
    tarefa = {"id": proximo_id, "concluida": False, **dados.model_dump()}
    tarefas.append(tarefa)
    proximo_id += 1
    return tarefa


@app.get("/tarefas/{tarefa_id}", response_model=TarefaSaida)
def buscar(tarefa_id: int):
    for tarefa in tarefas:
        if tarefa["id"] == tarefa_id:
            return tarefa
    raise HTTPException(status_code=404, detail="Tarefa não encontrada")


@app.delete("/tarefas/{tarefa_id}", status_code=status.HTTP_204_NO_CONTENT)
def remover(tarefa_id: int):
    global tarefas
    if not any(t["id"] == tarefa_id for t in tarefas):
        raise HTTPException(status_code=404, detail="Tarefa não encontrada")
    tarefas = [t for t in tarefas if t["id"] != tarefa_id]
```

O `Enum` na prioridade faz o FastAPI **recusar** qualquer valor fora da lista,
e ainda mostra um seletor no `/docs`. Validação de graça.

---

## Testando

Pelo `/docs` (mais fácil), ou por linha de comando:

```bash
# criar
curl -X POST http://127.0.0.1:8000/tarefas \
  -H "Content-Type: application/json" \
  -d '{"titulo": "Estudar FastAPI", "prioridade": "alta"}'

# listar
curl http://127.0.0.1:8000/tarefas

# filtrar
curl "http://127.0.0.1:8000/tarefas?prioridade=alta&concluida=false"

# remover
curl -X DELETE http://127.0.0.1:8000/tarefas/1 -i
```

---

## Exemplo de resposta

```json
POST /tarefas  →  201 Created
{
  "id": 1,
  "titulo": "Estudar FastAPI",
  "descricao": null,
  "prioridade": "alta",
  "concluida": false
}

GET /tarefas/99  →  404 Not Found
{ "detail": "Tarefa não encontrada" }

POST /tarefas com {"titulo": "ab"}  →  422 Unprocessable Entity
{
  "detail": [
    {
      "type": "string_too_short",
      "loc": ["body", "titulo"],
      "msg": "String should have at least 3 characters"
    }
  ]
}
```

---

## Conceitos que você vai praticar

- Rotas e decoradores (`@app.get`, `@app.post`)
- Path params, query params e request body
- Schemas Pydantic e validação declarativa
- `response_model` filtrando o que sai
- `HTTPException` e status codes
- Documentação automática OpenAPI

---

## Desafios extras

- [ ] `PATCH` que só altera os campos enviados (dica: `dados.model_dump(exclude_unset=True)`)
- [ ] Paginação: `?pagina=1&tamanho=20` com metadados no envelope da resposta
- [ ] Ordenação: `?ordenar_por=prioridade&ordem=desc`
- [ ] Endpoint `/tarefas/estatisticas` com total, pendentes e percentual concluído
- [ ] Persistir num JSON para os dados sobreviverem ao restart
- [ ] Middleware que loga cada requisição e quanto tempo ela levou
- [ ] Configurar CORS (necessário assim que existir um front-end)
