# NextFlow · Sürümlü süreçler ve durma koşulları

[English](WORKFLOW.md) · [Türkçe](WORKFLOW.tr.md) · [Modül sayfası](../README.tr.md)

Önerilen iş akışı. Bu depo belge aşamasındadır; çalışan hizmeti, otomasyonu veya üretim dağıtımını doğrulamaz.

![Sürümlü süreçler ve durma koşulları](../assets/workflow.tr.svg)

## Adımlar

1. Süreç sahibini, kesin tanım sürümünü, izinli tetikleyiciyi ve kapsamı belirle. Tanımlanmış iş akışını çalışma yetkisiyle karıştırma.
2. Çalışmadan önce izinli durum geçişlerini, bağımlılıkları, hataları ve insan kararı gereken durakları belgeye işle.
3. Yetkili örnekleri kesin sürümde gerçek yan etki oluşturmadan dene; yetki reddi ve eksik girdi de sınansın.
4. Gerçek çalışmada tetikleyiciyi ve her görevlinin yetkisini doğrula. Gerekli insan kararı henüz geçerli biçimde kaydedilmemişse bekle.
5. Gerçek sonucu veya durma nedenini kaydet. Sürümü ve tamamlanan son adımı doğruladıktan sonra yalnızca yetkili durumdan devam et.

## Durma koşulu

Girdiler, yetkiler ya da gerekli insan kararı eksikse, geçersizse veya başka sürüme aitse ilerleme.

## Önerilen kabul kontrolleri

- Deneme gerçek bir süreç başlatmaz.
- Onay eksikse süreç kapıyı atlamaz, bulunduğu durumda bekler.
- Geçersiz durum geçişi başarı olarak kaydedilmez.

İncelenen kaynak: [`main` README](https://github.com/human-centered-computing/nextflow/blob/f0ce9433ab4073db8e481c5b3d8b843f485a9e28/README.md) · [NextHumanAI](https://github.com/human-centered-computing/nexthumanai/tree/main/Modules/NextFlow).
