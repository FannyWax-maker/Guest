# CLAUDE.md

## Project Overview

**Vive Stays** is a single-page HTML application for managing guest check-in enquiries for short-term rental / Airbnb / OTA properties. The entire application lives in one self-contained file (`index.html`) with embedded CSS and JavaScript -- no build system, no frameworks, no external dependencies.

Data is stored exclusively in the browser via `localStorage`. There is no backend; email is handled through a `mailto:` link fallback.

## Repository Structure

```
Guest/
├── index.html          # The full application (HTML + CSS + JS)
├── Index.html          # Duplicate file (case-sensitivity artifact)
└── CLAUDE.md           # This file
```

This is a minimal repository. There is no `package.json`, no build tooling, and no test framework.

## Technology Stack

- **HTML5** with semantic elements (`<header>`, `<main>`, `<footer>`, `<section>`, `<form>`)
- **CSS3** with custom properties (CSS variables) for theming, CSS Grid, Flexbox
- **Vanilla JavaScript (ES6+)** -- arrow functions, template literals, `const`/`let`, optional chaining
- **No external dependencies** -- zero npm packages, no CDN imports

## Architecture

The application is structured in three sections within `index.html`:

1. **HTML (lines 4-176)** -- Form UI, header, recent enquiries section, footer
2. **CSS (lines 10-53)** -- Embedded `<style>` block with CSS custom properties
3. **JavaScript (lines 179-326)** -- Embedded `<script>` block with all logic

### Key JavaScript Components

| Function/Section | Lines | Purpose |
|---|---|---|
| `CONFIG` object | 180-190 | Central configuration (brand name, accent color, email, property list, storage key) |
| `loadSubmissions()` | 203-205 | Read enquiries from `localStorage` |
| `saveSubmissions()` | 206 | Write enquiries to `localStorage` |
| `renderRecent()` | 209-227 | Render stored enquiries as tiles in the UI |
| `toCSV()` | 232-238 | Convert submissions array to CSV string |
| `validate()` | 261-274 | Form validation (required fields, email format, honeypot) |
| Form submit handler | 276-319 | Collect form data, save locally, open mailto draft, show confirmation |

### Data Model

Each submitted enquiry is stored as a JSON object:

```js
{
  fullName, email, phone, reservationCode, property,
  checkInDate, checkInTime, guests, flightNumber, eta,
  message, idProvided, consent, submittedAt
}
```

Stored under `localStorage` key: `"enquiry_submissions_html_v1"`

## Development Workflow

### Running Locally

Open `index.html` directly in a browser. No server, build step, or installation is required.

```bash
# Any of these will work:
open index.html              # macOS
xdg-open index.html          # Linux
start index.html             # Windows
python3 -m http.server 8000  # Serve via local HTTP server
```

### Build / Test / Lint

There are **no build, test, or lint commands**. The project has no `package.json`, no CI/CD pipeline, and no automated tests. All changes are verified manually by opening the file in a browser.

## Code Conventions

### Naming

- **JavaScript variables/functions**: camelCase (`loadSubmissions`, `renderRecent`, `showError`)
- **Constants**: UPPER_CASE (`CONFIG`)
- **CSS classes**: short kebab-case or single words (`.wrap`, `.card`, `.ipt`, `.muted`, `.tile`, `.badge`)
- **HTML IDs**: camelCase (`enquiryForm`, `fullName`, `exportBtn`, `recentList`)

### CSS Design System

All theme colors are defined as CSS custom properties on `:root`:

| Variable | Value | Usage |
|---|---|---|
| `--bg` | `#fffbea` | Page background |
| `--card` | `#ffffff` | Card backgrounds |
| `--text` | `#111827` | Primary text |
| `--muted` | `#6b7280` | Secondary/helper text |
| `--accent` | `#f59e0b` | Brand highlight (amber) |
| `--ring` | `#fde68a` | Focus ring color |
| `--border` | `#00000010` | Subtle border color |

### Layout

- Max content width: **880px** (`.wrap`)
- Border radius: **12px** for inputs, **14-18px** for cards
- Responsive breakpoint: **720px** (switches to multi-column grid layouts)
- Mobile-first approach

### Patterns

- **Configuration object pattern** -- All customizable settings live in the `CONFIG` object at the top of the script block
- **Event-driven** -- DOM event listeners for form submission, button clicks
- **LocalStorage persistence** -- Simple JSON serialization with try/catch error handling
- **Honeypot spam protection** -- Hidden input field (`id="hp"`) catches bots
- **XSS prevention** -- HTML entities escaped in user-generated content (`s.message.replace(/</g,'&lt;')`)
- **CSV escaping** -- Proper quote-doubling for CSV export

## Configuration

To customize the application, edit the `CONFIG` object at `index.html:180`:

```js
const CONFIG = {
  brandName: "Vive Stays",
  accent: "#f59e0b",
  emailTo: "bookings@example.com",
  properties: [
    "Hardwick House – Derby",
    "Mercia Lodge – Coventry",
    "Burton Storage – Burton‑upon‑Trent",
  ],
  storageKey: "enquiry_submissions_html_v1"
};
```

## Security Considerations

- All data stays in the browser (`localStorage`) -- nothing is sent to a server
- Honeypot field for basic spam protection
- HTML escaping applied to user-generated content displayed in the UI
- File upload input captures filename only; files are not uploaded anywhere
- Email regex validation: `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`

## Known Issues

- `index.html` and `Index.html` both exist -- likely a case-sensitivity artifact. Only `index.html` (lowercase) should be the canonical file.
- The application is marked as a "demo" in the footer. To go live, a real backend (email service, Google Sheets, or server) would need to be connected.
- The `emailTo` is set to `bookings@example.com` (placeholder).

## Making Changes

When editing this project:

1. All changes go in `index.html` -- there is only one source file
2. CSS goes in the `<style>` block (lines 10-53)
3. HTML structure is in the `<body>` (lines 55-177)
4. JavaScript logic is in the `<script>` block (lines 178-326)
5. Test changes by reloading the file in a browser
6. Keep the single-file architecture -- do not split into separate CSS/JS files unless explicitly asked
