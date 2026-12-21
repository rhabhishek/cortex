---
name: campaign-review
agent: campaign-manager
description: "Review campaign results and decide what to scale, fix, pause or test next."
profiles: [anchor, people-manager, engineering-manager, product-manager, founder-maker]
---

Review campaign results: $input

Ask `campaign-manager` to review the numbers the user provides (pasted or from a file) against the campaign's success metric and stop/scale rules. Return what's working, what isn't, noise vs signal, and a recommended next step. Offer to hand learnings to `copywriter` (copy bank) and `marketing-strategist`.
