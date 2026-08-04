# Projeto — Cotação de Moedas

**Dificuldade:** ⭐⭐☆☆☆  ← segundo projeto recomendado do módulo
**Arquivo sugerido:** `cotacao.py`
**API:** [AwesomeAPI](https://docs.awesomeapi.com.br/api-de-moedas) — gratuita, **sem cadastro**

---

## Objetivo

Refazer o [conversor de moedas do Módulo 01](../../01-logica-de-programacao/03-conversor-de-moedas/),
mas agora com **cotações reais e atualizadas**.

Abra os dois códigos lado a lado quando terminar. A diferença entre eles é exatamente
o valor que uma API entrega.

---

## Requisitos

- [ ] Buscar a cotação atual de USD, EUR, BTC e ARS em relação ao Real
- [ ] Converter um valor informado pelo usuário
- [ ] Mostrar a data e hora da cotação
- [ ] Mostrar a variação do dia (alta/baixa, com seta e percentual)
- [ ] Tratar falha de conexão **usando a última cotação salva em cache**
- [ ] Consultar o histórico dos últimos dias de uma moeda

---

## Os endpoints

**Cotação atual de várias moedas de uma vez:**
```
https://economia.awesomeapi.com.br/json/last/USD-BRL,EUR-BRL,BTC-BRL
```

**Histórico dos últimos 30 dias:**
```
https://economia.awesomeapi.com.br/json/daily/USD-BRL/30
```

Resposta:

```json
{
  "USDBRL": {
    "code": "USD",
    "codein": "BRL",
    "name": "Dólar Americano/Real Brasileiro",
    "high": "5.4210",
    "low": "5.3890",
    "varBid": "0.0180",
    "pctChange": "0.33",
    "bid": "5.4050",
    "ask": "5.4060",
    "create_date": "2026-08-04 09:15:02"
  }
}
```

> **Atenção:** todos os valores vêm como **texto**, não como número.
> Você precisa converter com `float()` antes de fazer contas. Esse é um detalhe
> que pega muita gente desprevenida.

---

## Exemplo de uso

```
=== COTAÇÃO DE MOEDAS ===
Atualizado em 04/08/2026 às 09:15

Dólar     R$ 5,4050   ▲ +0,33%
Euro      R$ 5,8710   ▼ -0,12%
Bitcoin   R$ 612.340,00   ▲ +2,41%
Peso Arg  R$ 0,0055   ▬  0,00%

--- CONVERSOR ---
Valor:  250
De:     USD
Para:   BRL

250,00 USD = R$ 1.351,25

--- HISTÓRICO USD (últimos 7 dias) ---
29/07  R$ 5,3720  ▁
30/07  R$ 5,3890  ▂
31/07  R$ 5,4110  ▄
01/08  R$ 5,4350  ▆
02/08  R$ 5,4280  ▅
03/08  R$ 5,3870  ▂
04/08  R$ 5,4050  ▃

Máxima: R$ 5,4350   Mínima: R$ 5,3720   Média: R$ 5,4038
```

---

## Conceitos que você vai praticar

- Requisição com múltiplos recursos numa chamada só
- Conversão de tipos vindos da API (`float(dados["bid"])`)
- Cache local para funcionar offline
- Cálculo de variação percentual
- Séries de dados: máxima, mínima e média
- Gráfico simples em texto

---

## Dicas

```python
# cache: salva sempre que der certo, usa se falhar
def cotacoes_com_cache():
    try:
        dados = buscar_da_api()
        salvar_cache(dados)
        return dados, False          # False = dados frescos
    except requests.RequestException:
        return carregar_cache(), True   # True = dados antigos

dados, do_cache = cotacoes_com_cache()
if do_cache:
    print("⚠ Sem conexão. Mostrando a última cotação salva.")

# seta de variação
pct = float(d["pctChange"])
seta = "▲" if pct > 0 else "▼" if pct < 0 else "▬"

# minigráfico com blocos
BLOCOS = "▁▂▃▄▅▆▇█"
def bloco(valor, minimo, maximo):
    if maximo == minimo:
        return BLOCOS[0]
    posicao = (valor - minimo) / (maximo - minimo)
    return BLOCOS[int(posicao * (len(BLOCOS) - 1))]
```

---

## Desafios extras

- [ ] Alerta de cotação: avisar quando o dólar passar de um valor que você definir
- [ ] Comparar a cotação de hoje com a de uma data específica
- [ ] Simulador: "se eu tivesse comprado R$ 1.000 em BTC há 30 dias, teria quanto hoje?"
- [ ] Atualização automática a cada 60 segundos (`time.sleep`)
- [ ] Salvar o histórico de consultas e gerar um relatório mensal
- [ ] Adicionar mais moedas e deixar o usuário escolher quais acompanhar
