# Projeto 03 — Controle Financeiro (SQLite → PostgreSQL)

**Dificuldade:** ⭐⭐⭐⭐☆
**Arquivos sugeridos:** `main.py`, `repositorio.py`, `schema.sql`

---

## Objetivo

Refazer o [controle de despesas do Módulo 02](../../02-manipulacao-de-dados/05-controle-de-despesas/)
com banco de dados — e depois **migrar do SQLite para o PostgreSQL**, que é o que se usa em produção.

Este projeto tem duas fases. Faça a fase 1 inteira antes de pensar na fase 2.

---

## Fase 1 — SQLite

### Requisitos

- [ ] Tabelas `categorias` e `lancamentos` (com chave estrangeira)
- [ ] Registrar receita e despesa
- [ ] Consultas por período usando `WHERE data BETWEEN ? AND ?`
- [ ] Saldo do mês calculado **no banco**, não em Python
- [ ] Relatório por categoria com `GROUP BY`
- [ ] Relatório mensal do ano inteiro
- [ ] Orçamento por categoria com alerta de estouro
- [ ] Maiores despesas do período

### As tabelas

```sql
CREATE TABLE IF NOT EXISTS categorias (
    id        INTEGER PRIMARY KEY AUTOINCREMENT,
    nome      TEXT UNIQUE NOT NULL,
    orcamento REAL DEFAULT 0
);

CREATE TABLE IF NOT EXISTS lancamentos (
    id           INTEGER PRIMARY KEY AUTOINCREMENT,
    descricao    TEXT NOT NULL,
    valor        REAL NOT NULL CHECK (valor > 0),
    tipo         TEXT NOT NULL CHECK (tipo IN ('receita', 'despesa')),
    data         TEXT NOT NULL,
    categoria_id INTEGER REFERENCES categorias(id)
);
```

O `CHECK` é o banco garantindo suas regras: valor negativo ou tipo inválido nem entram.

### Deixe o banco fazer as contas

Este é o ponto do projeto. Compare:

```python
# Módulo 02 — Python fazia tudo
totais = {}
for l in lancamentos:
    totais[l["categoria"]] = totais.get(l["categoria"], 0) + l["valor"]
```

```sql
-- Aqui — o banco faz, e faz mais rápido
SELECT c.nome,
       SUM(l.valor) AS total,
       COUNT(*)     AS quantidade,
       ROUND(AVG(l.valor), 2) AS media
FROM lancamentos l
JOIN categorias c ON c.id = l.categoria_id
WHERE l.tipo = 'despesa'
  AND l.data BETWEEN ? AND ?
GROUP BY c.id
ORDER BY total DESC;
```

Outras consultas úteis:

```sql
-- saldo do período
SELECT
    SUM(CASE WHEN tipo = 'receita' THEN valor ELSE 0 END) AS receitas,
    SUM(CASE WHEN tipo = 'despesa' THEN valor ELSE 0 END) AS despesas,
    SUM(CASE WHEN tipo = 'receita' THEN valor ELSE -valor END) AS saldo
FROM lancamentos
WHERE data BETWEEN ? AND ?;

-- relatório do ano, mês a mês
SELECT strftime('%Y-%m', data) AS mes,
       SUM(CASE WHEN tipo = 'receita' THEN valor ELSE 0 END) AS receitas,
       SUM(CASE WHEN tipo = 'despesa' THEN valor ELSE 0 END) AS despesas
FROM lancamentos
GROUP BY mes
ORDER BY mes;

-- categorias que estouraram o orçamento
SELECT c.nome, c.orcamento, SUM(l.valor) AS gasto
FROM categorias c
JOIN lancamentos l ON l.categoria_id = c.id AND l.tipo = 'despesa'
WHERE l.data BETWEEN ? AND ?
GROUP BY c.id
HAVING gasto > c.orcamento AND c.orcamento > 0;
```

> **`WHERE` vs `HAVING`:** o `WHERE` filtra as linhas **antes** de agrupar,
> o `HAVING` filtra os grupos **depois**. Por isso o filtro em cima de `SUM()` usa `HAVING`.

---

## Fase 2 — Migrar para PostgreSQL

### Instalando

```bash
# macOS
brew install postgresql@16
brew services start postgresql@16

# Linux (Debian/Ubuntu)
sudo apt install postgresql

# Windows: instalador em postgresql.org/download/windows/

# Ou, se você tem Docker (o jeito mais fácil de todos):
docker run --name pg-estudo -e POSTGRES_PASSWORD=senha123 -p 5432:5432 -d postgres:16
```

Criando o banco:

```bash
createdb financeiro
psql financeiro          # abre o terminal SQL
```

### Conectando pelo Python

```bash
pip install "psycopg[binary]" python-dotenv
```

