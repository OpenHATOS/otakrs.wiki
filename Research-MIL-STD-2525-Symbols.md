# Research: MIL-STD-2525 symbol source for the desktop GUI

*Status:* Evidence collected; source recommendation awaits the maintainer · *Date:* 2026-12-11 · *Spike:* [#15](https://github.com/OpenHATOS/otakrs/issues/15) · *Tracker:* [#26](https://github.com/OpenHATOS/otakrs/issues/26)

## Question

Which redistributable MIL-STD-2525 / STANAG APP-6 symbol source can `otak-gui` vendor and render offline with `resvg`, and what is the initial offline acceptance case?

## Sources and provenance

| Source | Version | License | Provenance | Use |
|---|---|---|---|---|
| [`milsymbol`](https://www.npmjs.com/package/milsymbol) | 3.0.6 | MIT | npm tarball `https://registry.npmjs.org/milsymbol/-/milsymbol-3.0.6.tgz`, integrity `sha512-Mj4c9Mxb9SPAghQXj9+15ojiKTyjC6tzGvgNtPWnv4AHXL/m5CwauXyqPrZAr3DQEmhSAcP4xUbUP+aOovRJpw==`, git `906120c5cc9f1538d0a8aad0f07d12b2f63f32a8`, copyright Måns Beckman | Candidate renderer |
| ATAK `ms2525cd-mapping.csv` | ATAK-CIV 5.9.0.4 | tak.gov terms; do not redistribute | Extracted from `assets/ms2525cd-mapping.csv` in the local APK; 2,074 C→D rows | Reference only for legacy SIDC conversion |
| ATAK `iconset_fema.zip`, `iconset_numbers.zip` | ATAK 5.9 loadout | tak.gov terms; do not redistribute | Local tak-gov archives; PNG pins | Not a 2525 base set; emergency-service and letter-pin decorations only |

Source-inspection evidence: `milsymbol` builds symbols from SVG paths with no images. Version 3.0.6 documents support for MIL-STD-2525C, 2525D, 2525E, FM 1-02.2 and STANAG APP-6 B/D/E, and renders with 2525E/APP-6 E shapes by default.

## Coverage check

Generated with `milsymbol` 3.0.6 at `size: 64`, no text fields. Every SIDC was valid; every output contained no `href=`, `url(` or `font-family`.

| Case | SIDC | Geometry (px) | SVG bytes |
|---|---|---|---|
| Friendly ground unit | `SFGPUCI----K---` | 101.1 × 94.7 | 597 |
| Hostile ground unit | `SHGPUCI----K---` | 97.3 × 122.9 | 609 |
| Neutral surface unit | `SNGPUCI----K---` | 88.3 × 101.1 | 594 |
| Unknown | `UUUP-----------` | 101.1 × 88.3 | 286 |
| Hostile air unit | `SHAPMF----*****` | 75.5 × 88.3 | 613 |
| 2525E friendly infantry | `130310001412110000000000000000` | 101.1 × 86.7 | 749 |

Text fields change the result: `uniqueDesignation` adds `font-family="Arial"` and a wider box (for example 235.1 × 106.2 for `SFGPUCI----K---`). Keep labels out of the vendored SVGs and draw them in `egui` so the Flatpak does not depend on a system font.

## Offline render check

`inkscape 1.4.4` converted the six text-free SVGs to RGBA PNGs at their intrinsic sizes (for example 101 × 95 for the friendly ground unit). This proves the generated vectors render without a network or external assets, but it is not the `resvg` + Flatpak path yet.

Generated vector hashes (text-free):

```
1bcefde5caaf2fcf238ece93136eab4c955fdb56949a5adc740cd71a1b3a41cc  friendly-ground.svg
350dbf1669bcdc0fe068986b1b8c2209413c10fc547c8a9ac09a39555d490d27  hostile-ground.svg
bc867146ab3e3b1e0618ce7f1184ee8fb16662dbafb730dac869ed005348f8e0  neutral-surface.svg
db620905a48c75fa1cb7a4aacaccc04691de74385816d76bd9b0b8eb56216c44  unknown.svg
bfb69c526be0a51557f252415dcb87112686af1169277464a4193067b089c9e1  hostile-air.svg
75f6b84a75c230f4ee7d8e4594c475191ff7050204ca61ee89c33e059024c402  2525e-friendly-infantry.svg
```

## Recommendation

1. Use `milsymbol` 3.0.6 as the generation source. Pin the version, commit the MIT license and the provenance above, and vendor the generated SVG set with its hashes.
2. Generate glyphs without text fields. Render labels, quantity and direction marks in `egui`.
3. Convert CoT `type` values to SIDC with our own table. Use ATAK's `ms2525cd-mapping.csv` only as a reference for C→D conversion; do not commit the file.
4. Render with `resvg` (ADR-0008) and fall back to the unknown-affiliation symbol for an invalid SIDC or an unmapped CoT type.
5. Keep the generator deterministic: regeneration with the same version and options must reproduce the committed hashes.

## Initial offline acceptance case

Given a synthetic CoT fixture with eight events (friendly, hostile, neutral and unknown across ground, air and surface):

- the GUI shows each event with the correct frame, affiliation colour and function icon from the vendored set;
- no network request occurs and no system font is required;
- an event with an invalid or unmapped type falls back to the unknown symbol and still appears on the map;
- a 64 px render of each symbol matches its committed golden image.

## Gaps

- The `resvg` + Flatpak offline prototype is not built. It belongs to M5 after the M0–M4 code exists.
- The mapping from CoT `type` to SIDC is not written. ATAK's C→D table is reference evidence only.
- Coverage beyond the six cases above needs a matrix against the 2525E appendices before the set is frozen.
- The maintainer must approve `milsymbol` 3.0.6, the 2525E rendering baseline and the MIT attribution text.
- The generator location (`apps/otak-gui` build step or a checked-in script) depends on the M5 plan.

## Reproduction

```sh
mkdir -p /tmp/milsymbol-eval && cd /tmp/milsymbol-eval
npm init -y
npm install milsymbol@3.0.6 --no-audit --no-fund

node - <<'EOF'
const fs = require('fs');
const ms = require('milsymbol');
const rows = [
  ['friendly-ground', 'SFGPUCI----K---'],
  ['hostile-ground', 'SHGPUCI----K---'],
  ['neutral-surface', 'SNGPUCI----K---'],
  ['unknown', 'UUUP-----------'],
  ['hostile-air', 'SHAPMF----*****'],
  ['2525e-friendly-infantry', '130310001412110000000000000000'],
];
fs.mkdirSync('out', { recursive: true });
for (const [name, sidc] of rows) {
  const sym = new ms.Symbol(sidc, { size: 64 });
  fs.writeFileSync(`out/${name}.svg`, sym.asSVG());
  console.log(name, sym.isValid(), sym.getSize());
}
EOF

for f in out/*.svg; do inkscape "$f" --export-type=png --export-filename="${f%.svg}.png"; done
```
