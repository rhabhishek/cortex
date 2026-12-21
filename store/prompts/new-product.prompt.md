---
name: new-product
agent: marketing-strategist
description: "Set up a product for marketing: interview, then create its dossier, brand kit and voice guide."
profiles: [anchor, people-manager, engineering-manager, product-manager, founder-maker]
---

Set up marketing for a product: $input

1. If the product name is missing, ask for it. Then interview briefly (one or two questions at a time, via the host's choice affordance where it fits): what it does, who it's for, stage, pricing, goal for the next 30-90 days, time and budget, any claims or policies to be careful with (e.g. health).
2. Do a quick, light research pass on the closest alternatives and where the audience hangs out (see the marketing-research skill). Skip it if the user supplied enough.
3. Draft the product dossier, a lean brand kit (ask `brand-designer`) and a voice guide (ask `copywriter`) from what you learned.
4. Show the drafts. Only after the user approves, save them under `{{VAULT_ROOT}}/08-products/<product>/` (`product.md`, `brand.md`, `voice.md`). Keep it low-ceremony; offer to fill gaps later.
