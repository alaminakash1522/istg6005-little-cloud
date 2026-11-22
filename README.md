# istg6005-little-cloud

A one-page personal portfolio website built with plain HTML, CSS and JavaScript — no frameworks, no build step. It currently uses sample data for a fictional developer ("Maya Tran"), ready to be swapped for real content.

## Features

- **Hero** with headline, call-to-action buttons and animated stat counters
- **About** section with avatar placeholder and short bio
- **Skills** grouped into cards (Frontend, Backend, DevOps & Cloud, Design)
- **Projects** grid with category filters (Web App, Dashboard, Mobile)
- **Experience** timeline
- **Testimonials** from clients
- **Contact** section with a demo form (shows a confirmation, does not send)
- Dark / light theme toggle (remembers your choice)
- Responsive layout with a mobile menu
- Scroll-reveal animations (disabled for users who prefer reduced motion)

## Project structure

```
.
├── .devcontainer/       # Dev container config (Ubuntu + Python)
├── project/
│   └── index.html       # The entire site: markup, styles and scripts
└── README.md
```

## Running locally

From the repository root:

```bash
cd project
python3 -m http.server 8000
```

Then open <http://localhost:8000>. In the dev container, VS Code forwards port 8000 automatically (check the **Ports** tab if it doesn't open).

You can also open `project/index.html` directly in a browser.

## Customizing

Most content lives in the data arrays at the top of the `<script>` block in `project/index.html`:

| Array          | Controls                          |
| -------------- | --------------------------------- |
| `skills`       | Skill cards and their tags        |
| `projects`     | Project cards and filter options  |
| `jobs`         | Experience timeline entries       |
| `testimonials` | Testimonial quotes                |

The name, hero text, about section and contact details are written directly in the HTML. Colors are defined as CSS variables in `:root` (light) and `[data-theme="dark"]` (dark).

## Tech

- HTML5, CSS3 (custom properties, grid, flexbox)
- Vanilla JavaScript (no dependencies)
- Google Fonts: Inter, JetBrains Mono
