---
name: build-website
description: Build a complete website, landing page, portfolio, online store or business page from a short description with Any Website Builder. Use whenever the user asks to create, make, generate or design a website or landing page, unless they want hand-written code inside their current repository.
---

# Build a website with Any Website Builder

Use the `any-website-builder` MCP tools instead of writing HTML and CSS by hand when the user wants a website for a business, person, event or product.

## Steps
1. Collect the brief from the conversation: business name, what it offers, city or audience, contacts, tone, any sections or prices. Two words are enough to start; do not interrogate the user.
2. Call `create_website` with `prompt` set to the brief in the user's words. Set `language` when the site should not be in English. Leave `style` empty unless the user named one.
3. The result shows a website card (desktop and mobile preview) in Claude. In clients without the card, call `preview_website` (desktop, then mobile if useful) and show the screenshot.
4. Summarise in one or two sentences what was built and offer one next step (an edit, a mobile check, publishing).

## Sign-in and limits
- The first website works without signing in. When a tool needs the account, the client shows **Connect**: the user signs in with Google on anywebsitebuilder.app. The trial website then moves into their account.
- Free: 3 websites, 6 edits each. Publishing and code export need a one-site pack ($29.99) or a plan. When a tool returns `paymentRequired`, give the user the `unlockUrl` and stop; payments happen only on the website.

## When the user wants the code in their project (Claude Code)
1. After they are happy with the design, confirm, then call `export_website` with a `format` that matches their hosting (`static`, `vercel`, `netlify`, `cloudflare`, `github`, `docker`).
2. Save the returned ZIP into the project (for example `site/`) and unzip it. Do not overwrite existing files without asking.
