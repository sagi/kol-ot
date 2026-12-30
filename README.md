<p align="center">
  <img src="logo.svg" width="88" height="88" alt="Kol-Ot (קול-אות) logo">
</p>

# Kol-Ot (קול-אות)

**See how Hebrew sounds. · לראות איך עברית נשמעת.**

https://github.com/user-attachments/assets/9554c4b0-7af3-45d5-8e69-e75d73ef0127

Kol-Ot is a free and open-source Modern Hebrew dual-axis variable color font family (**Kol-Ot Sans** & **Kol-Ot Serif**, continuous `wght` 100–900 + `HELP` 0–100) paired with an offline **Chrome & Firefox extension**, inspired by [Say Sans](https://adam.am/saysans/) by Adam Miribyan. It reveals Modern Israeli Hebrew vowels, dagesh (`בּ כּ פּ`), sin (`שׂ`), silent letters, and word stress (`מלעיל / מלרע`) directly on plain, unpointed Hebrew text — and automatically converts words that already carry traditional Unicode nikud directly into Kol-Ot's 5 spoken forms without overriding author intent — using pure OpenType `GSUB` + `GPOS` + `COLR v0` + `fvar`, with **zero JavaScript**, **zero server calls**, and **0 px horizontal layout shift**.

Live demo & downloads: **https://kol-ot.org/** ([English](https://kol-ot.org/en/)) · Updates on X: **[@SagiKedmi](https://x.com/SagiKedmi)**

---

## Highlights & Measured Benchmarks

Verified against **25,006 strictly unseen held-out Hebrew word tokens** via HarfBuzz:

| Metric | Result |
|---|---|
| Hebrew word forms covered | **900,000+** (83,000+ exact words + 52,000+ root stems + 3-pass GSUB prefix peeling) |
| Context-sensitive homograph rules | **2,900+** multi-word `ChainContextSubst` rules (`ספר × 4`, `מדבר × 2`, `בירה × 2`, `את × 2`, `אוכל × 3`, `בית` constructs, numbers 11-19, gender agreement) |
| Held-out unseen token coverage | **99.6%** |
| Per-letter vowel accuracy | **99.1%** (96.9% full-word) |
| Existing Unicode nikud conversion | **99.4%** per-letter vowel accuracy on 10,000+ standard pointed words (0 raw mark leaks; smart kamatz katan, shva na/nach, silent grey letters, furtive patach, clean fade to `HELP 0`) |
| Horizontal layout shift (`HELP` 0 → 100) | **0 UPM / 0 px** across Sans and Book Serif |
| Webfont size (WOFF2, dual-axis `wght` + `HELP`) | **757 KB** (`KolOtSans.woff2`), **788 KB** (`KolOtSerif.woff2`) |

---

## Downloads

- **Webfonts (`fonts/`):** Ready-to-serve dual-axis WOFF2 files right in this repository (`fonts/KolOtSans.woff2`, `fonts/KolOtSerif.woff2`).
- **Browser Extensions (100% offline):**
  - **[Chrome Web Store (Live)](https://chromewebstore.google.com/detail/okpngdkhfnakkbnlnicpfjlnbfnfadbn):** One-click install for Chrome, Edge, and Brave (`Alt+K` toggle).
  - **Desktop, Kindle/Kobo & Offline ZIPs ([GitHub Releases](https://github.com/sagi/kol-ot/releases)):**
    - `KolOtSans.zip`: Variable TTF + WOFF2 (`variable/`) plus static Regular, Medium & Bold TTFs (`static/`) for macOS, Windows, Kindle, and Kobo.
    - `KolOtSans-Extension.zip`: Offline Chrome / Edge / Brave extension ZIP.
    - `KolOtSans-Firefox.zip`: Offline Firefox Desktop & Firefox for Android add-on ZIP.

---

## Font Axes, Layers & Palettes

| Control | CSS | Effect |
|---|---|---|
| Gradual training wheels | `font-variation-settings: "HELP" 100;` | `100` = full hints · `60` = Ulpan · `25` = consonants & stress · `0` = completely clean |
| Continuous weight | `font-weight: 300;` .. `800;` | Smooth variable weight across light, regular, medium, and bold |
| Hide vowels | `font-feature-settings: "ss01" 1;` | Hides the 5 red spoken vowel cues |
| Hide silent-letter grey | `font-feature-settings: "ss02" 1;` | Renders silent `א / ה / י` in normal ink |
| Hide stress bolding | `font-feature-settings: "ss03" 1;` | Disables same-width stressed syllable emphasis |
| Hide dagesh & sin dots | `font-feature-settings: "ss04" 1;` | Hides `בּ כּ פּ` and `שׂ` dots |
| Color palettes (`CPAL`) | `@font-palette-values` (`base-palette: 0 / 1 / 2`) | `0` = Light terracotta · `1` = Dark coral · `2` = E-Ink / monochrome print |

### Quick Web CSS

```css
@font-face {
  font-family: "Kol-Ot Sans";
  src: url("fonts/KolOtSans.woff2") format("woff2");
  font-weight: 100 900;
  unicode-range: U+0590-05FF, U+0020, U+0022, U+0027;
  font-display: swap;
}
@font-face {
  font-family: "Kol-Ot Serif";
  src: url("fonts/KolOtSerif.woff2") format("woff2");
  font-weight: 100 900;
  unicode-range: U+0590-05FF, U+0020, U+0022, U+0027;
  font-display: swap;
}

.hebrew-reading {
  font-family: "Kol-Ot Sans", system-ui, sans-serif; /* or "Kol-Ot Serif" for books */
  font-weight: 400;
  font-variation-settings: "HELP" 100;
  font-feature-settings: "ss01" 0, "ss02" 0, "ss03" 0, "ss04" 0;
}
```

### 30-Second Kindle & Kobo Install

1. Connect your Kindle or Kobo via USB.
2. Copy `static/KolOtSerif-Regular.ttf` and `static/KolOtSerif-Bold.ttf` (or `KolOtSans-Medium.ttf`) from `KolOtSans.zip` into the device's `fonts/` folder.
3. Open any Hebrew book → tap **Aa** → select **Kol-Ot Serif**.

---

## Reporting a Missing or Mispronounced Word

Because Kol-Ot runs purely inside OpenType shaping tables (with no cloud API), community reports directly improve future releases! [Open a word report issue](https://github.com/sagi/kol-ot/issues/new?template=vocalization-bug.yml) with:

- **Sentence:** the exact unpointed Hebrew phrase
- **Expected pronunciation:** how a native Israeli speaker reads it (e.g. `סַפָּר` / `sapar`)
- **Context rule needed?:** yes/no (if the word is a homograph whose reading depends on neighboring words)

---

## Commercial Licensing & Partnerships

Looking to deploy Kol-Ot inside an **e-reader app**, **graded children's book series**, **school / Ulpan network**, **website accessibility widget**, or compiled directly onto **your organization's proprietary brand typeface**?

Contact **`hello@kol-ot.org`** for commercial licensing, SDK access, and custom domain lexicons.

---

## Credits & Licensing Boundaries

- **Community Font Binaries (`KolOtSans`, `KolOtSerif`):** Licensed under the [SIL Open Font License 1.1](OFL.txt) with Reserved Font Names **`Kol-Ot`** and **`קול-אות`**, as derived from **Heebo** (Oded Ezer / Google Fonts, SIL OFL 1.1) and **Frank Ruhl Libre** (Yanek Iontef / Google Fonts, SIL OFL 1.1).
- **Kol-Ot Engine, Extension, Brand & Commercial Licensing:** The OpenType compiler engine, curated homograph context rules, Chrome/Firefox extension source, website, and `Kol-Ot` brand/logo are **All Rights Reserved** (extension is free for personal use; commercial redistribution, institutional deployment, and custom brand-font builds require a license from `hello@kol-ot.org`).
- **Hebrew Vocalization Data:** Derived from **Phonikud** (MIT License).
- **Inspiration:** Inspired by [Say Sans](https://adam.am/saysans/) by Adam Miribyan.
- **Author:** Made with ♥ in Tel Aviv by [Sagi Kedmi (@SagiKedmi)](https://x.com/SagiKedmi) on X.
- See [`credits.txt`](credits.txt) for full attribution details.
