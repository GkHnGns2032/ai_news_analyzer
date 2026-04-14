# Google Apps Script

**Summary**: Google'ın ücretsiz otomasyon motoru. Gmail, Calendar, Sheets, Docs ve Forms'u JavaScript ile otomatize eder.

**Sources**: FAZ-1 _ozet_.pdf

**Last updated**: 2026-04-13

---

## Nasıl Çalışır?

- JavaScript ile yazılır
- Trigger (zamanlayıcı) ile belirli saatlerde otomatik çalışır
- Gmail, Calendar, Sheets, Docs, Forms'a tam erişim
- Ücretsiz — Google hesabıyla gelir

## Kurulan Otomasyon: Günlük Brifing Sistemi

Her sabah otomatik çalışarak:
1. Gmail + Calendar verilerini çeker
2. Gemini 2.0 Flash-Lite API'ye gönderir
3. Türkçe özet oluşturur

**Maliyet:** Neredeyse sıfır — Flash-Lite = $0.075 / 1M token

## Önemli Teknik Notlar

- Gemini API model adı URL string'inde gömülü — ayrı config parametresi değil
- API kotası **hesap bazlıdır** — kota dolunca model değiştirmek işe yaramaz, sıfırlanmasını bekle
- API key'i asla chat'e yapıştırma — yanlışlıkla paylaşılırsa Google AI Studio'dan hemen revoke et

## Faz 3 Planı

Apps Script + YouTube Data API v3 ile haftalık otomatik kanal tarayıcısı kurulacak (kota maliyeti yok).

## Ticari Değer

Google Workspace otomasyonu kurulumu → **$500–1.500 proje başı**

## Related pages

- [[faz-1-temel-altyapi]]
- [[gemini-gems]]
- [[gmail-connector]]
- [[arac-ekosistemi]]
- [[faz-2-onizleme]]
