# YouTube Takip Listesi

**Summary**: AI News Analyzer skill'inin takip ettiği 18 YouTube kanalı. Türkçe kanallar öncelikli.

**Sources**: SKILL.md, FAZ-1 _ozet_.pdf

**Last updated**: 2026-04-13

---

## Kanal Listesi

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

## Türkçe Öncelikli Kanallar

@DigitalAcademyTurkiye, @esadcom, @burhan.kocabiyik — içerik boşluğu analizi için özellikle değerli.

## Teknik Not

Claude YouTube URL'lerini doğrudan okuyamaz. Web aramasıyla her kanalın son videoları taranır:
```
"[kanal adı] youtube yeni video 2026"
"site:youtube.com [kanal adı]"
```

Video içeriği analiz edilmek isteniyorsa → [[notebooklm]]'e yükle.

## Faz 3 Planı

Apps Script + YouTube Data API v3 ile haftalık otomatik kanal tarayıcısı kurulacak (kota maliyeti yok).

## Related pages

- [[ai-news-analyzer]]
- [[notebooklm]]
- [[faz-1-temel-altyapi]]
- [[faz-2-onizleme]]
