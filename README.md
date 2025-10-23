# UT AMRL RoboRacer Documentation

## Setup

Install project dependencies using the [uv](https://docs.astral.sh/uv/getting-started/installation/) python package manager:

```bash
uv sync
``` 

## Development

To build the documentation locally, run:

```bash
uv run mkdocs serve --live-reload
```

## Deployment

To deploy the documentation to Cloudflare Pages, simply commit your changes and push the changes to the main branch.

```bash
git push
```