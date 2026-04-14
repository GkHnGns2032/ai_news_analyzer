# NotebookLM

**Summary**: Google'ın döküman analiz aracı. Kaynak yükle, soru sor, Whiteboard Video Overview üret. YouTube içeriklerini Claude'a beslemek için ara katman olarak kullanılır.

**Sources**: FAZ-1 _ozet_.pdf

**Last updated**: 2026-04-13

---

## Ne İçin Kullanılır?

- YouTube videoları Claude'a direkt beslenemez (bot engeli) → NotebookLM ara katman olarak kullanılır
- Birden fazla haber kaynağını karşılaştırmalı analiz etmek için
- KuruşDedektifi pipeline'ının ara katmanı

## KuruşDedektifi Pipeline

Kaynak → formül çıkarma → fikir → script → Whiteboard Video

## Plan Karşılaştırması

| Özellik | Ücretsiz / Pro | Ultra |
|---------|---------------|-------|
| Whiteboard Video Overview | Türkçe çalışır | Türkçe çalışır |
| Cinematic Video Overview | Yok | Sadece İngilizce |

## Faydalı Araçlar

- **claudecertifications.com** → Claude'un direkt fetch edebildiği alternatif içerik kaynağı
- **whispertranscribe.com** → Mevcut video/ses dosyasını Türkçe transcript etmek için (Wispr Flow değil — o gerçek zamanlı dikte içindir)

## Related pages

- [[faz-1-temel-altyapi]]
- [[google-apps-script]]
- [[arac-ekosistemi]]
- [[youtube-takip-listesi]]
