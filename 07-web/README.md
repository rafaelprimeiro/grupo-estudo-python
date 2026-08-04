# Módulo 07 — Web com FastAPI

**Tempo estimado:** 3 a 4 semanas
**Objetivo:** construir uma API REST completa, do zero ao deploy.

No [Módulo 04](../04-consumindo-apis/) você **consumiu** APIs feitas por outras pessoas.
Agora você vai do outro lado do balcão: **construir** a API que outros programas vão consumir.

Este módulo é diferente dos anteriores: os quatro projetos formam **uma única aplicação**
que cresce a cada etapa. Não são quatro programas separados.

---

## Por que FastAPI

- Documentação interativa automática (`/docs`) — você testa a API pelo navegador, sem Postman
- Validação de dados embutida com Pydantic: dado errado nem chega no seu código
- Sintaxe moderna, baseada em type hints do Python
- É o framework Python que mais cresce, e é o padrão para APIs novas

Django e Flask continuam ótimos e muito usados. Mas para aprender API REST hoje, o FastAPI
é o caminho mais direto entre "não sei nada" e "tenho algo funcionando".

---

## Instalando

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install "fastapi[standard]" sqlalchemy alembic "passlib[bcrypt]" "python-jose[cryptography]" python-multipart
pip freeze > requirements.txt
```

Rodando:

```bash
fastapi dev main.py
```

Abra:
- http://127.0.0.1:8000 — sua API
- **http://127.0.0.1:8000/docs** — documentação interativa (é aqui que você vai viver)
- http://127.0.0.1:8000/redoc — documentação alternativa

---

## Conceitos de HTTP que você precisa dominar

### Verbos

| Verbo | Uso | Exemplo |
|-------|-----|---------|
| `GET` | Buscar dados | `GET /usuarios` — lista todos |
| `POST` | Criar | `POST /usuarios` — cria um novo |
| `PUT` | Substituir por inteiro | `PUT /usuarios/1` — troca todos os campos |
| `PATCH` | Atualizar parcialmente | `PATCH /usuarios/1` — só o e-mail |
| `DELETE` | Remover | `DELETE /usuarios/1` |

### Status codes que você vai usar

| Código | Quando |
|--------|--------|
| `200 OK` | Deu certo (GET, PUT, PATCH) |
| `201 Created` | Recurso criado (POST) |
| `204 No Content` | Deu certo e não há o que devolver (DELETE) |
| `400 Bad Request` | O cliente mandou algo errado |
| `401 Unauthorized` | Não está autenticado |
| `403 Forbidden` | Está autenticado, mas não pode fazer isso |
| `404 Not Found` | Não existe |
| `409 Conflict` | Conflito (e-mail já cadastrado) |
| `422 Unprocessable Entity` | Falhou na validação (o FastAPI devolve sozinho) |
| `500 Internal Server Error` | Bug no seu código |

> Não devolva `200` com `{"erro": "não encontrado"}`. Use o status certo — é o que
> qualquer cliente HTTP espera, e é o que permite tratar erros automaticamente.

---

## O básico do FastAPI

```python
from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel, EmailStr, Field

app = FastAPI(title="Minha API", version="1.0.0")


class UsuarioEntrada(BaseModel):          # o que o cliente envia
    nome: str = Field(min_length=2, max_length=100)
    email: EmailStr
    idade: int = Field(ge=0, le=120)


class UsuarioSaida(BaseModel):            # o que a API devolve (sem senha!)
    id: int
    nome: str
    email: EmailStr


@app.get("/usuarios", response_model=list[UsuarioSaida])
def listar(pagina: int = 1, tamanho: int = 20):     # query params: ?pagina=2
    return repositorio.listar(pagina, tamanho)


@app.get("/usuarios/{usuario_id}", response_model=UsuarioSaida)
def buscar(usuario_id: int):                        # path param
    usuario = repositorio.buscar(usuario_id)
    if usuario is None:
        raise HTTPException(status_code=404, detail="Usuário não encontrado")
    return usuario


@app.post("/usuarios", response_model=UsuarioSaida, status_code=status.HTTP_201_CREATED)
def criar(dados: UsuarioEntrada):                   # body em JSON, validado
    return repositorio.criar(dados)
```

O Pydantic faz a validação sozinho. Se alguém mandar `{"nome": "x", "idade": 999}`,
o FastAPI responde `422` com a explicação — sem você escrever um `if`.

---

## A arquitetura que você vai construir

Não jogue tudo no `main.py`. A estrutura final do módulo:

```
app/
├── main.py              # cria o app e inclui os routers
├── database.py          # conexão e sessão do banco
├── models.py            # tabelas (SQLAlchemy)
├── schemas.py           # contratos de entrada/saída (Pydantic)
├── security.py          # hash de senha e JWT
├── dependencies.py      # get_db, get_usuario_atual
└── routers/
    ├── usuarios.py
    ├── auth.py
    └── arquivos.py
uploads/
tests/
.env
requirements.txt
```

> **Models ≠ Schemas.** O *model* é a tabela do banco (tem `senha_hash`).
> O *schema* é o contrato da API (nunca expõe a senha). Manter os dois separados
> é o que impede vazamento acidental de dado sensível.

---

## Ordem dos projetos

Cada um continua de onde o anterior parou:

1. [API REST com FastAPI](01-api-rest-fastapi/) — primeiros endpoints, dados em memória
2. [CRUD de usuários](02-crud-de-usuarios/) — banco de dados, SQLAlchemy, paginação
3. [Sistema de autenticação](03-autenticacao/) — hash de senha, JWT, rotas protegidas
4. [Upload de arquivos](04-upload-de-arquivos/) — arquivos, validação e servir estáticos

---

## Checklist do módulo

- [ ] Projeto 01 — API REST básica
- [ ] Projeto 02 — CRUD com banco de dados
- [ ] Projeto 03 — Autenticação com JWT
- [ ] Projeto 04 — Upload de arquivos
- [ ] Sei quando usar cada verbo HTTP
- [ ] Uso o status code correto em cada resposta
- [ ] Meus schemas de saída nunca expõem senha
- [ ] Sei explicar o que é um JWT e por que ele não guarda senha
- [ ] Minha API tem `/docs` funcionando e testável

Quando terminar, siga para o [Módulo 08](../08-testes/) — e volte aqui para escrever
os testes desta API.
