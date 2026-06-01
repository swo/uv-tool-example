# uv tool example

## Usage

Install with `uv tool install git+https://github.com/swo/uv-tool-example`. Run with `uv run mytool`.

For development, run ephemerally and locally: `uvx --no-cache --from . mytool`.

## How it works

- The package is called `mytool`.
- Note the `[project.scripts]` in `pyproject.toml`, which gives the entrypoint to `mytool.cli`.
