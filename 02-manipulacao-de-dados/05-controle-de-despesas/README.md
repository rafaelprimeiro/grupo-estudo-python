# Projeto 05 — Controle de Despesas Pessoais

**Dificuldade:** ⭐⭐⭐☆☆
**Arquivos sugeridos:** `despesas.py`, `despesas.json`

---

## Objetivo

O projeto que fecha o módulo. Registrar receitas e despesas, agrupar por categoria e mês,
e gerar relatórios com o saldo.

Aqui você sai do "guardar dados" e entra em **analisar dados** — agrupar, somar e comparar.

---

## Requisitos

- [ ] Registrar um lançamento: data, descrição, valor, categoria e tipo (receita/despesa)
- [ ] Listar todos os lançamentos de um mês
- [ ] Calcular o saldo do mês (receitas − despesas)
- [ ] Relatório por categoria, com o percentual de cada uma
- [ ] Mostrar a maior despesa do mês
- [ ] Comparar dois meses
- [ ] Definir um orçamento por categoria e alertar quando estourar
- [ ] Salvar em JSON

---

## Passo a passo sugerido

1. Registrar e listar tudo (sem filtro de mês).
2. Somar receitas e despesas → saldo.
3. Filtrar por mês.
4. Agrupar por categoria — é a parte nova e mais importante.
5. Percentuais, gráfico de barras em texto e orçamento.

---

## Como agrupar por categoria

Este é o conceito central do projeto. Estude com calma:

```python
totais = {}
for lancamento in despesas:
    categoria = lancamento["categoria"]
    totais[categoria] = totais.get(categoria, 0) + lancamento["valor"]

# resultado: {"Alimentação": 850.0, "Transporte": 320.0}
```

O `.get(categoria, 0)` é o truque: se a categoria ainda não existe no dicionário,
ele devolve `0` em vez de quebrar.

---

## Exemplo de uso

```
=== CONTROLE DE DESPESAS ===
Mês: 08/2026

Data        Descrição              Categoria      Valor
04/08/2026  Salário                Receita        + R$ 5.000,00
04/08/2026  Supermercado           Alimentação    -   R$ 620,00
05/08/2026  Uber                   Transporte     -    R$ 45,00
06/08/2026  Aluguel                Moradia        - R$ 1.800,00

Receitas:  R$ 5.000,00
Despesas:  R$ 2.465,00
SALDO:     R$ 2.535,00

=== POR CATEGORIA ===
Moradia        R$ 1.800,00   73.0%  ████████████████████
Alimentação    R$   620,00   25.2%  ███████
Transporte     R$    45,00    1.8%  █

Maior despesa: Aluguel (R$ 1.800,00)
⚠ Alimentação estourou o orçamento de R$ 500,00 em R$ 120,00
```

---

## Formato do `despesas.json`

```json
[
  {
    "data": "04/08/2026",
    "descricao": "Supermercado",
    "valor": 620.00,
    "categoria": "Alimentação",
    "tipo": "despesa"
  }
]
```

---

## Conceitos que você vai praticar

- Agrupamento com dicionário (`.get()` com valor padrão)
- Filtro por período usando strings de data
- Percentuais e totais
- Gráfico de barras em texto
- Ordenação de dicionários por valor

---

## Dicas

```python
# filtrar por mês (data no formato dd/mm/aaaa)
def do_mes(lancamentos, mes, ano):
    return [l for l in lancamentos if l["data"][3:5] == mes and l["data"][6:] == ano]

# somar por tipo
receitas = sum(l["valor"] for l in mes_atual if l["tipo"] == "receita")
despesas = sum(l["valor"] for l in mes_atual if l["tipo"] == "despesa")

# ordenar categorias da maior para a menor
ordenadas = sorted(totais.items(), key=lambda item: item[1], reverse=True)

# barra de progresso em texto
percentual = valor / total * 100
barra = "█" * int(percentual / 5)

# maior despesa
maior = max(despesas_do_mes, key=lambda l: l["valor"])
```

---

## Desafios extras

- [ ] Usar `datetime` de verdade em vez de comparar strings de data
- [ ] Relatório anual: uma linha por mês com receitas, despesas e saldo
- [ ] Média de gastos por categoria nos últimos 3 meses
- [ ] Despesas recorrentes lançadas automaticamente todo mês
- [ ] Exportar o relatório mensal para CSV
- [ ] Projeção: no ritmo atual, quanto você vai gastar até o fim do mês?
