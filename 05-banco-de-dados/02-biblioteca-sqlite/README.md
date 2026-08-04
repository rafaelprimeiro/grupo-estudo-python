# Projeto 02 — Sistema de Biblioteca com SQLite

**Dificuldade:** ⭐⭐⭐⭐☆
**Arquivos sugeridos:** `main.py`, `banco.py`, `biblioteca.db`

---

## Objetivo

Refazer a [biblioteca do Módulo 03](../../03-orientacao-a-objetos/02-biblioteca/) com banco de dados.
Aqui entra o conceito mais importante de bancos relacionais: **relacionamento entre tabelas** e `JOIN`.

---

## O modelo de dados

```
┌──────────────┐        ┌────────────────────┐        ┌──────────────┐
│   livros     │        │    emprestimos     │        │   usuarios   │
├──────────────┤        ├────────────────────┤        ├──────────────┤
│ id       PK  │───┐    │ id             PK  │    ┌───│ id       PK  │
│ titulo       │   └───<│ livro_id       FK  │    │   │ nome         │
│ autor        │        │ usuario_id     FK  │>───┘   │ matricula    │
│ isbn         │        │ data_emprestimo    │        │ email        │
│ ano          │        │ data_prevista      │        │ ativo        │
│ genero       │        │ data_devolucao     │        └──────────────┘
│ disponivel   │        │ multa              │
└──────────────┘        └────────────────────┘
```

`PK` = chave primária (identifica a linha).
`FK` = chave estrangeira (aponta para a chave primária de outra tabela).

---

## As tabelas

```sql
CREATE TABLE IF NOT EXISTS livros (
    id         INTEGER PRIMARY KEY AUTOINCREMENT,
    titulo     TEXT NOT NULL,
    autor      TEXT NOT NULL,
    isbn       TEXT UNIQUE,
    ano        INTEGER,
    genero     TEXT,
    disponivel INTEGER NOT NULL DEFAULT 1     -- SQLite não tem BOOLEAN: 0 ou 1
);

CREATE TABLE IF NOT EXISTS usuarios (
    id        INTEGER PRIMARY KEY AUTOINCREMENT,
    nome      TEXT NOT NULL,
    matricula TEXT UNIQUE NOT NULL,
    email     TEXT,
    ativo     INTEGER NOT NULL DEFAULT 1
);

CREATE TABLE IF NOT EXISTS emprestimos (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    livro_id        INTEGER NOT NULL,
    usuario_id      INTEGER NOT NULL,
    data_emprestimo TEXT NOT NULL,
    data_prevista   TEXT NOT NULL,
    data_devolucao  TEXT,                      -- NULL = ainda não devolveu
    multa           REAL DEFAULT 0,
    FOREIGN KEY (livro_id)   REFERENCES livros(id),
    FOREIGN KEY (usuario_id) REFERENCES usuarios(id)
);
```

> **SQLite não valida chaves estrangeiras por padrão.** Ative em toda conexão:
> ```python
> conexao.execute("PRAGMA foreign_keys = ON")
> ```
> Sem isso, você consegue inserir um empréstimo apontando para um livro que não existe.

---

## Requisitos

- [ ] CRUD de livros e de usuários
- [ ] Registrar empréstimo (marcando o livro como indisponível)
- [ ] Registrar devolução (liberando o livro e calculando a multa)
- [ ] Consulta de empréstimos ativos com `JOIN` mostrando título e nome do usuário
- [ ] Não emprestar livro indisponível
- [ ] Limite de 3 empréstimos ativos por usuário
- [ ] Relatório de atrasados
- [ ] Ranking dos livros mais emprestados
- [ ] Usar transação: emprestar deve atualizar as duas tabelas ou nenhuma

---

## As consultas que importam

