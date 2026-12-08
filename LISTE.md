# 📌 tugpiksel — yorumdan gelen liste

Videoda "yoruma LİSTE yaz" dediğimiz içeriklerin tam hali burada. En yenisi en üstte.
Bunu kaybetme: linki **sonra.** uygulamasına kaydet, kendisi kategorilesin → [App Store](https://apps.apple.com/tr/app/id6819872471) · [Google Play](https://play.google.com/store/apps/details?id=com.goktug.sonra)

---

## 8 Aralık 2026 — 20:30 videosu: Telefonunda açık bırakmaman gereken 5 ayar

Hepsi ücretsiz, birkaç dokunuş. Menü adları telefon markasına ve sürüme göre biraz değişebilir; bulamazsan Ayarlar'ın arama kutusuna adını yaz.

### 1. Uygulama takibi / reklam kimliği
- **iPhone:** Ayarlar → Gizlilik ve Güvenlik → **Takip** → "Uygulamaların Takip İstemesine İzin Ver"i kapat. ([Apple](https://support.apple.com/en-us/102420))
- **Android:** Ayarlar → Gizlilik → Reklamlar (bazı sürümlerde "Reklamlar ve Dil ve giriş") → **Reklam kimliğini sil** ya da sıfırla. ([Google](https://support.google.com/googleplay/android-developer/answer/6048248))

### 2. Kesin konum
Hava durumu, market, sosyal medya gibi uygulamaların evinin tam yerini bilmesine gerek yok; yaklaşık konum yeter.
- **iPhone:** Ayarlar → Gizlilik ve Güvenlik → Konum Servisleri → uygulamayı seç → **Kesin Konum**'u kapat. ([Apple](https://support.apple.com/en-us/102647))
- **Android:** Ayarlar → Konum → Uygulama konum izinleri → uygulamayı seç → **Tam konumu kullan**'ı kapat. ([Google](https://support.google.com/android/answer/6179507))

### 3. Kilit ekranında bildirim içeriği
Telefon masadayken gelen mesajın ve doğrulama kodunun herkese görünmesini engeller.
- **iPhone:** Ayarlar → Bildirimler → **Önizlemeleri Göster** → "Kilitli Değilken" ya da "Hiçbir Zaman". ([Apple](https://support.apple.com/guide/iphone/change-notification-settings-iph7c3d96bab/ios))
- **Android:** Ayarlar → Bildirimler → Kilit ekranındaki bildirimler → **hassas içeriği gizle** (Pixel'de: Ayarlar → Güvenlik ve gizlilik → Diğer güvenlik ayarları → Kilit ekranındaki bildirimler). ([Google](https://support.google.com/android/answer/9079661))

### 4. Wi-Fi ağlarına otomatik katılma
Kafe, havalimanı gibi bir kez bağlandığın açık ağlara telefon kendiliğinden tekrar bağlanmasın.
- **iPhone:** Ayarlar → Wi-Fi → ağın yanındaki (i) → **Otomatik Katıl**'ı kapat ya da "Bu Ağı Unut". ([Apple](https://support.apple.com/en-us/102480))
- **Android:** Ayarlar → Ağ ve internet → Wi-Fi → kayıtlı ağa dokun → **Unut** (bazı telefonlarda "Otomatik bağlan"ı kapatma seçeneği de var).

### 5. Fotoğraflardaki konum bilgisi
Çektiğin fotoğrafın içine nerede çekildiği yazılıyor; paylaşınca ev adresin ele geçebilir.
- **iPhone:** Ayarlar → Gizlilik ve Güvenlik → Konum Servisleri → **Kamera** → "Hiçbir Zaman". Tek bir fotoğrafı paylaşırken: Paylaş → **Seçenekler** → Konum'u kapat. ([Apple](https://support.apple.com/guide/personal-safety/manage-location-metadata-in-photos-ips0d7a5df82/web))
- **Android:** Ayarlar → Konum → Uygulama konum izinleri → **Kamera** → "İzin verme" (ya da Kamera uygulamasının kendi ayarlarında konum kaydetmeyi kapat).

---

## 8 Aralık 2026 — 19:00 videosu: Android telefonu hızlı gösteren gizli ayar (animasyon ölçeği)

Telefon yavaşladı sanıyorsun ama çoğu zaman her açılışta ve geçişte animasyonu bekliyorsun. Animasyonları yarıya indirince uygulamalar anında açılıyormuş gibi gelir. Ücretsiz, uygulama gerekmez, istediğin an geri alınır.

### 1. Geliştirici seçeneklerini aç
- **Pixel ve çoğu Android:** Ayarlar → Telefon hakkında → **Derleme numarası**'na 7 kez dokun ("Artık geliştiricisiniz!" yazısı çıkar).
- **Samsung:** Ayarlar → Telefon hakkında → Yazılım bilgileri → **Yapım numarası**'na 7 kez dokun.
- Ekran kilidi şifreni sorabilir. Menü artık Ayarlar'da (Pixel'de Ayarlar → Sistem → Geliştirici seçenekleri, Samsung'da Ayarlar'ın en altında).

### 2. Animasyonları yarıya indir
Geliştirici seçenekleri içinde **Çizim** bölümüne in, şu üçünü **0,5x** yap:
- Pencere animasyonu ölçeği
- Geçiş animasyonu ölçeği
- Animatör süre ölçeği

💡 "Animasyon kapalı" da seçebilirsin ama 0,5x daha doğal görünür. Beğenmezsen üçünü tekrar 1x yap. Geliştirici seçeneklerindeki başka ayarlara bilmeden dokunma.

Kaynak: [Android geliştirici belgeleri](https://developer.android.com/studio/debug/dev-options)

---

## 8 Aralık 2026 — 13:00 videosu: Claude'un illegal özelliklerini kullanıyormuşsun gibi hissettiren 3 skill

Üçü de Anthropic'in resmi skill deposunda: [github.com/anthropics/skills](https://github.com/anthropics/skills) (açık kaynak, Apache 2.0).

1. **skill-creator:** Her gün yaptığın bir işi anlat, Claude o iş için sana özel yeni bir skill yazsın, test etsin ve iyileştirsin.
2. **canvas-design:** Poster, afiş, davetiye gibi tasarımları PNG ve PDF olarak hazırlar.
3. **webapp-testing:** Bilgisayarında çalışan siteni Playwright ile gerçek bir tarayıcıda açar, tıklar, ekran görüntüsü alır, hataları ve konsol kayıtlarını gösterir.

### claude.ai'de (Free, Pro, Max, Team, Enterprise)
1. Ayarlar → Capabilities: **kod çalıştırma ve dosya oluşturma** açık olsun.
2. **Customize → Skills**'e gir, Anthropic'in hazır skill'lerini aç/kapat.
3. Kendi skill'ini yüklemek için: Skills'te **+** → Create skill → Upload a skill → klasörün ZIP'i.

### Claude Code'da
```
/plugin marketplace add anthropics/skills
/plugin install example-skills@anthropic-agent-skills
```
Sonra sadece adını an:
```
skill-creator skill'ini kullan: her pazartesi yaptığım haftalık raporu benim için bir skill'e çevir.
```

💡 Ücretsiz. Kaynak: [Using skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude)

---

## 7 Aralık 2026 — 20:30 videosu: Claude'a ses dinletme, audio-transcriber skill'i

Claude ses dosyalarını kendi başına dinleyemiyor. Bu skill sesi Whisper ile yazıya çevirip Claude'a okutuyor.

**Neler yapıyor:** konuşmacı ve zaman damgalı metin · toplantı notu · uzun kayıtlar için özet · SRT/VTT altyazı. MP3, WAV, M4A, OGG, FLAC, WEBM ve video dosyalarıyla çalışıyor.

### Kurulum
1. Claude Code'u aç (terminal).
2. Şu komutu yapıştır:
```
npx skills add https://github.com/ericgandrade/claude-superskills --skill audio-transcriber
```
3. Claude'a ses dosyanı ver ve şunu yaz:
```
Bu kaydı konuşmacılara ve zamanlara ayırarak yazıya dök, sonra 5 maddelik bir özet ve toplantı notu çıkar.
```

💡 Skill Faster-Whisper/Whisper kullanıyor, API anahtarı istemiyor. Bilgisayarında Python ve ffmpeg kurulu değilse kurulum bunları isteyebilir. Üçüncü taraf bir skill olduğu için kurmadan önce GitHub sayfasına göz at.

---

## 7 Aralık 2026 — 19:00 videosu: Ctrl + V'nin büyük kardeşi, Win + V

Windows 10 ve 11'de pano geçmişi: son kopyaladığın 25 öğe (yazı, link, ekran görüntüsü) tek tuşta.

### Nasıl açılır
1. **Win + V**'ye bas.
2. İlk seferde çıkan **Aç** düğmesine tıkla (ya da Ayarlar → Sistem → Pano → **Pano geçmişi**'ni aç).
3. Bundan sonra kopyaladığın her şey listeye düşer. Birine tıkla, olduğun yere yapışsın.

### İşe yarayan ayrıntılar
- Sık kullandığın metni **sabitle** (öğenin yanındaki ··· → Sabitle). Sabitlenenler bilgisayarı kapatsan da silinmez.
- Sabitlenmemiş öğeler yeniden başlatınca temizlenir.
- Ayarlar → Sistem → Pano → **Cihazlar arasında eşitle** ile aynı Microsoft hesabındaki bilgisayarlar arasında da kullanabilirsin (isteğe bağlı).

💡 Şifre gibi hassas şeyleri kopyaladıysan listeden ··· → Sil ile kaldır.

---

## 7 Aralık 2026 — 13:00 videosu: Bilgisayarına program kurmana gerek bırakmayan 5 site

Hepsi tarayıcıda çalışıyor, kurulum yok.

1. **Squoosh** — https://squoosh.app
   Fotoğrafı kalitesini gözle görülür bozmadan küçültür, formatını çevirir (JPG, WebP, AVIF…). İşlem tarayıcında yapılır, ücretsiz.
2. **Excalidraw** — https://excalidraw.com
   Elle çizilmiş görünümlü şema, akış çizelgesi, taslak. Ücretsiz; linkle paylaşıp birlikte çizebilirsin.
3. **iLovePDF** — https://www.ilovepdf.com
   PDF birleştir, böl, sıkıştır, Word/Excel'e çevir. Temel araçlar ücretsiz (dosya boyutu ve sayı sınırı var).
4. **Remove.bg** — https://www.remove.bg
   Fotoğrafın arka planını saniyeler içinde siler. Ücretsiz indirme düşük çözünürlükte; tam çözünürlük kredi ister.
5. **Wormhole** — https://wormhole.app
   10 GB'a kadar dosyayı uçtan uca şifreli linkle gönderir. Linkler bir süre sonra kendiliğinden silinir.

💡 Kişisel belgeleri yüklemeden önce sitenin gizlilik notuna göz at; Squoosh dosyayı hiç yüklemeden tarayıcında işler.

---

## 6 Aralık 2026 — İşini 10 kat hızlandıran 5 hazır prompt

ChatGPT, Claude, Gemini… hangisini kullanıyorsan kopyala, köşeli parantezleri kendi bilginle doldur, gönder.

### 1) Metin özetleyici
```
Aşağıdaki metni oku. Bana şunları ver:
1) 3 cümlelik özet
2) En önemli 5 madde (her biri en fazla 12 kelime)
3) Metinde eksik kalan ya da şüpheli görünen 2 nokta
Dil: sade Türkçe. Metin:
[METNİ YAPIŞTIR]
```

### 2) E-posta yazıcı
```
Bana [KİME: ör. müdürüme / müşteriye] gidecek bir e-posta yaz.
Amaç: [NE İSTİYORSUN]
Ton: [resmi / samimi / kibar ama net]
Kurallar: en fazla 120 kelime, ilk cümlede amacı söyle, sonda net bir sonraki adım iste.
Ayrıca 3 farklı konu satırı öner.
```

### 3) Excel formülü bulucu
```
Excel'de [SÜTUNLAR: ör. A=tarih, B=ürün, C=tutar] var.
Yapmak istediğim: [ör. her ürünün aylık toplamını bulmak].
Bana Türkçe Excel'de çalışan formülü ver (fonksiyon adları Türkçe: ETOPLA, DÜŞEYARA vb.),
formülün her parçasını tek satırla açıkla ve olası hatayı nasıl düzelteceğimi söyle.
```

### 4) Sunum planlayıcı
```
[KONU] hakkında [SÜRE: ör. 10 dakikalık] bir sunum hazırlayacağım. Dinleyici: [KİM].
Bana 8 slaytlık plan çıkar: her slayt için başlık, 3 madde ve konuşurken söyleyeceğim tek cümle.
İlk slayt dikkat çeken bir soru ya da rakamla başlasın, son slayt tek bir çağrıyla bitsin.
```

### 5) Hata ayıklayıcı (kod / formül / ayar)
```
Şu hatayı alıyorum: [HATA MESAJI]
Ne yapmaya çalışıyordum: [AMAÇ]
Kullandığım şey: [ör. Python 3.12 / Excel / iPhone ayarı]
Kod veya adımlar: [YAPIŞTIR]
Önce hatanın en olası 3 sebebini sırala, sonra en olası olanı adım adım düzelt.
Emin olmadığın yerde bana soru sor, tahmin etme.
```

💡 İpucu: Cevap beğenmezsen "Daha kısa yaz", "Örnek ver" ya da "Bir uzman gibi eleştir" diye devam et.

---
Takip et: Instagram **@tugpiksel** · TikTok **@tugpixel** · YouTube **Tugpiksel**
