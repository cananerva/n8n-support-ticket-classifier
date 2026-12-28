# n8n Support Ticket Classifier

An n8n workflow that uses Gemini to assign a category and priority to incoming support tickets, stores them, and sends urgent ones to Telegram. When the AI service is unavailable, it keeps working with rule-based classification.

![Workflow](docs/workflow.png)

> **Language note:** The README is in English. The workflow's node names, field names, code comments, AI prompt, error messages and Telegram messages are in Turkish. The fallback rules look for Turkish keywords, so tickets are expected to be in Turkish.

## How it works

A ticket arrives at a webhook as JSON. Incomplete or invalid requests are rejected with status `400` and never reach the model. For valid tickets, Gemini is asked for a response that follows a JSON schema listing the allowed values.

The model's answer is not trusted blindly. If the category or priority is not in the expected list, or the service does not respond, keyword rules take over. The method used is stored in the `yontem` field. The result is saved to an n8n data table (`destek_talepleri`, created automatically if missing), the client receives a ticket number, and a Telegram alert is sent if the priority is `acil` (urgent).

| Field | Values |
| --- | --- |
| Category (`kategori`) | `teknik` (technical), `fatura` (billing), `hesap` (account), `oneri` (suggestion), `diger` (other) |
| Priority (`oncelik`) | `dusuk` (low), `normal`, `yuksek` (high), `acil` (urgent) |
| Method (`yontem`) | `gemini`, `kural` (rule) |

## Setup

With Docker:

```bash
docker compose up -d
```

Open `http://localhost:5678`, create an account, open a new workflow and use **Import from File** to import `workflow.json`. If you already run n8n, importing the file is enough. The workflow was tested end to end on n8n 2.50.20 against mock services.

**Gemini:** Get an API key from Google AI Studio. In n8n, create a **Header Auth** credential with the name `x-goog-api-key` and the key as its value, then select it in the **Gemini ile Sınıflandır** node. To run without Gemini, deactivate this node and the rules will classify every ticket.

**Telegram bot:** Create a bot with BotFather and copy its token. In n8n, create a Telegram credential with this token and select it in the **Acil Bildirimi Gönder** node. Send your bot a message, then copy the `chat.id` value from `https://api.telegram.org/bot<TOKEN>/getUpdates` into the `telegramChatId` field of the **Ayarlar** (Settings) node.

Finally, publish the workflow.

## Usage

The request fields are `ad` (name), `eposta` (email) and `mesaj` (message). The message below means "My account was stolen, I can't log in".

```bash
curl -X POST http://localhost:5678/webhook/destek-talebi \
  -H "Content-Type: application/json" \
  -d '{"ad": "Ayşe", "eposta": "ayse@example.com", "mesaj": "Hesabım çalındı, giriş yapamıyorum"}'
```

Response (`201`):

```json
{"talepNo": "DT-20261228-UGOPBO", "kategori": "hesap", "oncelik": "acil"}
```

## Limitations

The webhook has no authentication. Before exposing it to the internet, enable Header Auth on the webhook node and add rate limiting. The ticket text is sent to Gemini; the name and email are not, but the message itself may contain personal data.

Tokens and passwords are stored in n8n credentials and are not part of `workflow.json`. Before pushing a re-exported workflow, clear any personal values from the **Ayarlar** node.
