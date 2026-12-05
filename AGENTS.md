# Repository Guidelines

## Project Structure

This repository is intended to contain a browser game implemented in an HTML file at the project root. Keep the game’s entry point easy to find. If the page currently embeds CSS and JavaScript, keep related changes together; if the project already has separate asset folders, follow that layout and avoid duplicating files. No source, test, or asset files were visible in the available workspace when this guide was prepared, so confirm the actual layout before adding directories or moving files.

## Build, Run, and Development

No package manifest or build scripts were visible. For a self-contained HTML game, open the HTML file in a modern browser to play it. If browser restrictions require a local server, run `python3 -m http.server 8000` from the repository root, then visit `http://localhost:8000/`. Stop the server with `Ctrl-C`.

## Coding Style

Use consistent two-space indentation in HTML, CSS, and JavaScript. Keep HTML semantic, use descriptive `camelCase` names for JavaScript variables and functions, and use lowercase kebab-case for CSS classes. Prefer small functions with clear names, and keep gameplay behavior separate from presentation where practical. Match the existing file’s style when it becomes available.

## Testing

No automated test framework or test files were visible. After a change, load the game in a browser and check the affected gameplay, keyboard or pointer controls, restart behavior, and browser console for errors. Check a narrow/mobile viewport when the change affects layout. Add automated tests only if a test setup is introduced.

## Commits and Pull Requests

Git history was not available in this workspace, so existing commit conventions could not be confirmed. Use a short, imperative commit subject, such as `Fix player movement at screen edge`. Pull requests should describe the player-visible change, list manual checks performed, link related issues when applicable, and include screenshots for visual changes.

## Configuration and Assets

Do not add secrets or machine-specific paths to the game. Keep new images, audio, and other assets in the project’s established asset location, and use relative paths so the game works when served locally.
