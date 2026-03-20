---
description: Export HTML code from a Stitch screen for development
allowed-tools: mcp__stitch__get_screen_code, mcp__stitch__get_screen_image, mcp__stitch__list_projects, mcp__stitch__list_screens, Write
argument-hint: "screen-id or screen-name"
---

Export the HTML/CSS code from a Google Stitch screen, ready for development: $ARGUMENTS

Follow these steps:

1. Identify the target screen. If a screen name or ID was provided, locate it:
   - If it looks like an ID, use it directly.
   - If it's a name, call `list_projects` then `list_screens` to find the matching screen ID. If multiple projects exist, ask the user which project the screen belongs to.

2. If no screen was specified, call `list_projects` and `list_screens` to present the user with a list of available screens to export.

3. Call `get_screen_image` to show the user the screen they're about to export, so they can confirm it's the right one.

4. Call `get_screen_code` to retrieve the HTML for the screen.

5. Display the HTML in the conversation.

6. Ask the user what they want to do with the code:
   - **Save as-is**: Write the HTML to `exports/[screen-name].html` in the outputs folder.
   - **Convert to React**: Convert the HTML to a functional React component with props and export it.
   - **Convert to Vue**: Convert the HTML to a Vue SFC (`.vue` file).
   - **Vanilla JS enhancement**: Add JavaScript interactivity (form handling, animations, etc.) to the static HTML.
   - **Full-stack scaffold**: Generate the frontend component plus a matching API/data schema based on the UI's content.

7. Perform the requested conversion or save.

8. Offer the next step: "Use `/stitch-deploy` to publish this to Firebase Hosting, or `/stitch-preview` to build the full interactive prototype."
