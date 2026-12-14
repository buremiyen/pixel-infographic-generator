# Desen Doldurucu

Bir SVG ya da PNG şekli yükle, kategorileri ve yüzdelerini gir; şekil kare ızgaraya bölünür ve her hücre kategorisinin sembolüyle dolar. Yüzdeye dayalı "piksel" infografikler (örneğin ayak izi biçiminde bir dağılım) hazırlamak için yapıldı.

**Canlı sürüm:** https://buremiyen.github.io/desen-doldurucu/

![Desen Doldurucu ekran görüntüsü](ekran.png)

## Özellikler

- **Şekil:** SVG/PNG sürükle-bırak; saydamlığa ya da koyu alana göre algılama, tersine çevirme. Hazır örnekler: ayak izi, kalp.
- **Izgara:** Sütun sayısı, kenar eşiği ve hücre boşluğu ayarı.
- **Kategoriler:** Ad, yüzde, renk ve sembol. 11 hazır sembol ya da kendi SVG/PNG görselin (istersen kategori rengine boyanır). Yüzdeler tam hücre sayısına yuvarlanır, tek tıkla 100'e eşitlenir.
- **Dağılım:** Yönlü geçiş (açı ayarlı), merkezden dışa, kümeler ya da rastgele; dağınıklık ve tohum (seed) ayarı.
- **Büyük bloklar:** Aynı kategorideki komşu hücreleri 2×2 ile 5×5 arası büyük sembollerde birleştirir.
- **Çevre halkası:** Şeklin dışına 1–6 halka; dama, dolu, seyrek ya da solan desen.
- **Dışa aktarma:** Katmanlı SVG (Illustrator'da kategori başına grup), 4× PNG, ayarları JSON olarak kaydet ve geri yükle.

## Kullanım

Kurulum gerekmez. `index.html` dosyasını tarayıcıda aç ya da canlı sürümü kullan. Her şey tarayıcında çalışır; görseller hiçbir yere yüklenmez.

## Lisans

[MIT](LICENSE)

---

*English:* Desen Doldurucu turns any SVG/PNG shape into a square grid filled with category symbols in the percentages you set. Single HTML file, no install, runs fully in the browser. MIT licensed.
