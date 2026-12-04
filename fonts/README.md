# Bundled fonts

Self-hosted so pages look the same on every device without contacting Google Fonts.
Pages reference them as `../fonts/<file>` (same layout as `../photos/`); `templates/_shared/fonts.css`
declares them and `scripts/enhance_html.py` inlines that CSS.

| Family | Source (pinned) | Licence |
|---|---|---|
| Lora (variable, 400–700, upright + italic) | npm `@fontsource-variable/lora@5.3.0` via cdn.jsdelivr.net | SIL OFL 1.1 — `LICENSE-lora.txt` |
| Source Sans 3 (variable, 400–700, upright + italic) | npm `@fontsource-variable/source-sans-3@5.3.1` via cdn.jsdelivr.net | SIL OFL 1.1 — `LICENSE-source-sans-3.txt` |

Subsets: latin, latin-ext (Spanish), vietnamese. Chinese text uses system fonts.
Checksums: `SHA256SUMS` (`shasum -a 256 -c SHA256SUMS`). Downloaded 2026-12-03.
