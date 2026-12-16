# Olivia Sophia · Baby Shower

The animated invitation website. Plain HTML, no build step.

| Page | What it is |
|---|---|
| `/` | Formal invitation: envelope, short opening, the card. English and Spanish. |
| `/en/` | Formal invitation, English only. |
| `/es/` | Formal invitation, Spanish only. |
| `/abuelas/` | Long opening with the Bible verses, Spanish only. |
| `/story/` | Long opening with the Bible verses, English and Spanish. |
| `/registry/` | Gift registry only (no date or address), English and Spanish. `/registry/en/` and `/registry/es/` are one language each. |

Hosting on Render: New > Static Site, pick this repository, branch `render`, build command `true`, publish directory `./`.
