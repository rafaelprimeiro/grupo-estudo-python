# Projeto 01 — Agenda usando SQLite

**Dificuldade:** ⭐⭐⭐☆☆
**Arquivos sugeridos:** `agenda.py`, `banco.py`, `agenda.db`

---

## Objetivo

Refazer a [agenda de contatos do Módulo 02](../../02-manipulacao-de-dados/01-agenda-de-contatos/),
trocando o arquivo JSON por um banco SQLite.

**Faça as duas versões conviverem na sua cabeça.** No final, responda para si mesmo:
o que ficou mais fácil? O que ficou mais chato? Quando você usaria cada um?

---

## Requisitos

- [ ] Criar o banco e a tabela automaticamente na primeira execução (`CREATE TABLE IF NOT EXISTS`)
- [ ] Inserir contato (nome, telefone, e-mail, criado_em)
- [ ] Listar todos, ordenados por nome
- [ ] Buscar por parte do nome usando `LIKE`
- [ ] Atualizar um contato pelo id
- [ ] Apagar um contato pelo id, com confirmação
- [ ] **Todas** as consultas com parâmetros `?`, nenhuma f-string em SQL
- [ ] E-mail com restrição `UNIQUE` — tratar a exceção quando duplicar
- [ ] Separar o acesso ao banco (`banco.py`) da interface (`agenda.py`)

---

## A tabela

```sql
CREATE TABLE IF NOT EXISTS contatos (
    id        INTEGER PRIMARY KEY AUTOINCREMENT,
    nome      TEXT NOT NULL,
    telefone  TEXT,
    email     TEXT UNIQUE,
    criado_em TEXT DEFAULT CURRENT_TIMESTAMP
);
```

---

## Passo a passo sugerido

1. Crie o banco e a tabela. Abra o arquivo `.db` no DB Browser e veja a tabela vazia.
2. `INSERT` de um contato fixo no código. Confira no DB Browser que o registro apareceu.
3. `SELECT` listando tudo.
4. Busca com `LIKE`.
5. `UPDATE` e `DELETE`.
6. Menu e validações.

---

## Estrutura sugerida do `banco.py`

```python
import sqlite3
from contextlib import closing

CAMINHO = "agenda.db"


def conectar():
    conexao = sqlite3.connect(CAMINHO)
    conexao.row_factory = sqlite3.Row
    return conexao


def criar_tabela():
    with closing(conectar()) as conexao, conexao:
        conexao.execute("""
            CREATE TABLE IF NOT EXISTS contatos (
                id        INTEGER PRIMARY KEY AUTOINCREMENT,
                nome      TEXT NOT NULL,
                telefone  TEXT,
                email     TEXT UNIQUE,
                criado_em TEXT DEFAULT CURRENT_TIMESTAMP
            )
        """)


def inserir(nome, telefone, email):
    with closing(conectar()) as conexao, conexao:
        cursor = conexao.execute(
            "INSERT INTO contatos (nome, telefone, email) VALUES (?, ?, ?)",
            (nome, telefone, email),
        )
        return cursor.lastrowid          # o id gerado


def listar():
    with closing(conectar()) as conexao:
        return conexao.execute("SELECT * FROM contatos ORDER BY nome").fetchall()


def buscar(termo):
    with closing(conectar()) as conexao:
        return conexao.execute(
            "SELECT * FROM contatos WHERE nome LIKE ? OR email LIKE ? ORDER BY nome",
            (f"%{termo}%", f"%{termo}%"),
        ).fetchall()


def remover(contato_id):
    with closing(conectar()) as conexao, conexao:
        cursor = conexao.execute("DELETE FROM contatos WHERE id = ?", (contato_id,))
        return cursor.rowcount           # 0 = não existia
```

E no `agenda.py`, tratando o e-mail duplicado:

```python
import sqlite3
import banco

try:
    novo_id = banco.inserir(nome, telefone, email)
    print(f"Contato cadastrado com id {novo_id}.")
except sqlite3.IntegrityError:
    print("Já existe um contato com esse e-mail.")
```

---

## Exemplo de uso

```
=== AGENDA (SQLite) ===
Banco: agenda.db | 3 contatos

1 - Adicionar  2 - Listar  3 - Buscar  4 - Editar  5 - Remover  0 - Sair

Opção: 3
Buscar por: silva

id  nome              telefone       email
2   Ana Silva         11999998888    ana@email.com
7   Carlos Silva      11955554444    carlos@email.com

2 resultados.

Opção: 5
Id do contato: 7
Remover "Carlos Silva"? (s/n): s
Contato removido.
```

---

## Conceitos que você vai praticar

- `sqlite3` da biblioteca padrão
- `CREATE TABLE`, `INSERT`, `SELECT`, `UPDATE`, `DELETE`
- Parâmetros `?` (proteção contra SQL Injection)
- `commit` e transações
- `sqlite3.Row` para acessar colunas por nome
- `lastrowid` e `rowcount`
- Restrição `UNIQUE` e `sqlite3.IntegrityError`
- Separação entre camada de dados e camada de interface

---

## Desafios extras

- [ ] Adicionar aniversário e uma consulta "aniversariantes do mês" com SQL
- [ ] Paginação: `LIMIT 10 OFFSET 20`
- [ ] Contar contatos por DDD com `GROUP BY`
- [ ] Migrar seu `contatos.json` antigo para o banco (script de importação)
- [ ] Exportar o banco para CSV
- [ ] Adicionar um índice (`CREATE INDEX`) no nome e comparar a velocidade com 10.000 registros
