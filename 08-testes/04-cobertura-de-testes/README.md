# Projeto 04 — Cobertura de Testes e Testes de API

**Dificuldade:** ⭐⭐⭐⭐☆
**Alvo:** a API do [Módulo 07](../../07-web/)

---

## Objetivo

Fechar o guia: medir a cobertura dos seus testes, aprender a interpretar (e desconfiar) desse número,
e testar a API FastAPI de ponta a ponta.

---

## Parte 1 — Cobertura

```bash
pip install pytest-cov

pytest --cov=app                          # resumo no terminal
pytest --cov=app --cov-report=term-missing   # mostra as LINHAS não testadas
pytest --cov=app --cov-report=html           # relatório navegável em htmlcov/index.html
```

```
---------- coverage: platform darwin, python 3.12 -----------
Name                        Stmts   Miss  Cover   Missing
---------------------------------------------------------
app/main.py                    12      0   100%
app/models.py                  28      0   100%
app/schemas.py                 24      0   100%
app/security.py                31      4    87%   45-48
app/routers/usuarios.py        68     12    82%   34-38, 91-97
app/routers/auth.py            42      3    93%   67-69
---------------------------------------------------------
TOTAL                         205     19    91%
```

A coluna **Missing** é a única que interessa de verdade. Ela diz exatamente quais linhas
nenhum teste executou. Abra `app/routers/usuarios.py` na linha 34 e pergunte:
*"por que ninguém testa isso?"* — quase sempre é um caminho de erro esquecido.

### ⚠ 100% de cobertura não significa código sem bugs

```python
def dividir(a, b):
    return a / b

def test_dividir():
    assert dividir(10, 2) == 5      # 100% de cobertura desta função!
```

Cobertura mede quais linhas **rodaram**, não se o comportamento está **correto**.
O teste acima cobre 100% e não percebe que `dividir(10, 0)` explode.

Uma meta saudável: **70–85%**, com foco nas regras de negócio.
Perseguir 100% costuma levar a testes inúteis escritos só para subir o número.

Configure no `pyproject.toml`:

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-v --cov=app --cov-report=term-missing"

[tool.coverage.run]
omit = ["*/tests/*", "*/__init__.py"]
```

---

## Parte 2 — Testando a API

O FastAPI tem um `TestClient` que executa as requisições **sem subir servidor**.

### `conftest.py` — banco isolado por teste

```python
import pytest
from fastapi.testclient import TestClient
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from sqlalchemy.pool import StaticPool

from app.main import app
from app.database import Base, get_db


@pytest.fixture
def db_session():
    engine = create_engine(
        "sqlite:///:memory:",                     # banco em memória, sumiu ao fim do teste
        connect_args={"check_same_thread": False},
        poolclass=StaticPool,
    )
    Base.metadata.create_all(bind=engine)
    Session = sessionmaker(bind=engine)
    sessao = Session()
    try:
        yield sessao
    finally:
        sessao.close()


@pytest.fixture
def client(db_session):
    def get_db_de_teste():
        yield db_session

    app.dependency_overrides[get_db] = get_db_de_teste   # troca o banco real pelo de teste
    yield TestClient(app)
    app.dependency_overrides.clear()


@pytest.fixture
def usuario_autenticado(client):
    client.post("/auth/registrar", json={
        "nome": "Teste", "email": "teste@email.com", "senha": "senhaforte123",
    })
    resposta = client.post("/auth/login", data={
        "username": "teste@email.com", "password": "senhaforte123",
    })
    token = resposta.json()["access_token"]
    return {"Authorization": f"Bearer {token}"}
```

O `dependency_overrides` é o recurso que torna o FastAPI tão testável: você troca qualquer
dependência (banco, autenticação, cliente HTTP externo) por uma versão de teste, sem tocar no código da aplicação.

### Os testes

```python
class TestCriarUsuario:
    def test_criar_usuario_valido(self, client):
        resposta = client.post("/usuarios", json={
            "nome": "Ana Silva", "email": "ana@email.com", "senha": "senhaforte123",
        })
        assert resposta.status_code == 201
        corpo = resposta.json()
        assert corpo["email"] == "ana@email.com"
        assert "id" in corpo

    def test_senha_nunca_aparece_na_resposta(self, client):
        resposta = client.post("/usuarios", json={
            "nome": "Ana", "email": "ana@email.com", "senha": "senhaforte123",
        })
        corpo = resposta.json()
        assert "senha" not in corpo
        assert "senha_hash" not in corpo          # o teste de segurança mais importante da API

    def test_email_duplicado_devolve_409(self, client):
        dados = {"nome": "Ana", "email": "ana@email.com", "senha": "senhaforte123"}
        client.post("/usuarios", json=dados)
        resposta = client.post("/usuarios", json=dados)
        assert resposta.status_code == 409

    @pytest.mark.parametrize("payload", [
        {"nome": "A", "email": "ana@email.com", "senha": "senhaforte123"},   # nome curto
        {"nome": "Ana", "email": "nao-e-email", "senha": "senhaforte123"},   # e-mail inválido
        {"nome": "Ana", "email": "ana@email.com", "senha": "123"},           # senha fraca
        {"nome": "Ana"},                                                      # campos faltando
    ])
    def test_dados_invalidos_devolvem_422(self, client, payload):
        assert client.post("/usuarios", json=payload).status_code == 422


