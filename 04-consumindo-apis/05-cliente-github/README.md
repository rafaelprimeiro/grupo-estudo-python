# Projeto — Cliente da API do GitHub

**Dificuldade:** ⭐⭐⭐⭐☆
**Arquivo sugerido:** `github_cli.py`
**API:** [GitHub REST API](https://docs.github.com/pt/rest) — funciona sem chave, mas com limite baixo

---

## Objetivo

O projeto mais completo do módulo. Consultar perfis, repositórios, issues e estatísticas de linguagens
do GitHub — com **autenticação, paginação e requisições assíncronas com `httpx`**.

---

## Antes de começar

Sem autenticação você tem **60 requisições por hora**. Com um token, **5.000**.
Crie um token em: GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic).
Para dados públicos, não marque nenhum escopo — um token sem permissões já resolve.

```
GITHUB_TOKEN=ghp_seu_token_aqui
```

```python
headers = {
    "Accept": "application/vnd.github+json",
    "Authorization": f"Bearer {TOKEN}",     # só se o token existir
}
```

---

## Requisitos

- [ ] Buscar o perfil de um usuário: nome, bio, seguidores, repos públicos, data de criação
- [ ] Listar os repositórios do usuário, ordenados por estrelas
- [ ] **Paginação:** buscar todos os repositórios, não só os 30 da primeira página
- [ ] Mostrar as linguagens mais usadas, com percentual
- [ ] Ver as issues abertas de um repositório específico
- [ ] Mostrar quantas requisições ainda restam no seu limite (`X-RateLimit-Remaining`)
- [ ] Tratar usuário inexistente (404) e limite estourado (403)
- [ ] **Refazer a busca de linguagens com `httpx` assíncrono** e comparar o tempo

---

## Os endpoints

```
GET https://api.github.com/users/{usuario}
GET https://api.github.com/users/{usuario}/repos?per_page=100&page=1&sort=updated
GET https://api.github.com/repos/{dono}/{repo}
GET https://api.github.com/repos/{dono}/{repo}/languages
GET https://api.github.com/repos/{dono}/{repo}/issues?state=open
GET https://api.github.com/rate_limit
```

---

## Paginação — o conceito novo deste projeto

A API devolve no máximo 100 itens por vez. Para pegar tudo, você repete a requisição
aumentando o `page` até vir uma página vazia:

```python
def todos_os_repos(usuario):
    repos = []
    pagina = 1
    while True:
        r = requests.get(
            f"https://api.github.com/users/{usuario}/repos",
            params={"per_page": 100, "page": pagina},
            headers=HEADERS,
            timeout=10,
        )
        r.raise_for_status()
        lote = r.json()
        if not lote:              # página vazia = acabou
            break
        repos.extend(lote)
        pagina += 1
    return repos
```

---

## httpx assíncrono — o outro conceito novo

Buscar as linguagens de 50 repositórios é 50 requisições. Uma de cada vez leva uns 30 segundos.
Todas ao mesmo tempo levam 2.

```python
import asyncio
import httpx

async def linguagens_de_todos(repos):
    async with httpx.AsyncClient(headers=HEADERS, timeout=10) as cliente:
        tarefas = [cliente.get(r["languages_url"]) for r in repos]
        respostas = await asyncio.gather(*tarefas)
    return [r.json() for r in respostas]


resultado = asyncio.run(linguagens_de_todos(repos))
```

> **Faça a versão síncrona com `requests` primeiro**, meça o tempo com `time.perf_counter()`,
> e só então reescreva com `httpx`. Ver o número cair de 30s para 2s ensina mais sobre
> programação assíncrona do que qualquer explicação.

---

## Exemplo de uso

```
=== CLIENTE GITHUB ===
Requisições restantes: 4.987/5.000

Usuário: torvalds

╔══════════════════════════════════════════════╗
║  Linus Torvalds  (@torvalds)                 ║
║  Criador do Linux e do Git                   ║
║                                              ║
║  📍 Portland, OR                             ║
║  👥 234.156 seguidores  ·  0 seguindo        ║
║  📦 8 repositórios públicos                  ║
║  📅 no GitHub desde set/2011                 ║
╚══════════════════════════════════════════════╝

--- REPOSITÓRIOS (por estrelas) ---
⭐ 189.234  linux         C        Linux kernel source tree
⭐   6.012  subsurface    C        Dive log program
⭐   1.845  test-tlb      C        Simple TLB benchmark

--- LINGUAGENS MAIS USADAS ---
C           ████████████████████  87.3%
Assembly    ██                     6.1%
Shell       █                      3.2%
Makefile    █                      2.1%
Outras                             1.3%

Buscando linguagens de 8 repositórios...
  requests (síncrono):  4.82s
  httpx (assíncrono):   0.71s   ← 6.8x mais rápido
```

---

## Conceitos que você vai praticar

- Autenticação por token (header `Authorization`)
- Paginação de resultados
- Headers de resposta (`X-RateLimit-Remaining`)
- `httpx` + `asyncio` + `asyncio.gather()`
- Medir e comparar performance
- Agregação de dados (somar bytes por linguagem e calcular percentuais)

---

## Dicas

```python
# ler headers da resposta
restantes = resposta.headers.get("X-RateLimit-Remaining")

# token opcional: funciona com e sem
HEADERS = {"Accept": "application/vnd.github+json"}
if TOKEN:
    HEADERS["Authorization"] = f"Bearer {TOKEN}"

# somar linguagens de vários repos (vem em bytes)
from collections import Counter
total = Counter()
for langs in resultados:
    total.update(langs)

soma = sum(total.values())
for lingua, bytes_ in total.most_common(5):
    print(f"{lingua:<12} {bytes_ / soma * 100:.1f}%")

# medir tempo
import time
inicio = time.perf_counter()
# ... código ...
print(f"{time.perf_counter() - inicio:.2f}s")
```

---

## Desafios extras

- [ ] Comparar dois usuários lado a lado
- [ ] Gráfico de commits por mês no último ano (endpoint `/stats/commit_activity`)
- [ ] Listar os repositórios que você marcou com estrela
- [ ] Buscar repositórios por tema: `/search/repositories?q=topic:python&sort=stars`
- [ ] Exportar o relatório completo de um usuário para Markdown
- [ ] Cache em disco com validade de 1 hora, para não gastar o rate limit à toa
- [ ] Transformar tudo num CLI de verdade usando `argparse`: `python github_cli.py perfil torvalds`
