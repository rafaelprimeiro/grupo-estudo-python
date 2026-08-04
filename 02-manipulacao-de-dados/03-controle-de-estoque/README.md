# Projeto 03 — Controle de Estoque

**Dificuldade:** ⭐⭐⭐☆☆
**Arquivos sugeridos:** `estoque.py`, `produtos.json`

---

## Objetivo

Controlar produtos de uma loja: cadastro, entrada e saída de mercadoria, alerta de estoque baixo
e cálculo do valor total em estoque.

A novidade aqui são os **números**: quantidades e preços exigem validação de verdade.

---

## Requisitos

- [ ] Cadastrar produto: código, nome, quantidade, preço unitário, estoque mínimo
- [ ] Listar todos os produtos com o valor total de cada linha (quantidade × preço)
- [ ] **Dar entrada** de mercadoria (aumenta a quantidade)
- [ ] **Dar saída** de mercadoria (diminui a quantidade)
- [ ] Nunca permitir que a quantidade fique negativa
- [ ] Alertar quando a quantidade estiver abaixo do estoque mínimo
- [ ] Mostrar o valor total do estoque (soma de tudo)
- [ ] Impedir código de produto duplicado
- [ ] Salvar em `produtos.json`

---

## Passo a passo sugerido

1. Cadastro e listagem primeiro.
2. Entrada de mercadoria (é a operação mais simples).
3. Saída — aqui mora a regra importante: **não pode ficar negativo**.
4. Relatório de valor total e alerta de estoque baixo.
5. Validações de entrada (número negativo, texto onde deveria ser número).

---

## Exemplo de uso

```
=== CONTROLE DE ESTOQUE ===

Cód.  Produto              Qtd   Preço      Total       Status
001   Teclado mecânico      12   R$ 250,00  R$ 3.000,00  OK
002   Mouse sem fio          3   R$  90,00  R$   270,00  ⚠ ESTOQUE BAIXO
003   Monitor 24"            7   R$ 900,00  R$ 6.300,00  OK

VALOR TOTAL DO ESTOQUE: R$ 9.570,00
⚠ 1 produto abaixo do estoque mínimo

1 - Cadastrar  2 - Listar  3 - Entrada  4 - Saída  5 - Relatório  0 - Sair

Opção: 4
Código do produto: 002
Quantidade de saída: 10

Erro: estoque insuficiente. Disponível: 3 unidades.

Opção: 4
Código do produto: 002
Quantidade de saída: 2
Saída registrada. "Mouse sem fio" agora tem 1 unidade.
⚠ Atenção: abaixo do estoque mínimo (5).
```

---

## Formato do `produtos.json`

```json
[
  {
    "codigo": "001",
    "nome": "Teclado mecânico",
    "quantidade": 12,
    "preco": 250.00,
    "estoque_minimo": 5
  }
]
```

---

## Conceitos que você vai praticar

- Validação de números (positivo, inteiro, formato)
- Regras de negócio (a saída não pode passar do disponível)
- `sum()` com generator para totalizar
- Formatação monetária
- Busca por chave única (código)

---

## Dicas

```python
# validar número inteiro positivo, sem quebrar
def ler_inteiro_positivo(mensagem):
    while True:
        try:
            valor = int(input(mensagem))
            if valor <= 0:
                print("Digite um número maior que zero.")
                continue
            return valor
        except ValueError:
            print("Digite apenas números.")

# buscar produto pelo código
def buscar_produto(produtos, codigo):
    for p in produtos:
        if p["codigo"] == codigo:
            return p
    return None

# valor total do estoque
total = sum(p["quantidade"] * p["preco"] for p in produtos)

# formato brasileiro de moeda
def brl(valor):
    return f"R$ {valor:,.2f}".replace(",", "X").replace(".", ",").replace("X", ".")
```

> A função `ler_inteiro_positivo` é ouro. Copie ela para todos os projetos seguintes.

---

## Desafios extras

- [ ] Registrar um histórico de movimentações (data, tipo, quantidade) em outro arquivo
- [ ] Relatório dos 5 produtos de maior valor em estoque
- [ ] Buscar produto por parte do nome
- [ ] Adicionar categoria e relatório por categoria
- [ ] Exportar o relatório para CSV
- [ ] Calcular o preço de venda com uma margem de lucro configurável
