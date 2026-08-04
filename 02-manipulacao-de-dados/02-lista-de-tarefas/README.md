# Projeto 02 — Lista de Tarefas (To-do)

**Dificuldade:** ⭐⭐☆☆☆
**Arquivos sugeridos:** `todo.py`, `tarefas.json`

---

## Objetivo

Um gerenciador de tarefas no terminal: adicionar, marcar como concluída, filtrar e remover.

O padrão é o mesmo da agenda — a novidade aqui é o **estado** de cada item (pendente/concluída)
e os **filtros**.

---

## Requisitos

- [ ] Adicionar tarefa com título e prioridade (baixa / média / alta)
- [ ] Cada tarefa tem `id`, `titulo`, `prioridade`, `concluida` e `criada_em`
- [ ] Listar todas, mostrando `[ ]` para pendente e `[x]` para concluída
- [ ] Marcar uma tarefa como concluída pelo id
- [ ] Filtrar: todas / só pendentes / só concluídas
- [ ] Remover tarefa
- [ ] Salvar tudo em `tarefas.json`
- [ ] Mostrar um resumo: quantas pendentes e quantas concluídas

---

## Passo a passo sugerido

1. Reaproveite o esqueleto (`carregar`, `salvar`, `menu`) da agenda de contatos.
2. Comece com tarefa tendo só `titulo` e `concluida`.
3. Faça o "marcar como concluída" funcionar — é o coração do projeto.
4. Adicione o `id` sequencial.
5. Adicione prioridade, data e filtros.

---

## Como gerar o id

Nunca use a posição na lista como id (ela muda quando você remove algo). Use:

```python
def proximo_id(tarefas):
    if not tarefas:
        return 1
    return max(t["id"] for t in tarefas) + 1
```

---

## Data de criação

```python
from datetime import datetime

criada_em = datetime.now().strftime("%d/%m/%Y %H:%M")
```

---

## Exemplo de uso

```
=== MINHAS TAREFAS ===

[ ] #1  (alta)  Estudar Python                  criada em 04/08/2026
[x] #2  (média) Comprar café                    criada em 03/08/2026
[ ] #3  (baixa) Organizar a mesa                criada em 04/08/2026

Resumo: 2 pendentes | 1 concluída

1 - Adicionar   2 - Concluir   3 - Filtrar   4 - Remover   0 - Sair

Opção: 2
Id da tarefa concluída: 1
Tarefa "Estudar Python" marcada como concluída!

Opção: 3
Mostrar: (1) todas (2) pendentes (3) concluídas: 2

[ ] #3  (baixa) Organizar a mesa
```

---

## Formato do `tarefas.json`

```json
[
  {
    "id": 1,
    "titulo": "Estudar Python",
    "prioridade": "alta",
    "concluida": false,
    "criada_em": "04/08/2026 09:30"
  }
]
```

---

## Conceitos que você vai praticar

- Booleanos (`True` / `False`) como estado
- Buscar um item pelo id e **alterar** ele dentro da lista
- Filtros com list comprehension
- `datetime` para marcar data e hora
- `max()` com generator

---

## Dicas

```python
# encontrar e alterar (o dicionário é o mesmo objeto que está na lista)
for t in tarefas:
    if t["id"] == id_buscado:
        t["concluida"] = True
        break
else:
    print("Tarefa não encontrada.")

# filtros
pendentes  = [t for t in tarefas if not t["concluida"]]
concluidas = [t for t in tarefas if t["concluida"]]

# marcador visual
marcador = "[x]" if tarefa["concluida"] else "[ ]"
```

> O `else` do `for` (sim, isso existe) roda quando o laço termina **sem** `break`.
> É perfeito para "não encontrei nada".

---

## Desafios extras

- [ ] Ordenar a listagem por prioridade (alta primeiro)
- [ ] Adicionar data de vencimento e destacar as atrasadas
- [ ] Adicionar categorias/tags e filtrar por elas
- [ ] Desmarcar uma tarefa concluída
- [ ] Comando "limpar concluídas" que remove todas de uma vez
- [ ] Editar o título de uma tarefa existente
