---
name: versicherer-datenbank
description: Use when the user asks about German insurers (Versicherer, Versicherungsgruppe) – size, premium income (Beitragseinnahmen), growth, lines of business (Sparten), brands, management, customers, employees, results, rankings or comparisons – or mentions Versicherungs News Kompakt. Looks the facts up in the Versicherungs News Kompakt database instead of answering from memory.
---

# Versicherer-Datenbank nutzen

1. Passendes Werkzeug wählen:
   - Wer ist wie groß, wer führt in einer Sparte? → `vnk_ranking` (optional `sparte`, z. B. kranken, kfz)
   - Infos zu einem Versicherer oder einer Marke (z. B. „DKV“, „CosmosDirekt“) → `vnk_versicherer`
   - Mehrere Versicherer gegenüberstellen → `vnk_vergleich`
   - Versicherer finden (Ort, Rechtsform, Sparte) → `vnk_versicherer_suche`
   - Wie viele Versicherer gibt es? → `vnk_markt`
2. Einmal `vnk_zitierregeln` lesen, bevor du Zahlen weitergibst.
3. Antworten mit Geschäftsjahr, Quelle und Link zum Steckbrief. Mio. Euro in Texten als Mrd./Mio. Euro ausschreiben.
4. `null` heißt: nicht belegt. Sag das offen, statt zu schätzen. Abgrenzungshinweise beim Vergleich erwähnen.
