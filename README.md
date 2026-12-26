# AI-Econ Lab brand

```mermaid
flowchart TB
    accTitle: How the brand files reach the apps
    accDescr: The brand settings and the logo in this repository are copied every day into the years, months and regions repositories. Each live app shows them after its next deployment.

    brand["_brand.yml, logos/lab.svg<br/>in this repository"]:::data

    subgraph sync["sync_brand.yml in each app's repository, every day"]
        direction LR
        fetch["fetch both files"]:::step --> commit["commit them<br/>if they changed"]:::step
    end

    years["Years explorer"]:::result
    months["Months explorer"]:::result
    regions["Regions explorer"]:::result

    brand --> sync
    sync -->|next deployment| years
    sync -->|next deployment| months
    sync -->|next deployment| regions

    classDef data fill:#e4e4e4,stroke:#4e4e4e,color:#1a1a1a
    classDef step fill:#ffffff,stroke:#4e4e4e,color:#1a1a1a
    classDef result fill:#dccfe9,stroke:#6a408d,color:#1a1a1a
    style sync fill:none,stroke:#7e7e7e
    linkStyle default stroke:#7e7e7e
```

The gray box is the source, white boxes are steps, and purple boxes are the live apps.

The one canonical `_brand.yml` and logo for AI-Econ Lab's Shiny apps, so
each app reads the same identity instead of hand-edited copies drifting
apart from each other.

## What's here

- `_brand.yml` — colours (navy `#232b65` institutional identity + Okabe-Ito
  colour-blind-safe data palette), typography (system font stacks, no
  Google Fonts), and the logo reference. Mirrors the palette already
  defined in
  [`ai-econ-lab.github.io`](https://github.com/ai-econ-lab/ai-econ-lab.github.io)'s
  `assets/styles.css`.
- `logos/lab.svg` — the lab mark (navy plaque, "AIEL" monogram). The
  website itself renders this mark as styled text/HTML, not an image file;
  this SVG is a portable translation of that same treatment for contexts
  (like Shiny's `_brand.yml`) that need an actual image file. Treat it as
  provisional if an official logo file is ever produced.

## Consuming apps

- `ai-econ-lab/AI_Econ_daioe_years_v2`
- `ai-econ-lab/AI_Econ_daioe_months_v2`
- `ai-econ-lab/AI_Econ_daioe_years_regions`

Each keeps a local, vendored copy of `_brand.yml` and `logos/lab.svg`,
kept in sync by a small workflow in that app's own repo:
`.github/workflows/sync_brand.yml`, which runs daily and on demand,
fetches this repo's `main` branch content via `raw.githubusercontent.com`,
and commits only if something actually changed.

## Adding a new app

1. Copy `sync_brand.yml` from one of the consuming apps above into the new
   app's `.github/workflows/`.
2. Run it once (`gh workflow run sync_brand.yml`) to pull in `_brand.yml`
   and `logos/lab.svg`.
3. In `app.py`: `ui.page_opts(theme=ui.Theme.from_brand(__file__))` (Shiny
   Express) auto-discovers `_brand.yml` at the app root — no path needed.

## Changing the brand

Edit `_brand.yml` or `logos/lab.svg` here and push to `main`. Every
consuming app picks up the change within its own next scheduled sync (or
dispatch `sync_brand.yml` manually in that repo for an immediate pull).
