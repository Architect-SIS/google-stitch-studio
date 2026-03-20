---
description: Start a new Stitch design project from a brief
allowed-tools: mcp__stitch__create_project, mcp__stitch__generate_screen_from_text, mcp__stitch__get_screen_image, mcp__stitch__list_screens
argument-hint: "app brief description"
---

Start a new Google Stitch design project based on the user's brief: $ARGUMENTS

Follow these steps exactly:

1. If no brief was provided, ask the user: "What are you building? Give me a quick description of your app — who it's for, what it does, and any visual style preferences."

2. Once you have the brief, ask the user to confirm the app name and the 3–5 key screens they want to start with (e.g., Landing, Login, Dashboard, Profile). Suggest sensible defaults based on the brief if they are unsure.

3. Call `create_project` with a clear, descriptive project name derived from the app brief.

4. For each confirmed screen, call `generate_screen_from_text`. Write detailed prompts that include:
   - The screen name and its role in the user journey
   - Layout description (header, content area, footer, sidebar, etc.)
   - Color palette and visual tone from the brief
   - Key UI elements and components
   - Target platform (mobile or web)

5. After each screen is generated, immediately call `get_screen_image` to retrieve and display the screenshot.

6. After all screens are generated, show a summary:
   - Project name and ID
   - List of screens created with their IDs
   - Suggest next steps: "You can now use `/stitch-screen` to add more screens, `/stitch-preview` to build an interactive prototype, or `/stitch-export` to get the code."
