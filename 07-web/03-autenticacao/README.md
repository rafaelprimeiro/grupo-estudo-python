# Projeto 03 — Sistema de Autenticação com JWT

**Dificuldade:** ⭐⭐⭐⭐⭐
**Arquivos:** `app/security.py`, `app/routers/auth.py`, `app/dependencies.py`

---

## Objetivo

Proteger a API: cadastro, login, token JWT e rotas que só usuários autenticados acessam.

É o projeto mais difícil do módulo — e o mais valioso. Praticamente toda aplicação real
precisa disso, e é onde mais gente erra de um jeito perigoso.

---

## ⚠ As três regras inegociáveis

1. **Nunca guarde a senha em texto puro.** Sempre hash com bcrypt ou argon2.
   Vazamento de banco acontece; senha em texto puro transforma isso em catástrofe.
2. **Nunca coloque dado sensível dentro do JWT.** O token é apenas *assinado*, não criptografado —
   qualquer um consegue ler o conteúdo em [jwt.io](https://jwt.io). Ele prova quem você é, não esconde nada.
3. **Nunca comite a `SECRET_KEY`.** Ela fica no `.env`. Com ela, qualquer pessoa forja tokens válidos.

Gere sua chave:
```bash
python3 -c "import secrets; print(secrets.token_urlsafe(32))"
```

---

## Requisitos

- [ ] `POST /auth/registrar` — cria usuário com senha hasheada
- [ ] `POST /auth/login` — devolve o token JWT
- [ ] `GET /auth/eu` — devolve os dados do usuário logado
- [ ] Dependência `get_usuario_atual` que valida o token
- [ ] Rotas protegidas devolvendo `401` sem token e com token inválido/expirado
- [ ] Token com expiração (30 minutos)
- [ ] Senha com regra mínima (8+ caracteres, letra e número)
- [ ] Login errado devolve mensagem **genérica** ("e-mail ou senha incorretos"),
      sem revelar se o e-mail existe
- [ ] Botão "Authorize" funcionando no `/docs`

---

## Como funciona o fluxo

```
1. POST /auth/registrar  { email, senha }
   → servidor faz hash da senha e salva

2. POST /auth/login      { email, senha }
   → servidor compara o hash
   → devolve  { "access_token": "eyJhbGc...", "token_type": "bearer" }

3. GET /tarefas
   Header:  Authorization: Bearer eyJhbGc...
   → servidor valida a assinatura e a expiração do token
   → identifica o usuário e responde
```

O servidor **não guarda sessão**. Toda a informação está no token, protegida pela assinatura.

---

## `security.py`

```python
import os
from datetime import datetime, timedelta, timezone

from jose import JWTError, jwt
from passlib.context import CryptContext

SECRET_KEY = os.getenv("SECRET_KEY")
ALGORITMO = "HS256"
EXPIRA_MINUTOS = 30

contexto = CryptContext(schemes=["bcrypt"], deprecated="auto")


def hash_senha(senha: str) -> str:
    return contexto.hash(senha)


def verificar_senha(senha: str, senha_hash: str) -> bool:
    return contexto.verify(senha, senha_hash)


def criar_token(dados: dict) -> str:
    payload = dados.copy()
    payload["exp"] = datetime.now(timezone.utc) + timedelta(minutes=EXPIRA_MINUTOS)
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITMO)


def decodificar_token(token: str) -> dict | None:
    try:
        return jwt.decode(token, SECRET_KEY, algorithms=[ALGORITMO])
    except JWTError:
        return None
```

## `dependencies.py` — a peça central

```python
from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer
from sqlalchemy import select
from sqlalchemy.orm import Session

from .database import get_db
from .models import Usuario
from .security import decodificar_token

oauth2 = OAuth2PasswordBearer(tokenUrl="auth/login")

CREDENCIAIS_INVALIDAS = HTTPException(
    status_code=status.HTTP_401_UNAUTHORIZED,
    detail="Não foi possível validar as credenciais",
    headers={"WWW-Authenticate": "Bearer"},
)


def get_usuario_atual(token: str = Depends(oauth2), db: Session = Depends(get_db)) -> Usuario:
    payload = decodificar_token(token)
    if payload is None:
        raise CREDENCIAIS_INVALIDAS

    email = payload.get("sub")
    if email is None:
        raise CREDENCIAIS_INVALIDAS

    usuario = db.scalar(select(Usuario).where(Usuario.email == email))
    if usuario is None or not usuario.ativo:
        raise CREDENCIAIS_INVALIDAS
    return usuario
```

## `routers/auth.py`

```python
from fastapi import APIRouter, Depends, HTTPException, status
from fastapi.security import OAuth2PasswordRequestForm

router = APIRouter(prefix="/auth", tags=["auth"])


@router.post("/login")
def login(form: OAuth2PasswordRequestForm = Depends(), db: Session = Depends(get_db)):
    usuario = db.scalar(select(Usuario).where(Usuario.email == form.username))

    # mensagem IGUAL nos dois casos - não revele se o e-mail existe
    if usuario is None or not verificar_senha(form.password, usuario.senha_hash):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="E-mail ou senha incorretos",
            headers={"WWW-Authenticate": "Bearer"},
        )

    return {"access_token": criar_token({"sub": usuario.email}), "token_type": "bearer"}


@router.get("/eu", response_model=UsuarioResposta)
def eu(usuario: Usuario = Depends(get_usuario_atual)):
    return usuario
```

## Protegendo qualquer rota

Basta adicionar a dependência. É só isso:

```python
@router.get("/tarefas")
def listar(usuario: Usuario = Depends(get_usuario_atual), db: Session = Depends(get_db)):
    return db.scalars(select(Tarefa).where(Tarefa.dono_id == usuario.id)).all()
```

Sem token → `401` automático. Com token → você tem o `usuario` pronto para usar.

---

## Testando

```bash
# registrar
curl -X POST http://127.0.0.1:8000/auth/registrar \
  -H "Content-Type: application/json" \
  -d '{"nome":"Ana","email":"ana@email.com","senha":"senhaforte123"}'

# login (OAuth2PasswordRequestForm espera FORM, não JSON)
curl -X POST http://127.0.0.1:8000/auth/login \
  -d "username=ana@email.com&password=senhaforte123"

# usar o token
TOKEN="cole_o_token_aqui"
curl http://127.0.0.1:8000/auth/eu -H "Authorization: Bearer $TOKEN"

# sem token
curl -i http://127.0.0.1:8000/auth/eu     # 401
```

No `/docs`, clique em **Authorize** no canto superior direito, faça login,
e todas as rotas protegidas passam a funcionar na interface.

---

## Conceitos que você vai praticar

- Hash de senha com bcrypt (e por que hash ≠ criptografia)
- JWT: header, payload, assinatura, expiração
- `OAuth2PasswordBearer` e o esquema Bearer
- Dependências encadeadas (`get_usuario_atual` usa `get_db`)
- Diferença entre `401` (não sei quem é você) e `403` (sei, mas você não pode)
- Não vazar informação em mensagens de erro

---

## Desafios extras

- [ ] Refresh token: um de longa duração que gera novos tokens de acesso
- [ ] Papéis (`admin` / `usuario`) e uma dependência `apenas_admin`
- [ ] Recuperação de senha por e-mail — integra com o [Módulo 06](../../06-automatizacao/04-enviar-emails/)
- [ ] Confirmação de cadastro por e-mail com token de uso único
- [ ] Rate limiting no login (bloquear após 5 tentativas erradas)
- [ ] Logout com lista de tokens revogados
- [ ] Trocar bcrypt por argon2 e comparar o tempo de hash