```sql
-- empréstimos ativos, com dados das três tabelas
SELECT
    e.id,
    l.titulo,
    l.autor,
    u.nome,
    e.data_prevista
FROM emprestimos e
JOIN livros   l ON l.id = e.livro_id
JOIN usuarios u ON u.id = e.usuario_id
WHERE e.data_devolucao IS NULL
ORDER BY e.data_prevista;

-- quantos empréstimos ativos um usuário tem
SELECT COUNT(*) FROM emprestimos
WHERE usuario_id = ? AND data_devolucao IS NULL;

-- atrasados (data prevista já passou e não devolveu)
SELECT l.titulo, u.nome, e.data_prevista,
       julianday('now') - julianday(e.data_prevista) AS dias_atraso
FROM emprestimos e
JOIN livros l   ON l.id = e.livro_id
JOIN usuarios u ON u.id = e.usuario_id
WHERE e.data_devolucao IS NULL
  AND date(e.data_prevista) < date('now');

-- ranking dos mais emprestados
SELECT l.titulo, COUNT(e.id) AS total
FROM livros l
LEFT JOIN emprestimos e ON e.livro_id = l.id
GROUP BY l.id
ORDER BY total DESC
LIMIT 10;
```

> **`JOIN` vs `LEFT JOIN`:** o `JOIN` normal só traz linhas que têm correspondência nas duas tabelas.
> O `LEFT JOIN` traz todas as da esquerda, mesmo sem correspondência — por isso o ranking usa
> `LEFT JOIN`: livros nunca emprestados aparecem com total 0.

---

## Transação: as duas alterações ou nenhuma

```python
def emprestar(livro_id, usuario_id, dias=14):
    hoje = date.today()
    prevista = hoje + timedelta(days=dias)

    with closing(conectar()) as conexao, conexao:      # commit/rollback automático
        conexao.execute("PRAGMA foreign_keys = ON")

        livro = conexao.execute(
            "SELECT disponivel FROM livros WHERE id = ?", (livro_id,)
        ).fetchone()
        if livro is None:
            raise ValueError("Livro não encontrado.")
        if not livro["disponivel"]:
            raise ValueError("Livro já está emprestado.")

        ativos = conexao.execute(
            "SELECT COUNT(*) AS n FROM emprestimos WHERE usuario_id = ? AND data_devolucao IS NULL",
            (usuario_id,),
        ).fetchone()["n"]
        if ativos >= 3:
            raise ValueError("Usuário já possui 3 empréstimos ativos.")

        conexao.execute(
            "INSERT INTO emprestimos (livro_id, usuario_id, data_emprestimo, data_prevista)"
            " VALUES (?, ?, ?, ?)",
            (livro_id, usuario_id, hoje.isoformat(), prevista.isoformat()),
        )
        conexao.execute("UPDATE livros SET disponivel = 0 WHERE id = ?", (livro_id,))
```

Se qualquer linha levantar exceção, o `with conexao:` desfaz tudo (rollback).
Você nunca fica com um empréstimo registrado e o livro ainda marcado como disponível.

> Guarde datas no formato ISO (`2026-08-04`). É o único formato em que as funções
> `date()` e `julianday()` do SQLite funcionam, e ele ordena corretamente como texto.

---

## Exemplo de uso

```
=== BIBLIOTECA (SQLite) ===
142 livros | 38 usuários | 17 empréstimos ativos | 3 atrasados

1 - Livros  2 - Usuários  3 - Emprestar  4 - Devolver
5 - Ativos  6 - Atrasados 7 - Ranking    0 - Sair

Opção: 5

id   livro                        usuário          devolver até
14   Duna                         Ana Silva        18/08/2026
15   Clean Code                   Bruno Costa      20/08/2026
16   O Hobbit                     Carla Dias       12/08/2026  ⚠ ATRASADO

Opção: 4
Id do empréstimo: 16
Devolução registrada. 3 dias de atraso — multa: R$ 3,00
Livro "O Hobbit" disponível novamente.
```

---

## Conceitos que você vai praticar

- Chave estrangeira e integridade referencial
- `JOIN` e `LEFT JOIN`
- `GROUP BY` com `COUNT`
- `IS NULL` para representar "ainda não aconteceu"
- Transações com rollback
- Datas em SQL (`date()`, `julianday()`)

---

## Desafios extras

- [ ] Vários exemplares do mesmo livro (nova tabela `exemplares`)
- [ ] Fila de reserva
- [ ] Relação muitos-para-muitos entre livros e autores (tabela de ligação)
- [ ] `VIEW` com o relatório de atrasados pronto
- [ ] Índices nas colunas usadas em `WHERE` e comparação de performance com `EXPLAIN QUERY PLAN`
- [ ] Popular o banco com 10.000 registros falsos e ver o que fica lento
