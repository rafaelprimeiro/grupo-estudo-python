# Projeto 04 — Cadastro de Livros

**Dificuldade:** ⭐⭐⭐☆☆
**Arquivos sugeridos:** `livros.py`, `livros.json`, `livros.csv`

---

## Objetivo

Catalogar sua biblioteca pessoal, com busca por vários campos, ordenação e
**exportação/importação em CSV** — o formato que abre no Excel.

---

## Requisitos

- [ ] Cadastrar livro: título, autor, ano, gênero, páginas, lido (sim/não), nota (0–10)
- [ ] Listar todos os livros
- [ ] Buscar por título **ou** autor **ou** gênero
- [ ] Ordenar por título, ano ou nota
- [ ] Marcar um livro como lido e atribuir nota
- [ ] Estatísticas: total de livros, quantos lidos, nota média, total de páginas
- [ ] Salvar em JSON
- [ ] **Exportar para CSV** e **importar de CSV**

---

## Passo a passo sugerido

1. CRUD básico com JSON (você já fez três vezes, deve sair rápido agora).
2. Busca por múltiplos campos.
3. Ordenação com `sorted()` e `key=`.
4. Estatísticas.
5. Exportação CSV, depois a importação.

---

## Exemplo de uso

```
=== MINHA BIBLIOTECA ===

1 - Cadastrar   2 - Listar    3 - Buscar    4 - Ordenar
5 - Marcar lido 6 - Estatísticas   7 - Exportar CSV   8 - Importar CSV   0 - Sair

Opção: 2

Título                      Autor              Ano   Gênero     Pág.  Lido  Nota
O Hobbit                    J.R.R. Tolkien     1937  Fantasia   336   sim   9
Duna                        Frank Herbert      1965  Ficção     680   sim   10
Clean Code                  Robert C. Martin   2008  Técnico    464   não   -

Opção: 3
Buscar por: (1) título (2) autor (3) gênero: 2
Termo: tolkien

1 resultado:
O Hobbit | J.R.R. Tolkien | 1937

Opção: 6

=== ESTATÍSTICAS ===
Total de livros: 3
Lidos: 2 (66.7%)
Nota média dos lidos: 9.5
Total de páginas: 1480
Gênero mais comum: Fantasia
```

---

## Conceitos que você vai praticar

- `sorted()` com `key=lambda`
- Busca em múltiplos campos
- Média, contagem e percentual
- `csv.DictWriter` e `csv.DictReader`
- Conversão de tipos ao ler CSV (**tudo vem como texto!**)

---

## Dicas

```python
# ordenar
por_ano  = sorted(livros, key=lambda l: l["ano"])
por_nota = sorted(livros, key=lambda l: l["nota"], reverse=True)   # maior primeiro
por_titulo = sorted(livros, key=lambda l: l["titulo"].lower())

# exportar CSV
import csv
CAMPOS = ["titulo", "autor", "ano", "genero", "paginas", "lido", "nota"]

with open("livros.csv", "w", newline="", encoding="utf-8") as f:
    w = csv.DictWriter(f, fieldnames=CAMPOS)
    w.writeheader()
    w.writerows(livros)

# importar CSV - ATENÇÃO: números viram texto, precisa converter
with open("livros.csv", "r", encoding="utf-8") as f:
    for linha in csv.DictReader(f):
        linha["ano"] = int(linha["ano"])
        linha["paginas"] = int(linha["paginas"])
        livros.append(linha)

# gênero mais comum
from collections import Counter
mais_comum = Counter(l["genero"] for l in livros).most_common(1)[0][0]
```

> **A pegada do CSV:** JSON preserva tipos (número continua número).
> CSV é texto puro — `2008` volta como `"2008"`. Sempre converta ao importar.

---

## Desafios extras

- [ ] Impedir cadastro duplicado (mesmo título e autor)
- [ ] Adicionar ISBN e validar o formato
- [ ] Filtrar livros com mais de N páginas ou publicados após certo ano
- [ ] Ranking dos autores com mais livros na estante
- [ ] Lista de "quero ler" separada dos lidos
- [ ] Buscar dados do livro pelo ISBN usando a API do Google Books — prévia do [Módulo 04](../../04-consumindo-apis/)
