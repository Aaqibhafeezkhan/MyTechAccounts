# MyTechAccounts

A personal dashboard for discovering and opening my developer, learning, data, research, community, and freelance profiles from one place.

**Live dashboard:** [aaqibhafeezkhan.github.io/MyTechAccounts](https://aaqibhafeezkhan.github.io/MyTechAccounts/)

## What it does

MyTechAccounts keeps external profiles in one searchable, lightweight directory. It is a static website built with plain HTML, CSS, and JavaScript, with no framework, package installation, backend, or build step.

### Features

- **Search:** Find profiles by platform name, category, or description.
- **Category filters:** Browse coding, learning, data, research, community, and freelance profiles.
- **Pinned profiles:** Keep frequently used accounts at the top. Pins are saved in the browser with `localStorage`.
- **Light and dark themes:** Your theme preference is remembered locally.
- **Platform icons:** Loads icons from Simple Icons and falls back to initials if an icon is unavailable.
- **Copy profile links:** Copy an account URL directly from its row.
- **Live summary:** Shows total and visible profiles, pinned profiles, and category totals.
- **Responsive layout:** Works across desktop and mobile screen sizes, with reduced-motion preferences respected.

## Run locally

No dependencies or build tools are required.

1. Clone the repository:
   ```bash
   git clone https://github.com/Aaqibhafeezkhan/MyTechAccounts.git
   cd MyTechAccounts
   ```
2. Open `index.html` in a browser.

   Alternatively, start a local static server:
   ```bash
   python -m http.server 8000
   ```
   Then visit [http://localhost:8000](http://localhost:8000).

The page uses external Google Fonts and Simple Icons assets, so those assets require an internet connection. The profile directory and interactions run in the browser.

## Add or update a profile

The profile directory is maintained in the `platforms` array near the top of the script in `index.html`. Add one object per account:

```js
{
  name: "ORCID",
  slug: "orcid",
  url: "https://orcid.org/0009-0004-5153-5715",
  cat: "research",
  desc: "researcher identifier and scholarly works",
},
```

Use these fields:

| Field | Purpose |
| --- | --- |
| `name` | Display name shown in the dashboard |
| `slug` | Simple Icons identifier used to load the platform logo |
| `url` | Destination profile URL |
| `cat` | Category used by the filter controls |
| `desc` | Short searchable description |

Choose a unique `slug`, use the canonical profile URL, and keep descriptions short. Category filters and summary counts are generated from the profile data, so a new category appears automatically.

## Deployment

The live dashboard is published with **GitHub Pages**:

- Repository: [Aaqibhafeezkhan/MyTechAccounts](https://github.com/Aaqibhafeezkhan/MyTechAccounts)
- Published site: [https://aaqibhafeezkhan.github.io/MyTechAccounts/](https://aaqibhafeezkhan.github.io/MyTechAccounts/)

The project is static and does not require a build pipeline. The published site serves the repository's HTML entry point.

## Tech stack

- HTML5
- CSS3
- Vanilla JavaScript
- Browser `localStorage` for theme and pinned-profile preferences
- [Simple Icons](https://simpleicons.org/) for platform logos
- [Google Fonts](https://fonts.google.com/) for Inter and JetBrains Mono

## Roadmap

Ideas under consideration:

- Keyboard shortcuts for search and navigation.
- Sorting profiles by name, category, or recently added.
- A recently visited section.
- Optional installable PWA support.

---

Maintained by [Aaqibhafeez Khan](https://github.com/Aaqibhafeezkhan).
