# İğne

**A 9-pin dot-matrix printer typeface.**

![İğne](documentation/igne.png)

İğne (Turkish for "needle") brings back the sound and texture of the dot-matrix printer: the invoices, stock lists and bank statements of the 1980s, printed on continuous green-bar paper. Every pixel is one strike of a needle, so the letters are built from round, overlapping dots, and diagonals get an extra half-step dot as on a real 9-pin head. The letters share the 16-pixel skeleton of [Modul](https://github.com/serkankosemek-maker/modul).

![Regular and Bold](documentation/igne-family.png)

## Family

| Style | Strike |
|---|---|
| **Igne Regular** | one strike per dot |
| **Igne Bold** | emphasized, like the printer's own bold mode: every dot is struck twice, half a dot apart |

The family name inside the fonts is ASCII (`Igne`); "İğne" is the Turkish spelling and is used in the descriptions.

![Text](documentation/igne-text.png)

## Specs

- Cap height 10 px, x-height 7 px, ascenders 11 px, descender 3 px; 1 pixel = 128 units of a 2048-unit em; default line height 1.25 em
- For lists, receipts, invoices, labels, posters and packaging with a retro office look
- Latin: Turkish and all Western, Central and Eastern European alphabets (GF Latin Core), 361 characters plus 14 combining marks
- OpenType: `kern`, `tnum` (tabular figures), `zero` (slashed zero), `ccmp`, `mark`, `mkmk`

## Building

The letters are defined pixel by pixel in Python (`sources/glifler.py`, `sources/genis.py`) and shared with Modul. `sources/igne.py` draws every pixel as a needle dot (built on [Shapely](https://shapely.readthedocs.io)). With the Shapely version pinned in `requirements.txt`, every build gives byte-identical fonts.

```
cd sources
pip install -r requirements.txt
python igne.py ../fonts   # writes fonts/ttf and fonts/woff2
```

### UFO sources

`sources/ufo/` holds editable UFO sources for all 2 fonts, for font editors and for the Google Fonts toolchain. They are generated from the Python sources by `sources/ufo.py`, which runs the build and exports every font with its exact OpenType feature code (`features.fea`), so the two never drift apart. Built with fontmake or gftools, the UFOs give the same glyphs, metrics, features and shaping as the Python build.

```
cd sources
python ufo.py ../fonts          # rebuilds the fonts and regenerates the UFO sources
gftools builder config.yaml     # builds the fonts from the UFO sources (Google Fonts toolchain)
```

## License

Copyright 2026 The Igne Project Authors. This Font Software is licensed under the SIL Open Font License, Version 1.1 (see `OFL.txt`). The license is also available with a FAQ at https://openfontlicense.org

## Author

Serkan KÖSEMEK, Istanbul. More: [barkodyap.com/font](https://barkodyap.com/font)

---

**Türkçe:** İğne, nokta vuruşlu (9 iğneli) yazıcı fontudur: her piksel bir iğne vuruşu, harfler yuvarlak ve üst üste binen noktalardan oluşur. Regular ve Bold (her noktayı iki kez vuran "vurgulu" kip). Ücretsizdir; SIL Open Font License 1.1 ile kişisel ve ticari işlerde kullanılabilir, değiştirilebilir ve dağıtılabilir.
