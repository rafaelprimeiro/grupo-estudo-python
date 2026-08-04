# Módulo 05 — Banco de Dados

**Tempo estimado:** cerca de 2 semanas
**Objetivo:** guardar dados de verdade, com SQL.

No [Módulo 02](../02-manipulacao-de-dados/) você salvou dados em JSON. Funciona — até o arquivo
crescer, até dois programas tentarem escrever ao mesmo tempo, até você precisar buscar
"todos os lançamentos de agosto acima de R$ 500 ordenados por valor" sem carregar tudo na memória.

Banco de dados resolve tudo isso. E o SQL que você aprende aqui é o mesmo há 40 anos —
é provavelmente o conhecimento com maior vida útil de todo este guia.

---

## Por que SQLite primeiro

O SQLite **já vem instalado com o Python**. Não precisa instalar servidor, criar usuário, configurar nada.
O banco inteiro é um arquivo `.db` na sua pasta. É o jeito certo de aprender SQL sem se distrair com infraestrutura.

Depois de dominar, o projeto 03 te leva ao PostgreSQL, que é o que se usa em produção.

---

## SQL básico — o que você precisa saber

```sql
-- criar tabela
CREATE TABLE contatos (
    id        INTEGER PRIMARY KEY AUTOINCREMENT,
    nome      TEXT NOT NULL,
    telefone  TEXT,
    email     TEXT UNIQUE,
    criado_em TEXT DEFAULT CURRENT_TIMESTAMP
);

-- inserir
INSERT INTO contatos (nome, telefone) VALUES ('Ana', '11999998888');

-- consultar
SELECT * FROM contatos;
SELECT nome, telefone FROM contatos WHERE nome LIKE '%ana%';
SELECT * FROM contatos ORDER BY nome ASC LIMIT 10;

-- atualizar
UPDATE contatos SET telefone = '11977776666' WHERE id = 1;

-- apagar
DELETE FROM contatos WHERE id = 1;

-- agregar
SELECT COUNT(*) FROM contatos;
SELECT categoria, SUM(valor) FROM despesas GROUP BY categoria;

-- juntar tabelas
SELECT e.id, l.titulo, u.nome
FROM emprestimos e
JOIN livros   l ON l.id = e.livro_id
JOIN usuarios u ON u.id = e.usuario_id
WHERE e.devolvido_em IS NULL;
```

---

## Python + SQLite

```python
import sqlite3

conexao = sqlite3.connect("agenda.db")
conexao.row_factory = sqlite3.Row      # permite acessar por nome: linha["nome"]
cursor = conexao.cursor()

cursor.execute("""
    CREATE TABLE IF NOT EXISTS contatos (
        id       INTEGER PRIMARY KEY AUTOINCREMENT,
        nome     TEXT NOT NULL,
        telefone TEXT
    )
""")

# INSERIR - repare no "?" no lugar do valor
cursor.execute(
    "INSERT INTO contatos (nome, telefone) VALUES (?, ?)",
    ("Ana", "11999998888"),
)
conexao.commit()          # sem commit, nada é salvo de verdade!

# CONSULTAR
cursor.execute("SELECT * FROM contatos WHERE nome LIKE ?", (f"%{termo}%",))
for linha in cursor.fetchall():
    print(linha["id"], linha["nome"], linha["telefone"])

conexao.close()
```

### A regra mais importante deste módulo

```python
# ❌ NUNCA FAÇA ISSO — SQL Injection
cursor.execute(f"SELECT * FROM contatos WHERE nome = '{nome}'")

# ✅ SEMPRE FAÇA ISSO — parâmetros com "?"
cursor.execute("SELECT * FROM contatos WHERE nome = ?", (nome,))
```

Na primeira forma, se o usuário digitar `'; DROP TABLE contatos; --`, ele apaga sua tabela.
Isso não é teoria: é a vulnerabilidade mais explorada da história da web.
**Nunca monte SQL com f-string ou concatenação. Nunca.**

> Detalhe da sintaxe: a tupla de parâmetros precisa da vírgula quando tem um item só —
> `(nome,)` é uma tupla, `(nome)` é só o valor entre parênteses.

### Usando `with` para não esquecer o commit

```python
from contextlib import closing

with closing(sqlite3.connect("agenda.db")) as conexao:
    conexao.row_factory = sqlite3.Row
    with conexao:                       # commit automático; rollback se der erro
        conexao.execute("INSERT INTO contatos (nome) VALUES (?)", ("Ana",))
```

---

## Ordem dos projetos

1. [Agenda usando SQLite](01-agenda-sqlite/) — refazer a agenda do Módulo 02, agora com SQL
2. [Sistema de biblioteca](02-biblioteca-sqlite/) — várias tabelas e `JOIN`
3. [Controle financeiro](03-controle-financeiro-postgres/) — SQLite → PostgreSQL

O projeto 01 é de propósito uma **refação** do projeto que você já fez com JSON.
Comparar as duas versões é o melhor jeito de entender o que um banco de dados resolve.

---

## Ferramenta recomendada

Instale o [DB Browser for SQLite](https://sqlitebrowser.org/) — é gratuito e te deixa
**ver** as tabelas e rodar SQL direto, sem Python no meio. Ajuda demais no começo.

---

## Checklist do módulo

- [ ] Projeto 01 — Agenda com SQLite
- [ ] Projeto 02 — Biblioteca com relacionamentos
- [ ] Projeto 03 — Controle financeiro com PostgreSQL
- [ ] Sei escrever `SELECT`, `INSERT`, `UPDATE` e `DELETE` de cabeça
- [ ] Entendo o que é chave primária e chave estrangeira
- [ ] Sei fazer um `JOIN` entre duas tabelas
- [ ] **Nunca** monto SQL com f-string
- [ ] Sei explicar o que `GROUP BY` faz

Quando terminar, siga para o [Módulo 06](../06-automatizacao/).
