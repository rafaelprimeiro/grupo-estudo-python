# Projeto 02 — Organizar a Pasta de Downloads

**Dificuldade:** ⭐⭐⭐☆☆
**Arquivo sugerido:** `organizador.py`

---

## Objetivo

Aquele script que todo mundo quer ter: varre a pasta de downloads e distribui os arquivos
em subpastas por tipo (Imagens, Documentos, Vídeos, Instaladores...).

---

## Requisitos

- [ ] Mapear extensões para categorias
- [ ] Criar as subpastas automaticamente, só quando houver arquivo para elas
- [ ] Mover cada arquivo para a pasta certa
- [ ] Arquivos de extensão desconhecida vão para `Outros`
- [ ] Nunca sobrescrever: se já existe, adicionar `_1`, `_2`
- [ ] Ignorar arquivos temporários (`.part`, `.crdownload`, `.tmp`) e arquivos ocultos
- [ ] Modo simulação obrigatório antes da execução real
- [ ] Relatório final: quantos arquivos, quanto espaço, por categoria
- [ ] **Não** mexer nas subpastas que o próprio script criou (senão ele se embaralha)

---

## O mapa de categorias

```python
CATEGORIAS = {
    "Imagens":      {".jpg", ".jpeg", ".png", ".gif", ".webp", ".svg", ".heic", ".bmp"},
    "Documentos":   {".pdf", ".docx", ".doc", ".txt", ".odt", ".rtf", ".md", ".epub"},
    "Planilhas":    {".xlsx", ".xls", ".csv", ".ods"},
    "Apresentacoes":{".pptx", ".ppt", ".odp"},
    "Videos":       {".mp4", ".mkv", ".avi", ".mov", ".webm"},
    "Audio":        {".mp3", ".wav", ".flac", ".m4a", ".ogg"},
    "Compactados":  {".zip", ".rar", ".7z", ".tar", ".gz"},
    "Instaladores": {".dmg", ".pkg", ".exe", ".msi", ".deb", ".appimage"},
    "Codigo":       {".py", ".js", ".html", ".css", ".json", ".sql", ".sh"},
}

def categoria_de(arquivo: Path) -> str:
    ext = arquivo.suffix.lower()
    for categoria, extensoes in CATEGORIAS.items():
        if ext in extensoes:
            return categoria
    return "Outros"
```

---

## O laço principal

```python
import shutil
from pathlib import Path

IGNORAR = {".part", ".crdownload", ".tmp", ".download"}

def organizar(pasta: Path, simulacao=True):
    categorias_criadas = set(CATEGORIAS) | {"Outros"}
    relatorio = {}

    for arquivo in pasta.iterdir():
        if arquivo.is_dir():
            continue                                   # não mexe em pastas
        if arquivo.name.startswith("."):
            continue                                   # arquivos ocultos
        if arquivo.suffix.lower() in IGNORAR:
            continue                                   # downloads em andamento

        categoria = categoria_de(arquivo)
        destino_pasta = pasta / categoria
        destino = nome_livre(destino_pasta / arquivo.name)

        if simulacao:
            print(f"[SIM] {arquivo.name:<45} → {categoria}/")
        else:
            destino_pasta.mkdir(exist_ok=True)
            shutil.move(str(arquivo), str(destino))

        relatorio.setdefault(categoria, []).append(arquivo)

    return relatorio
```

> Use `shutil.move()` em vez de `rename()`: o `rename` falha ao mover entre discos diferentes,
> o `move` funciona sempre.

---

## Exemplo de uso

```
=== ORGANIZADOR DE DOWNLOADS ===
Pasta: /Users/ana/Downloads
47 arquivos encontrados

[SIM] contrato_assinado.pdf                    → Documentos/
[SIM] print da tela.png                        → Imagens/
[SIM] planilha_orcamento.xlsx                  → Planilhas/
[SIM] Docker.dmg                               → Instaladores/
[SIM] arquivo_estranho.xyz                     → Outros/
[SIM] video-aula-python.mp4                    → Videos/
...

--- RESUMO DA SIMULAÇÃO ---
Documentos      14 arquivos    82,4 MB
Imagens         12 arquivos    24,1 MB
Instaladores     6 arquivos   1,2 GB
Planilhas        5 arquivos     3,8 MB
Videos           4 arquivos   890,2 MB
Compactados      3 arquivos   145,0 MB
Outros           3 arquivos     2,1 MB

Total: 47 arquivos | 2,3 GB
Ignorados: 2 (downloads em andamento)

Executar de verdade? (digite SIM): SIM
✓ 47 arquivos organizados em 7 pastas.
```

---

## Conceitos que você vai praticar

- `pathlib.iterdir()` e `is_dir()`
- `shutil.move()`
- Dicionário mapeando extensão → categoria
- Conjuntos (`set`) para busca rápida de extensão
- Formatação de tamanho de arquivo
- Casos de borda: arquivos ocultos, temporários, duplicados

---

## Dicas

```python
# tamanho legível
def formatar_tamanho(bytes_):
    for unidade in ["B", "KB", "MB", "GB"]:
        if bytes_ < 1024:
            return f"{bytes_:.1f} {unidade}"
        bytes_ /= 1024
    return f"{bytes_:.1f} TB"

# organizar por data em vez de tipo: Downloads/2026/08/
data = datetime.fromtimestamp(arquivo.stat().st_mtime)
destino = pasta / str(data.year) / f"{data.month:02d}"
```

---

## Desafios extras

- [ ] Organizar por ano/mês dentro de cada categoria
- [ ] Arquivar em `_Antigos` o que não é acessado há mais de 6 meses (`st_atime`)
- [ ] Encontrar e listar arquivos duplicados por hash do conteúdo
- [ ] Configuração externa: ler o mapa de categorias de um `config.json`
- [ ] Modo "vigia": rodar a cada 30 segundos e organizar o que for chegando (biblioteca `watchdog`)
- [ ] Agendar a execução diária com `cron` (macOS/Linux) ou Agendador de Tarefas (Windows)
- [ ] Notificação no sistema ao terminar (`osascript` no macOS, `plyer` multiplataforma)
