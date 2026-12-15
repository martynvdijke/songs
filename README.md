# songs

A personal collection of songs: lyrics, notes, and the context around them,
published as a small documentation site via GitHub Pages.

## Status

Scaffolding only. No songs have been added yet; the pages describe how the
collection is organised and will be filled in as songs are written or collected.

## Structure

| Path | Purpose |
| --- | --- |
| `docs/` | Site content (Markdown), rendered with Zensical |
| `docs/index.md` | Landing page |
| `docs/songs/` | One page per song (placeholder until songs are added) |
| `zensical.toml` | Site configuration and navigation |
| `.github/workflows/docs.yml` | Builds the site and deploys it to GitHub Pages |

## Local preview

```bash
pip install zensical
zensical serve
```

Then open the local URL printed by Zensical.

## Contributing

- Add each song as its own Markdown file under `docs/songs/`.
- Add the page to the `nav` list in `zensical.toml`.
- Run `prek run --all-files` (or `pre-commit run --all-files`) before pushing.

Only add material you have the right to publish. If a song is a cover or
adaptation, note the original writer and rights status on its page.
