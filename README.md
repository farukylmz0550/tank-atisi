# Tank Atışı

Tarayıcıda çalışan, sıra tabanlı, çok oyunculu bir tank düellosu ve fizik laboratuvarı. Tek bir HTML dosyasından oluşur; kurulum, derleme veya internet bağlantısı gerektirmez.

## Oynanış

Oyuncular sırayla tanklarını yönetir: aracı hareket ettirir, namlunun açısını ve atış hızını ayarlar, ardından mermiyi ateşler. Mermiler yerçekimi altında eğik atış izler; arazi yüksekliği ve harita yerçekimi isabeti doğrudan etkiler. Rakip tanka isabet ettirmek para kazandırır, canını azaltır. Canı sıfırlanan tank elenir ve raund biter.

- Her raundu kazanan 1 puan alır; seçilen raund sayısı tamamlandığında en yüksek skorlu oyuncu maçı kazanır.
- Beraberlikte ek raund oynanır.
- Her başarılı isabet **+50 para** kazandırır; para mağazada harcanır.

### Oyun modları

| Mod | Açıklama |
| --- | --- |
| ⚑ Klasik | Herkes tek başına; son ayakta kalan (veya en çok puan toplayan) kazanır. |
| ⚑ Takımlı (2'ye 2) | Oyuncular iki takıma ayrılır; takım skorları toplanır. |
| ♛ Turnuva | Eleme usulü; yarı final ve final eşleşmeleri bir turnuva tablosunda gösterilir. |
| ◉ Fizik Laboratuvarı | Oyun dışı serbest atış denemesi; yörünge ve grafiklerle fiziği inceler. |
| 🧪 Sandbox | Tek tank, sınırsız yakıt ve mühimmat; sıra/raund yok. `R` haritayı yeniler. |

Botlar yalnızca **Klasik** modda kullanılabilir (takımlı, turnuva ve sandbox'ta bot yoktur). Her zorluktaki bot hareket eder, mühimmat seçer ve nişan alır; zorluk yalnızca nişan doğruluğunu değiştirir: **Kolay %15**, **Orta %45**, **Zor %75** isabet şansı.

## Mühimmat

Sürtünmeli modda hız limiti merminin kütlesine göre değişir; sürtünmesiz modda ise tüm mermiler aynı rotayı izler.

| Mühimmat | Kütle | Hasar | Etki alanı | Krater | Fiyat | Stok |
| --- | --- | --- | --- | --- | --- | --- |
| Small | 1 | 20 | 28 | 24 | ücretsiz | ∞ |
| Middle | 4 | 30 | 42 | 40 | 150 | 4 |
| Large | 9 | 45 | 58 | 60 | 225 | 3 |
| Sniper | 2 | 100 | 40 | 27 | 500 | 2 |
| Cannon Ball | 16 | 40 | 48 | 55 | 200 | 3 |
| Atomic | 25 | 1000 (dolaysız) | 50 | 110 | 1000 | 1 |

Atomic mermisi isabet noktasında öldürücüdür; orta ve uzak mesafede sırasıyla 60 ve 50 hasar verir. **Krater**, merminin zeminde açtığı tahribatın yarıçapıdır ve her mühimmatın krateri farklı boyuttadır; tank isabetlerinde bu değerin %70'i uygulanır.

## Mağaza

Sıranızdan önce veya sırasında mağazadan alışveriş yapabilirsiniz:

- **Hedefleme** (120) – Rakip tankı işaretler ve merminin izleyeceği yörüngeyi kesikli çizgiyle gösterir.
- **Kalkan** (55) – Bir sonraki isabetin hasarını azaltır.
- **Tamir** (45) – 30 can yeniler.
- **Yakıt** (30) – 12 yakıt doldurur; yakıt birikiminde üst sınır yoktur.

## Kaynaklar (yakıt ve mühimmat)

- Raund arasında hayatta kalan oyuncunun yakıtı ve mühimmat stoğu aynen devam eder.
- Elenen oyuncu yeni raunda en az başlangıç yakıtıyla (25) başlar; başlangıçtan fazla yakıtı varsa bu korunur.
- Mühimmat birikimi hiçbir zaman sıfırlanmaz.

## Haritalar

Düz ve dağlık arazi türleri; çimen, kum, beton ve kar temalarının yanı sıra yerçekimi 2 m/s² olan **Ay yüzeyi** haritası vardır. Tema her raund rastgele seçilebilir ya da sabit bir temada kalınabilir.

## Kontroller

### Klavye

| Tuş | İşlev |
| --- | --- |
| `A` / `D` | Tankı sola / sağa hareket ettir (yakıt harcar) |
| `←` / `→` | Açıyı azalt / artır |
| `↑` / `↓` | Atış hızını azalt / artır |
| `Enter` | Ateş et |
| `B` | Mağazayı aç |
| `Esc` | Duraklat / kapat |
| `Shift`+`Esc` | Maçı anında bitir ve sonuç ekranını aç |
| `R` | Sandbox'ta haritayı yeniden üret |

Açı, -10° ile 200° arasında ayarlanabilir; göstergede 90° tam ortadır ve her iki yönde de simetrik olarak okunur (sol taraf -10…89, sağ taraf 89…-10).

### Gamepad

| Girdi | İşlev |
| --- | --- |
| Sol çubuk / D-pad yatay | Hareket |
| Sol çubuk dikey / D-pad dikey | Açı |
| Sağ çubuk | Açı (yatay) ve hız (dikey) |
| A | Ateş |
| B | Mağaza |
| X | Seçili eşyayı kullan |
| Y | Sandbox'ta haritayı yenile |
| Start | Duraklat |

### Dokunmatik

Ekranın altındaki büyük düğmelerle hareket edin, açıyı ve hızı ayarlayın, eşya seçip kullanın, mağazayı açın ve ateş edin. Düğmelere basılı tutmak adımları tekrarlar. Telefonlar yatay modda oynanmalıdır.

## Fizik Laboratuvarı

Serbest atış denemeleri için ayrı bir sayfa:

- Yerçekimi seçimi: **Dünya** (10 m/s²) veya **Ay** (2 m/s²).
- Sürtünmeli (hız limiti) ve sürtünmesiz (ideal) modlar.
- Small, Middle, Large, Sniper, Cannon Ball ve Atomic mühimmatları ile kütle karşılaştırması.
- Yörüngenin yanında anlık grafikler: yükseklik–zaman, dikey hız–zaman, sürat–konum ve enerji–zaman.
- Kesikli çizgiyle ideal (sürtünmesiz) yörünge karşılaştırması; son atışlar soluk iz olarak saklanır.
- Çıktı bileşenleri: namlu hızı, v₀x/v₀y, uçuş süresi, tepe noktası ve iniş hızı.
- Canvas'a tıklayarak hedef işaretleyin; menzil farkı readout'ta gösterilir. "İzleri temizle" ile sıfırlayın.

## Ayarlar

Ana ses, müzik, ses efektleri, sessiz mod, parçacık yoğunluğu, ekran sarsıntısı ve koyu arayüz seçenekleri. Ayarlar yalnızca sayfa açıkken bellekte tutulur; sayfa yenilendiğinde sıfırlanır.

## İstatistikler

Maç sonunda oyuncu başına isabet, hasar, kazanç ve harcama, kazanılan raundlar gibi veriler tabloda gösterilir; en iyi değerler vurgulanır ve başarımlar (title) listelenir.

## Çalıştırma

`index.html` dosyasını modern bir tarayıcıda açmanız yeterlidir. Yerel sunucu gerekirse:

```bash
python3 -m http.server 8000
# http://localhost:8000 adresinden açın
```

## Proje Yapısı

| Yol | İçerik |
| --- | --- |
| `index.html` | Oyunun tamamı: HTML iskeleti, CSS ve JavaScript tek dosyada |
| `AGENTS.md` | Geliştirme rehberi (yapı, stil ve commit kuralları) |

Harici bağımlılık yoktur; tüm görseller (SVG/emoji), sesler ve grafikler dosyanın içindedir.

## Geliştirme Notları

- Tarz ve yapı kuralları için `AGENTS.md`'ye bakın: iki boşluk girinti, `camelCase` JS adları, kebab-case CSS sınıfları.
- Değişiklikten sonra oyunu tarayıcıda yükleyip etkilenen oynanışı, klavye/dokunmatik kontrolleri, yeniden başlatmayı ve konsol hatalarını kontrol edin.
- Görsel değişikliklerde dar/mobil ekran oranını da deneyin.

## Tarayıcı Desteği

Canvas, CSS grid ve modern JavaScript kullanır. Güncel Chrome, Firefox, Edge ve Safari sürümleriyle uyumludur.

## Katkı

Commit mesajları kısa ve emir kipiyle yazılmalıdır (örn. `Fix player movement at screen edge`). Pull request'lerde oyuncuya görünen değişiklik, yapılan manuel kontroller ve varsa ekran görüntüleri belirtilmelidir.
