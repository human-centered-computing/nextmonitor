[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextMonitor

![Ein Team überwacht unabhängige NextLife-Module](assets/module-cover.jpg)

[Ablauf und Algorithmus (Englisch)](docs/WORKFLOW.md)

> Dieses öffentliche Repository wurde anhand der Framework-Spezifikation eingerichtet. Implementierung, Veröffentlichung und Betriebsreife erfordern eine gesonderte Prüfung. Originalmaterial und Historie bleiben im Framework erhalten.
>
> [Quellspezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextMonitor/README.de.md) · [Planung und Analyse](https://github.com/human-centered-computing/nextroadmap/tree/main/NextMonitor)

> **README-Sprachstandard:** Englisch ist die maßgebliche Sprache und der Rückfall. Die acht README-Sprachen sind oben auswählbar. [HCC-Richtlinie](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design)

## Repository und Modulabhängigkeiten

- **Eigenständiges Produkt-Repository:** [NextMonitor](https://github.com/human-centered-computing/nextmonitor)
- [Framework-Repository-Katalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.de.md)

**Verbundene Module und Repositories (Entwurfsreferenzen, kein Nachweis laufender Integrationen):**

- [NextLog](https://github.com/human-centered-computing/nextlog) · [Framework-Spezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextLog/README.de.md)
- [NextIntegration](https://github.com/human-centered-computing/nextintegration) · [Framework-Spezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextIntegration/README.de.md)

## Zweck

NextMonitor ist der NextLife-Anwendungsarbeitsbereich für Dienstzustand, Observability, Metriken und Betriebsüberwachung.

## Entwurfs- und Abnahmekriterien (vorgeschlagen)

Definieren Sie Zustandsindikatoren, beobachtbare Dienstziele und Eskalationswege. Überwachung bleibt von Bereitstellungsbefugnissen unabhängig; sensible Telemetrie ist zu schützen.

## Architektur

Anwendungsspezifische Konfiguration, Schnittstellen und Integrationen gehören hierher. Gemeinsame Open-Source-Core-Komponenten bleiben unabhängig versioniert und werden über den zentralen [Core-Katalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.md) referenziert, statt in dieses Modul kopiert zu werden.

## Bestehende Arbeiten

Das persönliche NextLife-Repository enthält einen [bestehenden NextMonitor-Anwendungsarbeitsbereich](https://github.com/muratdelen/NextLife/tree/main/apps/NextMonitor). Er dient als Referenz für spätere Bewertung und Migration; **sein Quellcode und seine Konfiguration wurden noch nicht hierher kopiert**. Prüfen Sie Abhängigkeiten, Lizenzen, Datenschutz und Geheimnisse vor jeder Migration.

**Status:** Nur Dokumentationsgerüst; dieses Repository enthält noch keine migrierte Anwendungsimplementierung.
