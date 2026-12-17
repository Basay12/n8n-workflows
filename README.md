# n8n-workflows

A collection of [n8n](https://n8n.io/) automation workflows.

## Workflow: AI Customer Support / AI Receptionist

File: `AI customer support _ chat agent _AI Receptionist.json`

This workflow is an AI receptionist and customer-support chat agent for a fictional/demo business, BrightPath Digital Studio. It answers visitor questions from a knowledge base, captures and scores leads, books and manages appointments, sends follow-up messages, and escalates conversations to a human when needed.

### What it does

- **Chat receptionist** — Receives messages through the n8n chat trigger and replies as a friendly front-desk assistant.
- **Knowledge-base answers (RAG)** — Searches business documents stored in Qdrant (embeddings via Ollama) so answers about services, pricing, policies, and FAQs come from the knowledge base instead of being invented. Unanswered questions are logged as knowledge gaps.
- **Safety checks** — Screens incoming messages for prompt-injection attempts and validates outgoing replies before they are sent.
- **Lead capture and scoring** — Extracts contact details from the conversation, stores leads in MongoDB, scores them, and alerts the team about high-value ("hot") leads.
- **Appointment booking** — Checks Google Calendar availability and can create, reschedule, and cancel appointments, then sends booking confirmations.
- **Follow-ups and reminders** — Sends follow-up email through Gmail and scheduled appointment reminders.
- **Human handoff and reporting** — Escalates complaints, refund requests, and other sensitive cases to Slack, and posts a daily summary digest.
- **Conversation memory and audit log** — Keeps chat memory and an audit trail in Postgres.
- **Knowledge ingestion** — A separate manual flow loads Markdown files from `/files/knowledge/` into Qdrant so the receptionist's answers stay up to date.

### How to use it

1. In n8n, choose **Workflows → Import from File** and select the JSON file from this repository.
2. Reconnect every credential with your own accounts: Google Gemini, Ollama, Qdrant, Postgres, MongoDB, Google Calendar, Gmail, and Slack. The exported file references the original author's credential IDs, which will not work in another n8n instance.
3. Replace the demo business details in the agent prompts (business name, services, pricing, hours, policies, and calendar) with your own.
4. Load your knowledge-base Markdown files using the ingestion flow, then test the chat before activating the workflow.
5. Review the scheduled digest/reminder nodes and the disabled evaluation nodes, and enable only what you need.

### Notes

- Never commit real API keys, passwords, or other secrets to this repository; store them in n8n credentials.
- Test booking, email, and Slack notifications with your own accounts before using the workflow with real customers.

## License

MIT — see [LICENSE](LICENSE).
