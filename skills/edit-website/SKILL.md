---
name: edit-website
description: Change, preview, share or publish a website made with Any Website Builder. Use when the user asks to change copy, colors, fonts, photos, sections, FAQ, prices or layout of their website, to see it on mobile, to share a preview link, or to publish or export it.
---

# Edit and publish an Any Website Builder website

1. Find the website: use the `projectId` from earlier in the conversation, otherwise call `list_websites` and pick the one the user means (ask only if it is ambiguous).
2. For changes, call `edit_website` with an `instruction` in plain words, the way the user would brief a designer. Several changes can go in one instruction. Pass `block` (a section ID from `get_website`) to change only one section.
3. Show the result: the website card updates in Claude; otherwise call `preview_website`.
4. Sharing and publishing make the site public. Confirm with the user first, then call `share_website` (view-only link) or `publish_website` (live at name.awbsites.com).
5. If a tool returns `paymentRequired`, give the user the `unlockUrl` and do not retry.
