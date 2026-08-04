# Projeto 02 — CRUD de Usuários com Banco de Dados

**Dificuldade:** ⭐⭐⭐⭐☆
**Estrutura:** `app/` com módulos separados

---

## Objetivo

Trocar a lista em memória por um banco de dados de verdade, usando **SQLAlchemy**,
e organizar o projeto em camadas.

Aqui você conecta o [Módulo 05](../../05-banco-de-dados/) com o Módulo 07.

---

## Requisitos

- [ ] Estrutura em pacotes: `models`, `schemas`, `routers`, `database`
- [ ] SQLAlchemy com SQLite (fácil de trocar por PostgreSQL depois)
- [ ] Tabela `usuarios`: id, nome, email (único), senha_hash, ativo, criado_em
- [ ] CRUD completo em `/usuarios`
- [ ] Senha **nunca** aparece em nenhuma resposta
- [ ] E-mail duplicado devolve `409 Conflict`, não `500`
- [ ] Paginação com `skip` e `limit`
- [ ] Busca por nome ou e-mail: `?busca=ana`
- [ ] Soft delete: desativar em vez de apagar (`ativo = False`)
- [ ] Dependency injection da sessão do banco com `Depends`

---

## `database.py`

```python
from sqlalchemy import create_engine
from sqlalchemy.orm import DeclarativeBase, sessionmaker

URL = "sqlite:///./app.db"

engine = create_engine(URL, connect_args={"check_same_thread": False})   # o arg é só para SQLite
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)


class Base(DeclarativeBase):
    pass


def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

O `get_db` com `yield` é uma **dependência** do FastAPI: ele abre a sessão antes da rota,
entrega para ela, e fecha depois — mesmo se der erro.

---

## `models.py` — a tabela

```python
from datetime import datetime
from sqlalchemy import String, Boolean, DateTime, func
from sqlalchemy.orm import Mapped, mapped_column
from .database import Base


class Usuario(Base):
    __tablename__ = "usuarios"

    id: Mapped[int] = mapped_column(primary_key=True)
    nome: Mapped[str] = mapped_column(String(100))
    email: Mapped[str] = mapped_column(String(255), unique=True, index=True)
    senha_hash: Mapped[str] = mapped_column(String(255))
    ativo: Mapped[bool] = mapped_column(Boolean, default=True)
    criado_em: Mapped[datetime] = mapped_column(DateTime, server_default=func.now())
```

## `schemas.py` — os contratos

```python
from datetime import datetime
from pydantic import BaseModel, EmailStr, Field, ConfigDict


class UsuarioCriar(BaseModel):
    nome: str = Field(min_length=2, max_length=100)
    email: EmailStr
    senha: str = Field(min_length=8)


class UsuarioAtualizar(BaseModel):
    nome: str | None = Field(default=None, min_length=2, max_length=100)
    email: EmailStr | None = None


class UsuarioResposta(BaseModel):
    model_config = ConfigDict(from_attributes=True)   # aceita objeto do SQLAlchemy

    id: int
    nome: str
    email: EmailStr
    ativo: bool
    criado_em: datetime
    # senha_hash NÃO está aqui — e é por isso que ela nunca vaza
```

## `routers/usuarios.py`

```python
from fastapi import APIRouter, Depends, HTTPException, Query, status
from sqlalchemy import select
from sqlalchemy.orm import Session

from ..database import get_db
from ..models import Usuario
from ..schemas import UsuarioCriar, UsuarioResposta
from ..security import hash_senha

router = APIRouter(prefix="/usuarios", tags=["usuarios"])


@router.post("", response_model=UsuarioResposta, status_code=status.HTTP_201_CREATED)
def criar(dados: UsuarioCriar, db: Session = Depends(get_db)):
    existente = db.scalar(select(Usuario).where(Usuario.email == dados.email))
    if existente:
        raise HTTPException(status.HTTP_409_CONFLICT, "E-mail já cadastrado")

    usuario = Usuario(
        nome=dados.nome,
        email=dados.email,
        senha_hash=hash_senha(dados.senha),
    )
    db.add(usuario)
    db.commit()
    db.refresh(usuario)          # recarrega para pegar o id e o criado_em
    return usuario


@router.get("", response_model=list[UsuarioResposta])
def listar(
    skip: int = 0,
    limit: int = Query(default=20, le=100),
    busca: str | None = None,
    db: Session = Depends(get_db),
):
    consulta = select(Usuario).where(Usuario.ativo.is_(True))
    if busca:
        consulta = consulta.where(Usuario.nome.ilike(f"%{busca}%"))
    return db.scalars(consulta.offset(skip).limit(limit)).all()
```

E no `main.py`:

```python
from fastapi import FastAPI
from .database import Base, engine
from .routers import usuarios

Base.metadata.create_all(bind=engine)      # cria as tabelas (em produção: use Alembic)

app = FastAPI(title="API de Usuários")
app.include_router(usuarios.router)
```

---

## Conceitos que você vai praticar

- SQLAlchemy ORM: models, `select()`, sessão
- Dependency injection com `Depends`
- Separação models / schemas / routers
- `APIRouter` organizando as rotas
- `from_attributes` convertendo objeto do banco em resposta JSON
- Tratamento de conflito (`409`)
- Soft delete

---

## Exemplo de uso

```
POST /usuarios
{ "nome": "Ana Silva", "email": "ana@email.com", "senha": "senhaforte123" }

→ 201 Created
{
  "id": 1,
  "nome": "Ana Silva",
  "email": "ana@email.com",
  "ativo": true,
  "criado_em": "2026-08-04T09:30:00"
}

POST /usuarios  (mesmo e-mail de novo)
→ 409 Conflict
{ "detail": "E-mail já cadastrado" }

GET /usuarios?busca=ana&limit=10
→ 200 OK
[ { "id": 1, "nome": "Ana Silva", ... } ]
```

---

## Desafios extras

- [ ] Migrar para PostgreSQL: mudar só a `URL` e ver tudo continuar funcionando
- [ ] Alembic para versionar o schema (migrations de verdade)
- [ ] Envelope de paginação: `{"itens": [...], "total": 142, "pagina": 1, "paginas": 8}`
- [ ] Segunda entidade relacionada (posts de um usuário) com `relationship`
- [ ] `GET /usuarios/{id}/tarefas` listando o que é dele
- [ ] Índice no e-mail e comparação de performance com 100 mil registros
- [ ] Tratador de exceção global com `@app.exception_handler`
