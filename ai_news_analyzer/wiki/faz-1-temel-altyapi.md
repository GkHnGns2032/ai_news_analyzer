# Faz 1 — Temel Altyapı

**Summary**: AI otomasyon yolculuğunun ilk fazı. 5 araç öğrenildi, 2 otomasyon kuruldu, 1 özel skill geliştirildi.

**Sources**: FAZ-1 _ozet_.pdf, SKILL.md

**Last updated**: 2026-04-13

---

## Özet Metrikler

| Metrik | Değer |
|--------|-------|
| Araç öğrenildi | 5 |
| Otomasyon kuruldu | 2 |
| Özel skill | 1 |
| Takip edilen YouTube kanalı | 16 |
| Ticari potansiyel | $500+ |

## Öğrenilen Araçlar

1. [[claude-projects]] — Özel bağlam ve bilgi tabanı olan AI çalışma alanı
2. [[gemini-gems]] — Google'ın Claude Projects muadili
3. [[google-apps-script]] — Google ekosistemi otomasyon motoru
4. [[gmail-connector]] — Claude'un Gmail'i doğrudan okuması
5. [[notebooklm]] — Döküman analiz ve video üretim aracı

## Kurulan Otomasyonlar

1. **Günlük Brifing Sistemi** — Apps Script + Gemini Flash-Lite, her sabah Gmail + Calendar özetler
2. **[[ai-news-analyzer]] Skill** — AI haberlerini 4 boyutlu çerçeveyle analiz eden özel skill

## Ticari Değer

"Google Workspace AI Dönüşümü" paketi olarak sunulabilir:

| Hizmet | Araç | Süre |
|--------|------|------|
| Gmail otomasyonu | Apps Script + Gemini | 2–3 saat |
| Özel Gemini asistanı | Gemini Gems | 1–2 saat |
| Claude Projects bilgi tabanı | Claude Pro | 1–2 saat |
| Günlük AI brifing sistemi | Apps Script + API | 2–4 saat |
| AI haber takip sistemi | Gmail Connector + Skill | 1 saat |

- Kurulum paketi (tek seferlik): **$500–2.000**
- Aylık bakım & destek: **$200–500**
- Hedef müşteri: Türkiye'deki KOBİ'ler

## Kritik Öğrenimler

### Güvenlik
- API key'leri asla chat'e yapıştırma
- Yanlışlıkla paylaşılırsa → Google AI Studio'dan hemen revoke et

### Maliyet Bilinci
- Kota hesap bazlıdır — dolunca model değiştirmek işe yaramaz, bekle
- Ücretsiz araçları önce dene; ücretli araç sadece gerçek fark yaratıyorsa al

### Teknik Notlar
- Gmail Connector Projects içinde çalışmaz — sadece normal chat
- YouTube URL'leri Claude'a direkt beslenemez → NotebookLM ara katman
- Gemini API model adı URL string'inde gömülü — ayrı config parametresi değil
- Gems sadece web tarayıcısında oluşturulabilir

## Related pages

- [[faz-2-onizleme]]
- [[kullanici-profili]]
- [[arac-ekosistemi]]
- [[claude-projects]]
- [[gemini-gems]]
- [[google-apps-script]]
- [[gmail-connector]]
- [[notebooklm]]
- [[ai-news-analyzer]]
