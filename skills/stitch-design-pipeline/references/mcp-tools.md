# Stitch MCP Tool Reference

Full parameter reference for all Stitch MCP tools available via the `stitch` MCP server.

## create_project

Creates a new Stitch design project.

**Parameters:**
- `name` (string, required) — Project name
- `description` (string, optional) — Brief description of the project

**Returns:** Project object with `id`, `name`, `created_at`

**Example prompt:**
```
Create a Stitch project called "FitTrack Mobile App"
```

---

## generate_screen_from_text

Generates a UI screen from a natural language description. This is the core generation tool.

**Parameters:**
- `project_id` (string, required) — The Stitch project ID
- `prompt` (string, required) — Detailed description of the screen to generate
- `screen_name` (string, optional) — Name for this screen (e.g., "Login", "Dashboard")

**Returns:** Screen object with `id`, `name`, `status`

**Prompt tips:**
- Be specific about layout, colors, and component types
- Mention the target platform (mobile/web/tablet)
- Include tone and visual style cues
- Reference the screen's position in the user journey (onboarding, main dashboard, settings, etc.)

**Example prompts:**
```
"A mobile onboarding welcome screen with a centered illustration of a running shoe,
a bold headline 'Start Your Journey', a subtitle 'Track every step, every day',
and a large coral CTA button labeled 'Get Started'. Clean white background."

"A web analytics dashboard in dark mode with a left sidebar nav, a top header with
user avatar and notification bell, three KPI cards (Users, Revenue, Conversions)
with sparklines, and a large line chart below. Navy and electric blue color palette."
```

---

## get_screen

Retrieves metadata for a specific screen.

**Parameters:**
- `screen_id` (string, required) — The screen ID

**Returns:** Screen metadata including `id`, `name`, `project_id`, `status`, `created_at`

---

## get_screen_code

Downloads the production HTML/CSS code for a screen.

**Parameters:**
- `screen_id` (string, required) — The screen ID

**Returns:** HTML string containing the complete screen markup and inline styles

**Use cases:**
- Handoff to developers
- Converting to React/Vue components
- Adding to a full-stack codebase

---

## get_screen_image

Downloads a screenshot of the generated screen as a base64-encoded image.

**Parameters:**
- `screen_id` (string, required) — The screen ID

**Returns:** Base64 image data (PNG)

**Note:** Always call this after `generate_screen_from_text` to show the user what was created. Display the image in the conversation.

---

## build_site

Compiles all screens in a project into a fully routed interactive website. Maps each screen to a URL path and generates the complete HTML for the site.

**Parameters:**
- `project_id` (string, required) — The Stitch project ID

**Returns:** Object with a `pages` array, each containing:
- `route` — URL path (e.g., `/`, `/dashboard`, `/settings`)
- `screen_name` — Name of the screen
- `html` — Complete HTML for that page

**Use cases:**
- Creating the interactive prototype
- Generating the final deployment package

---

## list_projects

Lists all Stitch projects for the authenticated account.

**Parameters:** None

**Returns:** Array of project objects with `id`, `name`, `screen_count`, `created_at`

---

## list_screens

Lists all screens within a project.

**Parameters:**
- `project_id` (string, required) — The Stitch project ID

**Returns:** Array of screen objects with `id`, `name`, `status`, `created_at`
