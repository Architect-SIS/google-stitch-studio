---
description: Connect your Google Stitch API key to Claude
allowed-tools: Bash
---

Walk the user through connecting their Google Stitch API key. This is a one-time setup required before any other stitch-* commands will work.

Follow these steps:

1. Explain to the user that Stitch uses a Google API key for authentication (not browser sign-in), and that we'll register it directly with Claude so it persists across all sessions.

2. Tell the user exactly where to get their API key:
   - Go to https://aistudio.google.com/apikey while signed into the Google account they use for Stitch
   - Copy the key — it starts with "AIza"
   - If they don't have one yet, there's a "Create API key" button on that page (free tier available)

3. Once they have the key, ask them to open their terminal and run the following command, replacing YOUR_KEY with their actual key:

```
claude mcp add stitch \
  --transport http https://stitch.googleapis.com/mcp \
  --header "X-Goog-Api-Key: YOUR_KEY" \
  -s user
```

   Explain that `-s user` saves it to their user profile (`~/.claude.json`) so it works everywhere, not just this project.

4. After they confirm they ran it, tell them to restart Claude (quit and reopen) for the new MCP server to be picked up.

5. Once restarted, confirm setup is complete by telling them they can now use:
   - `/stitch-new` to start a design project from a brief
   - `/stitch-screen` to generate individual screens
   - `/stitch-preview` to build an interactive prototype
   - `/stitch-export` to get the HTML code for any screen
   - `/stitch-deploy` to publish to Firebase Hosting

6. If they run into a "connection refused" or auth error after restarting:
   - Double-check the key was copied correctly (no extra spaces)
   - Confirm the key is from the same Google account that has Stitch access
   - They can re-run the `claude mcp add` command with the corrected key — it will overwrite the previous entry
