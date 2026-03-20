---
name: stitch-design-pipeline
description: >
  This skill should be used when the user wants to design a UI, create app screens,
  build a prototype, generate a website from a description, or deploy a design to Firebase.
  Trigger phrases include: "design a screen", "create a UI", "generate an interface",
  "make a prototype", "stitch a design", "build an app UI", "vibe design", "export
  my design", "deploy my Stitch project", or any mention of Google Stitch, Stitch MCP,
  or building web/mobile UI with AI. Also triggers for "build site from screens",
  "interactive prototype", or "deploy to Firebase Hosting".
version: 0.1.0
---

# Google Stitch Design Pipeline

This skill guides Claude through the complete E2E design workflow: from a text brief, through AI-generated screens, to an interactive prototype, to production-ready HTML, to a live Firebase deployment.

## Pipeline Overview

```
Idea (text brief)
    → Create Stitch Project
    → Generate Screens from prompts
    → Preview Screenshots
    → Build Interactive Prototype (in browser)
    → Export HTML/CSS code
    → Finalize full-stack code (Gemini / Claude)
    → Deploy to Firebase Hosting
```

## The MCP Tools Available

See `references/mcp-tools.md` for the full Stitch MCP tool reference.

### Stitch MCP (core design tools)

| Tool | What it does |
|------|-------------|
| `create_project` | Creates a new Stitch design project |
| `generate_screen_from_text` | Generates a UI screen from a text prompt |
| `get_screen` | Retrieves screen metadata |
| `get_screen_code` | Downloads the HTML/CSS code for a screen |
| `get_screen_image` | Downloads a screenshot of the screen (base64) |
| `build_site` | Compiles all screens into a routed interactive site |
| `list_projects` | Lists all Stitch projects for the account |
| `list_screens` | Lists all screens in a project |

### Firebase MCP (30+ tools for backend and deployment)

Firebase MCP tools auto-activate based on the project. Common tools include:
- Firestore CRUD operations
- Firebase Hosting deploy and preview
- Firebase Auth user management
- Cloud Functions management
- Firebase project configuration

## Workflow Guidance

### Starting a New Design

1. Ask the user for the app concept, target platform (web/mobile), and tone/style preferences.
2. Use `create_project` to initialize a named Stitch project.
3. Use `generate_screen_from_text` for each screen the user describes. Be descriptive in prompts — include layout, color palette, content type, and UI patterns (e.g., "A dark-mode dashboard for a fitness app with a weekly activity chart, step counter card, and bottom navigation bar").
4. Use `get_screen_image` to show the user the screenshot of each generated screen.

### Iterating on Designs

- Generate multiple screen variants by calling `generate_screen_from_text` again with adjusted prompts.
- Use comparative language in the prompt to guide refinements: "Same as before but with a blue header instead of green and a card grid instead of a list."
- Always show the screenshot after each generation so the user can see progress.

### Building the Interactive Prototype

Use `build_site` to compile all screens in the project into a fully routed interactive site. This returns HTML for each page. To preview it interactively in the browser:

1. Call `build_site` on the project.
2. Write the returned HTML to a local file (e.g., `prototype/index.html`).
3. Open it in the browser using Claude in Chrome or a local server.
4. Walk the user through the clickable prototype flow.

This simulates a real user journey across all screens.

### Exporting for Full-Stack Development

Use `get_screen_code` to extract production-ready HTML/CSS from any screen. This code is the handoff artifact for full-stack development.

After export:
- Use Claude to convert the HTML into React, Vue, or other framework components.
- Replace placeholder content with real data bindings.
- Add API calls, authentication, and business logic.
- If the user has a Gemini API key (from Google AI Studio), they can use Gemini models to generate the backend code that complements the Stitch-generated frontend.

### Deploying with Firebase

Use the Firebase MCP tools to deploy the finalized site:

1. Initialize a Firebase project if not already done (Firebase MCP: init).
2. Use Firebase Hosting tools to deploy the HTML/assets.
3. Optionally configure Firestore for data storage, Firebase Auth for user login, and Cloud Functions for serverless logic.

See `references/workflow-guide.md` for step-by-step deployment instructions.

## Prompt Writing Tips for Stitch

Better prompts produce better screens. Follow these patterns:

- **Specify the platform**: "A mobile app screen..." vs "A web dashboard..."
- **Name the component type**: "...with a hero section, feature card grid, and sticky header nav"
- **Include visual tone**: "...in a clean, minimal style with a dark navy and electric blue palette"
- **Describe interactions**: "...where the CTA button is prominent and above the fold"
- **Reference real apps for style**: "...inspired by Linear's UI density and Stripe's color use"

## First-Time Setup

If the Stitch MCP tools aren't available yet, direct the user to run `/stitch-setup`. This walks them through registering their API key via `claude mcp add` at user level — no browser OAuth, no env var needed.

Firebase MCP uses `firebase login` credentials — no additional setup needed after login.
