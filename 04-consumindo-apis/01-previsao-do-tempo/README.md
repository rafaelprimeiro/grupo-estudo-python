# Projeto — Previsão do Tempo

**Dificuldade:** ⭐⭐⭐☆☆
**Arquivo sugerido:** `tempo.py`
**API:** [OpenWeatherMap](https://openweathermap.org/api) — plano gratuito, **precisa de cadastro**

---

## Objetivo

Consultar a previsão do tempo de qualquer cidade e mostrar de forma bonita no terminal.

Este é o primeiro projeto com **chave de API** — o que traz junto o cuidado de não vazar essa chave.

---

## Antes de começar

1. Crie uma conta gratuita em [openweathermap.org](https://openweathermap.org/api)
2. Copie sua API key no painel da conta
3. Crie um arquivo `.env` nesta pasta:
   ```
   OPENWEATHER_API_KEY=sua_chave_aqui
   ```
4. **A chave pode levar algumas horas para ser ativada** depois do cadastro. Se der 401 no começo, é isso.

> Alternativa sem cadastro nenhum: a [Open-Meteo](https://open-meteo.com/) é gratuita e não pede chave.
> Se preferir, faça o projeto com ela — a lógica é a mesma.

---

## Requisitos

- [ ] Ler a chave do `.env`, nunca do código
- [ ] Perguntar a cidade ao usuário
- [ ] Mostrar: temperatura atual, sensação térmica, mínima, máxima, umidade, vento e descrição
- [ ] Mostrar tudo em português e em Celsius
- [ ] Tratar cidade não encontrada (404) com mensagem amigável
- [ ] Tratar falha de conexão e timeout
- [ ] Mostrar um ícone/emoji conforme a condição do tempo
- [ ] Permitir consultar várias cidades sem reiniciar o programa

---

## O endpoint

```
https://api.openweathermap.org/data/2.5/weather
    ?q=São Paulo,BR
    &appid=SUA_CHAVE
    &units=metric        <- para vir em Celsius
    &lang=pt_br          <- para a descrição vir em português
```

Em Python:

```python
URL = "https://api.openweathermap.org/data/2.5/weather"

params = {
    "q": f"{cidade},BR",
    "appid": CHAVE,
    "units": "metric",
    "lang": "pt_br",
}
resposta = requests.get(URL, params=params, timeout=10)
```

---

## O que vem na resposta (resumido)

```json
{
  "name": "São Paulo",
  "sys": { "country": "BR", "sunrise": 1754300000, "sunset": 1754340000 },
  "main": {
    "temp": 22.5,
    "feels_like": 22.9,
    "temp_min": 19.1,
    "temp_max": 25.3,
    "humidity": 68,
    "pressure": 1017
  },
  "weather": [ { "main": "Clouds", "description": "nublado", "icon": "04d" } ],
  "wind": { "speed": 3.6 }
}
```

Repare que `weather` é uma **lista**. O primeiro item é o que interessa: `dados["weather"][0]["description"]`.

---

## Exemplo de uso

```
=== PREVISÃO DO TEMPO ===

Cidade (ou "sair"): São Paulo

┌────────────────────────────────────┐
│  ☁  SÃO PAULO, BR                  │
│                                    │
│  22.5 °C          nublado          │
│  Sensação: 22.9 °C                 │
│                                    │
│  Mín: 19.1 °C   Máx: 25.3 °C       │
│  Umidade: 68%   Vento: 13 km/h     │
│                                    │
│  Nascer do sol: 06:42              │
│  Pôr do sol:    17:58              │
└────────────────────────────────────┘

Cidade (ou "sair"): Cidade Inexistente
Cidade não encontrada. Confira a grafia e tente de novo.

Cidade (ou "sair"): sair
```

---

## Conceitos que você vai praticar

- Requisição GET com parâmetros
- Autenticação por API key
- Variáveis de ambiente com `python-dotenv`
- Navegar em JSON aninhado (`dados["main"]["temp"]`)
- Tratamento de erros específicos por status code
- `datetime.fromtimestamp()` para converter o horário do nascer do sol

---

## Dicas

```python
# a API devolve horários em timestamp Unix
from datetime import datetime
nascer = datetime.fromtimestamp(dados["sys"]["sunrise"]).strftime("%H:%M")

# vento vem em m/s; para km/h, multiplique por 3.6
vento_kmh = dados["wind"]["speed"] * 3.6

# emoji conforme a condição
ICONES = {
    "Clear": "☀", "Clouds": "☁", "Rain": "🌧",
    "Drizzle": "🌦", "Thunderstorm": "⛈", "Snow": "❄", "Mist": "🌫",
}
icone = ICONES.get(dados["weather"][0]["main"], "🌡")

# distinguir 404 de outros erros
if resposta.status_code == 404:
    print("Cidade não encontrada.")
    return None
```

---

## Desafios extras

- [ ] Previsão de 5 dias usando o endpoint `/forecast` (agrupe por dia e mostre mín/máx)
- [ ] Comparar o clima de duas cidades lado a lado
- [ ] Salvar as consultas num histórico JSON
- [ ] Cidade favorita salva em arquivo, consultada automaticamente ao abrir
- [ ] Avisar quando a chance de chuva for alta ("leve guarda-chuva!")
- [ ] Cache: se você já consultou a mesma cidade há menos de 10 minutos, não chame a API de novo
