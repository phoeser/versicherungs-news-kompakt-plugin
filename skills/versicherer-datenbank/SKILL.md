---
name: versicherer-datenbank
description: Use when the user asks about German insurers, Pensionskassen or Pensionsfonds – size, premium income (Beitragseinnahmen), growth, combined ratio, Schaden- und Kostenquoten, Abschluss- und Verwaltungskostenquote, Storno, Verzinsung, Verträge, Durchschnittsbeitrag, BaFin-Beschwerden, Solvenzquote, lines of business (Sparten wie Kfz, Hausrat, Wohngebäude), brands, groups, rankings or comparisons – or asks about insurance terms and conditions (AVB, Versicherungsbedingungen), coverage features of tariffs or product ratings (AVB-Check, Bedingungsscore), or mentions Versicherungs News Kompakt. Looks the facts up in the Versicherungs News Kompakt database instead of answering from memory.
---

# Versicherer-Datenbank nutzen

Die Datenbank hat zwei Ebenen: **Konzerne** (rund 25 Versicherungsgruppen mit Steckbrief) und **Einzelgesellschaften** (alle rund 540 Gesellschaften laut BaFin-Statistik mit vergleichbaren Kennzahlen).

1. Passendes Werkzeug wählen:
   - Konzern, Marke, Leitung, Kunden, Mitarbeitende → `vnk_versicherer`; Konzerne suchen → `vnk_versicherer_suche`; Konzern-Ranking → `vnk_ranking`; Konzerne vergleichen → `vnk_vergleich`
   - Eine Gesellschaft mit allen Kennzahlen (z. B. „HUK-COBURG Allgemeine“, „DKV“) → `vnk_gesellschaft`; Gesellschaften finden → `vnk_gesellschaft_suche`
   - Alle Anbieter einer Sparte nebeneinander (Kfz-Haftpflicht, Kasko, Hausrat, Wohngebäude, Leben, Kranken …) → `vnk_spartenvergleich`
   - Wer ist am günstigsten/besten bei einer Kennzahl? → `vnk_kennzahl_ranking` (immer mit Sparte, Mindestgröße beachten)
   - Marktdurchschnitt einer Sparte → `vnk_marktwerte`
   - Beschwerden bei der BaFin → `vnk_beschwerden`
   - Welche Gesellschaften gehören zu einem Konzern? → `vnk_gruppe_gesellschaften`
   - Mehrere Gesellschaften, auch je Sparte → `vnk_gesellschaften_vergleich`
   - Wer wächst oder schrumpft? → `vnk_wachstum`; Versicherer einer Region → `vnk_regional`
   - Fertige Ranglisten (z. B. „beste Combined Ratio Kfz“, „höchste Solvenzquote Leben“, „wenigste Beschwerden“) → `vnk_rangliste` (ohne Angabe: Verzeichnis)
   - Wie hat sich ein Versicherer oder eine Sparte seit 2021 entwickelt? → `vnk_zeitreihe`
   - Versicherungsbedingungen (AVB) von Tarifen, Leistungsmerkmale, „welcher Tarif zahlt bei …“, Produktbewertung → AVB-Check: Überblick `vnk_avb_sparten`, ein Tarif `vnk_avb_tarif`, Tarife nach Merkmalen filtern `vnk_avb_suche`, Tarife vergleichen `vnk_avb_vergleich`, beste Tarife `vnk_avb_rangliste`, Kriterien `vnk_avb_kriterien`. Den VNK-Bedingungsscore (0–100) immer mit Klasse bzw. „vorläufig“, Bedingungsstand und Fundstelle nennen; er bewertet nur die Bedingungen, nicht Preis oder Service.
   - Was bedeutet eine Kennzahl? → `vnk_kennzahlen_definitionen`; Marktzahlen gesamt → `vnk_markt`
2. Einmal `vnk_zitierregeln` lesen, bevor du Zahlen weitergibst.
3. Antworten mit Geschäftsjahr, Quelle (z. B. „BaFin-Erstversicherungsstatistik 2025“) und Link zur Seite. Mio. Euro in Texten als Mrd./Mio. Euro ausschreiben.
4. Quoten nur innerhalb derselben Art bzw. Sparte vergleichen. Berechnete Werte (Combined Ratio, Ø-Beitrag, Beschwerden je 100.000) so kennzeichnen.
5. `null` heißt: nicht belegt. Sag das offen, statt zu schätzen.
