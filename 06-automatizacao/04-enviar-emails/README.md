# Projeto 04 — Enviar E-mails Automaticamente

**Dificuldade:** ⭐⭐⭐☆☆
**Arquivos sugeridos:** `email_sender.py`, `template.html`, `destinatarios.csv`

---

## Objetivo

Enviar e-mails pelo Python: texto, HTML, com anexo e em lote personalizado (mala direta).

---

## ⚠ Antes de qualquer coisa

1. **Nunca use sua senha normal do Gmail.** Ative a verificação em duas etapas e gere uma
   **senha de app** em [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords).
2. Guarde no `.env`, nunca no código:
   ```
   EMAIL_REMETENTE=seu_email@gmail.com
   EMAIL_SENHA_APP=abcd efgh ijkl mnop
   ```
3. **Teste sempre enviando para você mesmo primeiro.** Um bug num laço de envio
   manda 300 e-mails errados antes de você conseguir apertar Ctrl+C.
4. Use isto para o que é legítimo: relatórios, notificações, avisos para quem pediu.
   Disparo em massa não solicitado é spam, derruba sua conta e é ilegal.

---

## Requisitos

- [ ] Ler credenciais do `.env`
- [ ] Enviar um e-mail simples de texto
- [ ] Enviar e-mail em HTML com fallback em texto puro
- [ ] Enviar com anexo (PDF, Excel, imagem)
- [ ] Enviar para vários destinatários lidos de um CSV
- [ ] Personalizar o conteúdo por destinatário (nome, valor, vencimento)
- [ ] Pausa entre os envios para não ser bloqueado por spam
- [ ] Log de sucessos e falhas em CSV
- [ ] Modo simulação que só mostra o que enviaria

---

## O envio básico

```python
import os
import smtplib
from email.message import EmailMessage
from dotenv import load_dotenv

load_dotenv()
REMETENTE = os.getenv("EMAIL_REMETENTE")
SENHA = os.getenv("EMAIL_SENHA_APP")

SERVIDOR = "smtp.gmail.com"
PORTA = 465                                # 465 = SSL


def enviar(destinatario, assunto, corpo_texto, corpo_html=None, anexos=None):
    msg = EmailMessage()
    msg["From"] = REMETENTE
    msg["To"] = destinatario
    msg["Subject"] = assunto
    msg.set_content(corpo_texto)                       # versão texto puro

    if corpo_html:
        msg.add_alternative(corpo_html, subtype="html")  # versão HTML

    for caminho in anexos or []:
        caminho = Path(caminho)
        msg.add_attachment(
            caminho.read_bytes(),
            maintype="application",
            subtype="octet-stream",
            filename=caminho.name,
        )

    with smtplib.SMTP_SSL(SERVIDOR, PORTA) as servidor:
        servidor.login(REMETENTE, SENHA)
        servidor.send_message(msg)
```

Outros provedores:

| Provedor | Servidor | Porta |
|----------|----------|-------|
| Gmail | `smtp.gmail.com` | 465 (SSL) |
| Outlook / Hotmail | `smtp.office365.com` | 587 (TLS) |
| Yahoo | `smtp.mail.yahoo.com` | 465 (SSL) |

Na porta 587, use `smtplib.SMTP()` + `servidor.starttls()` em vez de `SMTP_SSL`.

---

## Mala direta personalizada

`destinatarios.csv`:
```csv
nome,email,valor,vencimento
Ana Silva,ana@email.com,1250.00,15/08/2026
Bruno Costa,bruno@email.com,890.50,20/08/2026
```

```python
import csv, time

TEMPLATE = """Olá, {nome}!

Sua fatura de R$ {valor} vence em {vencimento}.

Atenciosamente,
Equipe Financeira
"""

with open("destinatarios.csv", encoding="utf-8") as f:
    for pessoa in csv.DictReader(f):
        corpo = TEMPLATE.format(**pessoa)
        try:
            enviar(pessoa["email"], "Sua fatura", corpo)
            registrar(pessoa["email"], "ok")
        except Exception as erro:
            registrar(pessoa["email"], f"falha: {erro}")
        time.sleep(2)          # respire entre os envios
```

> O `**pessoa` desempacota o dicionário nos parâmetros do `.format()`.
> Se o CSV tem as colunas `nome`, `valor` e `vencimento`, o template usa `{nome}`, `{valor}` e `{vencimento}`.

---

## Exemplo de uso

```
=== ENVIO DE E-MAILS ===
Remetente: financeiro@empresa.com
Destinatários: 24 (destinatarios.csv)
Anexo: relatorio_agosto.pdf (248 KB)

[SIMULAÇÃO]
→ ana@email.com       "Sua fatura"  R$ 1.250,00  venc. 15/08
→ bruno@email.com     "Sua fatura"  R$   890,50  venc. 20/08
→ carla@email.com     "Sua fatura"  R$ 2.100,00  venc. 18/08
... e mais 21

Enviar de verdade? (digite ENVIAR): ENVIAR

[1/24] ana@email.com ....... ✓
[2/24] bruno@email.com ..... ✓
[3/24] carla@emailinvalido . ✗ (endereço recusado)
...

✓ 23 enviados | ✗ 1 falha
Log: envios_20260804_1042.csv
```

---

## Conceitos que você vai praticar

- `smtplib` e `EmailMessage`
- SSL/TLS e autenticação SMTP
- E-mail multipart (texto + HTML)
- Anexos em base64
- Templates com `.format()`
- Rate limiting com `time.sleep()`
- Tratamento de erro individual num laço (uma falha não derruba o resto)

---

## Erros comuns

| Erro | Causa |
|------|-------|
| `SMTPAuthenticationError` | Senha de app errada, ou 2FA não ativado no Google |
| E-mail vai para spam | Falta a versão em texto puro, ou assunto com cara de propaganda |
| `SMTPRecipientsRefused` | Endereço inválido — trate e continue o laço |
| Conta bloqueada temporariamente | Envios rápidos demais — aumente o `sleep` |

---

## Desafios extras

- [ ] Template HTML de verdade, lido de um arquivo, com CSS inline
- [ ] Imagem embutida no corpo do e-mail (CID)
- [ ] Agendar o envio para um horário específico
- [ ] **Ler** e-mails com `imaplib` em vez de só enviar
- [ ] Relatório de vendas do [projeto 03](../03-ler-planilhas-excel/) enviado toda segunda-feira
- [ ] Alerta automático: se o CPU passar de 90%, mandar e-mail (biblioteca `psutil`)
- [ ] Confirmação de leitura e tratamento de bounces
