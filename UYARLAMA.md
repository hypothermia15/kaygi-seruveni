# Uyarlama Kaydı — Kaygıyla Serüvenler!

- **Özgün eser:** [ncase/anxiety](https://github.com/ncase/anxiety) (*Adventures With Anxiety!*, Nicky Case & Monplaisir, 2019), `CC0 1.0` kamu malı ([`LICENSE.txt`](LICENSE.txt)).
- **Eşlikçi kaynak:** [Kaygı Kurdu ile Ruh Sağlığı İpuçları](https://hypothermia15.github.io/kaygi-kurdu/) ([`hypothermia15/kaygi-kurdu`](https://github.com/hypothermia15/kaygi-kurdu)).
- **Türkçe uyarlama:** Doç. Dr. Miraç Barış Usta (Ondokuz Mayıs Üniversitesi Tıp Fakültesi, Çocuk ve Ergen Ruh Sağlığı ve Hastalıkları Anabilim Dalı, Aralık 2026). Özgün yazarlar bu uyarlamayı incelemiş ya da onaylamış değildir.

> **Klinik uyarı:** Bu etkileşimli hikâye bilgilendirme ve psikoeğitim amaçlıdır; klinik değerlendirme veya tedavinin yerini tutmaz.

## Yapılan Değişiklikler

### 1. Arayüz ve Betik Yerelleştirmesi
- [`index.html`](index.html): `<html lang="tr">`, Türkçe sayfa başlığı ve paylaşım meta etiketleri (`Kaygıyla Serüvenler!`), içerik notları, ayarlar, hakkında penceresi ve köşe bağlantıları Türkçeleştirildi.
- `Kaygı Kurdu` eşlikçi bağlantıları: İçerik notları, *Hakkında* ekranı ve sağ alt köşedeki ruh sağlığı bağlantıları [`hypothermia15.github.io/kaygi-kurdu`](https://hypothermia15.github.io/kaygi-kurdu/) adresine yönlendirildi; Patreon bağış çağrısı kaldırıldı; `?c=1` küfürsüz/argo olmayan eğitimci modu eklendi.
- [`scripts/game/Options.js`](scripts/game/Options.js): İlerleme düğmesi (`"tıklayınca"` / `"otomatik"`) ve metin hızı ön izleme cümleleri (`"Bu hızda konuş"` / `"Bu yavaşlıkta konuş"`) Türkçeleştirildi.
- [`scripts/game/ContentNotes.js`](scripts/game/ContentNotes.js): Küfürsüz modda (`?c=1`) `#cn_cussing` öğesi yoksa hata fırlatılmasını önleyen null kontrolü eklendi.
- [`.nojekyll`](.nojekyll): GitHub Pages üzerinde statik sunum için eklendi.

### 2. Sahneler ve Diyaloglar (`scenes/*.md`)
- Tüm sahne ve bölüm dosyaları Türkçeye çevrildi ([`intro.md`](scenes/intro.md), [`intermission.md`](scenes/intermission.md), [`act1.md`](scenes/act1.md), [`act2.md`](scenes/act2.md), [`act3.md`](scenes/act3.md), [`act4.md`](scenes/act4.md)):
  - Bölüm adları: *I. Sandviç*, *II. Parti*, *III. Diğer Parti*, *IV. Diğer Sandviç*, *V. Emeği Geçenler* (`intro.md` bölüm seçimindeki özgün *"III. The Other Sandwich"* yazım hatası *"IV. Diğer Sandviç"* olarak düzeltildi).
  - Üç temel korku başlığı her yerde aynı tutuldu: **ZARAR GÖRMEK** (`harm`), **SEVİLMEMEK** (`alone`), **KÖTÜ BİRİ OLMAK** (`bad`).
  - Dinamik metin değişkenleri (`_.a2_hoodie_callback` ve `_.thanks_for`) Türkçe dilbilgisi ve akışla uyumlu biçimde yerelleştirildi.
  - Ağır küfürler ve açık cinsel argo ifadeleri ergenler, aileler ve tıp eğitimi bağlamına uygun şekilde yumuşatıldı; `?c=1` modunun süzebildiği hafif günlük ünlemlerde `^...^` biçimi korundu.
  - Tüm sahneler otomatik yapısal eşitlik denetiminden (`sections`, kod blokları, koşullar, atlama hedefleri, konuşmacı ön ekleri ve biçim işaretleri) geçirildi.

### 3. Görseller (`sprites/` ve `sharing/`)
- Türkçe başlık ve ekran yazıları için şu görseller özgün kare ızgaraları ve boyutları korunarak yerelleştirildi:
  - [`sharing/thumb.png`](sharing/thumb.png) (`sharing/thumb_no_words.png` zemininden üretildi)
  - [`sprites/intro/intro_logo.png`](sprites/intro/intro_logo.png)
  - [`sprites/ui/fear_captions.png`](sprites/ui/fear_captions.png)
  - [`sprites/intermission/youwin.png`](sprites/intermission/youwin.png)
  - [`sprites/about/replay.png`](sprites/about/replay.png)
  - [`sprites/about/cc0.png`](sprites/about/cc0.png)
  - [`sprites/act4/callback.png`](sprites/act4/callback.png)
  - [`sprites/credits/starring.png`](sprites/credits/starring.png)
  - [`sprites/credits/end_message.png`](sprites/credits/end_message.png)
  - [`sprites/credits/screens.png`](sprites/credits/screens.png)

## 7 Aralık 2026 Güncellemesi

- **Çevrimdışı PWA & Erişilebilirlik:** `manifest.webmanifest`, `sw.js`, `role="main"`, eksik görsel `alt` metni, `← Rehberler` bağlantısı ve `CITATION.cff` eklendi.
- **Kanıt Kaynakları:** Özgün oyun diyaloglarına dokunulmadan içerik notuna ve `README.md` dosyasına kaygı psikoeğitimi ve BDT literatüründen 5 doğrulanmış DOI (`10.1056/NEJMoa0804633`, `10.1038/nrn3524`, `10.1016/j.brat.2014.04.006`, `10.1016/j.jaac.2020.05.005`, `10.1002/14651858.CD013162.pub2`) ile sol üste sahneyi kapatmayan açılır *"Bu ne · Kimin için · Nasıl kullanılır · Sınır"* pusulası eklendi.

## 8 Aralık 2026 Görsel Güncellemesi

- Özgün oyun tuvaline dokunulmadan uyarlayanın sol üst açılır pusulasına (`assets/img/kapak-levha.jpg`) ve Open Graph kartına (`og-image.png`) koruyucu kurt, pusula ve aydınlık kemer yolunu betimleyen editoryal kapak levhası eklendi.

### 11 Aralık 2026 — Ruhsal Gelişim Atlası Bilimsel Eki ve GitHub Pro Yönetişimi
- Özgün etkileşimli deneyime dokunmadan izole `atlas-bilim.css`, `atlas-veri.js` ve `atlas-bilim.js` modülü eklendi.
- Açık / Sepya / Koyu okuma temaları, `A− / Aa / A+` yazı ölçeği, `/` ve `Ctrl+K` anlık arama, 5 gelişimsel/nörobiyolojik derinlik kartı, 3 kurgusal ÇRS eğitim vakası ve **17 PubMed/Crossref doğrulamalı DOI** kütüphanesi bütünleştirildi.
- `.github/CODEOWNERS`, `.github/copilot-instructions.md` ve otomatik bütünlük doğrulama CI akışı (`.github/workflows/dogrulama.yml`) eklendi.

### 26 Aralık 2026 — Geri çekilmiş kaynak ve dijital BDT özeti
- Miller ve Thabrew'in evrensel okul temelli e-sağlık meta-analizi (`10.1177/20552076241302204`, *Digit Health*, 2024) dergi tarafından 16 Haziran 2026'da geri çekildi (bildirim: `10.1177/20552076261453139`). Kaynak Atlas Eki'nden çıkarıldı; kütüphanede 16 DOI kaldı.
- "Dijital BDT, Okul Müdahaleleri ve Etkileşimli Psikoeğitim" kartının özeti kalan üç meta-analizin bulgularına göre yeniden yazıldı. Rehberliğin etkiyi artırdığı ifadesi, dayandığı meta-analizde anlamlı bulunmadığı için kaldırıldı.
