# Maintaining this profile

The public profile lives in `README.md`. Identity, featured repositories, palette,
and focus areas live in the tracked `config.yml`. The SVGs are generated files;
edit the configuration or generator rather than the SVGs themselves.

## Automatic updates

`Generate Profile SVGs` tests the generator, then refreshes all sixteen images
from real GitHub data at 04:23 and 16:23 UTC. It also runs after relevant changes
on `main`, or from Actions → Generate Profile SVGs → Run workflow. GitHub may
delay scheduled runs. Pull requests run validation with read-only permissions.

Generation uses the workflow's built-in `GITHUB_TOKEN`; no personal access token
or additional secret is needed. If GitHub data cannot be read, generation fails
and the previously committed images stay visible. Assets are only committed
when their contents change. The repository's existing Security Baseline remains
in place.

## Edit and validate locally

Use Linux Python 3.12 or newer and an isolated environment:

```sh
python3 -m venv .venv
.venv/bin/python -m pip install --require-hashes -r requirements-dev.txt
.venv/bin/python -m compileall -q generator tools tests
.venv/bin/python -m pytest -q -o addopts=--tb=short
```

Without a token, `.venv/bin/python -m generator.main` reads public REST data but
cannot draw the contribution calendar. Prefer the Actions workflow for complete
updates. `--demo` uses upstream sample data and must not be used for publication.

Each section has dark, light, mobile, and mobile-light variants, selected by the
README's `<picture>` elements. Motion follows the visitor's reduced-motion
preference; set `motion: false` for static artwork. Repository language shares
describe public code volume, not skill levels.

The upstream example config, README template, changelog, tests, and source fonts
are retained as reference material. See `NOTICE.md` for the pinned source and
license credits. The custom workflow and profile content are maintained here;
upstream changes should be reviewed before copying them in.

## Dependency updates

`requirements.in` and `requirements-dev.in` declare the direct dependencies.
The corresponding `.txt` files lock the complete dependency sets and distribution
hashes. Installation enforces those hashes. The HTTP dependency and transitive
IDNA and syntax-highlighting packages are pinned to patched versions rather than
the upstream template's outdated requirements.

After reviewing changes to the inputs, regenerate both locks with the existing
Linux `uv` tool, then run the tests and Security Baseline:

```sh
uv pip compile requirements.in --python-version 3.12 --universal --generate-hashes --no-header --no-annotate --output-file requirements.txt
uv pip compile requirements-dev.in --constraint requirements.txt --python-version 3.12 --universal --generate-hashes --no-header --no-annotate --output-file requirements-dev.txt
```

## Profile content and branding

The public README presents Agent Skills and Code Quality together in a compact
two-column row. Each project has one sentence and direct links; the four featured
agent skills remain in a collapsed details block. Keep setup instructions and
the full tool list in the project repositories. The Code Quality artwork is
loaded directly from its repository; both project images have the same 3:1 ratio
and use percentage widths to fit their columns. Its setup link targets the
specific companion skill, separately from the general Agent Skills plugin.

A three-column row follows for stark AI, servrox solutions and Panana Predictions. Each brand occupies
one cell, with its own logo, description and links. Images specify width only
so GitHub can preserve their aspect ratio when constraining mobile columns.
Discretionary soft hyphens (`&shy;`) in long words keep the three-column row within
narrow profile widths without changing the visible wording. Brand originals and provenance live in
`assets/brands/`. Keep essential descriptions as Markdown and verify both
light and dark picture variants when changing artwork. The language chart and activity are visible below the project links without
section headings. `languages.compact: true` omits the chart heading, divider and
declared stack; the default layout remains available to other configurations. Header image URLs carry a version query
to refresh stale image-proxy caches after editorial changes.

`profile.philosophy` supports multiple lines, including a separate attribution.
The mobile header places the full philosophy below the galaxy and grows its
frame to fit. The mobile sky uses a compact 350 px base frame and 110 px
radius; desktop keeps its existing geometry and quote beside the galaxy. Review content after role
changes, project launches, plugin distribution changes or broken destinations.
