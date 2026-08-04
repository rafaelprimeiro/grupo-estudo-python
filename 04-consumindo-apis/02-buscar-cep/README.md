# Projeto — Buscar CEP

**Dificuldade:** ⭐⭐☆☆☆  ← **comece o módulo por aqui**
**Arquivo sugerido:** `cep.py`
**API:** [ViaCEP](https://viacep.com.br/) — gratuita, **sem cadastro e sem chave**

---

## Objetivo

Consultar um endereço a partir do CEP. É a API mais simples que existe para começar:
uma URL, sem autenticação, resposta direta.

---

## Requisitos

- [ ] Ler o CEP digitado pelo usuário
- [ ] Aceitar o CEP com ou sem hífen (`01310-100` e `01310100`)
- [ ] Validar que tem 8 dígitos antes de chamar a API
- [ ] Mostrar o endereço completo formatado
- [ ] Tratar CEP inexistente (a ViaCEP devolve `{"erro": true}` com status 200!)
- [ ] Tratar falha de conexão
- [ ] Consultar vários CEPs sem reiniciar

---

## O endpoint

```
https://viacep.com.br/ws/01310100/json/
```

```python
def consultar_cep(cep):
    cep = "".join(c for c in cep if c.isdigit())    # só os números

    if len(cep) != 8:
        raise ValueError("O CEP deve ter 8 dígitos.")

    resposta = requests.get(f"https://viacep.com.br/ws/{cep}/json/", timeout=10)
    resposta.raise_for_status()
    dados = resposta.json()

    if dados.get("erro"):        # ATENÇÃO: status 200, mas CEP não existe
        return None
    return dados
```

> **A pegadinha deste projeto:** quando o CEP não existe, a ViaCEP responde com **status 200**
> e um corpo `{"erro": "true"}`. Se você só verificar o status code, vai achar que deu certo.
> Isso acontece com muitas APIs — sempre confira o **conteúdo** da resposta, não só o status.

---

## O que vem na resposta

```json
{
  "cep": "01310-100",
  "logradouro": "Avenida Paulista",
  "complemento": "de 612 a 1510 - lado par",
  "bairro": "Bela Vista",
  "localidade": "São Paulo",
  "uf": "SP",
  "ddd": "11"
}
```

---

## Exemplo de uso

```
=== CONSULTA DE CEP ===

CEP (ou "sair"): 01310-100

┌─────────────────────────────────────────┐
│ CEP:         01310-100                  │
│ Logradouro:  Avenida Paulista           │
│ Complemento: de 612 a 1510 - lado par   │
│ Bairro:      Bela Vista                 │
│ Cidade:      São Paulo / SP             │
│ DDD:         11                         │
└─────────────────────────────────────────┘

CEP (ou "sair"): 12345
Erro: o CEP deve ter 8 dígitos.

CEP (ou "sair"): 99999999
CEP não encontrado.
```

---

## Conceitos que você vai praticar

- Primeira requisição HTTP da sua vida
- Limpeza e validação de entrada antes de chamar a API
- `resposta.json()` virando dicionário
- Diferença entre "erro de HTTP" e "erro no conteúdo da resposta"
- `.get()` para campos que podem vir vazios

---

## Desafios extras

- [ ] **Busca reversa:** informar UF, cidade e rua e receber os CEPs correspondentes.
      Endpoint: `https://viacep.com.br/ws/SP/Sao Paulo/Paulista/json/` (devolve uma lista)
- [ ] Consultar vários CEPs de uma vez, lidos de um arquivo `.txt`
- [ ] Exportar os resultados para CSV
- [ ] Cache local em JSON: CEP já consultado não vai à internet de novo
- [ ] Montar um formulário de endereço completo, pedindo só número e complemento ao usuário
- [ ] Comparar com a [BrasilAPI](https://brasilapi.com.br/) — se a ViaCEP falhar, tenta a outra
