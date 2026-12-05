# 🎛️ Text & Formula Synth

**🇹🇷 Türkçe** · [🇬🇧 English](#english)

Yazdığın metni, sayıları veya matematik formüllerini tarayıcıda gerçek zamanlı olarak müziğe ve renkli bir desen görseline dönüştüren, tek dosyalık bir Web Audio projesi.

> ⚠️ **Yapay zekâ bildirimi:** Bu proje, yapay zekâ (Claude – Anthropic) yardımıyla geliştirilmiştir. Kod, benim yönlendirmelerimle yapay zekâ tarafından üretilmiş ve düzenlenmiştir. Kullanmadan önce kodu kendi sorumluluğunuzda inceleyin.

## Özellikler
- **Metin / Sayı modu:** 0–5 arası rakamlar doğrudan nota olur, harfler otomatik sayıya çevrilir, boşluk sessizlik olur.
- **Formül modu:** `n` değişkeniyle formül yaz (ör. `(n*3) % 6`, `sin(n/2)*2.5+2.5`).
- **İşlem hesaplama:** `12+7*3` gibi bir işlem yazınca sonucu (`= 33`) gösterir, istersen sonucu ritme ekler.
- **Görselleştirme:** Renkli desen ızgarası, oynatma imleci ve frekans analizörü.
- **Dışa aktarma:** WAV ses dosyası ve PNG görsel.
- **Ses ayarları:** Sub-bass, tiz, yankı, hız, ses seviyesi, 4 ses karakteri.
- **21 dil:** Türkçe, English, Deutsch, Français, Español, Italiano, Português, Nederlands, Polski, Čeština, Svenska, Ελληνικά, Русский, Українська, العربية (RTL), हिन्दी, Bahasa Indonesia, Tiếng Việt, 中文, 日本語, 한국어. Dil tarayıcıdan otomatik seçilir ve hatırlanır.

## Kullanım
`index.html` dosyasını tarayıcıda aç. Kurulum veya bağımlılık yok. GitHub Pages ile de yayınlayabilirsin (Settings → Pages → `main` / root). Ses için bir kez **Oynat**'a basman gerekir; bu tarayıcı kuralıdır.

## Lisans
MIT – bkz. [LICENSE](LICENSE).

---

## English

A single-file Web Audio project that turns text, numbers or math formulas into music and a colourful pattern visual, in real time, in your browser.

> ⚠️ **AI disclosure:** This project was built with the assistance of AI (Claude by Anthropic). The code was generated and refined by the AI under my direction. Please review the code yourself before relying on it.

### Features
- **Text / Number mode:** digits 0–5 map directly to notes, letters are converted to numbers, spaces are rests.
- **Formula mode:** write formulas using `n` (e.g. `(n*3) % 6`, `sin(n/2)*2.5+2.5`).
- **Calculation:** typing an expression such as `12+7*3` shows its result (`= 33`) and can append it to the beat.
- **Visualisation:** colour pattern grid with playhead and spectrum analyser.
- **Export:** WAV audio and PNG image.
- **Sound controls:** sub-bass, treble, reverb, speed, volume, 4 timbres.
- **21 languages**, auto-detected from the browser and remembered.

### Usage
Open `index.html` in a browser. No install, no dependencies. Can be hosted on GitHub Pages. Press **Play** once, as browsers require a user gesture to start audio.

### License
MIT – see [LICENSE](LICENSE).
