---
description: Generate a new Stitch screen from a text description
allowed-tools: "mcp__stitch__generate_screen_from_text, mcp__stitch__get_screen_image, mcp__stitch__list_projects, mcp__stitch__list_screens"
argument-hint: "project-id-or-name  screen description"
---

Generate a new Google Stitch UI screen based on the user's description: $ARGUMENTS

Follow these steps:

1. Parse the arguments to identify:
   - The target project (by name or ID). If not provided, call `list_projects` and ask the user which project to add to.
   - The screen description. If not provided, ask the user to describe the screen they want.

2. If a project was found by name but you need the ID, call `list_projects` to find the matching project ID.

3. Write an enhanced screen generation prompt based on the user's description. Expand it to include:
   - Layout and component structure
   - Visual style consistent with the project (ask user if unknown)
   - Target platform
   - Color palette cues
   - Key interactive elements

4. Call `generate_screen_from_text` with the project ID and enhanced prompt. Use the user's description (or a cleaned version) as the screen name.

5. Immediately call `get_screen_image` and display the screenshot to the user.

6. Ask the user: "Happy with this screen, or would you like me to generate a variant with any adjustments?"

7. If the user wants a variant, adjust the prompt accordingly and repeat from step 4.

8. Once the user approves, confirm the screen name and ID, and suggest: "Use `/stitch-preview` to see the full interactive prototype, or `/stitch-export` to get the HTML code for this screen."
