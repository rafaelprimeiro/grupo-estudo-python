# Projeto 05 — Extrair Dados de PDFs

**Dificuldade:** ⭐⭐⭐⭐☆
**Arquivos sugeridos:** `extrator.py`, `pdfs/`

---

## Objetivo

Ler PDFs, extrair texto e tabelas, e transformar em dados estruturados (CSV/Excel).

Este é o projeto mais imprevisível do módulo — e por isso o mais educativo.
PDF não foi feito para ser lido por programas: ele descreve **como desenhar** a página,
não o que ela significa. Você vai aprender a lidar com dados bagunçados, que é a realidade
da maior parte do trabalho com dados.

---

## As bibliotecas

```bash
pip install pypdf pdfplumber
```

| Biblioteca | Melhor para |
|------------|-------------|
| **`pypdf`** | Operações no arquivo: juntar, separar, girar, proteger com senha, ler metadados |
| **`pdfplumber`** | Extrair texto e **tabelas** com precisão, saber a posição de cada palavra |

> Se o PDF for um **scan** (foto de papel), nenhuma das duas funciona: não há texto,
> só imagem. Aí você precisa de OCR (`pytesseract`) — está nos desafios extras.

---

## Requisitos

- [ ] Extrair todo o texto de um PDF
- [ ] Extrair texto de uma página específica
- [ ] Extrair tabelas e salvar em CSV
- [ ] Ler os metadados (autor, título, data de criação, número de páginas)
- [ ] Buscar uma palavra e informar em quais páginas ela aparece
- [ ] Extrair campos específicos com expressões regulares (CNPJ, valor, data, número da nota)
- [ ] Processar uma pasta inteira de PDFs em lote
- [ ] Gerar uma planilha consolidada com os dados de todos
- [ ] Detectar e avisar quando o PDF não tem texto extraível (é imagem)

---

## Extraindo texto

```python
import pdfplumber

with pdfplumber.open("documento.pdf") as pdf:
    print(f"{len(pdf.pages)} páginas")

    # uma página
    texto = pdf.pages[0].extract_text()

    # o documento inteiro
    tudo = "\n".join(p.extract_text() or "" for p in pdf.pages)

    if not tudo.strip():
        print("⚠ Este PDF parece ser digitalizado (imagem). Precisa de OCR.")
```

## Extraindo tabelas

```python
import csv

with pdfplumber.open("relatorio.pdf") as pdf:
    for numero, pagina in enumerate(pdf.pages, start=1):
        for indice, tabela in enumerate(pagina.extract_tables(), start=1):
            arquivo = f"tabela_p{numero}_{indice}.csv"
            with open(arquivo, "w", newline="", encoding="utf-8") as f:
                csv.writer(f).writerows(tabela)
            print(f"✓ {arquivo} ({len(tabela)} linhas)")
```

## Extraindo campos com regex

O caso mais comum na vida real: você tem 200 notas fiscais em PDF e precisa dos valores numa planilha.

```python
import re

PADROES = {
    "cnpj":      r"\d{2}\.\d{3}\.\d{3}/\d{4}-\d{2}",
    "cpf":       r"\d{3}\.\d{3}\.\d{3}-\d{2}",
    "valor":     r"R\$\s*([\d.]+,\d{2})",
    "data":      r"\d{2}/\d{2}/\d{4}",
    "nota":      r"N[º°]\s*(\d+)",
    "email":     r"[\w.+-]+@[\w-]+\.[\w.]+",
}

def extrair_campos(texto):
    resultado = {}
    for campo, padrao in PADROES.items():
        achados = re.findall(padrao, texto)
        resultado[campo] = achados[0] if achados else None
    return resultado


def valor_para_float(texto):
    """'1.234,56' -> 1234.56"""
    return float(texto.replace(".", "").replace(",", "."))
```

## Manipulando arquivos com pypdf

```python
from pypdf import PdfReader, PdfWriter

leitor = PdfReader("documento.pdf")
print(leitor.metadata.title, leitor.metadata.author, len(leitor.pages))

# juntar PDFs
escritor = PdfWriter()
for arquivo in ["parte1.pdf", "parte2.pdf"]:
    for pagina in PdfReader(arquivo).pages:
        escritor.add_page(pagina)
escritor.write("completo.pdf")

# separar páginas
for i, pagina in enumerate(leitor.pages, start=1):
    saida = PdfWriter()
    saida.add_page(pagina)
    saida.write(f"pagina_{i:03d}.pdf")

# PDF protegido por senha
if leitor.is_encrypted:
    leitor.decrypt("senha")
```

---

## Exemplo de uso

```
=== EXTRATOR DE PDFs ===
Pasta: ./notas_fiscais/ (37 arquivos)

[1/37] NF_001234.pdf .......... ✓ CNPJ 12.345.678/0001-90 | R$ 1.250,00 | 15/07/2026
[2/37] NF_001235.pdf .......... ✓ CNPJ 98.765.432/0001-10 | R$   890,50 | 16/07/2026
[3/37] NF_001236_scan.pdf ..... ⚠ sem texto extraível (PDF digitalizado)
[4/37] NF_001237.pdf .......... ✓ CNPJ 12.345.678/0001-90 | R$ 3.400,00 | 18/07/2026
...

--- RESUMO ---
Processados com sucesso: 34
Sem texto (precisam de OCR): 2
Erro de leitura: 1

Valor total extraído: R$ 87.340,50
Fornecedores distintos: 12
Período: 01/07/2026 a 31/07/2026

✓ Planilha gerada: notas_consolidadas.xlsx
✓ Log de erros: erros_extracao.txt
```

---

## Conceitos que você vai praticar

- `pdfplumber` e `pypdf`
- Expressões regulares (`re.findall`, `re.search`, grupos de captura)
- Processamento em lote com relatório de falhas
- Dados sujos: normalizar valores, datas e espaços
- Integração PDF → CSV/Excel
- Falhar com elegância (um PDF ruim não pode derrubar os outros 36)

---

## Dicas

```python
# limpar texto extraído (PDFs vêm com espaços e quebras estranhas)
texto = re.sub(r"\s+", " ", texto).strip()

# processar em lote sem quebrar no primeiro erro
from pathlib import Path

resultados, erros = [], []
for pdf in Path("notas_fiscais").glob("*.pdf"):
    try:
        resultados.append(processar(pdf))
    except Exception as e:
        erros.append((pdf.name, str(e)))
        continue

# testar regex antes: use regex101.com com o "flavor" Python
```

---

## Desafios extras

- [ ] OCR para PDFs digitalizados: `pip install pytesseract pdf2image` (precisa instalar o Tesseract no sistema)
- [ ] Extrair as imagens embutidas no PDF
- [ ] Gerar PDFs do zero com `reportlab` ou `fpdf2`
- [ ] Preencher formulários PDF programaticamente
- [ ] Comparar dois PDFs e destacar as diferenças de texto
- [ ] Ler extratos bancários em PDF e alimentar o [controle financeiro](../../05-banco-de-dados/03-controle-financeiro-postgres/)
- [ ] Boletos: extrair a linha digitável e validar os dígitos verificadores
