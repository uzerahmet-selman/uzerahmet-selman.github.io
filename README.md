# drahmetuzer.com

Doç. Dr. Ahmet Üzer'in Türkçe/İngilizce akademik sitesi. Hugo + [Hugo Blox](https://github.com/HugoBlox/kit) ile kurulmuştur. `main` dalına giden her değişiklik GitHub Pages'te otomatik yayınlanır.

## Nerede ne var?

| Değiştirmek istediğiniz | Dosya |
|---|---|
| Unvan, tanıtım, deneyim, eğitim, sosyal medya | `data/authors/me.yaml` (TR), `data/en/authors/me.yaml` (EN) |
| Yayınlar (iki dilde ortak) | `content/publications/` - her yayın bir dosya |
| Hakkımda sayfası (anasayfadaki kısa tanıtım `me.yaml` içinde) | `content/tr/about.md`, `content/en/about.md` |
| Fotoblog yazıları (en yenisi anasayfada sağda da görünür) | `content/{tr,en}/fotoblog/`, fotoğraflar `assets/media/fotoblog/` |
| Telefon, adres, randevu | `content/{tr,en}/_index.md` ve `content/{tr,en}/contact.md` |
| Fotoğraf | `assets/media/authors/me.jpg` |
| Renkler | `config/_default/params.yaml` |

## Yeni yayın eklemek

`content/publications/` içinde yeni bir `.md` dosyası açın:

```yaml
---
title: "Makale başlığı"
authors_text: "Üzer A., Yazar B."
date: 2027-01-31
publication: "Dergi adı"
volume: "44"
issue: "1"
pages: "1-10"
doi: "10.xxxx/xxxxx"
category: sci
---
```

`category`: `sci`, `esci`, `diger-dergi`, `bildiri` veya `kitap`. Bilinmeyen alanı satırıyla birlikte silin. Listede yalnızca yıl görünür.

## Yeni fotoblog yazısı eklemek

`content/tr/fotoblog/` ve `content/en/fotoblog/` içindeki `doymak-ve-aramak.md` dosyasını örnek alın. `title`, `date`, `url`, `photo`, `photo_alt` alanlarını değiştirin; `translationKey` iki dilde aynı olsun. Fotoğrafı yüklemeden önce konum bilgisini (EXIF) silin.

## Bu depoya asla koymayın

Depo herkese açıktır ve silinen dosyalar geçmişte görünmeye devam eder: hasta bilgisi, araştırma verisi, yayımlanmamış makale, şifre/anahtar, kimlik bilgisi, imza, kişisel telefon.

## Haklar

Site içeriği ve fotoğraflar © Ahmet Üzer, tüm hakları saklıdır. Şablon kodu MIT lisanslıdır (`LICENSE.md`). Yazı tipleri SIL OFL lisanslıdır (`static/fonts/`).
