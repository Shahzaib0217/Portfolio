# Discover (2026-11-30)
Ask: highlight Bridge third-party + MCP integrations prominently, add to AI clone, add a "Try asking" query, remove "Tell me about Zehn" (user said "Sahan"). Mid-task add: include recent Bridge pipeline optimization work.
Source: ~/Desktop/simplora/backend (origin/development f141a34a), authorship by git author Shahzaib0217 / Shahzaib Khan.
Findings (verified spot-checks: b6a2f87f connector registry, 93133817 voice latency PR, 6fefc397 prompt cache, assistant-chat-rebuild-report-2026-11-26.pdf figures):
- 29 integrations: 16 remote MCP (Notion, Slack, ClickUp, Linear, Attio, Stripe, GitHub, Intercom, Apollo, Klaviyo, Mintlify, Documentation.ai, Puzzle, Fathom, Granola, Fireflies), 13 native (Gmail, GDocs, GDrive, GCal, Outlook Mail/Cal, HubSpot, Salesforce, Zendesk, Asana, X, Zoom/Meet import). Some newer ones feature-gated.
- Bridge MCP server: v1 by Fahad Noor; v2 + 41 tools by Shahzaib.
- Assistant Core rebuild (evals, ~980 trials): cost/1k turns -57%, cache 75->98%, pass 78->91%.
- Voice: parallel turn, prompt cache (~60% reply cost cut), 5.8s->4.7s first audio (small local sample only).
