# AGENTS.md

lmcad provides parametric 3D solids from lmscript: OpenCASCADE B-rep modelling, volume checks and a software renderer that writes PNG, APNG and STL without a GPU. This public repository holds only the README, docs, images, videos, examples and install script (MIT, `LICENSE-examples`). Implementation source lives privately in `lmctlhq/lmcad`.

Start with [durable-memory/index.md](durable-memory/index.md) for repository context and verified checks.

## Relationships

```repo-map
repo: lmctl-ai/lmcad
depends_on: lmctl-ai/lmplot
docs_for: lmctlhq/lmcad
dependents: lmctl-ai/lmgallery, lmctl-ai/lmvideo, lmctlhq/lmfilament, lmctlhq/lmvideo
```

## Layout

- `README.md`: gallery of example results.
- `examples/*.lms` and `examples/README.md`: lmscript programs behind each picture.
- `docs/images`, `docs/videos`, `docs/third-party-licenses`: assets and license texts.
- `scripts/install-hosts.sh`: installs host binaries.
- `.github/workflows/public-ci.yml`: the only CI; do not edit it as part of docs work.

## Rules for agents

- Run an example from an empty directory: `lmscript examples/<name>.lms`.
- When adding an example, add its image and caption to the README gallery.
- Keep `THIRD_PARTY_NOTICES.md` and `docs/third-party-licenses` in step with bundled libraries.
- Do not commit secrets or scratch output. Markdown only, no emoji.
- Product docs: https://www.lmctl.com/tools/lmcad/
