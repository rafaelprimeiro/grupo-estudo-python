# Projeto 03 — Ler e Gerar Planilhas Excel

**Dificuldade:** ⭐⭐⭐☆☆
**Arquivos sugeridos:** `planilhas.py`, `vendas.xlsx`, `relatorio.xlsx`

---

## Objetivo

Ler dados de uma planilha, processar e gerar um relatório novo — formatado, com fórmulas e gráfico.
É provavelmente a automação mais pedida no mundo corporativo.

Você vai fazer o **mesmo processamento duas vezes**: com `openpyxl` e com `pandas`.
Comparar os dois códigos é a melhor forma de entender quando usar cada um.

---

## Requisitos

- [ ] Gerar uma planilha de exemplo com 100+ linhas de vendas (não peça dados prontos — crie você)
- [ ] Ler a planilha e mostrar um resumo
- [ ] Total de vendas, ticket médio, produto mais vendido, melhor vendedor
- [ ] Agrupar por mês e por categoria
- [ ] Gerar uma planilha de relatório com abas separadas
- [ ] Formatar: cabeçalho em negrito com cor, colunas ajustadas, valores em R$
- [ ] Adicionar uma fórmula de soma na última linha
- [ ] Inserir um gráfico de barras
- [ ] Refazer todo o processamento com `pandas` e comparar

---

## A planilha de exemplo

Gere você mesmo, com dados aleatórios:

| data | vendedor | produto | categoria | quantidade | valor_unitario | total |
|------|----------|---------|-----------|-----------|----------------|-------|
| 2026-01-15 | Ana | Teclado | Periféricos | 2 | 250.00 | 500.00 |
| 2026-01-16 | Bruno | Monitor | Monitores | 1 | 900.00 | 900.00 |

```python
import random
from datetime import date, timedelta
from openpyxl import Workbook

VENDEDORES = ["Ana", "Bruno", "Carla", "Diego"]
PRODUTOS = [
    ("Teclado", "Periféricos", 250.0),
    ("Mouse", "Periféricos", 90.0),
    ("Monitor 24", "Monitores", 900.0),
    ("Notebook", "Computadores", 4200.0),
    ("Headset", "Áudio", 320.0),
]

wb = Workbook()
ws = wb.active
ws.title = "Vendas"
ws.append(["data", "vendedor", "produto", "categoria", "quantidade", "valor_unitario", "total"])

inicio = date(2026, 1, 1)
for _ in range(150):
    nome, categoria, preco = random.choice(PRODUTOS)
    qtd = random.randint(1, 5)
    dia = inicio + timedelta(days=random.randint(0, 210))
    ws.append([dia, random.choice(VENDEDORES), nome, categoria, qtd, preco, qtd * preco])

wb.save("vendas.xlsx")
```

---

## Lendo com openpyxl

```python
from openpyxl import load_workbook

wb = load_workbook("vendas.xlsx", data_only=True)   # data_only: valor, não a fórmula
ws = wb["Vendas"]

# primeira linha é o cabeçalho
cabecalho = [c.value for c in ws[1]]

vendas = []
for linha in ws.iter_rows(min_row=2, values_only=True):
    vendas.append(dict(zip(cabecalho, linha)))

total = sum(v["total"] for v in vendas)
print(f"Total de vendas: R$ {total:,.2f}")
```

---

## Gerando o relatório formatado

```python
from openpyxl import Workbook
from openpyxl.styles import Font, PatternFill, Alignment
from openpyxl.utils import get_column_letter
from openpyxl.chart import BarChart, Reference

wb = Workbook()
ws = wb.active
ws.title = "Resumo"

ws.append(["Categoria", "Quantidade", "Faturamento"])

# formatar o cabeçalho
azul = PatternFill(start_color="1F4E78", end_color="1F4E78", fill_type="solid")
for celula in ws[1]:
    celula.font = Font(bold=True, color="FFFFFF")
    celula.fill = azul
    celula.alignment = Alignment(horizontal="center")

for categoria, dados in resumo.items():
    ws.append([categoria, dados["qtd"], dados["total"]])

# formato de moeda
for linha in ws.iter_rows(min_row=2, min_col=3, max_col=3):
    for celula in linha:
        celula.number_format = 'R$ #,##0.00'

# fórmula de total
ultima = ws.max_row + 1
ws.cell(row=ultima, column=1, value="TOTAL").font = Font(bold=True)
ws.cell(row=ultima, column=3, value=f"=SUM(C2:C{ws.max_row})").number_format = 'R$ #,##0.00'

# largura das colunas
for coluna in ws.columns:
    largura = max(len(str(c.value or "")) for c in coluna) + 2
    ws.column_dimensions[get_column_letter(coluna[0].column)].width = largura

# gráfico
grafico = BarChart()
grafico.title = "Faturamento por categoria"
grafico.add_data(Reference(ws, min_col=3, min_row=1, max_row=ws.max_row - 1), titles_from_data=True)
grafico.set_categories(Reference(ws, min_col=1, min_row=2, max_row=ws.max_row - 1))
ws.add_chart(grafico, "E2")

wb.save("relatorio.xlsx")
```

