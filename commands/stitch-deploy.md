---
description: Deploy a Stitch prototype to Firebase Hosting
allowed-tools: mcp__stitch__build_site, mcp__stitch__list_projects, mcp__firebase__hosting_deploy, mcp__firebase__hosting_list, mcp__firebase__project_list, Write, Bash
argument-hint: "project-id or project-name"
---

Deploy the user's Stitch design to Firebase Hosting and return a live shareable URL: $ARGUMENTS

Follow these steps:

1. Identify the Stitch project to deploy. If not specified, call `list_projects` and ask the user to select one.

2. Call `build_site` on the project to compile all screens into a routed site.

3. Write the build output to a local staging directory:
   - Each page's HTML goes to `/tmp/stitch-deploy/[route]/index.html`
   - Root route `/` goes to `/tmp/stitch-deploy/index.html`

4. Check Firebase project status:
   - Use Firebase MCP to list available Firebase projects.
   - If no project is set up, guide the user: "You'll need a Firebase project first. I can help you set one up at console.firebase.google.com, or if you already have one, tell me the project ID."
   - If a project is available, confirm which one to deploy to.

5. Deploy to Firebase Hosting using the Firebase MCP hosting deploy tool, pointing to `/tmp/stitch-deploy/` as the public directory.

6. Return the live URL to the user (format: `https://[project-id].web.app`).

7. Present a summary:
   - Number of screens deployed
   - Live URL
   - How to update: "Run `/stitch-deploy [project-name]` again any time after making changes to push an updated version."

8. Ask if the user wants to:
   - Add a custom domain (guide them to Firebase Hosting settings)
   - Add a Firestore backend to make the app data-driven
   - Set up Firebase Auth for the login/signup screens
