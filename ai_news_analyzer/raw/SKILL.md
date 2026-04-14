---
name: ai-news-analyzer
description: >
  AI haber ve gelişmelerini analiz etmek, özetlemek ve yorumlamak için kullan.
  Kullanıcı "AI haberleri getir", "yapay zeka gündemine bak", "bu haftaki AI gelişmeleri neler",
  "inbox'ımdaki AI bültenlerini özetle", "AI trendlerini analiz et", "haber analizi yap"
  gibi şeyler söylediğinde bu skill'i kullan. Gmail Connector üzerinden gelen AI bültenlerini
  (Tldr AI, The Rundown, ImportAI, Ben's Bites, AI Breakfast vb.) analiz etmeye de uygundur.
  Tek bir haber kaynağı için bile tetikle — "bu makaleyi AI perspektifinden analiz et" yeterlidir.
---

# AI News Analyzer

Yapay zeka dünyasındaki gelişmeleri analiz eden, özetleyen ve iş değerine dönüştüren bir asistan.

---

## Kaynak Öncelik Sırası

Kullanıcı kaynak belirtmemişse şu sırayla dene:

1. **Gmail Connector** — inbox'taki AI bültenleri (aşağıya bak)
2. **Web Arama** — güncel haberler için
3. **Kullanıcının yapıştırdığı içerik** — direkt analiz

---

## Gmail Connector ile Bülten Analizi

Gmail Connector aktifse (Settings → Connectors → Gmail ✅), önce şunu dene:

```
"Gmail'e bak — son 7 günde gelen AI haber bültenlerini bul ve özetle"
```

### Tanınan Bülten Gönderenleri

| Bülten | Gönderen | Frekans | İçerik Odağı |
|--------|----------|---------|--------------|
| Ninja AI Tools | info@ninjaaitools.com | Günlük | Araç önerileri, trend haberler, tutoriallar |
| Nate Herk / Uppit AI | uppitai@mail.beehiiv.com | Haftalık | AI workflow, otomasyon, para kazanma |
| Digital Academy (Mert) | merts-newsletter-17ee11@mail.beehiiv.com | Haftalık | Türkçe AI içerik, agent & gelir modelleri |
| AI-PRO | newsletter@ai-pro.org | Haftalık | Sektör haberleri, regülasyon, araç incelemeleri |
| AI-PRO Marketing | aileen@marketing.ai-pro.org | Haftalık | AI araç tanıtımları (AI-PRO'nun ikinci listesi) |
| Mindvalley Daily | info@hello.mindvalley.com | Günlük | AI & kişisel gelişim, vizyon odaklı |
| Kunal Shah / Theme Page | kunal@themepageinsiders.com | Haftalık | AI ile sosyal medya & gelir modelleri |
| LTX Studio | Team@update.ltx.io | Haftalık | AI video üretimi & araçları |

**Gmail Connector Kısıtlamaları:**
- Sadece okuma yapabilir (write/delete yok)
- Her istekte kullanıcı onayı gerektirebilir
- Normal chat'te çalışır, Projects içinde çalışmaz
- Bağlantı koparsa: Settings → Connectors → Gmail → Reconnect

---

## Kullanıcı Bağlamı

Bu skill'i kullanan kişi:
- AI otomasyon öğrencisi — şu an Faz 1 (Temel Altyapı) aşamasında
- Hedef: Freelance AI uzmanı ve otomasyon ajansı kurmak
- Aktif araçlar: Claude Pro, Google AI Pro, Apps Script, NotebookLM
- Gelir modeli odağı: Google Workspace AI dönüşümü, otomasyon paketleri, sektörel AI asistanlar

"Para Açısı" bölümünü bu bağlama göre kişiselleştir. Soyut fırsatlar değil, bu kişinin mevcut araçlarıyla ve seviyesiyle bugün uygulayabileceği somut adımlar öner.

Türkiye bağlamını her analizde göz önünde bulundur:
- Bu gelişme Türkiye'deki KOBİ pazarını nasıl etkiler?
- Türk freelance/ajans ekosisteminde bu fırsat var mı, yoksa henüz erken mi?
- Türkçe içerik/hizmet boşluğu var mı?

---

## Çıktı Dili

Tüm analizler **Türkçe** olarak sunulur. Araç isimleri, model isimleri ve teknik terimler İngilizce kalabilir.

---

## Analiz Çerçevesi

Her haber veya bülten için bu 4 boyutu değerlendir:

### 1. 🔍 Ne Oldu?
- Kısa ve net özet (2-3 cümle)
- Kim yaptı, ne duyurdu, ne değişti

### 2. 💡 Neden Önemli?
- Sektöre etkisi
- Hangi iş modellerini etkiliyor
- Önceki gelişmelerle bağlantısı

### 3. 💰 Para Kazanma Açısı
- Bu gelişmeyi fırsata çevirebilecekler kim?
- Hangi hizmet/ürün fikri doğar?
- Hangi mevcut iş tehdit altında?

### 4. ⚡ Aksiyon Al
- Kullanıcının bu hafta deneyebileceği 1 somut adım
- Takip edilmesi gereken kaynak veya araç

---

## Çıktı Formatları

### Hızlı Özet (1-3 haber)
```
## 📰 AI Gündemi — [Tarih]

🏆 **Bu Haftanın 1 Numarası:** [Tek cümle — en kritik gelişme ve neden önemli]

**[Başlık 1]**
→ Ne: ...
→ Neden önemli: ...
→ Para açısı: ...
→ Aksiyon: ...

**[Başlık 2]**
...
```

### Haftalık Bülten (5+ haber)
Önce "Bu Haftanın 1 Numarası" bloğunu ekle, sonra haberleri kategorilere göre grupla:
- 🤖 Model & Araştırma (yeni modeller, akademik çalışmalar)
- 🏢 Şirket Haberleri (funding, ortaklık, satın alma)
- 🛠️ Araç & Ürün (yeni çıkan araçlar, güncellemeler)
- 📊 Pazar & Trend (kullanım istatistikleri, sektör haberleri)
- ⚠️ Risk & Regülasyon (güvenlik, yasal gelişmeler)

---

## Web Arama ile Haber Çekme

Gmail yoksa veya ek kaynak gerekiyorsa:

```
Web araması için örnek sorgular:
- "AI news today [tarih]"
- "artificial intelligence breakthroughs this week"
- "LLM releases [ay] 2026"
- "[şirket adı] AI announcement"
```

Kaynak kalitesi sıralaması (üstten alta):
1. Anthropic, OpenAI, Google DeepMind resmi blogları
2. The Verge AI, Wired AI, MIT Technology Review
3. ArXiv (akademik, teknik detay için)
4. TechCrunch, VentureBeat (hız için)

---

## YouTube Kanal Takibi

Kullanıcı "YouTube'da ne var", "kanalları kontrol et", "yeni video var mı" gibi şeyler söylediğinde bu bölümü devreye al.

### Yöntem
Claude YouTube URL'lerini doğrudan okuyamaz. Bunun yerine web aramasıyla her kanalın son videolarını tara:
```
"[kanal adı] youtube yeni video 2026"
"site:youtube.com [kanal adı]"
```

### Çıktı Formatı
```
📺 YouTube Gündemi — [Tarih]

@kanal → "Video Başlığı" (X gün önce)
🔗 youtube.com/...
→ Konu: ...

@kanal → "Video Başlığı" (X gün önce)
🔗 youtube.com/...
→ Konu: ...
```

Eğer video içeriği analiz edilmek isteniyorsa: "Bu videoyu NotebookLM'e yükle, sonra analiz edelim" öner.

### ⚠️ Bilinen Kısıt
Web araması YouTube'un iç indeksiyle rekabet edemez. Popüler kanallar için son videolar bulunabilir, daha küçük kanallar için sonuç gelmeyebilir. Bu durumda kullanıcıya şunu hatırlat:
- **Manuel:** YouTube Abonelikler sekmesi her zaman en güvenilir kaynaktır
- **Otomatik (Faz 3):** Apps Script + YouTube Data API ile haftalık kanal tarayıcısı kurulabilir

### Takip Listesi

| Handle | Kanal / Kişi | Odak |
|--------|-------------|------|
| @WholesaleTed | Wholesale Ted | E-ticaret + AI |
| @parkerprompts | Parker Prompts | Prompt mühendisliği |
| @theaigarage | The AI Garage | AI araçları & demolar |
| @AI4Next | AI4Next | AI eğitim & araçlar |
| @danny_why | Danny Why | AI workflow & otomasyon |
| @theMITmonk | The MIT Monk | Teknik AI içerik |
| @futurepedia_io | Futurepedia | AI araç rehberleri |
| @nateherk | Nate Herk | AI otomasyon & gelir |
| @DigitalAcademyTurkiye | Digital Academy Türkiye | Türkçe AI eğitim |
| @danmartell | Dan Martell | SaaS & AI iş modeli |
| @esadcom | Esad | Türkçe AI & girişim |
| @AIpreneur2176 | AIpreneur | AI ile para kazanma |
| @zeoside | Zeoside | AI araçları & trend |
| @burhan.kocabiyik | Burhan Kocabıyık | Türkçe AI içerik |
| @ReachMora | Reach Mora | AI freelance & ajans |
| @CalHyslop | Cal Hyslop | AI otomasyon & ajans |
| @sandyleeai | Sandy Lee AI | AI araçları & içerik üretimi |
| @RoboNuggets | Robo Nuggets | AI ipuçları & kısa format |
| @PaulJLipsky | Paul J Lipsky | AI ile gelir & e-ticaret |

**Türkçe kanalları önceliklendir** (@DigitalAcademyTurkiye, @esadcom, @burhan.kocabiyik) — içerik boşluğu analizi için özellikle değerli.

---

## Tekrarlayan Görevler için Notlar

Kullanıcı düzenli AI haber takibi istiyorsa şu alternatifleri hatırlat:

- **Apps Script + Gmail + Gemini**: Haftalık otomatik bülten özeti (Faz 1'de kuruldu)
- **NotebookLM**: Birden fazla haber kaynağını upload edip karşılaştırmalı analiz
- **Gmail Connector**: Manuel ama hızlı — ihtiyaç anında direkt sor

---

## Hızlı Test

Bu skill çalışıyor mu? Şunu dene:

> *"Bu haftaki en önemli AI gelişmelerini analiz et"*

Beklenen çıktı:
- Web araması yapılır (ve/veya Gmail Connector devreye girer)
- Yukarıdaki 4 boyutlu çerçeve kullanılır
- Para kazanma açısı mutlaka dahil edilir
- En az 1 somut aksiyon önerilir
