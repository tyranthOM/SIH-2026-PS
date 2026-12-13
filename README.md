# SIH 2026 Problem Statement Explorer

Offline-first browser explorer indexing all 226 Smart India Hackathon 2026 problem statements by domain, category, and nodal ministry.

- **Live Deployment:** https://sih-2026-ps-livid.vercel.app
- **Interactive 60fps Intro:** https://sih-2026-ps-livid.vercel.app/intro

## Directory Structure

```text
SIH-2026-PS/
├── SIH-26-main/
│   ├── index.html                 # Landing screen with live 3D intro stage & Live Demo player
│   ├── sih2026_explorer.html      # 226-statement searchable index and detail modal
│   ├── favicon.svg                # Custom SVG mark
│   ├── intro.html                 # 60fps Bang Motion 3D opener
│   ├── promo.mp4                  # Rendered walkthrough video
│   ├── privacy.html               # Privacy Policy
│   └── terms.html                 # Terms & Conditions
├── vercel.json                    # Vercel outputDirectory & cleanUrls config
└── README.md
```

## Quick Start

Serve `SIH-26-main/` locally or open `SIH-26-main/index.html` directly:

```bash
npx serve SIH-26-main
```

## Core Pipeline

1. **Embedded 226-PS Dataset:** Stores all 226 statement records directly in client JavaScript for instant sub-millisecond filtering.
2. **Multi-Facet Filter:** Filter simultaneously by free-text keyword, domain theme, Software vs. Hardware category, and ministry/organization.
3. **Full Specification Modal:** Inspect background, description, expected solution, and submission deadline for each statement.
