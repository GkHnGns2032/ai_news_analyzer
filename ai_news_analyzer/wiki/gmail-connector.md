# Gmail Connector

**Summary**: Claude'un Gmail'i doğrudan okumasını sağlayan bağlantı. Inbox'taki AI bültenlerini anında analiz etmeye olanak tanır.

**Sources**: FAZ-1 _ozet_.pdf, SKILL.md

**Last updated**: 2026-04-13

---

## Kurulum

Settings → Connectors → Gmail → Aktif et

- Read: "Always allow"
- Write/Delete: "Needs approval"

## Kritik Kısıt

**Sadece normal chat'te çalışır — Projects içinde kullanılamaz.** Bu Anthropic'in bilinen bir kısıtı.

Bağlantı koparsa: Settings → Connectors → Gmail → Reconnect

## Tanınan Bülten Göndericileri

| Bülten | Gönderen | Frekans | Odak |
|--------|----------|---------|------|
| Ninja AI Tools | info@ninjaaitools.com | Günlük | Araç önerileri, tutoriallar |
| Nate Herk / Uppit AI | uppitai@mail.beehiiv.com | Haftalık | AI workflow, para kazanma |
| Digital Academy (Mert) | merts-newsletter-17ee11@mail.beehiiv.com | Haftalık | Türkçe AI içerik |
| AI-PRO | newsletter@ai-pro.org | Haftalık | Sektör haberleri |
| AI-PRO Marketing | aileen@marketing.ai-pro.org | Haftalık | AI araç tanıtımları |
| Mindvalley Daily | info@hello.mindvalley.com | Günlük | AI & kişisel gelişim |
| Kunal Shah / Theme Page | kunal@themepageinsiders.com | Haftalık | AI ile sosyal medya & gelir |
| LTX Studio | Team@update.ltx.io | Haftalık | AI video üretimi |

## Kullanım

[[ai-news-analyzer]] skill'iyle birlikte çalışır. Skill tetiklendiğinde önce Gmail'e bakılır, sonra web araması yapılır.

## Related pages

- [[ai-news-analyzer]]
- [[claude-projects]]
- [[faz-1-temel-altyapi]]
- [[analiz-cercevesi]]
