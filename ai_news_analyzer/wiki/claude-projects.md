# Claude Projects

**Summary**: Claude'a özel bağlam, kişilik ve bilgi tabanı tanımladığın çalışma alanı. Her proje kendi sistem promptuna, yüklü dosyalarına ve konuşma geçmişine sahip.

**Sources**: FAZ-1 _ozet_.pdf

**Last updated**: 2026-04-13

---

## Nasıl Çalışır?

- **Yüklediğin dosyalar** — Claude her konuşmada bunlara erişir (RAG mantığı)
- **Sistem promptu** — Claude'un nasıl davranacağını belirler
- **Bağlam sınırı** — Proje ne kadar büyük olursa o kadar çok "hafıza" taşır

## Bu Projede Ne Kuruldu?

- Sistem promptu + Master_prompt_v3.json + SKILL.md dosyaları
- [[ai-news-analyzer]] skill'i: Claude'a tekrar kullanılabilir davranışlar öğretir

## Kısıtlar

- [[gmail-connector]] ve diğer Connector'lar **sadece normal chat'te** çalışır — Projects içinde kullanılamaz

## Gemini Gems ile Karşılaştırma

| Özellik | Claude Projects | Gemini Gems |
|---------|----------------|-------------|
| Dosya yükleme | Güçlü | Sınırlı |
| Google Workspace | Connector ile | Native (doğal) |
| En iyi kullanım | Genel AI asistan | Gmail, Drive, Docs işleri |

**Kural:** Google ekosistemi işleri → [[gemini-gems]] | Her şey else → Claude Projects

## Ticari Değer

Müşterilere "şirkete özel Claude asistanı" kurulumu → **$500–2.000**

## Related pages

- [[gemini-gems]]
- [[gmail-connector]]
- [[ai-news-analyzer]]
- [[faz-1-temel-altyapi]]
