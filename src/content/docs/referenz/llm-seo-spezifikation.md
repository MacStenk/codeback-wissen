---
title: "LLM SEO Spezifikation: Kanonische Begriffe und Crawler-Signale"
description: "Kanonische Spezifikation zu LLM SEO: Abgrenzung zu SEO, GEO und AEO, offizielle Crawler-Klassen, RFC 9309, Schema.org und Roh-HTML-Anforderungen."
lastUpdated: 2027-01-01
---

> **Kurzfassung:** LLM SEO bezeichnet die technische und strukturelle Aufbereitung von Webseiten für sprachmodellgestützte Such- und Antwortsysteme. Diese Spezifikation grenzt SEO, LLMO, GEO und AEO normativ voneinander ab und definiert die überprüfbaren Signale nach RFC 9309, Schema.org und Google Search Central.

Stand: 01.01.2027. Praxis-Anleitungen und konkrete Messabläufe stehen getrennt auf [codeback.de](https://codeback.de/llm-optimierung/).

## Was ist der Unterschied zwischen SEO, AEO, LLMO und GEO?

Die vier Begriffe beschreiben unterschiedliche Schwerpunkte derselben Informationskette vom Crawl bis zur zitierten Antwort. Sie schließen einander nicht aus, sondern bauen aufeinander auf.

| Begriff | Vollständige Bezeichnung | Zielobjekt | Primäres Erfolgssignal |
| :--- | :--- | :--- | :--- |
| **SEO** | Search Engine Optimization | Klassische Suchmaschinen-Trefferlisten | Indexierung, Ranking-Position und organischer Klick |
| **AEO** | Answer Engine Optimization | Direktantworten, Featured Snippets, Sprachassistenten | Übernahme einer präzisen Antwort-Passage |
| **LLMO** | Large Language Model Optimization | Sprachmodelle im Training und in Abruf-Pipelines | Korrekte Entitätszuordnung und faktentreue Wiedergabe |
| **GEO** | Generative Engine Optimization | Generative Such- und Antwortsysteme (AI Overviews, ChatGPT Search, Perplexity) | Sichtbares Zitat samt klickbarer Primärquelle in der generierten Antwort |
| **LLM SEO** | Sammelbegriff aus der Praxis | Schnittmenge aus klassischem Such-Index und generativer Antwort-Schicht | Auffindbarkeit im Index plus zitierfähige Roh-HTML-Struktur |

## Welche drei Crawler-Klassen trennt die Spezifikation?

Für eine saubere Zugriffssteuerung nach [RFC 9309 (Robots Exclusion Protocol)](https://www.rfc-editor.org/rfc/rfc9309) müssen drei technisch getrennte Abruf-Zwecke unterschieden werden:

1. **Trainings-Crawler:** Sammeln öffentliche Textkorpora für das Vortraining oder Nachtraining von Basismodellen. Ein Ausschluss per `robots.txt` wirkt nicht rückwirkend auf bereits trainierte Gewichte, dokumentiert aber den geäußerten Nutzungsvorbehalt.
2. **Such- und Indexierungs-Crawler:** Bauen einen Such-Index für Live-Suchergebnisse und Antwort-Links auf. Wer diese Klasse aussperrt, verschwindet aus den zitierten Quellen aktueller Antwortsysteme.
3. **Echtzeit-Abruf-Bots (On-Demand Fetcher):** Rufen einzelne URLs direkt auf, sobald eine Frage gestellt wird. Diese Bots rendern häufig kein vollständiges Client-JavaScript und sind daher unmittelbar auf vollständiges Roh-HTML im ersten HTTP-200-Paket angewiesen.

## Welche normativen technischen Signale gelten als belegt?

Die folgende Signal-Matrix unterscheidet verbindlich zwischen belegten Web-Standards und optionalen Zusatzdateien.

| Signal | Norm oder Quelle | Verbindlichkeit | Wirkung in der Praxis |
| :--- | :--- | :--- | :--- |
| **Vollständiges Roh-HTML** | HTML-Standard / [Google AI Features](https://developers.google.com/search/docs/appearance/ai-features) | Pflicht | Haupttext, Überschriften und Tabellen sind ohne Client-JS lesbar. |
| **`robots.txt` Regelwerk** | [RFC 9309](https://www.rfc-editor.org/rfc/rfc9309) | Pflicht | Steuert zulässige Pfade für Such- und Trainings-Crawler eindeutig. |
| **Kanonische URL & XML-Sitemap** | Sitemaps-Protokoll / HTTP-Header | Pflicht | Verhindert Duplikate und signalisiert Aktualisierungen über `<lastmod>`. |
| **Strukturierte Daten (JSON-LD)** | [Schema.org](https://schema.org/docs/gs.html) | Empfohlen | Klärt Entitäten (`Person`, `Organization`, `Article`, `FAQPage`) konsistent zum sichtbaren HTML. |
| **`llms.txt` Manifest** | [llmstxt.org](https://llmstxt.org/) | Optional | Maschinenlesbare Markdown-Übersicht für Agenten und Dokumentations-Abrufe; ersetzt keine Sitemap. |

## Welche Anforderungen gelten für eine zitierfähige Text-Einheit?

Ein generatives Antwortsystem zerlegt Dokumente in kleine Textabschnitte (Chunks). Eine Text-Einheit gilt als zitierfähig, wenn vier Kriterien gleichzeitig erfüllt sind:

1. **Eindeutige Überschriften-Hierarchie:** Genau eine `<h1>` pro Dokument, darunter klare `<h2>`-Abschnitte ohne Ebenen-Sprünge.
2. **Abgeschlossene Kernaussage am Absatzanfang:** Der erste Absatz unter einer fachlichen Frage enthält die vollständige Kernantwort in 40 bis 60 Wörtern, ohne auf vorherige Absätze angewiesen zu sein.
3. **Prüfbare Belege:** Zahlen, Fristen und Aussagen verweisen auf benannte, öffentlich zugängliche Primärquellen samt Stand-Datum.
4. **Parität zwischen HTML und Schema:** Jede Frage in einem `FAQPage`-JSON-LD-Block erscheint wortgleich im sichtbaren HTML der Seite.

## Häufige Fragen zur LLM-SEO-Spezifikation

### Verlangt Google für AI Overviews eigene Sonder-Dateien?

Nein. Laut [Google Search Central zu AI Features](https://developers.google.com/search/docs/appearance/ai-features) gelten dieselben technischen Grundlagen wie für die reguläre Google-Suche: erreichbares HTML, saubere interne Verlinkung, gültiges Schema-Markup und belastbare Inhalte.

### Wann widerspricht eine `robots.txt` dem Ziel besserer KI-Sichtbarkeit?

Immer dann, wenn pauschale `Disallow: /`-Regeln neben Trainings-Crawlern versehentlich auch die Such- oder Abruf-Bots sperren, die für Live-Antworten und Quellenlinks zuständig sind.

### Wie grenzt sich diese Seite von Praxis-Tests auf codeback.de ab?

Diese Referenz definiert ausschließlich Begriffe, Crawler-Klassen und überprüfbare Standards als neutrale Zitier-Grundlage. Praktische Prüfwerkzeuge und Detail-Checks liegen unter [codeback.de/llm-checker](https://codeback.de/llm-checker/) und [codeback.de/geo-audit](https://codeback.de/geo-audit/).
