# Pixel Infographic Generator

Turn any SVG or PNG shape into a **pixel infographic**: the shape is split into a square grid and every cell is filled with a category symbol, in exactly the percentages you set. Think unit chart / pictogram chart / isotype, but inside any silhouette you like (a footprint, a heart, a country map, a logo).

**Live demo:** https://buremiyen.github.io/pixel-infographic-generator/

![Pixel Infographic Generator screenshot](ekran.png)

> The interface is currently in Turkish (the tool was built as "Desen Doldurucu" for a graphic design course). The controls are listed in English below.

## Features

- **Any shape:** drag and drop an SVG or PNG. Detect the shape by transparency or by dark areas, or invert it. Built-in samples: footprint and heart.
- **Grid control:** number of columns, edge threshold and cell gap.
- **Categories:** name, percentage, colour and symbol for each. 11 built-in symbols, or upload your own SVG/PNG icon (optionally tinted to the category colour). Percentages are rounded to whole cells, and one click normalises them to 100%.
- **Distribution:** directional gradient with an angle, radial (centre outwards), clusters or random, with noise and a seed for repeatable results.
- **Big tiles:** merges neighbouring cells of the same category into 2×2 up to 5×5 symbols for visual rhythm.
- **Halo ring:** 1 to 6 rings of symbols around the shape, in checker, solid, sparse or fading patterns.
- **Export:** layered SVG (one group per category, ready for Adobe Illustrator / Figma / Inkscape), 4× PNG, and save/load settings as JSON.

## Usage

No install, no build, no server. Open `index.html` in a browser or use the live demo. Everything runs locally in your browser; your images are never uploaded anywhere.

## Use cases

Data-driven posters, sustainability and climate infographics, percentage breakdowns, editorial graphics, pictogram charts, generative pixel-art patterns.

## License

[MIT](LICENSE)

---

## Türkçe

**Desen Doldurucu:** Bir SVG ya da PNG şekli yükle, kategorileri ve yüzdelerini gir; şekil kare ızgaraya bölünür ve her hücre kategorisinin sembolüyle dolar. Kendi ikonlarını ekleyebilir, şeklin etrafına halka çizebilir, sonucu katmanlı SVG, PNG ya da JSON olarak indirebilirsin. Kurulum gerekmez, `index.html` dosyasını tarayıcıda açman yeterli.
