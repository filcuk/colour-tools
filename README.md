# <img src="app/res/app.svg" alt="" width="40" height="40">  Colour tools

Small static tools for working with colours. Live site: [filcuk.github.io/colour-tools](https://filcuk.github.io/colour-tools/)

![Screenshot of an example](/res/screenshot1.webp)

## Opacity match

When you need to use transparency **and** match a particular solid colour on a background, opacity match calculates the nearest opaque target colour or layer opacity.

1. Set **base colour** — the blended result you want to match.
2. Set **background colour** — the surface behind the semi-transparent layer.
3. Set **opacity** and click **Calculate Target**, set **target colour** and click **Calculate Opacity**, or click **Calculate both** to adjust target and opacity for the best match near your current settings.

The tool uses per-channel sRGB blending (`foreground × α + background × (1 − α)`). Opacity is the alpha byte (0–255) in `#RRGGBBAA`; only 8-bit channel rounding limits exact matches.

Results include a blended preview, output colour (`#RRGGBBAA` when target and opacity are set), match percentage, and a channel comparison chart.

## License

MIT — see [LICENSE](LICENSE).
