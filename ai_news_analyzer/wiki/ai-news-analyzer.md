# AI News Analyzer

**Summary**: Gmail ve web araması kullanarak AI haberlerini analiz eden, Türkçe çıktı üreten özel Claude skill'i.

**Sources**: SKILL.md, FAZ-1 _ozet_.pdf

**Last updated**: 2026-04-13

---

## Ne İşe Yarar?

Yapay zeka dünyasındaki gelişmeleri analiz eden, özetleyen ve iş değerine dönüştüren bir asistan. 4 boyutlu [[analiz-cercevesi]] kullanır.

## Ne Zaman Tetiklenir?

- "AI haberleri getir"
- "yapay zeka gündemine bak"
- "bu haftaki AI gelişmeleri neler"
- "inbox'ımdaki AI bültenlerini özetle"
- "AI trendlerini analiz et"
- "bu makaleyi AI perspektifinden analiz et"

## Kaynak Öncelik Sırası

1. **[[gmail-connector]]** — inbox'taki AI bültenleri
2. **Web arama** — güncel haberler
3. **Kullanıcının yapıştırdığı içerik** — direkt analiz

## Çıktı Formatları

### Hızlı Özet (1–3 haber)
```
## 📰 AI Gündemi — [Tarih]

🏆 Bu Haftanın 1 Numarası: [En kritik gelişme]

[Başlık]
→ Ne: ...
→ Neden önemli: ...
→ Para açısı: ...
→ Aksiyon: ...
```

### Haftalık Bülten (5+ haber)
Kategorilere göre gruplandırılır:
- Model & Araştırma
- Şirket Haberleri
- Araç & Ürün
- Pazar & Trend
- Risk & Regülasyon

## Web Arama Kaynak Kalitesi

1. Anthropic, OpenAI, Google DeepMind resmi blogları
2. The Verge AI, Wired AI, MIT Technology Review
3. ArXiv (teknik detay)
4. TechCrunch, VentureBeat (hız için)

## YouTube Takibi

Claude YouTube URL'lerini doğrudan okuyamaz. Web aramasıyla her kanalın son videolarını tarar. Tam liste: [[youtube-takip-listesi]]

## Related pages

- [[analiz-cercevesi]]
- [[gmail-connector]]
- [[youtube-takip-listesi]]
- [[faz-1-temel-altyapi]]
- [[kullanici-profili]]
