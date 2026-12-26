# 📌 tugpiksel — yorumdan gelen liste

Videoda "yoruma LİSTE yaz" dediğimiz içeriklerin tam hali burada. En yenisi en üstte.
Bunu kaybetme: linki **sonra.** uygulamasına kaydet, kendisi kategorilesin → [App Store](https://apps.apple.com/tr/app/id6819872471) · [Google Play](https://play.google.com/store/apps/details?id=com.goktug.sonra)

---

## 26 Aralık 2026 — 20:30 videosu: Excel'de 5 formül, beşincisi saatlik işi tek hücrede bitiriyor

Hepsi Microsoft 365, Excel 2021/2024 ve **Excel'in web sürümünde** var (web için ücretsiz Microsoft hesabı yeter). Türkçe Excel'de bağımsız değişkenler **noktalı virgülle (;)** ayrılır. Örnekler şu tabloya göre: A sütunu Ad, B sütunu Şehir, C sütunu Satış (satır 2–8).

1. **EĞERHATA** — formül hata verirse (#YOK, #SAYI/0! …) onun yerine senin yazdığını gösterir. Örnek: listede olmayan birini arayınca #YOK yerine "Bulunamadı".
```
=EĞERHATA(DÜŞEYARA("Ali"; A2:C8; 3; YANLIŞ); "Bulunamadı")
```
2. **METİNBİRLEŞTİR** — bir aralığı tek hücrede, araya ayraç koyarak birleştirir; boşları atlayabilir.
```
=METİNBİRLEŞTİR(", "; DOĞRU; A2:A8)
```
3. **SIRALA** — tabloyu formülle sıralar, asıl veri yerinde kalır. Örnek: satışa göre büyükten küçüğe (3. sütun, -1 = azalan).
```
=SIRALA(A2:C8; 3; -1)
```
4. **BENZERSİZ** — tekrar edenleri atar, temiz liste verir. Örnek: şehirlerin tekrarsız listesi.
```
=BENZERSİZ(B2:B8)
```
5. **FİLTRE** — şarta uyan bütün satırları tek hücreden çeker. Örnek: yalnız İzmir'dekiler, yoksa "Yok" yaz.
```
=FİLTRE(A2:C8; B2:B8="İzmir"; "Yok")
```
Birleştirme fikri: `=SIRALA(FİLTRE(A2:C8; B2:B8="İzmir"); 3; -1)` → İzmir'dekileri satışa göre sıralı getirir.

Resmi sayfalar: [BENZERSİZ](https://support.microsoft.com/tr-tr/office/benzersiz-i%C5%9Flevi-c5ab87fd-30a3-4ce9-9d1a-40204fb85e1e) · [FİLTRE](https://support.microsoft.com/tr-tr/office/filtre-i%C5%9Flevi-f4f7cb66-82eb-4767-8f7c-4877ad80c759) · [SIRALA](https://support.microsoft.com/tr-tr/office/s%C4%B1rala-i%C5%9Flevi-22f63bd0-ccc8-492f-953d-c20e8e44b86c) · [METİNBİRLEŞTİR](https://support.microsoft.com/tr-tr/office/metinbirle%C5%9Ftir-i%C5%9Flevi-357b449a-ec91-49d0-80c3-0e8fc845691c) · [EĞERHATA](https://support.microsoft.com/tr-tr/office/e%C4%9Ferhata-i%C5%9Flevi-c526fd07-caeb-47b8-8bb6-63f3e417f611)

---

## 26 Aralık 2026 — 19:00 videosu: Google hesabına hangi cihazlar girmiş? 2 dakikada bak (Güvenlik Kontrolü)

Ücretsiz, telefonda ve bilgisayarda aynı.

**Cihazları gör ve tanımadığını at** — [Google Hesabı](https://myaccount.google.com) › **Güvenlik ve oturum açma** › **Cihazlarınız** › **Tüm cihazları yönet** › tanımadığın cihaza dokun › **Oturumu kapat**. Aynı adla birden fazla oturum görürsen hepsini kapat (Google'ın önerisi). Tanımadığın bir cihaz ya da etkinlik varsa şifreni de değiştir · [Google Hesabı Yardım](https://support.google.com/accounts/answer/3067630?hl=tr)

**Güvenlik Kontrolü** — [myaccount.google.com/security-checkup](https://myaccount.google.com/security-checkup) › **Başlayın**. Cihazlarını, son güvenlik etkinliklerini ve hesabına erişimi olan uygulamaları tek tek gösterir, öneri verir. Yaklaşık 2 dakika.

---

## 26 Aralık 2026 — 13:00 videosu: Beş site, sıfır kurs parası (matematikten kodlamaya)

1. **Khan Academy** — matematik, fen, ekonomi dersleri Türkçe; kâr amacı gütmeyen, tamamen ücretsiz → https://tr.khanacademy.org
2. **freeCodeCamp** — kodlamayı sıfırdan öğretir (Python, web, veritabanı); kurslar, projeler ve sertifikalar ücretsiz. Arayüz İngilizce, ilerlemeni kaydetmek için ücretsiz hesap → https://www.freecodecamp.org
3. **Desmos** — denklemi yaz (ör. `y=3sin(x)`), grafiği anında çizer; kaydırıcı ekleyip oynatabilirsin. Türkçe arayüz, ücretsiz, üyelik istemez → https://www.desmos.com/calculator?lang=tr
4. **Wolfram|Alpha** — integral, denklem, birim çevirme… yaz, cevap ve grafik gelsin (ör. `integrate x^2 sin x`). Temel kullanım ücretsiz; adım adım çözüm Pro'da → https://www.wolframalpha.com
5. **Google Arts & Culture** — dünyanın müzelerinin koleksiyonları, yüksek çözünürlüklü tablolar ve sanal turlar; ücretsiz, Türkçe → https://artsandculture.google.com

---

## 26 Aralık 2026 — Carousel: Claude'un illegal özelliklerini açıyormuş gibi hissettiren 6 skill

Kaynak: Anthropic'in resmi deposu [anthropics/skills](https://github.com/anthropics/skills) (Apache-2.0). Skill'ler Free, Pro, Max, Team ve Enterprise planlarında var. **Şart:** Claude'da Settings › Capabilities › **Code execution and file creation** açık olsun. İlk dördünü (Anthropic skill'leri) Claude gerektiğinde kendisi kullanır; diğerlerini [skill listesinden](https://claude.ai/customize/skills/yours) açarsın · [Claude Yardım: Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

1. **xlsx** — formüllü, grafikli Excel dosyası oluşturur ve düzenler. Örnek: "Bu fiş listesini aylık gelir-gider tablosuna çevir, kâr sütunu ve grafik ekle." → https://github.com/anthropics/skills/tree/main/skills/xlsx
2. **docx** — başlıklı, içindekiler tablolu, sayfa numaralı Word belgesi yazar/düzenler. Örnek: "Bu notlardan iki sayfalık staj raporu yaz." → https://github.com/anthropics/skills/tree/main/skills/docx
3. **pptx** — düzenlenebilir PowerPoint sunumu hazırlar. Örnek: "Bu makaleden 8 slaytlık sunum hazırla, konuşmacı notları da olsun." → https://github.com/anthropics/skills/tree/main/skills/pptx
4. **pdf** — PDF birleştirir, böler, sayfa siler, metin/tablo çıkarır, form doldurur. Örnek: "Bu üç PDF'i birleştir, 2. sayfayı sil." → https://github.com/anthropics/skills/tree/main/skills/pdf
5. **theme-factory** — sunuma, belgeye, sayfaya 10 hazır renk ve yazı tipi temasından birini uygular ya da yeni tema üretir (örnek skill, listeden aç). → https://github.com/anthropics/skills/tree/main/skills/theme-factory
6. **algorithmic-art** — p5.js ile kaydırıcılı, özgün üretken sanat yapar: akış alanları, parçacıklar (örnek skill, listeden aç). → https://github.com/anthropics/skills/tree/main/skills/algorithmic-art

İpucu: Kendi skill'ini de yükleyebilirsin: skill klasörünü ZIP yap › claude.ai/plugins › Add › Upload plugin.

---

## 25 Aralık 2026 — 20:30 videosu: 5 prompt, 2027 planın on dakikada hazır

ChatGPT ya da Gemini'nin ücretsiz sürümünde, aynı sohbette sırayla kullan. Her birinde soruları cevapla, sonra bir sonrakine geç.

1. **Yılını değerlendir**
```
2026 yılımı değerlendirmeme yardım et. Bana tek tek sor: bu yıl beni en çok gururlandıran üç an, enerjimi en çok tüketen üç şey, yarım kalan işler. Her cevabımdan sonra bir sonraki soruya geç. Sonunda kısa bir özet çıkar: neyi sürdürmeliyim, neyi bırakmalıyım?
```
2. **Üç hedef seç**
```
Bu özete bakarak 2027 için en fazla üç hedef seçmeme yardım et. Her hedefi ölçülebilir yaz (ne, ne kadar, ne zamana kadar). Gerçekçi olmayanı söyle ve küçült. Bana önce hangi alanlarda (sağlık, iş/okul, para, ilişkiler, kişisel gelişim) hedef istediğimi sor.
```
3. **Aylara böl**
```
Bu üç hedefi on iki aya böl. Her ay için her hedefe tek bir somut adım yaz, tablo yap: Ay | Hedef 1 | Hedef 2 | Hedef 3. İlk ay çok kolay olsun, zorluk yavaş artsın. Haziranda bir ara değerlendirme ayı koy.
```
4. **Alışkanlık takibi**
```
Bu planı her gün yapılacak en fazla üç küçük alışkanlığa çevir (her biri 10 dakikadan kısa). Bana 30 günlük bir takip tablosu hazırla: satırlar gün, sütunlar alışkanlıklar, kutulara ✓ koyacağım. Bir günü kaçırırsam ne yapacağımı da tek cümleyle yaz.
```
5. **Pazar kontrolü**
```
Bana her pazar 5 dakikada cevaplayacağım beş kontrol sorusu yaz: bu hafta ne iyi gitti, ne aksadı, neden, gelecek hafta neyi değiştireceğim, plana sadık mıyım (1–10). Ben cevapları buraya yapıştırdığımda planı gerekirse güncelle ve bir sonraki haftanın tek önceliğini söyle.
```

İpucu: Çıkan aylık tabloyu Google Takvim'e ya da Notion'a geçir. Yapay zekâya sağlık, borç gibi çok kişisel ayrıntıları yazmak zorunda değilsin; genel ifadeler de yeter.

---

## 25 Aralık 2026 — 19:00 videosu: İki harf yaz, e-posta adresinin tamamı çıksın (Metin Değişimi)

Ücretsiz, telefonda zaten var.

**iPhone** — Ayarlar › Genel › Klavye › **Metin Değişimi** › sağ üstte **+** › **İfade** alanına e-posta adresini, **Kestirme** alanına iki harf yaz (ör. `ep`) › Kaydet. Artık `ep` yazınca adres öneri olarak çıkar, boşlukla yerleşir. Yazarken 🌐/😊 tuşuna basılı tutup Klavye Ayarları'ndan da girebilirsin. iCloud açıksa diğer Apple aygıtlarına da gelir · [Apple Destek](https://support.apple.com/tr-tr/guide/iphone/iph6d01d862/ios)

**Android (Gboard)** — Gboard ayarları (klavyedeki ⚙) › **Sözlük** › **Kişisel sözlük** › dili seç › **+** › kelimeyi/adresi yaz, altındaki **Kısayol** alanına iki harf yaz. Kısayolu yazınca öneri çubuğunda çıkar, dokunman yeter.

Fikir: e-posta (`ep`), ev adresi (`ev`), IBAN (`ib`), sık yazdığın cevaplar ("Toplantıdayım, sonra arayacağım"). Kestirme olarak gerçek bir kelime seçme, yoksa her yazışında araya girer.

---

## 25 Aralık 2026 — 13:00 videosu: Google'ın Haritalar'a sakladığı 4 özellik

Hepsi Google Haritalar uygulamasında ücretsiz (Android/iPhone).

1. **Çevrimdışı haritalar** — profil resmin › **Çevrimdışı haritalar** › **Kendi haritanızı seçin** › alanı ayarla › **İndir**. İnternet yokken araçla yol tarifi çalışır; toplu taşıma, bisiklet ve yürüyüş tarifleri çevrimdışı çalışmaz. Bazı ülke ve bölgelerde indirilemeyebilir · [Haritalar Yardım](https://support.google.com/maps/answer/6291838?hl=tr)
2. **Gerçek zamanlı konum paylaşımı** — profil resmin › **Konum paylaşımı** › **Yeni paylaşım** › süreyi seç (ör. 1 saat ya da "Siz kapatana kadar") › kişiyi seç › **Paylaş**. Google hesabı olmayana "Panoya kopyala" ile 24 saatlik bağlantı gönderebilirsin. İstediğin an aynı menüden durdurursun · [Haritalar Yardım](https://support.google.com/maps/answer/15437054?hl=tr&co=GENIE.Platform%3DAndroid)
3. **Mesafe ölç** — haritada yer adı olmayan bir noktaya basılı tut (kırmızı raptiye) › **Mesafe ölç** › haritayı kaydırıp **Nokta ekle (+)**. Alttaki sayı kuş uçuşu toplam mesafedir · [Haritalar Yardım](https://support.google.com/maps/answer/1628031?hl=tr&co=GENIE.Platform%3DAndroid)
4. **Street View'da eski yıllar** — Android: **Katmanlar** › **Street View** › Kapat › mavi çizgilerden birine dokun › **Daha fazla tarih göster** › alttaki banttan yıl seç. Bilgisayarda Pegman'i haritaya sürükle › **Diğer tarihleri göster**. Her konumda geçmiş görüntü yoktur · [Haritalar Yardım](https://support.google.com/maps/answer/3093484?hl=tr&co=GENIE.Platform%3DAndroid)

---

## 24 Aralık 2026 — 20:30 videosu: Telefonundaki 5 gizli çöplük, yılbaşından önce boşalt

Hepsi ücretsiz. Silmeden önce ne gittiğine bak; bazı adımlar geri alınamaz.

1. **WhatsApp** — Ayarlar › **Depolama ve veriler** › **Depolama alanını yönet**. Üstte WhatsApp'ın kapladığı yer yazar; "Öğeleri gözden geçir ve sil" bölümünde **5 MB'tan büyük** ve çok kez iletilmiş dosyaları seçip sil. Sohbet tek tek: sohbet adına dokun › Depolama alanını yönet. Silinen medya yalnız senden silinir, sohbet kalır · [WhatsApp Yardım](https://faq.whatsapp.com/5503646096388294/?cms_platform=android&locale=tr_TR)
2. **Google Fotoğraflar** — uygulamada sağ üstte profil fotoğrafına dokun › **Bu cihazda yer açın** › Android'de "Cihazda … yer açın", iPhone'da "Bu cihazdan … öğeyi sil" › Sil. Yalnız buluta yedeklenmiş fotoğrafların telefondaki kopyası silinir. iPhone'da sonra Fotoğraflar uygulamasında **Son Silinenler**'i de boşalt · [Google Fotoğraflar Yardım](https://support.google.com/photos/answer/6128843?hl=tr)
3. **iPhone Saklama Alanı** — Ayarlar › Genel › **iPhone Saklama Alanı**. Önerilerdeki **Kullanılmayanları Kaldır** açılırsa az kullandığın uygulamalar kaldırılır ama belgeleri ve verileri kalır; simgeye dokununca geri yüklenir. Listeden en çok yer kaplayan uygulamayı da görürsün · [Apple Destek](https://support.apple.com/tr-tr/guide/iphone/iph47c931112/ios)
4. **Files by Google (Android)** — Files uygulaması › Menü › **Temizle** › "İstenmeyen dosyalar" kartında **… MB'ı temizle** › Temizle. Geçici dosya ve önbellekleri kalıcı siler · [Files Yardım](https://support.google.com/files/answer/9713869?hl=tr)
5. **Chrome önbelleği (Android)** — Chrome › Diğer (⋮) › **Tarama verilerini sil** › zaman aralığını seç › Diğer seçenekler › yalnız **Önbelleğe alınan resimler ve dosyalar**'ı işaretle › **Verileri sil**. Geçmişin ve şifrelerin kalır; çerezleri seçersen sitelerden çıkış yaparsın · [Chrome Yardım](https://support.google.com/chrome/answer/2392709?hl=tr&co=GENIE.Platform%3DAndroid)

---

## 24 Aralık 2026 — 19:00 videosu: 20 dakikalık YouTube videosunu 30 saniyede özetle (Gemini)

Ücretsiz Gemini ile, Google hesabınla.

1. YouTube'da videonun altındaki **Paylaş** › **Kopyala**.
2. [gemini.google.com](https://gemini.google.com) ya da Gemini uygulamasını aç, bağlantıyı yapıştır ve yanına `özetle` yaz.
3. Devamında soru sor: `Malzemeleri listele`, `Bu videodan sınavda çıkabilecek 5 soru yaz`, `Hangi adımları atladım?` gibi. Ya da linksiz: `… konusunu anlatan videoları bul`, sonra `İlk videoyu özetle`.

Şart: Gemini'de **Etkinliği Sakla** ayarı açık olmalı ([myactivity.google.com/product/gemini](https://myactivity.google.com/product/gemini)); kapalıyken çalışmaz. Gemini YouTube'daki herkese açık bilgileri kullanır; Live sohbetlerinde bu özellik şimdilik yok · [Gemini Yardım](https://support.google.com/gemini/answer/16622858?hl=tr)

---

## 24 Aralık 2026 — 13:00 videosu: Gemini'nin bedava sürümündeki 3 özellik

Üçü de Türkiye'de Gemini'nin ücretsiz planında listeleniyor ([plan sayfası](https://gemini.google/subscriptions/?hl=tr)).

1. **Beceriler (Skills)** — bir kez yazdığın talimatı kaydet, sohbette `/` yazıp seç; Gemini uygun olduğunda kendisi de kullanır. Beceriler sayfasından boş ya da hazır şablonla oluşturulur. Eski Gem'ler Kasım 2026'dan itibaren kişisel hesaplarda becerilere dönüştürülüyor · [Beceri oluşturma](https://support.google.com/gemini/answer/17094296?hl=tr)
2. **Canvas** — gemini.google.com'da metin kutusunun altında Dosya ekle › **Canvas**; belge, slayt, uygulama ya da kod yazar, yanda açılan panelde düzenlersin. Sağ üstteki Oluştur ile Sesli Özet'e ya da teste çevirebilirsin · [Canvas Yardım](https://support.google.com/gemini/answer/16047321?hl=tr)
3. **Deep Research** — konuyu yaz, Gemini yüzlerce kaynağı tarar ve birkaç dakikada kapsamlı bir rapor hazırlar; raporu Canvas panelinden paylaşabilir, dışa aktarabilir ya da Sesli Özet'e çevirebilirsin. Günlük istek sınırı var · [Deep Research Yardım](https://support.google.com/gemini/answer/15719111?hl=tr)

---

## 23 Aralık 2026 — 20:30 videosu: Sunumu tasarımcı işi gibi gösteren 5 bedava site

Hepsi tarayıcıda açılıyor, hesap açmadan kullanılıyor. Lisans notlarını kendi sayfalarından kontrol etmeyi unutma.

1. **Google Fonts** — ücretsiz, açık lisanslı yazı tipleri; sunumda ve ticari işte kullanılabilir · [fonts.google.com](https://fonts.google.com)
2. **Unsplash** — ücretsiz yüksek çözünürlüklü fotoğraflar; Unsplash Lisansı ile ticari kullanım serbest, fotoğrafçıyı anmak nazik olur (Unsplash+ işaretli olanlar ücretli) · [unsplash.com](https://unsplash.com)
3. **Phosphor Icons** — 9.000'den fazla ikon, 6 farklı kalınlık; SVG/PNG indir, MIT lisanslı · [phosphoricons.com](https://phosphoricons.com)
4. **Coolors** — Boşluk tuşuna bastıkça yeni renk paleti üretir, beğendiğin rengi kilitlersin; temel özellikler ücretsiz, Pro ücretli · [coolors.co](https://coolors.co)
5. **unDraw** — sunum ve sitelere hazır çizimler; rengini kendi rengine göre değiştirip SVG/PNG indir, atıf gerekmez · [undraw.co](https://undraw.co)

---

## 23 Aralık 2026 — 19:00 videosu: On saniyede belge tara, PDF Drive'da

Android'de Google Drive uygulamasıyla ([resmi yardım sayfası](https://support.google.com/drive/answer/3145835?hl=tr)):

1. Google Drive'ı aç, **sağ alttaki Kamera simgesine** dokun.
2. Kamerayı belgeye tut; mavi çizgi kırpılacak alanı gösterir. Fotoğrafı çek.
3. Düzenle: Kırp ve döndür, Filtre, **Temizle** (leke ve parmak izi), başka sayfa için **Ekle (+)**.
4. **Bitti**'ye dokun, dosya adını yaz, **.pdf** seç (istersen **Konum** ile klasörü seç), **Kaydet**.

Belge aranabilir PDF olarak Drive'a kaydedilir, ücretsiz. İpucu: ana ekrana "Drive taraması" widget'ını eklersen tek dokunuşla tarar.

---

## 23 Aralık 2026 — 13:00 videosu: Bilmenin illegal hissettirdiği 3 minik Windows programı

Üçü de açık kaynak ve Microsoft Store'da ücretsiz.

1. **EarTrumpet** — her uygulamanın sesini görev çubuğundan ayrı ayrı ayarla, uygulamayı başka hoparlöre taşı · [Microsoft Store](https://www.microsoft.com/store/apps/9nblggh516xp) · [GitHub](https://github.com/File-New-Project/EarTrumpet)
2. **Twinkle Tray** — harici monitörlerin parlaklığını görev çubuğundan kaydırarak ayarla (DDC/CI destekli monitörler), saate göre otomatik ayar ve kısayol · `winget install xanderfrangos.twinkletray` · [Microsoft Store](https://www.microsoft.com/store/productId/9PLJWWSV01LK) · [GitHub](https://github.com/xanderfrangos/twinkle-tray)
3. **NanaZip** — 7-Zip'in modern hali; ZIP, 7z, RAR gibi arşivleri Windows 10/11 sağ tık menüsünden aç, Akıllı Çıkarma · [Microsoft Store](https://www.microsoft.com/store/productId/9N8G7TSCL18R) · [GitHub](https://github.com/M2Team/NanaZip)

---

## 23 Aralık 2026 — Carousel: Bilgisayarında bedava ve internetsiz çalışan 5 yapay zekâ programı

Hepsi açık kaynak ve ücretsiz. Modeli bir kere indiriyorsun, sonra internet olmadan bilgisayarında çalışıyor.

1. **Jan** — ChatGPT benzeri sohbet; Llama, Gemma, Qwen gibi açık modelleri indirip çevrimdışı kullan · Windows, Mac, Linux · [jan.ai](https://jan.ai) · [GitHub](https://github.com/janhq/jan)
2. **Buzz** — ses ve video dosyalarını Whisper ile çevrimdışı yazıya döker, İngilizceye çevirebilir · Windows, Mac, Linux · Windows'ta "imzasız uygulama" uyarısında Ek bilgi › Yine de çalıştır · [GitHub](https://github.com/chidiwilliams/buzz)
3. **Subtitle Edit** — videonun sesinden altyazıyı Whisper ile otomatik çıkarır, zamanlamayı düzeltir, SRT olarak kaydeder · Windows, Mac, Linux · [Konuşmadan metne özelliği](https://niksedk.github.io/subtitleedit-avalonia/features/speech-to-text.html) · [GitHub](https://github.com/SubtitleEdit/subtitleedit)
4. **Handy** — kısayola bas, konuş, bırak: söylediğin imlecin olduğu yere yazılır; tamamen çevrimdışı · Windows, Mac, Linux · Windows'ta kurulum: `winget install cjpais.Handy` · [handy.computer](https://handy.computer) · [GitHub](https://github.com/cjpais/Handy)
5. **GPT4All** — LocalDocs ile kendi PDF ve not klasörünü göster, soruları onlara bakarak cevaplasın; ekran kartı gerekmez · Windows, Mac, Ubuntu · [nomic.ai/gpt4all](https://www.nomic.ai/gpt4all) · [GitHub](https://github.com/nomic-ai/gpt4all)

Not: Modeller birkaç GB yer kaplar; büyük modeller için daha çok RAM gerekir.

---

## 22 Aralık 2026 — 20:30 videosu: Ders çalışmanın en hızlı yolu: 5 bedava prompt

ChatGPT, Gemini ya da Claude'un ücretsiz sürümünde çalışır. Köşeli parantezli yerleri kendi notunla doldur. Cevaplar yanlış olabilir; ders kitabınla karşılaştırmayı unutma.

### 1. Notlarını soru-cevaba çevir
```
Aşağıdaki notlarımı sınav sorusu ve kısa cevap şeklinde 20 kartlık bir listeye çevir. Önce soruları yaz, cevapları en sona koy ki kendimi test edebileyim.
[notlarını buraya yapıştır]
```

### 2. Feynman tekniğiyle anlattır
```
[Konu] konusunu Feynman tekniğiyle anlat: on iki yaşındaki birine anlatır gibi, benzetmelerle ve kısa cümlelerle. Sonra anlamadığım yeri bulmam için bana üç soru sor ve cevaplarımı düzelt.
```

### 3. Deneme sınavı hazırlat
```
Aşağıdaki notlardan [sınıf/sınav adı] seviyesinde 10 soruluk çoktan seçmeli bir deneme sınavı hazırla. Sorular kolaydan zora gitsin. Cevap anahtarını ve her sorunun kısa açıklamasını en sona koy.
[notlarını buraya yapıştır]
```

### 4. Yanlışlarını analiz ettir
```
Deneme sınavında şu soruları yanlış yaptım: [soru numaraları ve verdiğim cevaplar]. Her biri için hatanın sebebini (bilgi eksiği mi, dikkat hatası mı, yanlış yöntem mi) yaz, hangi konuyu tekrar etmem gerektiğini söyle ve o konudan 3 yeni alıştırma sorusu ver.
```

### 5. Üç günlük tekrar planı çıkart
```
Sınavım [tarih]. Konular: [konu listesi]. Günde [saat] çalışabiliyorum. Bana üç günlük, saat saat bir tekrar planı hazırla: zayıf olduğum [konular]a daha çok zaman ayır, her günün sonunda 15 dakikalık kısa bir test olsun, son gece yeni konu olmasın.
```

İpucu: 3. ve 4. promptu art arda kullan; deneme sınavını çöz, yanlışlarını aynı sohbete yaz.

---

## 22 Aralık 2026 — 19:00 videosu: Siri artık Türkçe yapay zekâ (iOS 27.3)

Apple 14 Aralık 2026'da **iOS 27.3**'ü yayınladı (ücretsiz güncelleme: Ayarlar › Genel › Yazılım Güncelleme). Sürüm notu: Siri AI artık Çince (Geleneksel), Vietnamca, **Türkçe** ve Norveççe destekliyor; AB'de ve Çin ana karasında yok.

**Siri AI (Türkçe) için**
- Uyumlu iPhone: iPhone 15 Pro, iPhone 15 Pro Max, iPhone 16 ve sonrası (iPhone Air ve iPhone Duo dahil). iPhone 15 ve 15 Plus'ta yok.
- Aygıt dili ve Siri dili aynı desteklenen dile ayarlı olmalı: Ayarlar › Genel › Dil ve Bölge'de Türkçe, Siri ayarlarında Dil: Türkçe.
- Apple Intelligence için yaklaşık 8 GB boş alan gerekiyor (bazı yeni modellerde daha fazla).
- Türkçe Siri AI şimdilik beta; bazı özelliklerde günlük kullanım sınırı var.
- Denemelik istekler (Apple'ın önerilerinden): "Okul etkinlikleriyle ilgili bütün e-postaları Aile klasörüne taşı", "Bu toplantıyla çakışan etkinliğe başka bir saat öner", Safari'de açık sayfa için "Bu menüde süt ürünü içermeyenleri göster".

**Safari'nin yeni karanlık modu (iOS 27.3 olan iPhone'larda)**
- Kendi karanlık teması olmayan açık renkli siteleri karartıyor.
- Yalnız telefon karanlık (Koyu) görünümdeyken çalışır: Ayarlar'dan görünümü Koyu yap ya da Denetim Merkezi'nde parlaklık çubuğuna basılı tutup Karanlık Mod'u aç.
- Açmak için: Ayarlar › Uygulamalar › Safari › yeni karanlık mod seçeneği (İngilizce adı "Adaptive Dark Mode"; varsayılan olarak kapalı). Siteye özel kapatmak için adres çubuğunun solundaki sayfa menüsünü kullan.

Kaynaklar: [Apple Destek — Apple Intelligence](https://support.apple.com/tr-tr/121115) · [iOS 27.3 sürüm notu (9to5Mac)](https://9to5mac.com/2026/12/14/ios-27-3-release-notes/)

---

## 22 Aralık 2026 — 13:00 videosu: Beş bedava site, hiçbiri üyelik istemiyor

1. **JustWatch** — https://www.justwatch.com/tr — Bir film ya da dizi Türkiye'de hangi platformda (Netflix, Prime Video, Disney+, Exxen, TOD…), tek aramada gösterir. Bakmak için hesap gerekmez.
2. **Temp Mail** — https://temp-mail.org/tr/ — Tek kullanımlık, geçici e-posta adresi. Spam'i kendi kutuna sokmak istemediğin kayıtlarda kullan; önemli hesaplarda (banka, e-Devlet) kullanma. Ücretsiz; reklamsız Premium ayrı.
3. **TinyWow** — https://tinywow.com/ — PDF, görsel, video ve dosya için 200'den fazla araç (PDF birleştirme, sıkıştırma, arka plan silme, format çevirme). Üyelik şartı yok; yüklenen dosyalar bir saat sonra silinir. Reklamsız Premium ayrı.
4. **Photopea** — https://www.photopea.com/ — Tarayıcıda çalışan, Photoshop benzeri ücretsiz editör. PSD dosyalarını açıp kaydedebilir; dosyalar bilgisayarında işlenir.
5. **neal.fun** — https://neal.fun/ — Neal Agarwal'ın etkileşimli oyun ve sayfaları: The Password Game, Infinite Craft, Wiki Spy, Size of Life. Dikkat: bağımlılık yapar.

---

## 21 Aralık 2026 — 20:30 videosu: ChatGPT cevabını değiştiren 6 kısa kalıp

Bunlar "gizli komut" değil: mesajın **başına** yazdığın düz talimatlar. ChatGPT'nin ücretsiz sürümünde, Gemini'de ve Claude'da aynı mantıkla çalışır. Kalıbı yaz, iki nokta koy, sonra sorunu yaz.

### 1. Kısaca:
Uzun, dolgulu cevap yerine tek paragraf.
```
Kısaca: Kredi kartı ekstresi ile hesap özeti arasındaki fark ne?
```

### 2. Tablo yap:
Karşılaştırmayı satır satır tabloya döker; iki ürün, iki seçenek, iki plan arasında kalınca birebir.
```
Tablo yap: A telefonu ile B telefonunu kamera, batarya, güncelleme süresi ve fiyat açısından karşılaştır.
```

### 3. Beş yaşındaymışım gibi anlat:
Zor bir konuyu en basit haliyle, benzetmelerle anlatır. Sonra "şimdi lise seviyesinde anlat" diyerek derinleştirebilirsin.
```
Beş yaşındaymışım gibi anlat: Enflasyon neden fiyatları artırır?
```

### 4. Adım adım:
Yapılacakları numaralı sıraya koyar; kurulum, başvuru, tarif gibi işlerde atlanan adım kalmaz.
```
Adım adım: Pasaport randevusu nasıl alınır, yanımda neler olmalı?
```

### 5. Karşı görüşü de yaz:
Tek taraflı cevabı dengeler; bir karar verirken artıları kadar eksileri de görürsün.
```
Karşı görüşü de yaz: Uzaktan çalışmak verimliliği artırır mı?
```

### 6. Önce bana soru sor: (en güçlüsü)
Eksik bilgiyle tahmin yürütmek yerine önce sana 3–5 soru sorar, cevaplarına göre yazar. Kişisel plan, öneri, CV, mesaj taslağı gibi işlerde farkı en çok bu kalıp yaratır.
```
Önce bana soru sor, cevaplarımdan sonra yaz: Bana 3 aylık bir İngilizce çalışma planı hazırla.
```

İpucu: Kalıpları birleştirebilirsin. `Önce bana soru sor, sonra tablo yap: Hangi laptopu almalıyım?`

---

## 21 Aralık 2026 — 19:00 videosu: Telefon kilitliyken bile Gemini Live işini bitiriyor

Google 14 Aralık 2026'da Gemini Live'ı güncelledi: işi söyleyip kapatabiliyor ya da telefonu kilitleyebiliyorsun, iş arka planda sürüyor, bitince bildirim geliyor. **Ücretsiz**, Android ve iPhone'da kademeli açılıyor.

1. **Gemini** uygulamasını aç (Android'de Google uygulaması da güncel olsun).
2. **Live**'a dokun.
3. Ne istediğini söyle ya da yaz. Örnekler: kamerayı dolabına tutup "bunları Google E-Tablolar'da listele", ekranı paylaşıp "bu uçuşları bir Google Dokümanı'nda karşılaştır", "yarın toplantıma yakın bir akşam yemeği yeri bul ve takvimime hatırlatıcı ekle".
4. Live'ı kapatabilir ya da telefonu kilitleyebilirsin; başlayan görevler iptal olmaz. Bitince sohbet güncellenir ve bildirim gelebilir.
5. İlerlemeyi sohbet çubuğunun üstündeki **Activity** bölümünden takip edebilir, görevi durdurabilirsin (Türkçe arayüzde adı farklı görünebilir).
6. E-posta göndermek, ortak belgeyi düzenlemek, takvim davetini değiştirmek gibi işlerde Gemini **önce izin ister**.

Şartlar: 18 yaş ve üstü, **kişisel** Google hesabı, Gemini geçmişi (Gemini Uygulamaları Etkinliği) açık. Avrupa Ekonomik Alanı, İngiltere, İsviçre ve Nijerya'da arka plan görevleri yok. Google Türkçe için ayrıca bir not vermedi (70+ dil diyor); senin telefonunda henüz yoksa kademeli geliyor demektir.

Kaynak: [Google Blog: The biggest upgrade to Gemini Live yet](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-live-agent/) · [Gemini Yardım: Run background tasks in Gemini Live](https://support.google.com/gemini/answer/19051762) · [Gemini Yardım TR: Gemini Live](https://support.google.com/gemini/answer/15274899?hl=tr)

---

## 21 Aralık 2026 — 13:00 videosu: Bilmenin illegal hissettirdiği 4 PowerToys aracı

**PowerToys**, Microsoft'un Windows için yaptığı **ücretsiz ve açık kaynak** araç paketi. Kurulum: Microsoft Store'da "PowerToys" ara ya da Komut İstemi/PowerShell'e yapıştır:
```
winget install --id Microsoft.PowerToys --source winget
```
Kurduktan sonra **PowerToys Ayarları**'nda her aracı tek tek açıp kapatabilir, kısayollarını değiştirebilirsin.

### 1. Always On Top — `Win + Ctrl + T`
Seçili pencereyi diğer bütün pencerelerin üstüne sabitler (video, hesap makinesi, not). Aynı kısayol sabitlemeyi kaldırır.
Kaynak: [Microsoft Learn: Always On Top](https://learn.microsoft.com/tr-tr/windows/powertoys/always-on-top)

### 2. Color Picker — `Win + Shift + C`
Ekranın herhangi bir yerindeki rengi seçer, kodunu (varsayılan HEX) panoya kopyalar. Sol tık: seç ve düzenleyiciyi aç; tekerlek tıkı: seç ve kapat; sağ tık: kapat.
Kaynak: [Microsoft Learn: Color Picker](https://learn.microsoft.com/tr-tr/windows/powertoys/color-picker)

### 3. Düz metin yapıştırma — `Ctrl + Win + Alt + V`
**Gelişmiş Yapıştırma** (Advanced Paste) aracının kısayolu: kopyaladığın yazıyı yazı tipi, renk, bağlantı gibi biçimler olmadan yapıştırır. Pencereli menü için `Win + Shift + V` (Markdown, JSON gibi seçenekler de var; yapay zekâlı seçenekler varsayılan kapalı ve ayrı API anahtarı ister, düz metin için gerekmez).
Kaynak: [Microsoft Learn: Gelişmiş Yapıştırma](https://learn.microsoft.com/tr-tr/windows/powertoys/advanced-paste)

### 4. FancyZones — `Shift` + sürükle
Ekranı kendi belirlediğin bölgelere ayırır. Pencereyi sürüklerken **Shift**'e basılı tut, bölgeler görünür; bırakınca pencere oraya oturur.
- Düzen düzenleyicisi: `` Win + Shift + ` `` (back-tick tuşu; bulamazsan PowerToys Ayarları › FancyZones'tan kısayolu değiştir ya da oradan düzen düzenleyicisini aç)
- Aynı bölgedeki pencereler arasında geçiş: `Win + PgUp / PgDn`
Kaynak: [Microsoft Learn: FancyZones](https://learn.microsoft.com/tr-tr/windows/powertoys/fancyzones)

---

## 20 Aralık 2026 — 20:30 videosu: Windows'un içinde zaten olan 5 araç

Hepsi Windows'ta yüklü gelir, **ücretsiz**, hiçbir şey indirmen gerekmez. En hızlı açma yolu: **Windows tuşu + R** → komutu yaz → **Tamam**.

### 1. Sistem Bilgileri — `msinfo32`
Bilgisayarın tam kimliği: işlemci, RAM, anakart, BIOS sürümü, sürücüler, Windows sürümü. Teknik servise ya da oyun gereksinimlerine bakarken işe yarar.
```
msinfo32
```
Raporu dosyaya almak için (Komut İstemi'nde): `msinfo32 /report C:\TEMP\sistem.txt`
Kaynak: [Microsoft Destek: Microsoft System Information (Msinfo32.exe)](https://support.microsoft.com/en-us/windows/experience/description-of-microsoft-system-information-msinfo32-exe-tool)

### 2. Kaynak İzleyicisi — `resmon`
Görev Yöneticisi'nin detaylı hali. **Disk** ve **Ağ** sekmelerinde hangi uygulamanın diski ya da interneti o an kullandığını tek tek görürsün; bilgisayar kasınca ilk bakılacak yer.
```
resmon
```

### 3. Windows Bellek Tanılama — `mdsched`
RAM'inde hata var mı diye test eder. Açınca bilgisayarı **hemen yeniden başlatıp denetlemeyi** ya da bir sonraki açılışta denetlemeyi seçersin; test açılışta kendiliğinden çalışır. (Önce açık işlerini kaydet.)
```
mdsched
```
Kaynak: [Microsoft Destek (Surface): Windows'un yerleşik tanılama araçları](https://support.microsoft.com/en-gb/surface/performance/windows-doesn-t-respond-or-stops-working-on-surface?nochrome=)

### 4. Pil raporu — `powercfg /batteryreport` (dizüstü)
Pilin tasarım kapasitesini, şu anki tam şarj kapasitesini ve son günlerin kullanımını gösteren bir HTML rapor çıkarır. Pil ne kadar yıpranmış, buradan anlaşılır.
1. Başlat'a `cmd` yaz, **Komut İstemi**'ni aç.
2. Şunu yapıştır:
```
powercfg /batteryreport /output "%USERPROFILE%\Desktop\pil-raporu.html"
```
3. Masaüstündeki `pil-raporu.html` dosyasını tarayıcıda aç. (`/output` yazmazsan rapor, komutu çalıştırdığın klasöre kaydedilir; yolu ekranda yazar.)
Kaynak: [Microsoft Learn: Powercfg komut satırı seçenekleri](https://learn.microsoft.com/windows-hardware/design/device-experiences/powercfg-command-line-options)

### 5. Karakter Eşlem — `charmap`
Klavyede olmayan her simge burada: ©, ™, €, →, ½, yabancı klavyede ç, ş, ğ gibi harfler… Simgeye tıkla → **Seç** → **Kopyala**, sonra istediğin yere yapıştır.
```
charmap
```
Kaynak: [Microsoft Destek: Karakter Eşlem (Using the Character Map)](https://support.microsoft.com/en-us/word/insert-ascii-or-unicode-latin-based-symbols-and-characters)

---

## 20 Aralık 2026 — 19:00 videosu: Program indirmeden Windows ekranını kaydet

**Ekran Alıntısı Aracı** (Snipping Tool) ile ekran videosu (ücretsiz, Windows 11'de yüklü gelir).

1. **Windows logo tuşu + Shift + R**'ye bas. (Ya da Ekran Alıntısı Aracı'nı aç → **Kaydet** → **Yeni**.)
2. Ekranında kaydetmek istediğin alanı seç.
3. Sesini de kaydetmek istiyorsan **mikrofonu** aç.
4. **Başlat**'a bas. İşin bitince **Durdur**.
5. Kayıt kendiliğinden **Ekran Kayıtları** klasörüne (Videolar altında) kaydedilir. İstersen **Clipchamp'te Düzenle** ile kırpabilirsin.
- Kayıt ekranın dikdörtgen bir alanını alır.
- Kaynak: [Microsoft Destek: Ekran Alıntısı Aracı'nı kullanarak ekran görüntüsü yakalama](https://support.microsoft.com/tr-tr/windows/ekran-al%C4%B1nt%C4%B1s%C4%B1-arac%C4%B1n%C4%B1-kullanarak-ekran-g%C3%B6r%C3%BCnt%C3%BCs%C3%BC-yakalama-00246869-1843-655f-f220-97299b865f6b)

---

## 20 Aralık 2026 — 13:00 videosu: YouTube'u fareye dokunmadan yöneten 5 tuş

Bilgisayarda (tarayıcıda) YouTube izlerken çalışır; önce videoya bir kere tıkla.

| Tuş | Ne yapar |
|---|---|
| **J** / **L** | 10 saniye geri / 10 saniye ileri |
| **.** / **,** | Video duraklatılmışken bir sonraki / önceki kare |
| **>** / **<** | Oynatma hızını artırır / azaltır (Türkçe klavyede `<` sol Shift'in yanındaki tuş, `>` için Shift ile bas) |
| **1–9** | Videonun %10–%90'ına atlar (5 = tam ortası), **0** = başına döner |
| **C** | Altyazıları açar / kapatır |

Bonus: **K** oynat/duraklat, **M** sesi kapat, **F** tam ekran, **Shift + ?** bütün kısayol listesi.
- Kaynak: [YouTube Yardım: YouTube için klavye kısayolları](https://support.google.com/youtube/answer/7631406?hl=tr)

---

## 19 Aralık 2026 — 20:30 videosu: İngilizce konuşmayı bedava çalıştıran 5 prompt

ChatGPT ya da Gemini'nin **ücretsiz** sürümünde çalışır. Metni olduğu gibi kopyala, köşeli parantezli yerleri kendine göre değiştir. Sesli pratik için telefondaki uygulamanın ses modunu kullan (ücretsiz planda kullanım sınırı olabilir).

### 1. Kafede rol oyunu
```
Bir kafede garson ol, ben müşteriyim. Sadece İngilizce konuş, kısa cümleler kur. Seviyem [A2/B1/B2]. Her cevabının sonunda benim son cümlemdeki hataları Türkçe açıkla ve doğrusunu yaz. Ben "bitti" diyene kadar devam et.
```
(Başka sahne: iş mülakatı, havalimanında check-in, doktor randevusu, otelde şikâyet.)

### 2. Hata düzeltme modu
```
Bundan sonra sana İngilizce yazacağım. Her mesajıma önce kısa bir cevap ver, sonra "Düzeltmeler" başlığı altında dilbilgisi ve kelime hatalarımı tek tek göster: yanlış hali → doğru hali → bir cümlelik Türkçe açıklama. Hata yoksa "Hata yok" yaz.
```

### 3. Kelime tekrar kartları
```
Bana [konu: iş hayatı / seyahat / günlük konuşma] üzerine [B1] seviyesinde 10 İngilizce kelime ver. Önce sadece kelimeyi yaz, benden Türkçesini ve bir örnek cümle iste. Cevabımı değerlendir, bilemediklerimi listenin sonunda tekrar sor. En sonda bilemediğim kelimeleri tablo halinde ver.
```

### 4. Sesli sohbet pratiği (ses modunda)
```
Seninle 5 dakika İngilizce sohbet etmek istiyorum. Konu: [hafta sonu planlarım]. Yavaş ve net konuş, her seferinde tek soru sor. Ben takılırsam bana cümlenin başını söyle. Konuşma bitince en sık yaptığım 3 hatayı Türkçe özetle.
```

### 5. Haftalık seviye testi
```
Bana 15 soruluk bir İngilizce seviye testi hazırla: 5 dilbilgisi, 5 kelime, 5 okuma sorusu. Soruları tek tek sor, cevabımı bekle. Sonunda puanımı ve CEFR'e göre tahmini seviyemi (A1–C2) söyle, bir haftalık çalışma için 3 öneri ver.
```
Her hafta aynı testi isteyip puanını not al; ilerlemeyi görürsün.

---

## 19 Aralık 2026 — 19:00 videosu: Edge her yazıyı sana Türkçe sesle okusun

**Microsoft Edge → Sesli okuma** (ücretsiz, Edge Windows'ta yüklü gelir).

1. Okumak istediğin sayfayı Edge'de aç.
2. Sayfada herhangi bir yere **sağ tıkla** → **Sesli okuma**. Ya da **Ayarlar ve daha fazlası (···)** → Sesli okuma (görmüyorsan Diğer araçlar altında).
3. Kısayol: **Ctrl + Shift + U** (başlatır / durdurur).
4. Üstte açılan çubukta **Ses seçenekleri** → Türkçe bir ses seç, hızı kaydırıcıyla ayarla.
- PDF'i Edge'de açınca da aynı kısayol çalışır.
- Kaynak: [Microsoft Destek: Microsoft Edge'de erişilebilirlik özellikleri → Web'in size sesli okumasını sağlama](https://support.microsoft.com/tr-tr/microsoft-edge/accessibility-features-in-microsoft-edge-4c696192-338e-9465-b2cd-bd9b698ad19a)

---

## 19 Aralık 2026 — 13:00 videosu: Google'da aradığını bulduran 4 işaret

İşaretle kelime arasına **boşluk koyma** (`site:youtube.com` çalışır, `site: youtube.com` çalışmaz).

| İşaret | Ne yapar | Örnek |
|---|---|---|
| `"tırnak"` | Tam ifadeyi, o sırayla arar | `"en yüksek bina"` |
| `site:` | Aramayı tek sitenin içinde tutar | `site:youtube.com kedi videoları` |
| `-` (eksi) | Kelimeyi sonuçlardan çıkarır | `jaguar hız -araba` |
| `filetype:` | Yalnız o dosya türünü getirir | `fotoelektrik etki filetype:pdf` |

- Birleştirebilirsin: `"iklim değişikliği" site:edu.tr filetype:pdf`
- Bonus (aynı sayfada): `before:2024` / `after:2024` ile tarih aralığı.
- Kaynak: [Google Arama Yardım: Google aramalarını daraltma](https://support.google.com/websearch/answer/2466433?hl=tr)

---

## 19 Aralık 2026 — Carousel: Reklamlı uygulamaların yerine 6 bedava ve reklamsız uygulama

Hepsi açık kaynak ve ücretsiz; reklam yok.

1. **Organic Maps** — çevrimdışı harita ve yol tarifi, yürüyüş/bisiklet rotaları · iPhone + Android · [organicmaps.app](https://organicmaps.app) · [GitHub](https://github.com/organicmaps/organicmaps)
2. **Aegis Authenticator** — iki adımlı doğrulama kodları şifreli kasada, yedeklenebilir · Android · [getaegis.app](https://getaegis.app) · [GitHub](https://github.com/beemdevelopment/Aegis)
3. **Fossify Gallery** — reklamsız, internet izni istemeyen galeri; kırp, döndür, gizle · Android · [GitHub](https://github.com/FossifyOrg/Gallery)
4. **AntennaPod** — hesapsız podcast, otomatik indirme, hız ve uyku zamanlayıcısı · Android · [antennapod.org](https://antennapod.org) · [GitHub](https://github.com/AntennaPod/AntennaPod)
5. **Catima** — market/mağaza kartlarını barkodla sakla, internet izni yok · Android · [catima.app](https://catima.app) · [GitHub](https://github.com/CatimaLoyalty/Android)
6. **Breezy Weather** — saatlik tahmin, yağış, hava kalitesi, uyarılar; veri kaynağını sen seç · Android (F-Droid / GitHub) · [GitHub](https://github.com/breezy-weather/breezy-weather)

---

## 16 Aralık 2026 — 20:30 videosu: Yapay zekâya asla yazmaman gereken 5 şey

Neden: Google, Gemini Gizlilik Merkezi'nde açıkça yazıyor: *"İnceleme uzmanlarının görmesini ya da Google'ın makine öğrenimi teknolojileri de dahil olmak üzere hizmetlerimizi geliştirmek için kullanmasını istemediğiniz gizli bilgileri lütfen girmeyin."* İncelenen sohbetler üç yıla kadar saklanabiliyor ([kaynak](https://support.google.com/gemini/answer/13594961?hl=tr)). ChatGPT'de de ücretsiz ve Plus hesaplarda konuşmaların model eğitiminde kullanılması **varsayılan olarak açık** ([kaynak](https://help.openai.com/tr-tr/articles/7730893-data-controls-in-chatgpt)).

### 1. Kimlik numaran (TC kimlik, pasaport, ehliyet no)
- **Güvenli yol:** Form ya da dilekçe yazdıracaksan numaranın yerine `XXXXXXXXXXX` yaz, son halini kendin doldur. Belge fotoğrafı yüklüyorsan önce numarayı karala.

### 2. Kart ve banka bilgin (kart no, son kullanma, CVV, internet bankacılığı şifresi)
- **Güvenli yol:** Ekstreni analiz ettirmek istiyorsan yalnız tutar ve kategori sütunlarını kopyala; kart ve hesap numaralarını sil. IBAN'ı da `TRXX ...` diye yaz.

### 3. Şifrelerin ve SMS doğrulama kodların
- **Güvenli yol:** Şifre ürettirmek yerine şifre yöneticisinin üreticisini kullan (Chrome'da Google Şifre Yöneticisi, Bitwarden, KeePassXC). Doğrulama kodu hiçbir yapay zekâya, hiçbir kişiye verilmez.

### 4. Başkasının sağlık bilgisi (annenin tahlili, arkadaşının raporu)
- **Güvenli yol:** Ad, TC, doğum tarihi, hastane adını sil; yalnız değerleri yaz ("hemoglobin 11,2, referans 12–16"). Sonucu mutlaka doktora sor; yapay zekâ teşhis koymaz.

### 5. İşyerinin gizli belgeleri (sözleşme, müşteri listesi, maaş tablosu, kaynak kod)
- **Güvenli yol:** Şirketinin onayladığı kurumsal sürüm yoksa yapıştırma. Gerekirse şirket ve kişi adlarını "A Şirketi", "Müşteri 1" diye değiştir, rakamları yuvarla.

### Ek: Yazdıklarının eğitimde kullanılmasını kapat
- **ChatGPT:** Profil → Ayarlar → Veri kontrolleri → "Modeli herkes için iyileştir" kapalı. Tek seferlik konuşmalar için **Geçici sohbet**.
- **Gemini:** [myactivity.google.com/product/gemini](https://myactivity.google.com/product/gemini) → Gemini Uygulamaları Etkinliği'ni kapat.

---

## 16 Aralık 2026 — 19:00 videosu: Chrome'da sızmış şifreni 10 saniyede bul

**Google Şifre Yöneticisi → Kontrol** (ücretsiz, Chrome'a yerleşik). Kaydettiğin şifrelerden bir veri ihlalinde ortaya çıkanları gösterir; tekrar kullandığın ve zayıf şifreleri de ayrıca listeler.

### Bilgisayarda
1. Chrome'da sağ üstteki **Diğer** (üç nokta) menüsü.
2. **Şifreler ve otomatik doldurma** → **Google Şifre Yöneticisi**.
3. Sol tarafta **Kontrol**'ü seç.
- Kısa yol: adres çubuğuna `chrome://password-manager/checkup` yaz.

### Telefonda
- Chrome → üç nokta → **Şifre Yöneticisi** → şifre kontrolü bölümü. Google hesabındaki şifreler için web'den: [passwords.google.com](https://passwords.google.com) → Şifre Kontrolü.

### Çıkan şifreler için
- Önce **güvenliği ihlal edilmiş** olanları değiştir, sonra aynı şifreyi kullandığın diğer sitelerdekileri. Mümkünse iki adımlı doğrulamayı aç.
- Kaynak: [Chrome Yardım: Kayıtlı şifrelerinizi kontrol etme](https://support.google.com/chrome/answer/10311524?hl=tr), [Chrome'da şifreleri yönetme](https://support.google.com/chrome/answer/95606?hl=tr)

---

## 16 Aralık 2026 — 13:00 videosu: iPhone'da Düşük Güç Modu'nu otomatik açan 3 otomasyon

Hepsi iPhone'da yüklü gelen **Kestirmeler** uygulamasıyla, ücretsiz. Başlangıç her seferinde aynı:
**Kestirmeler → Otomasyon → sağ üstteki + → Kişisel Otomasyon Yarat** → başlatıcıyı seç → **Sonraki** → **İşlem Ekle** → "Düşük Güç Modu" işlemini ara, ekle → **Bitti**. (Resmi adımlar: [Kestirmeler Kullanma Kılavuzu](https://support.apple.com/tr-tr/guide/shortcuts/apdfbdbd7123/ios))

### 1. Pil %20'nin altına inince aç
- Başlatıcı: **Pil Düzeyi** → kaydırıcıyı %20'ye getir → **Altına İndiğinde**.
- İşlem: Düşük Güç Modu → **Aç**.

### 2. Şarja takınca kapat, çıkarınca aç
- İki ayrı otomasyon: Başlatıcı **Şarj Aleti** → **Bağlı** → Düşük Güç Modu **Kapat**. İkincisi **Bağlı Değil** → **Aç**.

### 3. Her gece 23:00'te aç
- Başlatıcı: **Günün Belirli Bir Saati** → 23:00 → **Yinele: Günlük**. İşlem: Düşük Güç Modu → **Aç**.

İpucu: Otomasyonu kaydederken her seferinde onay sormasını istemiyorsan, otomasyonun ayarlarında çalıştırmadan önce sorma seçeneğini kapat (iOS sürümüne göre adı değişebilir).

---

## 16 Aralık 2026 — Carousel: Windows'una kurarsan bir daha silmeyeceğin 6 bedava program

Hepsi açık kaynak, ücretsiz, reklamsız. İndirirken yalnız resmi siteyi kullan.

### 1. ShareX — ekran görüntüsü, kayıt, GIF, resimden yazı (Windows)
- [getsharex.com](https://getsharex.com) · [GitHub: ShareX/ShareX](https://github.com/ShareX/ShareX) · GPL-3.0
- Varsayılan kısayollar: Print Screen tam ekran, Ctrl + Print Screen bölge seçimi. Görüntüyü açınca ok, yazı, bulanıklaştırma ekleyebilirsin; Araçlar menüsünde OCR (resimden metin).

### 2. Espanso — metin kısaltma (Windows, Mac, Linux)
- [espanso.org](https://espanso.org) · [GitHub: espanso/espanso](https://github.com/espanso/espanso) · GPL-3.0
- Kurduktan sonra herhangi bir yere `:espanso` yaz, çalıştığını gör. Kendi kısaltmaların `match/base.yml` dosyasına: `- trigger: ":imza"` ve `replace: "Adın Soyadın ..."`. Alt + Boşluk ile arama çubuğu açılır.

### 3. KeePassXC — çevrimdışı şifre kasası (Windows, Mac, Linux)
- [keepassxc.org](https://keepassxc.org) · [GitHub: keepassxreboot/keepassxc](https://github.com/keepassxreboot/keepassxc) · GPL
- Şifreler bilgisayarındaki tek bir şifreli `.kdbx` dosyasında durur; buluta sen koymazsan hiçbir yere gitmez. Tarayıcıda otomatik doldurma için KeePassXC-Browser eklentisi. Ana şifreni unutursan kurtarma YOK, bir yere yaz.

### 4. Bulk Crap Uninstaller — toplu ve artıksız kaldırma (Windows)
- [bcuninstaller.com](https://www.bcuninstaller.com) · [GitHub: Klocman/Bulk-Crap-Uninstaller](https://github.com/Klocman/Bulk-Crap-Uninstaller) · Apache-2.0
- Listeden birden fazla programı işaretle → Kaldır. Sonunda kalan klasör ve kayıt artıklarını tarayıp silmeyi önerir. Microsoft/sistem bileşenlerini kaldırmadan önce iki kere düşün.

### 5. WinDirStat — diski ne dolduruyor? (Windows)
- [windirstat.net](https://windirstat.net) · [GitHub: windirstat/windirstat](https://github.com/windirstat/windirstat) · GPL-2.0
- C: sürücüsünü seç, tara. Alttaki renkli kutular dosyalar: en büyük kutu en çok yer kaplayan. Kopya dosyaları bulma ve en büyük dosyalar listesi de var. Windows klasöründeki dosyaları elle silme.

### 6. Files — sekmeli, iki panelli dosya gezgini (Windows 10/11)
- [files.community](https://files.community) · [GitHub: files-community/Files](https://github.com/files-community/Files) · MIT
- Sekmeler, çift panel, renkli etiketler, komut paleti. Microsoft Store'da da var; site üzerinden de kurulabilir.

---

## 15 Aralık 2026 — 20:30 videosu: Telefonunda gizli menü açan 5 kod

Kodları telefonun **Telefon** uygulamasındaki tuş takımına yaz. Çoğu yazar yazmaz açılır, bazılarında arama tuşuna basman gerekir. Bunlar **bakmak için**: açılan menülerde ayar değiştirme (özellikle ağ türü, radyo ayarları), aramaların ya da mobil verinin bozulabilir. Sıfırlama yapan kod bu listede YOK. Marka, yazılım sürümü ve operatöre göre bazıları çalışmayabilir; bu telefonun bozuk olduğu anlamına gelmez.

### 1. IMEI kodu (neredeyse her telefonda)
```
*#06#
```
- Telefonun IMEI numarasını gösterir (çift SIM'de iki tane). Telefon çalınırsa ya da ikinci el alırken kayıt kontrolü için lazım olur. Numarayı kimseyle paylaşma.
- iPhone'da ayrıca: Ayarlar → Genel → Hakkında.
- Kaynak: [IMEI (Wikipedia)](https://en.wikipedia.org/wiki/International_Mobile_Equipment_Identity)

### 2. Android test menüsü (bazı Android telefonlarda)
```
*#*#4636#*#*
```
- Telefon bilgisi (sinyal gücü dBm olarak, ağ türü), pil ve Wi-Fi bilgisi, kullanım istatistikleri.
- Yeni Samsung telefonların çoğunda kapalı; Pixel ve birçok başka markada açılır. Samsung'da Google'ın Telefon uygulamasını varsayılan yaparak çalıştığı bildiriliyor.
- Kaynak: [PCMag](https://www.pcmag.com/explainers/these-secret-phone-codes-unlock-hidden-features), [ZDNET](https://www.zdnet.com/article/secret-phone-codes-unlock-hidden-features-on-your-android-iphone)

### 3. Samsung donanım testi (Samsung Galaxy)
```
*#0*#
```
- Ekran renkleri, dokunmatik, hoparlör, titreşim, sensörler, kamera testi. İkinci el telefon alırken çok işe yarar. Çıkmak için Geri.
- Açılmazsa: Ayarlar → Güvenlik ve gizlilik → **Otomatik Engelleyici** bu kodları engelliyor olabilir. Resmi alternatif: **Samsung Members** → Tanılama.
- Kaynak: [Android Authority](https://www.androidauthority.com/secret-dial-codes-samsung-phones-3684761)

### 4. iPhone saha testi (Field Test)
```
*3001#12345#*
```
- Yazıp **ara** tuşuna bas. Operatör, bağlı olduğun baz istasyonu ve sinyalin gerçek gücü (RSRP, dBm) görünür. Sıfıra yakın = güçlü: yaklaşık -80 çok iyi, -100 idare eder, -120 kopmak üzere.
- Kaynak: [ZDNET](https://www.zdnet.com/article/secret-phone-codes-unlock-hidden-features-on-your-android-iphone)

### 5. Arama yönlendirme kontrolü (operatöre bağlı)
```
*#21#
```
- Aramalarının koşulsuz olarak başka bir numaraya yönlendirilip yönlendirilmediğini operatöre sorar. Sadece sorgu, bir şey değiştirmez.
- Bilmediğin bir yönlendirme görürsen operatörünü ara. Birinin seni bir kodu tuşlamaya ikna etmeye çalışması dolandırıcılık işaretidir.

---

## 15 Aralık 2026 — 19:00 videosu: Windows'a geçen hafta gelen 3 yenilik

Microsoft'un Aralık 2026 güncellemesi (**KB5135566**, 8 Aralık 2026) ile geliyor. Windows 11 25H2 ve 26H2, ücretsiz. Yenilikler **kademeli** açılıyor: aynı güncellemeyi alan iki bilgisayar farklı görünebilir. Görmüyorsan **Ayarlar → Windows Update → Güncelleştirmeleri denetle**.

### 1. Yeni Çalıştır penceresi
- Win + R ile açılan 30 yıllık Çalıştır kutusu yeniden yazıldı: Windows 11 tasarımı, karanlık mod.
- **Açmak için:** Ayarlar → Sistem → **Gelişmiş** → en üstteki **Çalıştır** (Run dialog) anahtarını aç → Win + R.
- `~\` yazınca doğrudan kullanıcı klasörüne gider. Eskisine dönmek için aynı anahtarı kapat.
- Kaynak: [Microsoft Learn: Modern Run dialog](https://learn.microsoft.com/en-us/windows/advanced-settings/modern-run), [Windows Command Line blogu](https://devblogs.microsoft.com/commandline/the-new-run-dialog-faster-cleaner-and-more-capable/)

### 2. Yüz tanıma karanlık odada
- Windows Hello yüz tanıma, karanlıkta ekranı kısa süre aydınlatıp seni tanıyabiliyor. Varsayılan kapalı.
- **Açmak için:** Ayarlar → Hesaplar → Oturum açma seçenekleri → **Yüz tanıma (Windows Hello)** → ekran parlaklığını yüz tanıma sırasında otomatik ayarlama seçeneğini aç (Microsoft'un notundaki adı: "Automatically adjust screen brightness during face recognition").
- Windows Hello yüz tanımayı destekleyen kamera gerekir.

### 3. Yapışkan Tuşlar uyarısı içinden kapanıyor
- Shift'e yanlışlıkla 5 kez basınca çıkan Yapışkan Tuşlar (ya da Filtre Tuşları / Geçiş Tuşları) uyarısında artık kısayolu doğrudan kapatabiliyorsun.
- Bildirim ve sesleri yönetmek için: Ayarlar → Erişilebilirlik → Klavye → **Bildirim tercihleri**.
- Kaynak: [KB5132057 sürüm notları (Microsoft)](https://support.microsoft.com/en-us/servicing/os/windows-11/2026/11/kb5132057-windows-11-25h2-26h2-update), [KB5135566](https://support.microsoft.com/kb/5135566)

---

## 15 Aralık 2026 — 13:00 videosu: Android'inde yıllardır kapalı duran 4 özellik

Hepsi ücretsiz, Android'in kendi özelliği. Menü adları markaya ve sürüme göre biraz değişir; bulamazsan Ayarlar'daki arama kutusuna adını yaz.

### 1. Bildirim geçmişi
- Yanlışlıkla kaydırıp sildiğin bildirimleri (son 24 saat) ve ertelenenleri tekrar görürsün.
- **Nasıl:** Ayarlar → **Bildirimler** → **Bildirim geçmişi** → aç. Bazı cihazlarda olmayabilir.
- Kaynak: [Android'de bildirimleri kontrol etme](https://support.google.com/android/answer/9079661?hl=tr)

### 2. Uygulama sabitleme
- Telefonu birine (çocuğa) verdiğinde ekrandaki uygulamadan çıkamaz.
- **Açmak için:** Ayarlar → **Güvenlik** (ya da Güvenlik ve konum) → **Gelişmiş** → **Uygulama sabitleme** → aç. Kaldırırken PIN/desen/şifre istensin.
- **Sabitlemek için:** Genel Bakış'ı (son uygulamalar) aç → uygulamanın üstündeki simgeye dokun → **Sabitle**.
- **Kaldırmak için:** hareketle gezinmede yukarı kaydırıp basılı tut; 3 düğmede **Geri** ve **Genel Bakış**'ı birlikte basılı tut.
- Kaynak: [Ekranları sabitleme](https://support.google.com/android/answer/9455138?hl=tr)

### 3. Wi-Fi şifresini QR ile paylaş (Android 10 ve sonrası)
- **Pixel ve çoğu Android:** Ayarlar → Ağ ve internet → İnternet → bağlı ağ → **Paylaş** → QR kod çıkar.
- **Samsung:** Ayarlar → Bağlantılar → Wi-Fi → bağlı ağın yanındaki ayar simgesi → **QR kodu**.
- Karşıdaki kişi kamerasıyla okutur, şifreyi söylemene gerek kalmaz.
- Kaynak: [Samsung destek](https://www.samsung.com/ae/support/mobile-devices/how-to-share-your-wi-fi-password-without-typing-it/)

### 4. Seçerek Arat (Circle to Search)
- Ekrandaki herhangi bir şeyi, uygulamadan çıkmadan Google'da aratırsın.
- **Nasıl:** ekranın altındaki ana sayfa düğmesine ya da gezinme çubuğuna basılı tut → aramak istediğin şeyi daire içine al, karala ya da dokun → sonuçlar alttan açılır.
- Pixel 6 ve sonrası dahil belirli Android modellerinde (ör. yeni Samsung Galaxy'ler) var. Çıkmazsa Google'ın varsayılan dijital asistan olduğundan emin ol, Google uygulamasını güncelle.
- Kaynak: [Seçerek Arat ile ekranınızda arama yapma](https://support.google.com/android/answer/14508957?hl=tr)

---

## 14 Aralık 2026 — 20:30 videosu: WhatsApp'ta hiç açmadığın 5 özellik

Hepsi ücretsiz, WhatsApp'ın kendi özelliği, ek uygulama yok. Göremiyorsan önce WhatsApp'ı App Store ya da Google Play'den güncelle. Yollar WhatsApp Yardım Merkezi'nden.

### 1. Sohbet kilidi
- Seçtiğin sohbeti Face ID, parmak izi ya da telefon şifresiyle açılan ayrı bir klasöre gizler. Bildirimde kişi adı ve mesaj görünmez, sadece "WhatsApp" yazar.
- **Android:** sohbeti basılı tut → ⋮ (üç nokta) → **Sohbeti kilitle**.
- **iPhone:** sohbeti basılı tut → **Sohbeti kilitle**.
- Kilitli sohbetleri görmek için sohbet listesini aşağı kaydır → **Kilitlenmiş sohbetler**. İstersen **Ayarlar → Gizli kod** ile ayrı bir kod koyup klasörü tamamen gizleyebilirsin.
- Kaynak: [Sohbet kilidi](https://faq.whatsapp.com/764072925284841?locale=tr_TR)

### 2. Kendine mesaj
- Kendine not, link, fotoğraf, belge at. Telefon ile WhatsApp Web/masaüstü arasında dosya taşımanın en kısa yolu.
- **Nasıl:** yeni sohbet düğmesine dokun → listenin en üstünde kendi adın **(Sen)** → yaz, gönder. Sabitlersen hep en üstte durur.

### 3. Bilinmeyen kullanıcıları sessize al
- Rehberinde olmayan, daha önce konuşmadığın numaralardan gelen WhatsApp aramalarında telefonun çalmaz. Aramalar yine **Aramalar** sekmesinde ve bildirimlerde görünür.
- **Android:** ⋮ → **Ayarlar** → **Gizlilik** → **Aramalar** → **Bilinmeyen kullanıcıları sessize al**'ı aç.
- **iPhone:** **Ayarlar** (ya da profil resmin) → **Gizlilik** → **Aramalar** → **Bilinmeyen kullanıcıları sessize al**'ı aç.
- Not: o kişiyi sen arar ya da mesaj atarsan ondan gelen aramalar artık sessize alınmaz.
- Kaynak: [Bilinmeyen kullanıcıları sessize alma](https://faq.whatsapp.com/1238612517047244?locale=tr_TR)

### 4. Kısıtlı sohbet (eski adı: Gelişmiş sohbet gizliliği)
- Açık olduğu sohbette kimse medyaları galerisine otomatik kaydedemez, sohbeti dışa aktaramaz, o sohbette Meta AI kullanamaz ve bağlı cihazlardan (resmi olmayan uygulamalar, yapay zekâ ajanları) sohbete erişemez.
- **Android:** sohbeti aç → ⋮ → **Kişiyi görüntüle** → **Kısıtlı sohbet** → aç.
- **iPhone:** sohbeti aç → üstteki ada dokun → **Kısıtlı sohbet** → aç.
- Gruplarda yalnız yöneticiler açabilir. WhatsApp'ın en yeni sürümü gerekir.
- Kaynak: [Kısıtlı sohbet hakkında](https://faq.whatsapp.com/715385484388016?locale=tr_TR)

### 5. Tek seferlik sesli mesaj
- Karşı taraf sesli mesajı bir kez dinler, sonra sohbetten kaybolur. İletilemez, kaydedilemez, yıldız eklenemez. 14 gün içinde açılmazsa silinir.
- **Nasıl:** sohbette mikrofona basılı tut → kaydı kilitlemek için yukarı kaydır → konuş → **1** simgesine dokun (yeşile döner) → **Gönder**.
- Aynı **1** simgesi fotoğraf ve videoda da var: medyayı seçince yazı alanının yanındaki **1**'e dokun.
- Kaynak: [Sesli mesajlar artık daha gizli](https://blog.whatsapp.com/voice-messages-just-got-more-private)

---

## 14 Aralık 2026 — 19:00 videosu: Google Fotoğraflar 2026 yıl özetini paylaşmadan önce yapman gereken 3 şey

Google 7 Aralık 2026'da yıl özetini (Recap) tüm dünyada kademeli olarak açmaya başladı. Ücretsiz; Android ve iPhone'daki Google Fotoğraflar uygulamasında var, bilgisayarda yok.

### Özeti nerede bulursun
- Google Fotoğraflar'ı App Store ya da Google Play'den güncelle → uygulamanın en üstündeki anılar şeridinde ya da **Koleksiyonlar** sekmesinde.

### Paylaşmadan önce 3 düzenleme
1. **Fotoğrafı değiştir ya da kaldır:** istemediğin bir kareyi galerinden başka bir fotoğrafla değiştir ya da o anıyı özetten çıkar.
2. **Kişiyi gizle:** belirli birinin fotoğraflarının özette hiç görünmemesini sağla.
3. **Müziği değiştir:** özetin şarkısını kendin seç.
- Bonus: CapCut şablonlarıyla özetteki karelerden sosyal medya videosu yapabilirsin.

### Özet çıkmadıysa
- **Yüz grupları** açık olsun ve hangi yüzün sana ait olduğunu seçmiş ol.
- Bu yılın fotoğrafları için **yedekleme** açık olsun, yıl içinde yeterince fotoğraf çekmiş ol.
- Uygulama en yeni sürüm olsun. Kademeli açıldığı için birkaç gün sürebilir.
- Kaynaklar: [Google blog duyurusu](https://blog.google/products-and-platforms/products/photos/google-photos-recap-2026/) · [Google Fotoğraflar Yardım: Özetinizi bulma](https://support.google.com/photos/answer/15706520?hl=tr)

---

## 14 Aralık 2026 — 13:00 videosu: Bilmesi illegal hissettiren 5 site

Hepsi ücretsiz, üyelik gerekmeden tarayıcıdan açılıyor.

### 1. Have I Been Pwned — [haveibeenpwned.com](https://haveibeenpwned.com)
- E-posta adresini yaz → **Check**. Adresinin hangi şirketlerin veri sızıntılarında çıktığını tek tek gösterir.
- Çıktıysa: o sitedeki şifreni ve aynı şifreyi kullandığın her yeri değiştir, iki adımlı doğrulamayı aç. **Notify Me** ile yeni sızıntıda e-posta alabilirsin.
- Site aramaları kaydetmediğini söylüyor; temiz çıkman "hiç sızmadı" demek değil, sadece bilinen sızıntılarda yok demek.

### 2. Wayback Machine — [web.archive.org](https://web.archive.org)
- Kutuya bir sitenin adresini yapıştır → takvimden tarih seç → sayfanın o günkü kayıtlı halini aç. Silinmiş ya da değiştirilmiş sayfalar için birebir.
- Kendin de arşivletebilirsin: sayfadaki **Save Page Now** kutusuna adresi yapıştır.

### 3. VirusTotal — [virustotal.com](https://www.virustotal.com)
- **URL** sekmesine şüpheli linki yapıştır ya da **File** ile dosya yükle. 70'ten fazla antivirüs ve tarama servisinin sonucunu tek ekranda görürsün.
- Dikkat: yüklediğin dosyalar güvenlik firmalarıyla paylaşılır. Kişisel belge, kimlik, sözleşme gibi şeyleri YÜKLEME; sadece şüpheli link ve tanımadığın dosyalar için kullan.

### 4. Radio Garden — [radio.garden](https://radio.garden)
- Dünyayı çevir, yeşil noktalardan birine dokun: o şehirden şu an yayın yapan radyolar çalar. Uygulaması da ücretsiz (reklamsız sürüm ücretli).

### 5. WindowSwap — [window-swap.com](https://www.window-swap.com)
- **Open a window somewhere in the world**'e bas: dünyanın bir yerinde birinin penceresinden çekilmiş bir manzara videosu açılır. Her basışta başka bir ülke. Ücretsiz; tüm arşiv ve yer imleri için isteğe bağlı ücretli üyelik var.

---

## 13 Aralık 2026 — 20:30 videosu: ChatGPT'yi senin gibi konuşturan 5 özel talimat

Aşağıdaki bloğu olduğu gibi kopyala, yapıştır. İstediğin satırı silebilir, kendine göre değiştirebilirsin.

```
Kısa ve net cevap ver. Gereksiz giriş cümlesi yazma, doğrudan konuya gir.
Benimle sen diye, samimi ve günlük Türkçeyle konuş.
Emin olmadığın bir şey varsa bunu açıkça söyle, bilgi uydurma.
Sorum eksik ya da belirsizse cevaplamadan önce bana kısa bir soru sor.
Uzun cevapların sonunda en önemli noktaları üç maddelik bir özetle ver.
```

### ChatGPT'de nereye yapıştırılır
- **Web ve masaüstü:** **Ayarlar** → **Kişiselleştirme** → **Özel talimatlar** altında **ChatGPT** → metni **ChatGPT talimatları** alanına yapıştır → **Kaydet**.
- **iOS ve Android:** **Ayarlar** → **ChatGPT'yi özelleştir** → **Özelleştirmeyi etkinleştir** açık olsun → **Özel talimatlar** alanına yapıştır.
- Bütün planlarda var, ücretsiz planda da (Free ve Go'da en fazla 1.500 karakter). Kaydettiğin an mevcut sohbetler dahil hepsine uygulanır. Kaynak: [OpenAI Yardım Merkezi](https://help.openai.com/tr-tr/articles/8096356-chatgpt-custom-instructions)

### Claude'da nereye yapıştırılır
- Sol alttaki baş harflerine tıkla → **Settings (Ayarlar)** → **Your Claude** (eski düzende **Account**) → **Instructions** alanına yapıştır. Bütün sohbetlerine uygulanır. Kaynak: [Claude Yardım Merkezi](https://support.claude.com/en/articles/10185728-use-claude-s-personalization-features)

---

## 13 Aralık 2026 — 19:00 videosu: ChatGPT'de yazdıklarının modeli eğitmesini kapatan 2 ayar

ChatGPT Free, Plus ve Pro gibi kişisel hesaplarda sohbetlerin model eğitiminde kullanılması **varsayılan olarak açık**. İki ayar var, ikisi de ücretsiz planda çalışıyor.

### 1. "Modeli herkes için iyileştir"i kapat
- **Web:** profil menüsü → **Ayarlar** → **Veri kontrolleri** → **Modeli herkes için iyileştir** seçeneğini kapat.
- **iOS ve Android:** kenar çubuğunu aç → profil simgesi → **Ayarlar** → **Veri kontrolleri** → **Modeli herkes için iyileştir**'i kapat.
- Hesap genelinde geçerli: bir kere kapatınca web'de de telefonda da kapalı. Kayıtlı sohbetlerini silmez.
- Dikkat: bir cevaba **beğen / beğenme** verirsen o sohbetin tamamı yine eğitimde kullanılabilir.
- Kaynak: [ChatGPT'de veri kontrolleri](https://help.openai.com/tr-tr/articles/7730893-data-controls-in-chatgpt)

### 2. Özel sorular için Geçici sohbet
- Yeni sohbet aç → **Geçici** ya da **Geçici sohbet** seçeneğini seç → ilk mesajını gönder.
- Geçici kaldığı sürece geçmişinde görünmez, bellek oluşturmaz, modelleri geliştirmek için kullanılmaz. Güvenlik amacıyla en fazla 30 gün saklanabilir.
- Kaydedersen normal sohbete döner ve hesabının ayarlarına tabi olur.
- Kaynak: [ChatGPT'de geçici sohbet](https://help.openai.com/tr-tr/articles/8914046-temporary-chat-in-chatgpt)

---

## 13 Aralık 2026 — 13:00 videosu: Ücretli sandığın ama Microsoft'un bedava verdiği 3 araç

### 1. Clipchamp (video kurgu)
- Kişisel hesapla ücretsiz plan: temel kurgu araçları, ücretsiz stok medya, **filigransız 1080p** dışa aktarma. Premium özellikler için ücretli plan var.
- Nasıl: tarayıcıdan [app.clipchamp.com](https://app.clipchamp.com) (Edge ya da Chrome) ya da Microsoft Store'daki Windows uygulaması; Microsoft hesabınla giriş yap.
- Kaynak: [Clipchamp ürünleri ve fiyatları](https://support.microsoft.com/en-us/Clipchamp/what-clipchamp-products-are-there-and-what-s-their-cost)

### 2. Telefon Bağlantısı (Phone Link)
- Android telefonundaki mesajları okuyup yanıtla, aramaları bilgisayardan yap ve al, bildirimleri ve son fotoğrafları gör. iPhone desteği de var.
- Gereken: Windows 10 (Ekim 2022 güncellemesi ve sonrası) ya da Windows 11, Android 10 ve üstü; ikisi aynı Wi-Fi'da.
- Nasıl: çoğu Windows bilgisayarda yüklü gelir. Bilgisayarda **Telefon Bağlantısı**'nı aç, telefona **Link to Windows (Windows'a Bağlan)** uygulamasını kur, ekrandaki QR koduyla eşle.
- Kaynak: [microsoft.com/tr-tr/windows/sync-across-your-devices](https://www.microsoft.com/tr-tr/windows/sync-across-your-devices) · [Kurulum ve gereksinimler](https://support.microsoft.com/help/4531293)

### 3. Microsoft Designer
- Yazıyla görsel, çıkartma, davetiye üret; fotoğrafın arka planını kaldır ya da bulanıklaştır. Microsoft hesabıyla ücretsiz, her ay yenilenen ücretsiz kredilerle (her yapay zekâ işlemi 1 kredi). Kişisel, ticari olmayan kullanım için.
- Nasıl: [designer.microsoft.com](https://designer.microsoft.com) ya da App Store / Google Play'deki uygulama.
- Kaynak: [Designer SSS](https://support.microsoft.com/en-us/designer/frequently-asked-questions-about-microsoft-designer)

---

## 13 Aralık 2026 — Carousel: ChatGPT'ye para vermeden işini yarıya indiren 6 ücretsiz site

### 1. Gemini Notebook (eski adı NotebookLM) · ücretsiz · web
- PDF, YouTube videosu ya da siteden cevap verir, konuyu podcast gibi anlatır.
- Yeni not defteri aç, **Add sources** ile PDF ya da link ekle → sorunu sor (cevap sadece senin kaynaklarından gelir) → **Studio > Audio Overview** ile sesli özet.
- İpucu: Ayarlar'dan çıktı dilini Türkçe yap, sesli özet de Türkçe gelsin.
- Link: [notebooklm.google](https://notebooklm.google)

### 2. Google AI Studio · ücretsiz · web
- Gemini modellerini abonelik olmadan kullan, kalıcı talimatla kendi asistanını kur.
- Google hesabınla gir → **Run settings > System Instructions**'a talimatını yaz → mesajını yaz, **Run**'a bas.
- Not: ücretsiz kullanımda verilerin ürün geliştirmede kullanılabilir, gizli belge yükleme.
- Link: [aistudio.google.com](https://aistudio.google.com)

### 3. Perplexity · ücretsiz plan, günde 3 Pro arama
- Sorunu internette arar, cevabı numaralı kaynaklarla verir; her iddiayı tıklayıp kontrol edersin.
- Sorunu yaz → cevaptaki numaralara tıkla, kaynağı aç → zor sorular için **Pro Search**.
- Not: ücretsiz planda ayda 1 Research sorgusu var.
- Link: [perplexity.ai](https://www.perplexity.ai)

### 4. Gamma · 400 kredi hediye, Türkçe arayüz
- Konudan ya da kendi metninden dakikalar içinde sunum çıkarır, PowerPoint ve PDF indirirsin.
- **Create New AI > Paste** → metnini yapıştır, bölümler arasına `---` koy → **Preserve this exact text** ile cümlelerin aynen kalsın.
- Not: ücretsiz krediler yenilenmez, metni önce hazırla.
- Link: [gamma.app](https://gamma.app)

### 5. Napkin AI · ücretsiz, haftada 500 kredi
- Metni diyagrama, akış şemasına, infografiğe çevirir.
- Metnini yapıştır → paragrafın yanındaki mavi **Generate Visual** → görseli seç, PNG ya da PDF indir.
- Not: ücretsiz planda görselde Napkin logosu olur.
- Link: [napkin.ai](https://www.napkin.ai)

### 6. Claude · ücretsiz plan, web, masaüstü, mobil
- Uzun metin yazar, PDF ve tablo analiz eder, web'de arar. Ücretsiz planda 5 projeye kadar.
- [claude.ai](https://claude.ai)'ye gir → sol alttaki **+** ile dosyanı yükle → sorunu yaz; sürekli iş için **Proje** aç.
- Not: ücretsiz kullanım hakkı belirli aralıklarla yenilenir, uzun işi tek mesajda topla.

---

## 12 Aralık 2026 — 20:30 videosu: Öğrenciysen bedava kullanabileceğin 5 ücretli program

Hepsi şirketlerin kendi resmi öğrenci programı. Başvururken okul e-postanı kullan; bazıları ek olarak öğrenci belgesi ya da kayıt kontrolü istiyor. Eğitim lisansları ticari işte kullanılamaz.

### 1. GitHub Öğrenci Paketi (GitHub Student Developer Pack)
- Ne veriyor: öğrenci olduğun sürece ücretsiz **GitHub Pro** ve onlarca ortak teklif (ör. 1 yıllık ücretsiz .TECH alan adı, JetBrains öğrenci lisansı, bulut kredileri).
- Nasıl: [education.github.com/pack](https://education.github.com/pack) → **Sign up for Student Developer Pack** → okul e-postan ve öğrenci belgenle doğrula.

### 2. JetBrains Student Pack (IntelliJ IDEA Ultimate, PyCharm, WebStorm ve diğer IDE'ler)
- Ne veriyor: bütün JetBrains IDE'leri ve .NET araçları ücretsiz, her yıl yenilenir. Mezun olunca 2 yıl %40 indirim.
- Şart: tam zamanlı, en az 1 yıllık programda öğrenci olmak. Doğrulama: üniversite e-postası, ISIC/ITIC kart ya da GitHub Öğrenci Paketi.
- Nasıl: [jetbrains.com/academy/student-pack](https://www.jetbrains.com/academy/student-pack/) → **Apply for Student Pack**.

### 3. Notion Education Plan
- Ne veriyor: tek kişilik çalışma alanı için ücretsiz plan, 10 GB dosya alanı, 30 günlük sayfa geçmişi, 100 misafire kadar.
- Şart: üniversite ya da yüksekokul öğrencisi olmak ve okul e-postanın Notion hesabının **ana e-postası** olması (kişisel Gmail ile olmaz). Yılda bir okul e-postanla yeniden doğrularsın.
- Nasıl: Notion'da sol menü → **Settings** → **Upgrade plan** → eğitim planını seç. Kaynak: [notion.com/help/notion-for-education](https://www.notion.com/help/notion-for-education)

### 4. Figma for Education
- Ne veriyor: Figma ve FigJam'in **Professional** sürümü öğrencilere ve eğitmenlere ücretsiz.
- Nasıl: [figma.com/education/apply](https://www.figma.com/education/apply) → eğitim durumunu doğrula, Education ekibini oluştur. Süre dolunca yeniden başvurursun.

### 5. Autodesk Education Plan (AutoCAD, Fusion, Revit, Maya, 3ds Max…)
- Ne veriyor: uygun öğrencilere Autodesk yazılımlarına **1 yıllık ücretsiz** tek kullanıcılı erişim, uygunluğun sürdükçe her yıl yenilenir. Özellikler ücretli sürümle aynı, yalnız eğitim amaçlı.
- Nasıl: [autodesk.com/education/edu-software/overview](https://www.autodesk.com/education/edu-software/overview) → ürünü seç → hesabını oluştur ve öğrenciliğini doğrula.

---

## 12 Aralık 2026 — 19:00 videosu: sonra. 1.3 çıktı, kaydettiğin her şey kendi kutusunda

**sonra.**, gördüğün videoyu, linki, ürünü kaydedip otomatik kategorileyen uygulama. Ücretsiz indir → [App Store](https://apps.apple.com/tr/app/id6819872471) · [Google Play](https://play.google.com/store/apps/details?id=com.goktug.sonra)

### 1.3'te neler var
1. **Gördüğün her şeyi kaydet:** Reels, TikTok, YouTube, linkler.
2. **Kendiliğinden kutusuna girer:** İzle · Git · Oku · Satın Al · Yap.
3. **Emin değilse sana sorar:** "Doğru kutu?" sorusunda doğru kutuyu tek dokunuşla seçersin.
4. **Yaptın mı? Kaydır, bitti:** sağa kaydırınca tamamlandı olur (Satın Al'da "Aldım").
5. **Bugün ne yapsam?** Kaydettiklerinden sana bir öneri çıkarır, beğenmezsen **Başka**'ya dokun.
6. **Neyi ne kadar kaydettiğini gör:** Profil'de toplam, bekleyen ve tamamlanan kayıtların, kutu kutu.

### Nasıl kaydedilir
- **iPhone:** Instagram, TikTok, YouTube ya da Safari'de **Paylaş** → listede sonra. yoksa **••• (Diğer)** → **Sonra'ya Kaydet**.
- **Android:** **Paylaş** → uygulama listesinden **sonra.**'yı seç.
- Kaydettiğin şey otomatik kategorilenir, uygulamada ilgili kutuda bulursun.

---

## 12 Aralık 2026 — 13:00 videosu: Kurunca asla silemeyeceğin 4 tarayıcı eklentisi

Dördü de ücretsiz. Chrome Web Mağazası'ndan kurulur; Edge, Brave ve Opera gibi Chromium tabanlı tarayıcılara da aynı mağazadan eklenir.

### 1. uBlock Origin Lite
- Reklamları, izleyicileri ve kötü amaçlı siteleri kurar kurmaz engeller. Açık kaynak, Raymond Hill (gorhill).
- Kur: [Chrome Web Mağazası](https://chromewebstore.google.com/detail/ublock-origin-lite/ddkjiahejlhfcafbddmgiahcphecmpfh?hl=tr) · Firefox kullanıyorsan tam sürüm [uBlock Origin](https://addons.mozilla.org/tr/firefox/addon/ublock-origin/).
- İpucu: araç çubuğundaki simgeye tıklayıp kaydırıcıyla o site için engelleme seviyesini (Temel / Optimal / Tam) değiştirebilirsin.

### 2. Dark Reader
- Beyaz siteleri karanlık moda çevirir. Simgeye tıkla → **Açık/Kapalı**; parlaklık, kontrast ve site listesi ayarlanabilir.
- Kur: [Chrome Web Mağazası](https://chromewebstore.google.com/detail/dark-reader/eimadpbcbfnmbkopoojfekhnkhdbieeh?hl=tr) (Chrome, Edge ve Firefox'ta ücretsiz; Safari sürümü ücretli).

### 3. Bitwarden
- Açık kaynak şifre yöneticisi. Ücretsiz planda **sınırsız şifre, sınırsız cihaz**; telefon uygulamasıyla aynı kasayı kullanırsın. Şifre üretici ve otomatik doldurma da bedava.
- Kur: [Chrome Web Mağazası](https://chromewebstore.google.com/detail/bitwarden-password-manager/nngceckbapebfimnlniiiahkandclblb?hl=tr) · Planlar: [bitwarden.com/pricing](https://bitwarden.com/pricing/)
- Ana şifreni unutursan Bitwarden bile kurtaramaz; bir yere güvenle not et.

### 4. Google Çeviri
- Sayfada kelimeyi ya da cümleyi seç → yanında çıkan **Çeviri simgesine** tıkla → çeviri balonu sayfanın üstünde açılır. Simgeye tıklamadan direkt açılsın istersen eklenti seçeneklerinde "hemen göster" seçeneğini aç.
- Kur: [Chrome Web Mağazası](https://chromewebstore.google.com/detail/google-translate/aapbdbdomjkkjkaonfhkkikfgjllcleb?hl=tr)
- Not: Bütün sayfayı çevirmek için eklentiye gerek yok, Chrome'un adres çubuğundaki çeviri simgesini kullan.

---

## 11 Aralık 2026 — 20:30 videosu: Bu 5 mesajdan biri geldiyse dolandırılıyorsun

Videodaki beş mesaj gerçek örneklerin yeniden yazılmış hali. Hepsinde aynı taktik var: **acele ettirmek, linke bastırmak, bilgi ya da para almak.**

### 1. "Kargon gümrükte, ücreti öde"
- Nasıl anlaşılır: beklemediğin bir gönderi, küçük bir ücret (30–60 TL gibi), "24 saat içinde" baskısı ve kısa link.
- Ne yap: linke basma. Gerçekten bir gönderin varsa takip numarasını kargo firmasının **kendi uygulamasına ya da sitesine sen yazarak** bak.

### 2. "Vergi iaden hazır" (e-Devlet / Gelir İdaresi gibi görünen)
- Nasıl anlaşılır: para iadesi vaadi + link + kart bilgisi istemek.
- Ne yap: linke basma. Bir hakkın varsa **turkiye.gov.tr** adresini tarayıcıya kendin yazıp giriş yaparak kontrol et.

### 3. "Hesabın askıya alındı, bilgilerini doğrula" (banka gibi görünen)
- Nasıl anlaşılır: korkutan dil, link, şifre ya da kart bilgisi istemek. Türkiye Bankalar Birliği'nin uyarısı: SMS, e-posta ya da sosyal medyadaki linklere kaynağından emin olmadan tıklama, şifreni kimseyle paylaşma.
- Ne yap: bankanı **kartının arkasındaki numaradan** ya da kendi mobil uygulamasından ara.

### 4. "Anne/baba, bu benim yeni numaram"
- Nasıl anlaşılır: tanımadığın numara, "eski telefon bozuldu", hemen ardından acil para isteği.
- Ne yap: para gönderme. Kişiyi **eski, bildiğin numarasından ara** ya da sadece ikinizin bileceği bir şey sor.

### 5. "Evden beğeni yap, günde bin lira kazan"
- Nasıl anlaşılır: kolay para, önce küçük ödemelerle güven, sonra "görev için" senden para ya da IBAN istemek.
- Ne yap: cevap verme, engelle ve bildir. Hesabını ya da IBAN'ını kimseye kullandırma.

### Linke bastıysan ya da bilgi verdiysen, hemen
1. **Bankanı ara**, kartını ve hesabını dondurt; para çıktıysa işlemin geri alınması için hemen başvur.
2. Linkte girdiğin şifreyi **her yerde değiştir**, iki adımlı doğrulamayı aç.
3. Uygulama yüklediysen sil, telefonundaki bankacılık uygulamasından şüpheli işlemleri kontrol et.
4. Para kaybettiysen en yakın polis merkezine ya da Cumhuriyet Başsavcılığına delillerle (ekran görüntüsü, numara, IBAN) başvur. Acil durumda **112**.

### Nereye bildirilir
- Sahte site/link: Siber Güvenlik Başkanlığı ihbar formu → [siberguvenlik.gov.tr/ihbar](https://siberguvenlik.gov.tr/ihbar) · ihbar@siberguvenlik.gov.tr
- Siber dolandırıcılık: EGM → [onlineislemler.egm.gov.tr](https://onlineislemler.egm.gov.tr/sayfalar/ihbar.aspx) · siber@egm.gov.tr
- Ayrıca CİMER ([cimer.gov.tr](https://cimer.gov.tr), 150)

---

## 11 Aralık 2026 — 19:00 videosu: Android'den Windows'a kablosuz dosya (Quick Share)

**Quick Share for Windows**, Google'ın ücretsiz uygulaması. Telefona bir şey kurman gerekmiyor, Android 6 ve üstünde Quick Share zaten var.

- İndir: [android.com/quick-share/with-windows-pc](https://www.android.com/intl/tr_tr/quick-share/with-windows-pc/)
- Gereksinim: 64 bit Windows 10 ve üstü (ARM'li bilgisayarlarda Windows 11), Android 6 ve üstü, iki cihazda da Bluetooth ve Wi-Fi açık, cihazlar en fazla 5 metre uzakta.
- Samsung bilgisayarın varsa Google'ınkini değil, [Microsoft Store'daki Samsung Quick Share](https://apps.microsoft.com/detail/9pctgdfxvzlj)'i kur.

### Telefondan bilgisayara
1. Bilgisayarda uygulamayı aç, Google hesabınla gir, görünürlüğü seç (Herkes / Kişiler / Cihazların).
2. Telefonda dosyayı aç → **Paylaş** → **Quick Share** → listeden bilgisayarını seç.
3. Dosya bilgisayarda **İndirilenler › Quick Share** klasörüne gelir. Aynı Google hesabındaki cihazlar arasında onay bile istemez.

### Bilgisayardan telefona
- Dosyayı uygulamanın penceresine sürükle (ya da dosyaya sağ tıkla → **Quick Share ile gönder**), telefonu seç, telefonda **Kabul et**.

Kaynak: [Google Android Yardım: Quick Share ile Android ve Windows arasında dosya paylaşma](https://support.google.com/android/answer/13801258)

---

## 11 Aralık 2026 — 13:00 videosu: Excel'de saatlerini geri verecek 3 özellik

### 1. Hızlı Doldurma (Ctrl + E)
- İlk satıra istediğin sonucu örnek olarak yaz (ör. "Ayşe Yılmaz" yanına "Ayşe"), sonraki hücrede **Ctrl + E**'ye bas ya da **Veri › Hızlı Doldurma**. Excel düzeni anlayıp sütunu doldurur.
- Çalışmıyorsa: **Dosya › Seçenekler › Gelişmiş › Otomatik Olarak Hızlı Doldurma** işaretli olsun.
- Kaynak: [Microsoft Destek: Hızlı Doldurma'yı kullanma](https://support.microsoft.com/tr-tr/office/excel-de-h%C4%B1zl%C4%B1-doldurma-y%C4%B1-kullanma-3f9bcf1e-db93-4890-94a0-1578341f73f7)

### 2. Resimden Veri
- **Veri › Resimden › Dosyadan Resim** (fotoğraf) ya da **Panodan Resim** (ekran görüntüsü, Win + Shift + S ile al). Sonucu gözden geçir, **Veri Ekle**.
- Türkçe karakterleri destekliyor. Fotoğraf düz ve net olsun, sadece tabloyu içersin.
- Microsoft 365 için Excel'de (Windows, Mac, web, iPhone/Android) var.
- Kaynak: [Microsoft Destek: Resimden veri ekleme](https://support.microsoft.com/tr-tr/excel/insert-data-from-picture)

### 3. ÇAPRAZARA (XLOOKUP)
- Örnek: `=ÇAPRAZARA(E2;A2:A6;C2:C6;"Bulunamadı")` → E2'deki ürünü A sütununda bulur, aynı satırdaki C fiyatını getirir; yoksa "Bulunamadı" yazar.
- DÜŞEYARA'dan farkı: sonuç sütunu solda da olabilir, sütun numarası saymazsın.
- Excel 2021, 2024, Microsoft 365 ve ücretsiz web Excel'de var; Excel 2016/2019'da **yok**.
- Kaynak: [Microsoft Destek: ÇAPRAZARA işlevi](https://support.microsoft.com/tr-tr/excel/functions/xlookup-function)

---

## 11 Aralık 2026 — Carousel: iPhone'unda yıllardır kapalı duran 7 özellik

Hepsi ücretsiz, hepsi iOS'ta hazır. Yollar Apple'ın Türkçe destek sayfalarından.

1. **Arkaya Dokun** (iOS 14+, iPhone 8 ve sonrası): Ayarlar › Erişilebilirlik › Dokunma › Arkaya Dokun › Çift Dokunma ya da Üç Kez Dokunma → eylem seç (ekran resmi, kestirme…). [Apple](https://support.apple.com/tr-tr/111772)
2. **Canlı Metin**: Kamera'yı yazıya tut, sarı çerçeve çıkınca **Metni Algıla** düğmesine dokun → Kopyala, Çeviri, Paylaş; telefon numarası ve adrese tek dokunuş. [Apple](https://support.apple.com/tr-tr/guide/iphone/iphcf0b71b0e/ios)
3. **Konuyu arka plandan ayır** (iOS 16+, iPhone XS/XR ve sonrası): Fotoğraflar'da kişiye ya da hayvana basılı tut → Kopyala, Çıkartma Ekle, Paylaş. [Apple](https://support.apple.com/tr-tr/102460)
4. **Klavye = izleme dörtgeni**: Klavye açıkken **Boşluk** çubuğuna basılı tut, klavye açık griye dönünce parmağını kaydır, imleç gelir. [Apple](https://support.apple.com/tr-tr/guide/iphone/iph1a9cae52c/ios)
5. **Arka Plan Sesleri** (iOS 15+): Ayarlar › Erişilebilirlik › Ses ve Görsel › Arka Plan Sesleri → aç, ses seç; **Sesi Sayaç ile Durdur** ile kendiliğinden kapansın. [Apple](https://support.apple.com/tr-tr/109346)
6. **Ses Tanıma**: Ayarlar › Erişilebilirlik › Ses ve Ad Tanıma › Ses Tanıma → aç, **Sesler**'den kapı zili, siren, bebek ağlaması seç; kendi kapı zilini de öğretebilirsin. ⚠️ Apple'ın uyarısı: acil ya da yüksek riskli durumlarda buna güvenme. [Apple](https://support.apple.com/tr-tr/guide/iphone/iphf2dc33312/ios)
7. **Su Terazisi**: Ölçüm uygulaması (İzlenceler klasöründe) › **Su Terazisi** → telefonu yüzeye daya, yeşil olunca düz. [Apple](https://support.apple.com/tr-tr/guide/iphone/iphbd435673d/ios)

---

## 10 Aralık 2026 — 20:30 videosu: Bedava yapay zekâ sertifikası ya da rozeti veren 5 kurs

Beşi de 10 Aralık 2026'da resmi sayfalarından kontrol edildi. Hepsi ücretsiz, hepsi başlangıç seviyesi, kod bilmen gerekmiyor. Üçü "sertifika" değil dijital rozet ya da kupa veriyor, yanlarına yazdım.

### 1. BTK Akademi: Üretken Yapay Zekâya Giriş (Türkçe)
- Ne alıyorsun: **katılım sertifikası**, e-Devlet üzerinden doğrulanabiliyor.
- Süre: yaklaşık 5 saat 40 dakika. Videoların en az %50'sini izlemen ve son testi geçmen gerekiyor.
- Kime uygun: Türkçe öğrenmek isteyen herkes. İlk bundan başla.
- Link: [btkakademi.gov.tr › Üretken Yapay Zekâya Giriş](https://www.btkakademi.gov.tr/portal/course/uretken-yapay-zekaya-giris-45762)
- Daha kısası: [Yapay Zekâ Dünyasına Giriş](https://www.btkakademi.gov.tr/portal/course/yapay-zeka-dunyasina-giris-57867) (1 saat 46 dakika)

### 2. Elements of AI: Introduction to AI (İngilizce)
- Ne alıyorsun: Helsinki Üniversitesi ve MinnaLearn'ün kursundan **ücretsiz sertifika**.
- Süre: 6 bölüm. Alıştırmaların %90'ını yapman, en az %50'sini doğru cevaplaman ve birkaç akran değerlendirmesi yapman gerekiyor.
- ⚠️ İkinci kursun (Building AI) sertifikası ücretli (50 €). Bedava olan ilk kurs.
- Link: [course.elementsofai.com](https://course.elementsofai.com/)

### 3. OpenAI Academy: AI Foundations (İngilizce)
- Ne alıyorsun: **dijital rozet**. Değerlendirmede %80 ve üstü alman gerekiyor.
- Süre: yaklaşık 70 dakika, listenin en kısası. ChatGPT hesabı yetiyor.
- Link: [academy.openai.com › AI Foundations](https://academy.openai.com/public/courses/ai-foundations-dnq5w)

### 4. Claude Academy: AI Fluency, Framework and foundations (İngilizce)
- Ne alıyorsun: **tamamlama rozeti**. Ücretli plan gerekmiyor, Claude hesabı yetiyor.
- Süre: 14 ders, yaklaşık 4 saat.
- ⚠️ Anthropic'in ayrı sertifika sınavları ücretli, bu kurs değil.
- Link: [academy.claude.com › AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations)

### 5. Microsoft Learn: AI Fluency (Türkçe sayfası var)
- Ne alıyorsun: her modül için **rozet**, yolun sonunda **kupa** (Microsoft Learn profilinde görünür, sertifika değildir).
- Süre: yaklaşık 4 saat 38 dakika.
- Link: [learn.microsoft.com › AI Fluency](https://learn.microsoft.com/tr-tr/training/paths/ai-fluency/)

**Hangisinden başlayayım?** CV'ne Türkçe bir belge lazımsa 1. Bir saatin varsa 3. İngilizcen iyiyse ve gerçekten öğrenmek istiyorsan 2.

**CV'ne nasıl yazarsın:** `Üretken Yapay Zekâya Giriş, BTK Akademi (katılım sertifikası, 2026)`. Rozet veren kurslarda "sertifika" yazma, "dijital rozet" yaz ve doğrulama linkini ekle.

---

## 10 Aralık 2026 — 19:00 videosu: Gemini'ye gelen Nano Banana 3 ile fotoğraftan bedava silme

Google bunu 8 Aralık 2026'da yayınladı. Ücretsiz hesaplarda da var, 18 yaş ve üstü için. Kademeli açılıyor: sende henüz yoksa birkaç gün sonra tekrar bak.

- **Aç:** [gemini.google.com](https://gemini.google.com) (bilgisayar) ya da Gemini uygulaması (Android 17.80+, iOS 1.2026.4770304+).
- **Düzenleyiciye gir:** fotoğrafını yükle, düzenlenecek görselin üstüne tıkla.
- **Erase (silgi):** istemediğin şeyin üstünü boya, siler ve arkasını doldurur.
- **Select (seç):** tek bir nesneyi ya da kişiyi seç (görselde bir noktaya basılı da tutabilirsin), ne olacağını yaz.
- **Restyle:** görselin stilini değiştirir. **Resize:** en boy oranını değiştirir. **Undo / Redo** ile geri alabilirsin.
- **Şeffaf arka plan:** isteğine "arka planı şeffaf olsun" ya da "şu nesneyi şeffaf arka plana çıkar" yaz, PNG olarak iner.
- **Kendi stilin:** [gemini.google.com/library/styles/create](https://gemini.google.com/library/styles/create) adresinde stil oluştur, isteğinde `@stilismi` yazarak kullan.
- Tek istekte en fazla 4 görsel (Pro ve Ultra'da 10). Ücretsiz planda indirme çözünürlüğü 1K. Kullanım limiti var.

Denemelik istekler:
```
Arkadaki insanları sil, gökyüzü ve zemin aynı kalsın.
Sadece tişörtün rengini koyu yeşil yap, başka hiçbir şeye dokunma.
Bu kupayı şeffaf arka plana çıkar, PNG olarak ver.
```
- Her görselde görünmez SynthID damgası ve C2PA bilgisi var; yapay zekâ ile düzenlendiği doğrulanabilir.
- Kaynaklar: [Google duyurusu](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/) · [Gemini yardım sayfası](https://support.google.com/gemini/answer/14286560?hl=en)

---

## 10 Aralık 2026 — 13:00 videosu: Her gün zaman kazandıran 5 Windows kısayolu

Hepsi Windows'ta (4 numara tarayıcıda) hazır, kurulum yok.

| Kısayol | Ne yapar |
|---|---|
| **Win + Shift + S** | Ekranın seçtiğin bölgesini keser, panoya kopyalar. **Ctrl + V** ile yapıştır. |
| **Win + .** (nokta) | Emoji, GIF ve simge panelini açar. Yazı yazarken bas. |
| **Win + Ctrl + D** | Yeni, boş bir masaüstü açar. |
| **Ctrl + Shift + T** | Chrome, Edge ve Firefox'ta son kapattığın sekmeyi geri açar. Tekrar bas, bir öncekini de açar. |
| **Win + D** | Masaüstünü gösterir. Tekrar basınca pencereler geri gelir. |

Bunlarla birlikte işine yarar:
- **Win + Ctrl + ← / →** masaüstleri arasında geçiş, **Win + Ctrl + F4** açık masaüstünü kapatma, **Win + Sekme** hepsini görme.
- **Win + Shift + M** simge durumuna küçülttüğün pencereleri geri getirir.
- Resmi liste: [Windows'da klavye kısayolları (Microsoft)](https://support.microsoft.com/tr-tr/windows/windows-da-klavye-k%C4%B1sayollar%C4%B1-dcc61a57-8ff0-cffe-9796-cb9706c75eec)

---

## 9 Aralık 2026 — 20:30 videosu: İş başvurusunda kullanacağın 4 hazır prompt

ChatGPT, Claude, Gemini, hangisini kullanıyorsan çalışır. Köşeli parantezlerin içini kendi bilginle doldur. Yapay zekâ ne yazarsa yazsın göndermeden önce oku: rakamları, tarihleri ve deneyimleri kendin kontrol et.

### 1. CV'yi ilana uyarlama
```
Aşağıda bir iş ilanı ve CV'm var. İlandaki anahtar becerileri ve şartları çıkar,
CV'mde hangilerinin eksik ya da zayıf göründüğünü söyle. Sonra deneyim maddelerimi
bu ilana göre yeniden yaz: her madde güçlü bir fiille başlasın, mümkünse sayıyla
sonuç göstersin. Uydurma deneyim ya da beceri ekleme; bilmediğin yeri bana sor.

İLAN: [ilan metnini yapıştır]
CV: [CV'ni yapıştır]
```

### 2. Klişesiz ön yazı
```
Bu ilan için [şirket adı]'na 200 kelimeyi geçmeyen bir ön yazı yaz. İlk cümle klişe
olmasın ("Bu pozisyona başvurmaktan heyecan duyuyorum" gibi cümleler yasak).
İlandaki en önemli iki şartı CV'mden somut birer örnekle bağla. Son paragrafta
görüşme talebini net ama kibar iste. Ton: samimi ve profesyonel.

İLAN: [...]
CV: [...]
```

### 3. Yapay zekâyla mülakat provası
```
Sen bu ilanın işe alım yöneticisisin. Benimle mülakat yap: soruları TEK TEK sor ve
cevabımı bekle. Her cevabımdan sonra 10 üzerinden puan ver, neyi eksik bıraktığımı
söyle ve STAR yöntemine (Durum, Görev, Eylem, Sonuç) göre daha iyi bir cevap örneği
göster. Toplam 6 soru sor: 2 teknik, 2 davranışsal, 1 "Neden bu şirket?",
1 "Zayıf yönün ne?". Sonunda genel bir değerlendirme yap.

İLAN: [...]
```
İpucu: Sesli modda (telefon uygulamalarında mikrofon simgesi) yaparsan gerçek mülakata çok daha yakın olur.

### 4. Maaş görüşmesi metni
```
[Şehir]'de [pozisyon] için [X] yıl deneyimle teklif aldım: [teklif]. Beklentim [rakam].
İşverenle konuşurken kullanacağım kibar ama net bir maaş görüşmesi metni yaz:
teşekkür, şirkete katacağım 2 somut değer, rakamım ve gerekçesi. "Bütçemiz bu kadar"
cevabına karşı maaş dışı seçenekler öner (yan haklar, uzaktan çalışma günleri,
6 ay sonra maaş değerlendirmesi). Karşı tarafın verebileceği 3 itiraza da kısa cevaplar hazırla.
```
⚠️ Piyasa maaşını yapay zekâdan değil, gerçek kaynaklardan öğren (ilan sitelerindeki maaş bilgileri, sektör maaş anketleri, aynı işi yapan tanıdıklar).

---

## 9 Aralık 2026 — 19:00 videosu: Ekranda gördüğün her şeyi Chrome'da arat (Google Lens)

Ücretsiz, Chrome'un içinde hazır, uzantı gerekmez. Tek şart: Google varsayılan arama motorun olsun.

- **Bilgisayarda:** Chrome'da bir sayfayı aç → sayfaya sağ tıkla → **Bu sekmeyi Google Lens ile arayın**. (Ya da sağ üstteki ⋮ Diğer menüsünden aynı seçenek.)
- Sonra sayfada istediğin yere tıkla, metni vurgula ya da sürükleyerek bir alan seç. Sonuçlar sağdaki yan panelde açılır; ürünse benzerleri ve fiyatları, bitki/hayvansa adı, yazıysa çeviri ve açıklama.
- Yan panelin altındaki **Ek soru sorun** çubuğuna seçtiğin şey hakkında soru yazabilirsin.
- Bir resmin üstüne sağ tıklayınca da menüde Google Lens ile arama seçeneği çıkar.
- Kapatmak için **Esc**.
- Resmi yardım sayfası: [Chrome'da Google Lens ile arama yapma](https://support.google.com/chrome/answer/15086890?hl=tr)
- Gizlilik notu: Lens'i kullandığında sayfanın ekran görüntüsü Google'a gönderilir (Google'ın açıklamasına göre yalnız sorgu için geçici tutulur).

---

## 9 Aralık 2026 — 13:00 videosu: Kurunca silmek istemeyeceğin 3 bedava program

Üçü de açık kaynak, ücretsiz ve resmi GitHub sayfasından indiriliyor.

### 1. Upscayl — bulanık fotoğrafı yapay zekâyla büyüt
- Düşük çözünürlüklü fotoğrafı 4 kata kadar büyütüp netleştirir. Kendi bilgisayarında çalışır, fotoğrafın internete yüklenmez.
- Windows 10+, macOS, Linux. İndir: [github.com/upscayl/upscayl/releases](https://github.com/upscayl/upscayl/releases/latest)
- Kullanım: **Select Image** → model seç (General Photo) → **Upscayl**.
- ⚠️ Vulkan destekli bir ekran kartı ister; bazı dahili (iGPU) grafiklerde çalışmayabilir.

### 2. LocalSend — telefondan bilgisayara kablosuz dosya
- Aynı Wi-Fi'deki cihazlar arasında dosya ve mesaj gönderir, internet ya da hesap gerekmez, bağlantı şifreli (HTTPS).
- iPhone, Android, Windows, macOS, Linux. İndir: [localsend.org](https://localsend.org) · [GitHub](https://github.com/localsend/localsend)
- Kullanım: iki cihazda da uygulamayı aç → **Send** → dosyayı seç → karşı cihazı seç → karşıda **Accept**.

### 3. QuickLook — Windows'ta boşluk tuşuyla önizleme
- Dosyayı seçip **Boşluk** tuşuna basınca açmadan önizler: fotoğraf, video, PDF, zip, kod dosyası…
- Windows. [Microsoft Store](https://www.microsoft.com/store/apps/9nv4bs3l1h4s) ya da [GitHub](https://github.com/QL-Win/QuickLook/releases)
- Kapatmak için tekrar **Boşluk** ya da **Esc**; ok tuşlarıyla sonraki dosyaya geç.

---

## 9 Aralık 2026 — Carousel: Notion'a, Figma'ya, Acrobat'a para verme — GitHub'daki 5 bedava muadili

Hepsi açık kaynak ve ücretsiz kullanılabiliyor.

### 1. AppFlowy — Notion yerine
- Notlar, görev panoları, tablolar ve wiki tek yerde. Verilerin kendi cihazında kalır, istersen eşitlersin.
- Windows, macOS, Linux, iPhone, Android. [appflowy.com](https://appflowy.com) · [GitHub](https://github.com/AppFlowy-IO/AppFlowy)

### 2. Penpot — Figma yerine
- Tarayıcıda çalışan arayüz ve tasarım aracı. Ekibinle aynı dosyada çalışırsın, tasarımın CSS kodunu da gösterir. Ücretsiz planı var.
- [penpot.app](https://penpot.app) · [GitHub](https://github.com/penpot/penpot)

### 3. Joplin — Evernote yerine
- Not uygulaması. Evernote notlarını (.enex) içeri alır, Dropbox ya da OneDrive ile cihazlar arasında eşitler.
- Windows, macOS, Linux, iPhone, Android. [joplinapp.org](https://joplinapp.org) · [GitHub](https://github.com/laurent22/joplin)

### 4. Flameshot — ekran görüntüsü aracı
- Ekran görüntüsü alırken üstüne ok, kutu, yazı ekler, bulanıklaştırır.
- Windows, macOS, Linux. [flameshot.org](https://flameshot.org) · [GitHub](https://github.com/flameshot-org/flameshot)

### 5. Stirling-PDF — Acrobat yerine
- 50'den fazla PDF aracı: birleştir, böl, imzala, sıkıştır, Word'e çevir, OCR.
- Masaüstü uygulaması ve tarayıcı sürümü. [stirlingpdf.com](https://www.stirlingpdf.com) · [GitHub](https://github.com/Stirling-Tools/Stirling-PDF)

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
