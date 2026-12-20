# Any Website Builder plugin for Claude

Build, preview, edit and publish complete responsive websites from a short brief, right in Claude and Claude Code.

- MCP server: `https://anywebsitebuilder.app/mcp` (OAuth sign-in with Google when needed; the first website works without signing in)
- Skills: `build-website`, `edit-website` (Claude uses them automatically when you ask for a website)
- Guide: https://anywebsitebuilder.app/connect

## Install in Claude Code
```
/plugin marketplace add ghostoman/any-website-builder-plugin
/plugin install any-website-builder@any-website-builder
```
Or only the MCP server:
```
claude mcp add --transport http any-website-builder https://anywebsitebuilder.app/mcp
```

## Try
> Build a website for Juniper Yoga, a calm yoga studio in Porto with morning classes.

## Privacy and pricing
Privacy policy: https://anywebsitebuilder.app/privacy. Free: 3 websites with 6 edits each. A one-site pack ($29.99) or a plan adds publishing and code export. Payments happen only on anywebsitebuilder.app.

License: MIT (plugin files). The Any Website Builder service has its own terms: https://anywebsitebuilder.app/terms
