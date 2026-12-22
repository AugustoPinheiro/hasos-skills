# Hasos skills — WhatsApp voice calls for AI agents

Agent skills for [Hasos](https://hasos.com.br), which makes and receives **WhatsApp voice calls from a business's existing number**: a browser dialer for teams, mass calling, recording with AI transcripts, a REST API with signed webhooks, SIP and an MCP server.

| Skill | Use it when |
|---|---|
| [`hasos-whatsapp-call`](skills/hasos-whatsapp-call/SKILL.md) | You (the agent) should call the user or people on their behalf over WhatsApp, or answer their calls, with a real-time AI voice |
| [`hasos-integrate-whatsapp-calls`](skills/hasos-integrate-whatsapp-calls/SKILL.md) | You're writing code that adds WhatsApp calls to an app or CRM: QR linking, a "Call on WhatsApp" button, webhooks, recordings, leads |

## Install

```bash
npx skills add AugustoPinheiro/hasos-skills
```

Or copy a `skills/<name>` folder into your agent's skills directory.

## Links

- Site: https://hasos.com.br · English: https://hasos.com.br/en
- API reference: https://hasos.com.br/api.md · OpenAPI 3.1: https://hasos.com.br/openapi.json
- Code examples (11 stacks): https://hasos.com.br/en/examples
- MCP server: `https://api.hasos.com.br/mcp` — official registry `br.com.hasos/whatsapp-calls`, [Glama](https://glama.ai/mcp/connectors/br.com.hasos/whatsapp-calls)

MIT License.
