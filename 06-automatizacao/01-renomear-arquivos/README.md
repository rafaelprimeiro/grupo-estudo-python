# Projeto 01 — Renomear Arquivos em Lote

**Dificuldade:** ⭐⭐☆☆☆
**Arquivo sugerido:** `renomear.py`

---

## Objetivo

Renomear vários arquivos de uma vez seguindo um padrão: numerar, trocar texto,
padronizar maiúsculas, adicionar data.

Comece por aqui: é o projeto que estabelece o **padrão de segurança** que você vai usar
em todo o módulo.

---

## Requisitos

- [ ] Receber a pasta e o filtro de extensão (ex: só `.jpg`)
- [ ] **Modo simulação ligado por padrão** — mostra o que faria e não faz nada
- [ ] Pedir confirmação explícita antes de renomear de verdade
- [ ] Numeração sequencial com zeros à esquerda: `foto_001.jpg`, `foto_002.jpg`
- [ ] Substituir um texto por outro no nome
- [ ] Padronizar: minúsculas, espaços viram `_`, remover acentos
- [ ] Adicionar prefixo ou sufixo (inclusive a data de modificação do arquivo)
- [ ] Nunca sobrescrever um arquivo existente
- [ ] Gerar um log em CSV do que foi renomeado (para poder desfazer!)

---

## O padrão de segurança

```python
from pathlib import Path

def renomear_em_lote(pasta: Path, extensao: str, simulacao: bool = True):
    arquivos = sorted(pasta.glob(f"*{extensao}"))

    if not arquivos:
        print("Nenhum arquivo encontrado com esse filtro.")
        return

    planejado = []
    for i, arquivo in enumerate(arquivos, start=1):
        novo_nome = f"foto_{i:03d}{arquivo.suffix.lower()}"
        destino = arquivo.with_name(novo_nome)
        planejado.append((arquivo, destino))

    # 1. MOSTRAR o plano
    print(f"\n{len(planejado)} arquivo(s) serão renomeados:\n")
    for origem, destino in planejado:
        marca = "⚠ JÁ EXISTE" if destino.exists() and destino != origem else ""
        print(f"  {origem.name:<40} → {destino.name}  {marca}")

    # 2. Em simulação, para aqui
    if simulacao:
        print("\n[MODO SIMULAÇÃO] Nada foi alterado.")
        return

    # 3. Confirmar
    if input("\nConfirma? (digite SIM): ") != "SIM":
        print("Cancelado.")
        return

    # 4. Executar
    for origem, destino in planejado:
        origem.rename(nome_livre(destino))
```

> Repare na ordem: **planejar tudo → mostrar → confirmar → executar.**
> Nunca renomeie dentro do mesmo laço em que você decide o nome — se der erro no meio,
> você fica com metade renomeada e nenhuma forma de saber onde parou.

---

## Exemplo de uso

```
=== RENOMEADOR EM LOTE ===
Pasta: /Users/ana/Fotos/viagem
Extensão: .jpg
Padrão: (1) numerar (2) substituir texto (3) padronizar (4) adicionar data

Opção: 1
Prefixo: viagem_
Começar em: 1

12 arquivo(s) serão renomeados:

  IMG_20260715_101233.jpg              → viagem_001.jpg
  IMG_20260715_101547.jpg              → viagem_002.jpg
  WhatsApp Image 2026-07-15 at 10.jpg  → viagem_003.jpg
  ...

[MODO SIMULAÇÃO] Nada foi alterado.

Executar de verdade? (s/n): s
Confirma? (digite SIM): SIM

✓ 12 arquivos renomeados.
Log salvo em renomeacoes_20260804_0930.csv
```

---

## Conceitos que você vai praticar

- `pathlib`: `glob()`, `with_name()`, `with_stem()`, `rename()`
- Formatação com zeros à esquerda: `f"{i:03d}"`
- Padrão planejar-mostrar-confirmar-executar
- Log em CSV
- `unicodedata` para remover acentos

---

## Dicas

```python
# remover acentos
import unicodedata, re

def limpar(nome: str) -> str:
    sem_acento = unicodedata.normalize("NFKD", nome).encode("ascii", "ignore").decode()
    return re.sub(r"[^\w.-]+", "_", sem_acento).lower()

# data de modificação do arquivo
from datetime import datetime
data = datetime.fromtimestamp(arquivo.stat().st_mtime).strftime("%Y-%m-%d")

# ordenar numericamente (foto2 antes de foto10)
import re
arquivos = sorted(pasta.glob("*.jpg"),
                  key=lambda p: [int(t) if t.isdigit() else t.lower()
                                 for t in re.split(r"(\d+)", p.stem)])
```

---

## Desafios extras

- [ ] **Desfazer:** script que lê o CSV de log e reverte os nomes
- [ ] Renomear recursivamente em subpastas (`rglob`)
- [ ] Usar expressões regulares para o padrão de busca
- [ ] Ler a data real da foto nos metadados EXIF (biblioteca `Pillow`)
- [ ] Detectar duplicatas comparando o hash do conteúdo (`hashlib.md5`)
- [ ] Transformar em CLI com `argparse`: `python renomear.py ~/Fotos --ext .jpg --prefixo viagem --executar`