```python
import os
import psycopg
from psycopg.rows import dict_row
from dotenv import load_dotenv

load_dotenv()

def conectar():
    return psycopg.connect(os.getenv("DATABASE_URL"), row_factory=dict_row)


with conectar() as conexao:
    with conexao.cursor() as cursor:
        cursor.execute(
            "SELECT * FROM lancamentos WHERE data BETWEEN %s AND %s",
            (inicio, fim),
        )
        for linha in cursor.fetchall():
            print(linha["descricao"], linha["valor"])
```

No `.env`:
```
DATABASE_URL=postgresql://postgres:senha123@localhost:5432/financeiro
```

### O que muda do SQLite para o PostgreSQL

| | SQLite | PostgreSQL |
|---|--------|------------|
| Placeholder | `?` | `%s` |
| Auto incremento | `INTEGER PRIMARY KEY AUTOINCREMENT` | `SERIAL PRIMARY KEY` ou `GENERATED ALWAYS AS IDENTITY` |
| Tipo de data | `TEXT` | `DATE` / `TIMESTAMP` de verdade |
| Dinheiro | `REAL` | `NUMERIC(12,2)` (sem erro de arredondamento) |
| Booleano | `INTEGER` (0/1) | `BOOLEAN` |
| Mês de uma data | `strftime('%Y-%m', data)` | `to_char(data, 'YYYY-MM')` |
| Diferença de dias | `julianday(a) - julianday(b)` | `a - b` (já devolve inteiro) |
| Chave estrangeira | precisa do `PRAGMA` | ativa sempre |

### O schema em PostgreSQL

```sql
CREATE TABLE categorias (
    id        SERIAL PRIMARY KEY,
    nome      TEXT UNIQUE NOT NULL,
    orcamento NUMERIC(12,2) DEFAULT 0
);

CREATE TABLE lancamentos (
    id           SERIAL PRIMARY KEY,
    descricao    TEXT NOT NULL,
    valor        NUMERIC(12,2) NOT NULL CHECK (valor > 0),
    tipo         TEXT NOT NULL CHECK (tipo IN ('receita', 'despesa')),
    data         DATE NOT NULL,
    categoria_id INTEGER REFERENCES categorias(id) ON DELETE SET NULL,
    criado_em    TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_lancamentos_data ON lancamentos (data);
```

> **Use `NUMERIC` para dinheiro, nunca `REAL` ou `FLOAT`.**
> Em ponto flutuante, `0.1 + 0.2` não dá exatamente `0.3` — teste no Python e veja.
> Em contabilidade, esse centavo perdido é inaceitável.

### Requisitos da fase 2

- [ ] Instalar o PostgreSQL (ou subir via Docker)
- [ ] Recriar o schema com os tipos corretos
- [ ] Escrever um script que migra os dados do SQLite para o PostgreSQL
- [ ] Adaptar as consultas (`?` → `%s`, funções de data)
- [ ] Isolar o acesso ao banco num `repositorio.py`, para que o resto do programa não mude
- [ ] Comparar a mesma consulta nos dois bancos

---

## Exemplo de uso

```
=== CONTROLE FINANCEIRO ===
Banco: PostgreSQL @ localhost/financeiro
Período: 08/2026

RECEITAS   R$  5.000,00
DESPESAS   R$  2.465,00
SALDO      R$  2.535,00   (50,7% da receita guardada)

=== POR CATEGORIA ===
categoria        gasto       %      orçamento   situação
Moradia       R$ 1.800,00  73.0%   R$ 1.800,00  no limite
Alimentação   R$   620,00  25.2%   R$   500,00  ⚠ estourou R$ 120,00
Transporte    R$    45,00   1.8%   R$   300,00  ok

=== ANO DE 2026 ===
mês      receitas     despesas     saldo
01/2026  R$ 5.000,00  R$ 3.120,00  R$ 1.880,00
02/2026  R$ 5.000,00  R$ 2.890,00  R$ 2.110,00
...
08/2026  R$ 5.000,00  R$ 2.465,00  R$ 2.535,00

Média mensal de despesas: R$ 2.891,25
```

---

## Conceitos que você vai praticar

- Schema com `CHECK`, `REFERENCES` e índices
- Agregações (`SUM`, `AVG`, `COUNT`) e `CASE WHEN` dentro delas
- `GROUP BY` com `HAVING`
- Funções de data em SQL
- Migração entre bancos de dados
- Camada de repositório isolando o banco do resto do sistema
- Tipos numéricos exatos para dinheiro

---

## Desafios extras

- [ ] Lançamentos recorrentes gerados automaticamente
- [ ] Metas de economia com acompanhamento
- [ ] Importar o extrato do banco em CSV
- [ ] Usar um ORM (SQLAlchemy) e comparar com o SQL puro
- [ ] Versionar o schema com Alembic (migrations de verdade)
- [ ] Gerar gráficos com matplotlib a partir das consultas
- [ ] Preparar o repositório para virar a API do [Módulo 07](../../07-web/)
