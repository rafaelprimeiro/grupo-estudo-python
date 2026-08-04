# Módulo 06 — Automatização

**Tempo estimado:** 1 a 2 semanas
**Objetivo:** fazer o computador cuidar das tarefas chatas.

Este é o módulo com o melhor retorno prático imediato. Ao final dele você vai ter scripts
que economizam tempo de verdade no seu dia — e essa é a hora em que amigos e colegas começam
a te pedir ajuda com "aquela planilha".

---

## Bibliotecas do módulo

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install openpyxl pandas python-docx pypdf pdfplumber
pip freeze > requirements.txt
```

| Biblioteca | Para quê |
|------------|----------|
| **`pathlib`** | Manipular arquivos e pastas (já vem com o Python) |
| **`shutil`** | Copiar e mover arquivos (já vem com o Python) |
| **`openpyxl`** | Ler e escrever `.xlsx` preservando formatação |
| **`pandas`** | Análise de dados tabulares em escala |
| **`python-docx`** | Gerar e ler documentos `.docx` |
| **`pypdf` / `pdfplumber`** | Extrair texto e tabelas de PDFs |
| **`smtplib`** | Enviar e-mails (já vem com o Python) |

---

## `pathlib` — o básico que se repete em todo projeto

Esqueça `os.path`. O `pathlib` é mais legível e funciona igual em Windows, macOS e Linux.

```python
from pathlib import Path

pasta = Path.home() / "Downloads"       # o / monta o caminho

# listar
for arquivo in pasta.iterdir():
    print(arquivo.name)

# só os PDFs, inclusive em subpastas
for pdf in pasta.rglob("*.pdf"):
    print(pdf)

# partes de um caminho
arquivo = Path("/Users/ana/Downloads/relatorio_2026.pdf")
arquivo.name        # relatorio_2026.pdf
arquivo.stem        # relatorio_2026
arquivo.suffix      # .pdf
arquivo.parent      # /Users/ana/Downloads
arquivo.exists()    # True/False
arquivo.is_file()   # True
arquivo.stat().st_size   # tamanho em bytes

# criar pasta (sem erro se já existir)
(pasta / "PDFs").mkdir(parents=True, exist_ok=True)

# mover / renomear
arquivo.rename(pasta / "PDFs" / arquivo.name)

# ler e escrever texto
Path("nota.txt").write_text("olá", encoding="utf-8")
conteudo = Path("nota.txt").read_text(encoding="utf-8")
```

---

## ⚠ A regra de segurança deste módulo

Scripts de automação **mexem nos seus arquivos de verdade**. Um bug aqui não dá `Traceback` bonitinho —
ele apaga suas fotos.

Siga isto em **todos** os projetos:

1. **Sempre implemente o modo simulação (`dry-run`) primeiro.**
   O script mostra o que *faria*, sem fazer nada. Só depois de conferir a saída,
   você libera a execução real.

   ```python
   MODO_SIMULACAO = True

   if MODO_SIMULACAO:
       print(f"[SIMULAÇÃO] {origem.name} → {destino}")
   else:
       origem.rename(destino)
   ```

2. **Teste numa pasta de brinquedo.** Crie `~/teste_automacao` com arquivos descartáveis.
   Nunca aponte a primeira execução para `Downloads` ou `Documentos`.

3. **Nunca sobrescreva sem verificar.** `rename()` apaga o arquivo de destino silenciosamente
   no Linux e no macOS.

   ```python
   def nome_livre(destino: Path) -> Path:
       contador = 1
       novo = destino
       while novo.exists():
           novo = destino.with_stem(f"{destino.stem}_{contador}")
           contador += 1
       return novo
   ```

4. **Faça backup antes da primeira execução real.** Sempre.

---

## Ordem dos projetos

1. [Renomear arquivos em lote](01-renomear-arquivos/) — `pathlib` e o padrão dry-run
2. [Organizar a pasta de downloads](02-organizar-downloads/) — mover arquivos por tipo e data
3. [Ler planilhas Excel](03-ler-planilhas-excel/) — `openpyxl` e `pandas`
4. [Enviar e-mails automaticamente](04-enviar-emails/) — `smtplib`, anexos e mala direta
5. [Extrair dados de PDFs](05-extrair-dados-de-pdf/) — `pdfplumber` e texto não estruturado

---

## Checklist do módulo

- [ ] Projeto 01 — Renomear arquivos
- [ ] Projeto 02 — Organizar downloads
- [ ] Projeto 03 — Ler planilhas Excel
- [ ] Projeto 04 — Enviar e-mails
- [ ] Projeto 05 — Extrair dados de PDFs
- [ ] Todos os meus scripts têm modo simulação
- [ ] Testei tudo numa pasta descartável antes de rodar de verdade
- [ ] Nenhuma senha está escrita no código
- [ ] Automatizei pelo menos **uma tarefa real** do meu dia a dia

Quando terminar, siga para o [Módulo 07](../07-web/).
