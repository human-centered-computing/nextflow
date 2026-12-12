[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextFlow

[Ablauf und Abnahmekriterien (Englisch)](docs/WORKFLOW.md)

> Dieses öffentliche Dokumentations-Repository basiert auf der Framework-Spezifikation. Implementierung, Veröffentlichung und Betriebsreife erfordern eine gesonderte Prüfung. Originalmaterial und Historie bleiben im Framework erhalten.
>
> [Quellspezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextFlow/README.de.md) · [Planung und Analyse](https://github.com/human-centered-computing/nextroadmap/tree/main/NextFlow)

> **README-Sprachstandard:** Englisch ist die maßgebliche Sprache und der Rückfall. Die acht README-Sprachen sind oben auswählbar. [HCC-Richtlinie](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design)

## Repository und Modulabhängigkeiten

- **Eigenständiges Produkt-Repository:** [NextFlow](https://github.com/human-centered-computing/nextflow)
- [Framework-Repository-Katalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.de.md)

**Verbundene Module und Repositories (Entwurfsreferenzen, kein Nachweis laufender Integrationen):**

- [NextApproval](https://github.com/human-centered-computing/nextapproval) · [Framework-Spezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextApproval/README.de.md)
- [NextTask](https://github.com/human-centered-computing/nexttask) · [Framework-Spezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextTask/README.de.md)
- [NextIntegration](https://github.com/human-centered-computing/nextintegration) · [Framework-Spezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextIntegration/README.de.md)

## Zweck

NextFlow ist der NextLife-Anwendungsarbeitsbereich für konfigurierbare Geschäftsprozesse, Orchestrierung und Workflow-Ausführung.

## Entwurfs- und Abnahmekriterien (vorgeschlagen)

Definieren Sie Workflow-Auslöser, Zustandsübergänge, Fehlerbehebung, menschliche Entscheidungspunkte und Audit-Ereignisse. Workflow-Definitionen bleiben von Aufgaben- und Genehmigungsbefugnissen getrennt.

## Architektur

Anwendungsspezifische Konfiguration, Schnittstellen und Integrationen gehören hierher. Gemeinsame Open-Source-Core-Komponenten bleiben unabhängig versioniert und werden über den zentralen [Core-Katalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.md) referenziert, statt in dieses Modul kopiert zu werden.

## Bestehende Arbeiten

Das persönliche NextLife-Repository enthält einen [bestehenden NextFlow-Anwendungsarbeitsbereich](https://github.com/muratdelen/NextLife/tree/main/apps/NextFlow). Er dient als Referenz für spätere Bewertung und Migration; **sein Quellcode und seine Konfiguration wurden noch nicht hierher kopiert**. Prüfen Sie Abhängigkeiten, Lizenzen, Datenschutz und Geheimnisse vor jeder Migration.

**Status:** Nur Dokumentationsgerüst; dieses Repository enthält noch keine migrierte Anwendungsimplementierung.
