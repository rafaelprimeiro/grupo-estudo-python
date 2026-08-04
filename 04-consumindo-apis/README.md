# Módulo 04 — Consumindo APIs

**Tempo estimado:** 1 a 2 semanas
**Objetivo:** buscar dados reais na internet.

Este costuma ser o módulo mais motivador de todos, porque o programa deixa de trabalhar
com dados inventados e passa a mostrar **informação de verdade**: a previsão do tempo da sua cidade,
o dólar de hoje, seus próprios repositórios do GitHub.

---

## O que é uma API, sem enrolação

Uma API é um endereço na internet que devolve **dados** em vez de uma página bonita.
Você faz uma requisição HTTP para uma URL e recebe um JSON de volta — aquele mesmo JSON
que você aprendeu a ler no [Módulo 02](../02-manipulacao-de-dados/).

```
Seu programa  ──── GET https://viacep.com.br/ws/01310100/json/ ────>  Servidor
              <──── {"logradouro": "Avenida Paulista", ...}  ────────
```

É só isso. O resto é detalhe.

---

## Instalando as bibliotecas

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\Activate.ps1
pip install requests httpx python-dotenv
pip freeze > requirements.txt
```

- **`requests`** — a biblioteca clássica, simples e onipresente. Comece por ela.
- **`httpx`** — API praticamente idêntica à do requests, mas suporta requisições assíncronas.
  Use no projeto 05 para sentir a diferença.
- **`python-dotenv`** — carrega chaves de API de um arquivo `.env` (nunca escreva chave no código!).

---

## O básico que você precisa saber

```python
import requests

resposta = requests.get("https://viacep.com.br/ws/01310100/json/", timeout=10)

print(resposta.status_code)   # 200 = deu certo
dados = resposta.json()       # transforma o JSON em dicionário Python
print(dados["logradouro"])    # Avenida Paulista
```

### Códigos de status que importam

| Código | Significado | O que fazer |
|--------|-------------|-------------|
| 200 | Deu certo | Seguir |
| 400 | Você mandou algo errado | Revisar os parâmetros |
| 401 / 403 | Chave de API inválida ou ausente | Conferir a autenticação |
| 404 | Não existe | Avisar o usuário |
| 429 | Você fez requisições demais | Esperar e tentar de novo |
| 500+ | O problema é no servidor deles | Tentar de novo mais tarde |

### O jeito certo de fazer uma requisição

```python
import requests

def buscar(url, params=None):
    try:
        resposta = requests.get(url, params=params, timeout=10)
        resposta.raise_for_status()        # levanta exceção se não for 2xx
        return resposta.json()
    except requests.Timeout:
        print("A requisição demorou demais.")
    except requests.HTTPError as e:
        print(f"Erro do servidor: {e.response.status_code}")
    except requests.ConnectionError:
        print("Sem conexão com a internet.")
    return None
```

Três regras que você deve seguir em **todos** os projetos deste módulo:

1. **Sempre use `timeout`.** Sem ele, seu programa pode travar para sempre.
2. **Sempre trate a falha.** A internet cai, a API sai do ar, o servidor demora. Isso é normal.
3. **Nunca confie no formato da resposta.** Use `.get()` em vez de `[]` para campos opcionais.

### Parâmetros de URL

Não monte a URL na mão com `+`. Use o `params`:

```python
# ERRADO — quebra com acentos e espaços
url = "https://api.exemplo.com/busca?cidade=" + cidade

# CERTO — o requests codifica tudo corretamente
requests.get("https://api.exemplo.com/busca", params={"cidade": cidade})
```

### Guardando chaves de API com segurança

Crie um arquivo `.env` (que **nunca** vai para o Git — já está no `.gitignore`):

```
OPENWEATHER_API_KEY=abc123suachaveaqui
```

E leia assim:

```python
import os
from dotenv import load_dotenv

load_dotenv()
CHAVE = os.getenv("OPENWEATHER_API_KEY")

if not CHAVE:
    raise SystemExit("Defina OPENWEATHER_API_KEY no arquivo .env")
```

> **Chave de API é senha.** Se você comitar uma chave no GitHub, robôs a encontram em minutos.
> Use o `.env.example` na raiz deste repositório como modelo.

---

## Ordem dos projetos

1. [Buscar CEP](02-buscar-cep/) — comece por aqui: **não precisa de chave**, é o mais simples
2. [Cotação de moedas](04-cotacao-de-moedas/) — também sem chave, e refaz um projeto do Módulo 01
3. [Previsão do tempo](01-previsao-do-tempo/) — primeira API com chave
4. [Buscar filmes](03-buscar-filmes/) — busca com múltiplos resultados
5. [Cliente da API do GitHub](05-cliente-github/) — autenticação, paginação e `httpx`

> A numeração das pastas segue a grade original, mas **a ordem recomendada é a de cima**:
> começar pelas APIs sem cadastro tira o atrito do caminho.

---

## Ferramentas que ajudam muito

- **Testar a URL no navegador antes de codar.** Cole `https://viacep.com.br/ws/01310100/json/`
  no navegador e veja o JSON. Se funciona lá, funciona no código.
- **Ver o JSON formatado:** `print(json.dumps(dados, indent=2, ensure_ascii=False))`
- **Ler a documentação da API.** Toda API tem uma. É onde estão os parâmetros e os limites de uso.

---

## Checklist do módulo

- [ ] Projeto — Buscar CEP
- [ ] Projeto — Cotação de moedas
- [ ] Projeto — Previsão do tempo
- [ ] Projeto — Buscar filmes
- [ ] Projeto — Cliente da API do GitHub
- [ ] Todos os meus programas usam `timeout`
- [ ] Nenhuma chave de API está escrita direto no código
- [ ] Meus programas mostram uma mensagem amigável quando a internet cai
- [ ] Sei explicar a diferença entre status 200, 404 e 500

Quando terminar, siga para o [Módulo 05](../05-banco-de-dados/).
