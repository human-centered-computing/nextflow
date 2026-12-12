[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextFlow

[İş akışı ve kabul kontrolleri](docs/WORKFLOW.tr.md)

> Bu herkese açık belge deposu Framework tanımına dayanır. Geliştirme, sürüm ve işletim hazırlığı ayrı inceleme gerektirir. Asıl Framework malzemesi ve geçmişi korunur.
>
> [Kaynak tanım](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextFlow/README.tr.md) · [Planlama ve analiz](https://github.com/human-centered-computing/nextroadmap/tree/main/NextFlow)

> **README dil standardı:** İngilizce kaynak ve yedek dildir. Sekiz README sürümü yukarıdan seçilebilir. [HCC politikası](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design)

## Depo ve modül bağımlılıkları

- **Bağımsız ürün deposu:** [NextFlow](https://github.com/human-centered-computing/nextflow)
- [Framework depo kataloğu](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.tr.md)

**İlgili modüller ve depolar (tasarım bağlantılarıdır; çalışan entegrasyon kanıtı değildir):**

- [NextApproval](https://github.com/human-centered-computing/nextapproval) · [Framework tanımı](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextApproval/README.tr.md)
- [NextTask](https://github.com/human-centered-computing/nexttask) · [Framework tanımı](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextTask/README.tr.md)
- [NextIntegration](https://github.com/human-centered-computing/nextintegration) · [Framework tanımı](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextIntegration/README.tr.md)

## Amaç

NextFlow, NextLife platformunda yapılandırılabilir iş süreçleri, orkestrasyon ve iş akışı yürütme için planlanan uygulama çalışma alanıdır.

## Tasarım ve kabul ölçütleri (önerilen)

İş akışı tetikleyicilerini, durum geçişlerini, hata kurtarmayı, insan karar noktalarını ve denetim olaylarını tanımlayın. İş akışı tanımlarını görev ve onay yetkilerinden ayrı tutun.

## Mimari

Uygulamaya özgü ayarlar, arayüzler ve entegrasyonlar burada bulunur. Ortak açık kaynak Core bileşenlerini buraya kopyalamak yerine [merkezî Core kataloğundan](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.tr.md) sürümleri belirlenerek kullanırız.

## Mevcut çalışma

Kişisel NextLife deposunda [mevcut NextFlow uygulama klasörü](https://github.com/muratdelen/NextLife/tree/main/apps/NextFlow) bulunuyor. Bu bağlantı ileride inceleme ve uyarlama için referanstır; **kaynak kodlar ve yapılandırmalar bu depoya henüz aktarılmadı**. Taşımadan önce bağımlılıklar, lisanslar, gizlilik ve sır niteliğindeki veriler gözden geçirilmelidir.

**Durum:** Yalnızca başlangıç dokümantasyonu; uygulama kodunun aktarımı yapılmadı.