---

## O mesmo com pandas

```python
import pandas as pd

df = pd.read_excel("vendas.xlsx")

print(df.head())
print(df.describe())

# tudo que você fez com laços, em uma linha cada
por_categoria = df.groupby("categoria")["total"].agg(["sum", "count", "mean"])
por_vendedor  = df.groupby("vendedor")["total"].sum().sort_values(ascending=False)

df["mes"] = pd.to_datetime(df["data"]).dt.to_period("M")
por_mes = df.groupby("mes")["total"].sum()

# escrever várias abas de uma vez
with pd.ExcelWriter("relatorio_pandas.xlsx", engine="openpyxl") as writer:
    df.to_excel(writer, sheet_name="Dados", index=False)
    por_categoria.to_excel(writer, sheet_name="Por categoria")
    por_vendedor.to_excel(writer, sheet_name="Por vendedor")
    por_mes.to_excel(writer, sheet_name="Por mês")
```

### Quando usar cada um

| Situação | Use |
|----------|-----|
| Analisar, agrupar e cruzar dados | **pandas** |
| Ler/escrever milhares de linhas rapidamente | **pandas** |
| Formatar células, cores, fórmulas, gráficos | **openpyxl** |
| Editar uma planilha existente sem destruir a formatação | **openpyxl** |
| Planilha com layout maluco (cabeçalho na linha 7, células mescladas) | **openpyxl** |

Na prática, o combo mais usado é: **pandas para calcular, openpyxl para formatar a saída.**

---

## Exemplo de uso

```
=== ANALISADOR DE VENDAS ===
Arquivo: vendas.xlsx | 150 registros | jan/2026 a jul/2026

RESUMO GERAL
Faturamento total:  R$ 487.320,00
Ticket médio:       R$   3.248,80
Total de itens:     432 unidades

TOP VENDEDORES
1. Carla      R$ 142.850,00   (29.3%)
2. Ana        R$ 128.400,00   (26.3%)
3. Diego      R$ 118.070,00   (24.2%)
4. Bruno      R$  98.000,00   (20.1%)

POR CATEGORIA
Computadores    R$ 302.400,00   ████████████████
Monitores       R$  95.400,00   █████
Periféricos     R$  52.320,00   ███
Áudio           R$  37.200,00   ██

MELHOR MÊS: março/2026 (R$ 89.400,00)

✓ Relatório gerado: relatorio.xlsx (4 abas, 1 gráfico)
```

---

## Conceitos que você vai praticar

- `openpyxl`: `load_workbook`, `iter_rows`, estilos, `number_format`, gráficos
- `pandas`: `read_excel`, `groupby`, `agg`, `ExcelWriter`
- Agregação de dados tabulares
- Formatação condicional e visual
- Comparação prática entre duas abordagens

---

## Desafios extras

- [ ] Formatação condicional: pintar de vermelho as vendas abaixo da meta
- [ ] Consolidar várias planilhas de vendedores diferentes num arquivo só
- [ ] Ler um CSV do banco e gerar o Excel formatado
- [ ] Tabela dinâmica com `pd.pivot_table()`
- [ ] Gerar um PDF do relatório
- [ ] Enviar o relatório por e-mail automaticamente — integra com o [projeto 04](../04-enviar-emails/)
- [ ] Detectar e reportar linhas com dados inválidos (valor negativo, data futura, campo vazio)
