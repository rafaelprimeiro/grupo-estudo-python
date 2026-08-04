# Módulo 02 — Manipulação de Dados

**Tempo estimado:** cerca de 2 semanas
**Objetivo:** trabalhar com listas, dicionários e arquivos.

No módulo anterior, tudo que você digitava sumia quando o programa fechava.
Aqui você aprende a **guardar dados** — primeiro na memória (listas e dicionários) e depois em disco (JSON e CSV).
É o que separa um exercício de um programa de verdade.

---

## Conceitos praticados

| Conceito | Para que serve |
|----------|----------------|
| **Listas** | Guardar vários itens em ordem: `["ana", "bruno"]` |
| **Dicionários** | Guardar dados com nome: `{"nome": "Ana", "idade": 30}` |
| **Lista de dicionários** | O formato mais usado do módulo: uma "tabela" de registros |
| **`for` percorrendo coleções** | Buscar, filtrar e somar |
| **Arquivos** | `open()`, leitura e escrita |
| **JSON** | Salvar estruturas Python em arquivo (o formato padrão da web) |
| **CSV** | Planilhas em texto — abre no Excel |
| **`try` / `except`** | Impedir que o programa quebre com erros previsíveis |

---

## Ordem dos projetos

1. [Agenda de contatos](01-agenda-de-contatos/) — CRUD na memória + JSON
2. [Lista de tarefas](02-lista-de-tarefas/) — status, filtros e persistência
3. [Controle de estoque](03-controle-de-estoque/) — números, validações e alertas
4. [Cadastro de livros](04-cadastro-de-livros/) — busca, ordenação e CSV
5. [Controle de despesas](05-controle-de-despesas/) — relatórios e agrupamento

O primeiro projeto ensina o padrão **CRUD** (Criar, Ler, Atualizar, Deletar).
Os outros quatro repetem esse mesmo padrão com variações — é repetição proposital, é assim que fixa.

---

## O básico que você precisa saber

```python
# LISTAS
contatos = ["Ana", "Bruno"]
contatos.append("Carla")        # adiciona no fim
contatos.remove("Ana")          # remove pelo valor
print(len(contatos))            # quantidade
print(contatos[0])              # primeiro item

# DICIONÁRIOS
pessoa = {"nome": "Ana", "telefone": "11999999999"}
print(pessoa["nome"])           # quebra se a chave não existir
print(pessoa.get("email", ""))  # devolve "" se não existir - mais seguro
pessoa["email"] = "ana@x.com"   # adiciona ou atualiza

# LISTA DE DICIONÁRIOS - o formato que você mais vai usar
agenda = [
    {"nome": "Ana", "telefone": "11999999999"},
    {"nome": "Bruno", "telefone": "11888888888"},
]

for contato in agenda:
    print(contato["nome"], "-", contato["telefone"])

# buscar
encontrados = [c for c in agenda if "an" in c["nome"].lower()]
```

### JSON — salvar e carregar

```python
import json

# salvar
with open("dados.json", "w", encoding="utf-8") as f:
    json.dump(agenda, f, indent=2, ensure_ascii=False)

# carregar
with open("dados.json", "r", encoding="utf-8") as f:
    agenda = json.load(f)
```

> `encoding="utf-8"` e `ensure_ascii=False` fazem os acentos funcionarem. Use sempre.
> O `with` fecha o arquivo automaticamente — nunca use `open()` sem ele.

### CSV — planilha em texto

```python
import csv

# escrever
with open("dados.csv", "w", newline="", encoding="utf-8") as f:
    escritor = csv.DictWriter(f, fieldnames=["nome", "telefone"])
    escritor.writeheader()
    escritor.writerows(agenda)

# ler
with open("dados.csv", "r", encoding="utf-8") as f:
    agenda = list(csv.DictReader(f))
```

### try / except — não deixar o programa quebrar

```python
try:
    idade = int(input("Idade: "))
except ValueError:
    print("Isso não é um número válido!")

# arquivo que ainda não existe
try:
    with open("dados.json", "r", encoding="utf-8") as f:
        dados = json.load(f)
except FileNotFoundError:
    dados = []          # primeira execução: começa vazio
```

> Nunca use `except:` sozinho. Capture o erro específico que você espera —
> senão você esconde bugs de verdade sem perceber.

---

## Padrão que se repete em todos os projetos

Todo projeto deste módulo tem a mesma espinha dorsal:

```python
def carregar():        # lê o arquivo (ou devolve lista vazia)
def salvar(dados):     # grava o arquivo
def listar(dados):     # mostra tudo na tela
def adicionar(dados):  # cria um registro
def buscar(dados):     # procura por um campo
def remover(dados):    # apaga um registro
def menu():            # laço principal com as opções
```

Aprenda esse esqueleto no projeto 01 e reaproveite nos outros.

---

## Checklist do módulo

- [ ] Projeto 01 — Agenda de contatos
- [ ] Projeto 02 — Lista de tarefas
- [ ] Projeto 03 — Controle de estoque
- [ ] Projeto 04 — Cadastro de livros
- [ ] Projeto 05 — Controle de despesas
- [ ] Sei explicar quando usar lista e quando usar dicionário
- [ ] Consigo salvar e carregar um JSON sem consultar
- [ ] Meus programas não quebram quando o arquivo de dados não existe

Quando terminar, siga para o [Módulo 03](../03-orientacao-a-objetos/).
