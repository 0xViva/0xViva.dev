# Clean Canvas Design

## Intent and why
The current terminal-themed look is being retired so the site can be restyled from scratch while keeping all reusable code and assets.

## Goals
- Create a local branch `clean-canvas` from `master`; `master` keeps the old design.
- Keep the document shell, Header, Footer, and empty `<main>` body.
- Clear all page content from `views/home.templ`.
- Remove Tailwind and all styles/colors from the stylesheet and templates.
- Keep assets, components, GitHub logic, env variables, HTMX/JS wiring, and data structures.

## Non-goals
- Redesigning the page or adding replacement styles.
- Removing or rewriting Go/GitHub functionality.
- Deleting components that are not currently rendered.

## Approaches
- Only remove Tailwind CSS: leaves stale classes and visual overlays in the HTML. Not chosen because the canvas would not be clean.
- Strip styles and classes while keeping semantic HTML and components. Chosen; matches "no style or color just html" and leaves a clean base to rebuild on.
- Delete templates/components and rebuild from Go: too destructive; loses reusable components and GitHub rendering code.

## Constraints and decisions
- `style/input.css` is emptied and linked directly from the layout; the stale generated `style/output.css` is removed.
- Tailwind build steps are removed from `Taskfile.yaml`, `.air.toml`, and `Dockerfile`.
- `layout.templ`, `header.templ`, and `footer.templ` keep semantic structure; classes, decorative overlay divs, and color meta tags are removed.
- `home.templ` renders only the Layout wrapper with an empty body.
- Other components (`repo_card`, `repo_container`, `repo_error`, `form`, `submitted`, `failed`) stay, with presentational class/style attributes removed.
- Old styles and markup remain available in git history on `master`.
