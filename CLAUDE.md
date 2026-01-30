# CLAUDE.md

## Project Overview

Savens Stats Dashboard is a single-page static HTML application that displays iMessage group chat analytics for the "Savens" group (Dec 1, 2025 - Jan 28, 2026). It visualizes messaging statistics for 7 participants: Ashley, Alan, Renata, Harrison, Adam, Bianca, and Erin.

## Repository Structure

```
savens-stats/
├── index.html    # Entire application (HTML + CSS + JS, ~813 lines)
├── CLAUDE.md     # This file
└── .git/
```

This is a minimal, zero-dependency (no build tools) project. The entire app lives in a single `index.html` file.

## Tech Stack

- **HTML5** - Document structure with semantic `<section>` elements
- **CSS3** - Embedded in `<style>` tag; uses custom properties, Grid, Flexbox
- **Vanilla JavaScript** - Embedded in `<script>` tag at bottom of file
- **Chart.js 4.4.7** - Loaded via CDN (`cdn.jsdelivr.net`)
- **Google Fonts** - Inter (body) and JetBrains Mono (stats)

There is no build system, package manager, bundler, or test framework.

## Development Workflow

### Running Locally

Serve `index.html` with any static HTTP server. Examples:
```sh
python3 -m http.server 8000
# or
npx serve .
```

Internet connectivity is required for CDN dependencies (Chart.js, Google Fonts).

### Making Changes

All code lives in `index.html`. The file is organized in this order:
1. `<head>` - CDN imports and `<style>` block
2. `<body>` - HTML content sections
3. `<script>` - Chart.js configurations and Intersection Observer setup

### Testing

No automated tests. Verify changes by opening the page in a browser and checking visual output.

### Deployment

Static file hosting. No build step required.

## Code Conventions

### CSS

- **Theming via CSS custom properties** defined on `:root` (see lines 11-26 of `index.html`)
- **Dark theme**: background `#0a0e17`, cards `#131a2b`, text `#e8edf5`
- **Player colors** are named variables: `--ashley`, `--alan`, `--renata`, `--harrison`, `--adam`, `--bianca`, `--erin`
- **Mobile-first responsive** with a `@media (max-width: 640px)` breakpoint
- **BEM-like naming**: `.section-header`, `.award-card`, `.stat-bar-track`

### HTML

- Each dashboard section uses a `<section class="section fade-in">` wrapper
- Stats bars use inline `style="width: X%"` for dynamic fills
- Player color dots: `<span class="dot ashley"></span>`

### JavaScript

- Chart.js chart instances are created inline with configuration objects
- All data is hardcoded directly in the HTML/JS (no external data files or APIs)
- Scroll animations use the Intersection Observer API with the `.fade-in` class
- No modules, no imports, no framework abstractions

### Data Model

Statistics tracked per participant:
- Message count and percentage of total
- Reactions received/given (by type: loved, liked, laughed, emphasized, disliked, questioned)
- Average message length (characters)
- Like rate (reactions per message)
- Days active, hot/cold streaks
- Double/triple texts, conversation starters
- Response times (average and median)
- Late night activity (12-5 AM)
- Peak hours, questions asked, media shared, ALL CAPS count

## Key Constants

| Metric | Value |
|--------|-------|
| Total messages | 726 |
| Total reactions | 218 |
| Avg messages/day | 12.7 |
| Tracking period | Dec 1, 2025 - Jan 28, 2026 (57 days) |
| Participants | 7 |

## Git Info

- **Author**: Harrison Smith
- **Initial commit**: b344920 "Savens 2025-26 Season Stats"

## Guidelines for AI Assistants

1. **Single file** - All changes go in `index.html`. Do not split into separate CSS/JS files unless explicitly asked.
2. **Preserve the design system** - Use existing CSS custom properties for colors and theming. Follow the established dark-mode palette.
3. **Player colors are fixed** - Each participant has an assigned color. Always use the corresponding CSS variable.
4. **Data is hardcoded** - Statistics are embedded directly in HTML and JS. There is no data layer to update separately.
5. **Keep it static** - No server-side logic, no API calls, no database. This is a static dashboard.
6. **Chart.js patterns** - Follow existing Chart.js configuration patterns when adding new charts. Use the same styling (dark backgrounds, grid colors, font settings).
7. **Responsive** - Ensure any new sections work at both desktop and mobile (640px breakpoint).
8. **Animations** - New sections should include the `fade-in` class to match existing scroll-reveal behavior.
