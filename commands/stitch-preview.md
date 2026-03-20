---
description: Build an interactive prototype and open it in the browser
allowed-tools: mcp__stitch__build_site, mcp__stitch__list_projects, mcp__stitch__list_screens, mcp__stitch__get_screen_image, Write, Bash
argument-hint: "project-id or project-name"
---

Build a fully interactive prototype from the user's Stitch project and open it in the browser: $ARGUMENTS

Follow these steps:

1. Identify the target project. If a project name or ID was provided, use it. Otherwise, call `list_projects` and ask the user to select one.

2. Call `list_screens` for the project so you can show the user which screens will be included in the prototype.

3. Confirm with the user that they're ready to build the prototype with those screens.

4. Call `build_site` on the project. This compiles all screens into a multi-page routed site.

5. For each page returned in the build result:
   - Write the HTML to a local file at `/tmp/stitch-prototype/[route-path]/index.html`
   - Ensure the directory structure mirrors the routes (e.g., `/dashboard` → `/tmp/stitch-prototype/dashboard/index.html`)
   - The root route `/` writes to `/tmp/stitch-prototype/index.html`

6. After writing all files, create a simple navigation index if not already present:
   - Generate a `/tmp/stitch-prototype/nav.html` with links to all pages for easy browsing

7. Tell the user: "Your interactive prototype is ready! It has [N] screens. Open the file at /tmp/stitch-prototype/index.html in your browser to walk through the full flow."

8. Optionally display a screenshot of the first screen using `get_screen_image` for the first screen ID.

9. Offer next steps:
   - "Use `/stitch-export [screen-name]` to get the HTML code for any screen you want to develop."
   - "Use `/stitch-deploy` to publish this prototype to Firebase Hosting and get a live shareable link."
