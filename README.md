# Minnesota Carlson Student AI Innovation Showcase

Public site for the AI Innovation Showcase in IDSC 4590, Agentic AI for Business Applications, at the Carlson School of Management, University of Minnesota.

<https://de4liu.github.io/agentic-ai-public/>

Each year lives under `docs/years/`. Project overviews can be added later as a page inside that year. This site does not publish student solutions.

Built with [Zensical](https://zensical.org/).

## Commands

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/zensical serve
```

Pushes to `main` publish the site through GitHub Pages.

## Layout

    zensical.toml
    docs/
        index.md
        years/2026/index.md
        years/2026/assets/banner.jpg
