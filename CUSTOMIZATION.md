# Customize your GitHub profile package

## Files

- `README.md` — the profile content and image/theme switching.
- `assets/hero-*.svg` — editable animated vector profile banner.
- `assets/hero-*.gif` — raster animation backups for contexts where SVG CSS animation is not played.
- `assets/projects-*.svg` — animated project showcase panel.
- `assets/workflow-*.svg` — illustrative lead workflow diagram.
- `assets/stack-*.svg` — custom technology icon panel.
- `.github/workflows/snake.yml` — optional daily contribution-snake generator.

Each visual has a dark and light version. The README uses `<picture>` and `prefers-color-scheme` to select the matching asset. Keep both versions in sync when editing text or layout. The SVG banner is the default; if its animation appears static in your browser, replace the `.svg` references in the first `<picture>` block with the matching `.gif` files.

## Quick edits

1. Change profile copy and project descriptions directly in `README.md`.
2. Update project URLs in the selected-builds list if a deployment or repository changes.
3. Edit the SVG text, colors and spacing in `assets/`. The main palette is declared near the top of each SVG generator's markup as hex values.
4. Keep SVGs self-contained. Do not add external fonts, scripts, images or JavaScript. Animations use CSS keyframes and respect `prefers-reduced-motion`. The GIF backups animate the orbital marker and terminal cursor.

## Enable the contribution snake (optional)

1. Upload the entire folder to the public repository named exactly `aawaizazhar`.
2. Open **Settings → Actions → General → Workflow permissions** and allow read/write access to repository contents if the workflow cannot publish its branch.
3. Open **Actions → Generate contribution snake → Run workflow**.
4. After the run succeeds, GitHub creates an `output` branch containing the two SVGs.
5. In `README.md`, remove the HTML comment around the `OPTIONAL CONTRIBUTION SNAKE` block.

The workflow uses the repository's built-in `GITHUB_TOKEN`; no personal access token is required. It updates once a day and on pushes to `main`.

## External service note

The two statistics cards use the public `github-readme-stats.vercel.app` service. The rest of the visual assets are stored in this repository. If the stats service is unavailable or rate-limited, remove that section or deploy your own instance. GitHub's native contribution graph still appears elsewhere on your profile page.

## GitHub profile repository checklist

- Repository name: `aawaizazhar` (must exactly match your GitHub username).
- Visibility: Public.
- Branch: `main`.
- Root file: `README.md`.
- Upload the `assets/` directory and `.github/workflows/` directory without renaming them.