class TestAutenticacao:
    def test_rota_protegida_sem_token_devolve_401(self, client):
        assert client.get("/auth/eu").status_code == 401

    def test_rota_protegida_com_token_invalido_devolve_401(self, client):
        resposta = client.get("/auth/eu", headers={"Authorization": "Bearer token_falso"})
        assert resposta.status_code == 401

    def test_rota_protegida_com_token_valido(self, client, usuario_autenticado):
        resposta = client.get("/auth/eu", headers=usuario_autenticado)
        assert resposta.status_code == 200
        assert resposta.json()["email"] == "teste@email.com"

    def test_senha_errada_nao_revela_se_o_email_existe(self, client, usuario_autenticado):
        existente = client.post("/auth/login", data={
            "username": "teste@email.com", "password": "errada"})
        inexistente = client.post("/auth/login", data={
            "username": "naoexiste@email.com", "password": "errada"})

        assert existente.status_code == inexistente.status_code == 401
        assert existente.json()["detail"] == inexistente.json()["detail"]


class TestIsolamentoEntreUsuarios:
    def test_usuario_nao_ve_arquivo_de_outro(self, client):
        # crie dois usuários, faça upload com o primeiro,
        # e verifique que o segundo recebe 404 ao tentar baixar
        ...
```

---

## Requisitos

- [ ] `conftest.py` com banco em memória isolado por teste
- [ ] Testar todos os endpoints nos casos de sucesso
- [ ] Testar `404`, `409`, `422` e `401`
- [ ] Testar que a senha nunca vaza em nenhuma resposta
- [ ] Testar que um usuário não acessa recurso de outro
- [ ] Testar o fluxo completo: registrar → login → usar o token → criar recurso → ler → apagar
- [ ] Rodar `pytest --cov=app --cov-report=html` e abrir o relatório
- [ ] Atingir **pelo menos 80%** de cobertura
- [ ] Olhar a coluna `Missing` e escrever testes para os caminhos de erro descobertos

---

## Conceitos que você vai praticar

- `pytest-cov` e leitura de relatório de cobertura
- `TestClient` do FastAPI
- `dependency_overrides`
- Banco em memória isolado por teste
- Fixtures encadeadas (`usuario_autenticado` usa `client` que usa `db_session`)
- Testes de segurança (vazamento de dado, isolamento entre usuários)
- Testes de fluxo completo

---

## Desafios extras

- [ ] CI no GitHub Actions rodando `pytest` a cada push
- [ ] Badge de cobertura no README
- [ ] `pytest-xdist` para rodar os testes em paralelo (`pytest -n auto`)
- [ ] Testes de carga com `locust`
- [ ] Testes baseados em propriedades com `hypothesis` (ele inventa entradas para quebrar seu código)
- [ ] Teste de mutação com `mutmut`: ele altera seu código de propósito e verifica se algum teste percebe.
      É a prova real da qualidade da sua suíte
- [ ] Testar a API assíncrona com `httpx.AsyncClient` e `pytest-asyncio`

---

## 🎉 Você chegou ao fim da grade

Oito módulos, mais de 35 projetos. Se você fez a maioria deles de verdade — escrevendo o código,
travando, destravando — você já é capaz de construir e manter uma aplicação Python completa.

### O que fazer agora

1. **Escolha um projeto seu, de verdade.** Algo que resolva um problema que *você* tem.
   É a partir daqui que o aprendizado acelera.
2. **Publique no GitHub.** README explicando, código organizado, testes rodando.
   É o seu portfólio.
3. **Leia código dos outros.** Escolha uma biblioteca que você usa e leia o fonte.
4. **Contribua com um projeto open source.** Comece pela documentação ou por issues marcadas
   como `good first issue`.

### Caminhos para se aprofundar

| Área | Próximos passos |
|------|-----------------|
| **Back-end** | Docker, Redis, Celery, filas, WebSockets, arquitetura de microsserviços |
| **Dados** | pandas avançado, NumPy, visualização, Airflow, dbt |
| **Machine Learning** | scikit-learn, PyTorch, a [API do Claude](https://docs.claude.com/) para aplicações com IA |
| **DevOps** | Docker, CI/CD, Kubernetes, Terraform, observabilidade |
| **Qualidade** | type hints + mypy, ruff, pre-commit, arquitetura limpa, TDD |

Bom código. 🐍
