# Projeto 01 — Agenda de Contatos

**Dificuldade:** ⭐⭐☆☆☆
**Arquivos sugeridos:** `agenda.py`, `contatos.json`

---

## Objetivo

Uma agenda de terminal onde você cadastra, lista, busca, edita e apaga contatos —
e os dados **continuam lá** quando você fecha e abre o programa de novo.

Este é o projeto que ensina o padrão **CRUD**, que se repete nos outros quatro deste módulo.

---

## Requisitos

- [ ] Menu com as opções: adicionar, listar, buscar, editar, remover, sair
- [ ] Cada contato guarda: nome, telefone e e-mail
- [ ] Salvar os contatos em `contatos.json`
- [ ] Carregar o arquivo automaticamente ao iniciar
- [ ] Funcionar na primeira execução, quando o arquivo ainda não existe
- [ ] Buscar por parte do nome, ignorando maiúsculas/minúsculas
- [ ] Não deixar cadastrar contato com nome vazio
- [ ] Pedir confirmação antes de remover

---

## Passo a passo sugerido

1. Faça funcionar **só na memória** primeiro: adicionar e listar, sem arquivo nenhum.
2. Adicione buscar e remover.
3. Só então adicione `salvar()` e `carregar()` com JSON.
4. Adicione o `try/except FileNotFoundError` para a primeira execução.
5. Por último, editar e as validações.

---

## Exemplo de uso

```
=== AGENDA DE CONTATOS ===
1 - Adicionar contato
2 - Listar contatos
3 - Buscar contato
4 - Editar contato
5 - Remover contato
0 - Sair

Opção: 1
Nome: Ana Silva
Telefone: 11999998888
E-mail: ana@email.com
Contato "Ana Silva" adicionado!

Opção: 2

--- CONTATOS (2) ---
1. Ana Silva     | 11999998888   | ana@email.com
2. Bruno Costa   | 11977776666   | bruno@email.com

Opção: 3
Buscar por: ana

--- 1 RESULTADO ---
1. Ana Silva     | 11999998888   | ana@email.com

Opção: 0
Dados salvos. Até mais!
```

---

## Formato do arquivo `contatos.json`

```json
[
  {
    "nome": "Ana Silva",
    "telefone": "11999998888",
    "email": "ana@email.com"
  }
]
```

---

## Conceitos que você vai praticar

- Lista de dicionários
- CRUD completo
- `json.dump()` e `json.load()`
- `try` / `except FileNotFoundError`
- Busca com `in` e `.lower()`
- Funções recebendo e devolvendo a lista de dados

---

## Dicas

```python
ARQUIVO = "contatos.json"

def carregar():
    try:
        with open(ARQUIVO, "r", encoding="utf-8") as f:
            return json.load(f)
    except FileNotFoundError:
        return []

def salvar(contatos):
    with open(ARQUIVO, "w", encoding="utf-8") as f:
        json.dump(contatos, f, indent=2, ensure_ascii=False)

# busca "contém", ignorando maiúsculas
termo = input("Buscar por: ").lower()
achados = [c for c in contatos if termo in c["nome"].lower()]

# alinhar colunas na listagem
print(f"{i}. {c['nome']:<15} | {c['telefone']:<13} | {c['email']}")
```

> **Salve o arquivo depois de toda alteração**, não só ao sair.
> Se o programa fechar do nada, os dados não se perdem.

---

## Desafios extras

- [ ] Validar o e-mail: precisa ter `@` e um ponto depois dele
- [ ] Validar o telefone: só dígitos, entre 10 e 11 números
- [ ] Impedir dois contatos com o mesmo nome
- [ ] Listar em ordem alfabética
- [ ] Adicionar aniversário e mostrar quem faz aniversário no mês atual
- [ ] Exportar a agenda para CSV, para abrir no Excel
