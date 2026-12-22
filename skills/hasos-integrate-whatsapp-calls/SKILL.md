---
name: hasos-integrate-whatsapp-calls
description: Add WhatsApp voice calls to an app or CRM with the Hasos API — link the company's existing WhatsApp number by QR code, put a "Call on WhatsApp" button in the UI, receive signed call webhooks, download recordings, import leads and alert when a number disconnects. Use when the user asks to make or receive WhatsApp calls from their system, add click-to-call over WhatsApp, a WhatsApp dialer, WhatsApp call recording, or WhatsApp call webhooks.
---

# Integrate WhatsApp calls with Hasos

Hasos makes and receives WhatsApp voice (and video) calls from the number a business already uses — no new SIM, no per-minute fees, no Meta template approval.

- API base: `https://api.hasos.com.br` · header `x-api-key: hs_live_…` (server side only, never in the browser)
- OpenAPI 3.1 (API + webhooks): https://hasos.com.br/openapi.json — read it before writing code
- Ready-made code in Node/Express, Next.js, Flask, FastAPI, Django, Laravel, PHP, Go, Spring, Rails and .NET: https://hasos.com.br/en/examples.md
- Sign-up (3 free test calls): https://hasos.com.br/signup

## Pick the task

| The user wants | Do this |
|---|---|
| Link a WhatsApp number | `POST /v1/instances` → poll `GET /v1/instances/{id}/qr` every 2–3 s, render `qr` as a QR code until `status` is `CONNECTED` |
| A "Call on WhatsApp" button | Backend: `POST /v1/instances/{id}/tokens` → `{ token }`. Front end: `<script src="https://phone.hasos.com.br/embed.js">`, `HasosPhone.create({ token, allowedOrigin })`, `await phone.ready()`, `phone.call.start("5511999998888")` |
| Ready-made dialer UI | `<iframe src="https://phone.hasos.com.br/?token=TOKEN" allow="microphone; camera">` |
| Know what happened on calls | Webhook (`PUT /v1/webhook` or `POST /v1/instances/{id}/webhook`); events `CALL` (ringing/answered/ended), `RECORD`, `TRANSCRIPT`, `DEVICE` |
| Recordings | `GET /v1/calls/{callId}/recording` → `{ status, url }` (signed, short-lived: download it) |
| Contacts to call | `POST /v1/leads/bulk` `{ leads: [{ phone, name, tag }] }`; after a call `POST /v1/leads/status` |
| Call history / answer rate | `GET /v1/calls` → `{ calls }`; answered = `durationSec > 0` |

## Rules that avoid the usual bugs

1. **Verify webhooks on the raw body.** `x-webhook-signature` is `sha256=` + hex HMAC SHA-256 of the exact bytes received, with the webhook secret. Read the raw body before any JSON parsing (Express: `express.raw()`, Next.js: `await req.text()`, Flask: `request.get_data()`), compare in constant time.
2. **Reply 2xx within 8 s** and process afterwards; deliveries retry up to 3 times with the same `id` — drop duplicates by `id`.
3. **Never ship the API key to the browser.** The browser only gets a dialer token from your backend, and only for logged-in users.
4. **Phone format:** Brazilian numbers can be area code + number; other countries start with `+` and the country code.
5. **One call per number at a time** (two on Pro Plus). A busy number answers `QUOTA_EXCEEDED`; more numbers mean more parallel calls.
6. Errors come as `{ error, message }` — show `message` to the user.

For AI agents that should place calls themselves, use the MCP server `https://api.hasos.com.br/mcp` (official MCP registry: `br.com.hasos/whatsapp-calls`) or the `hasos-whatsapp-call` skill in this repo.
