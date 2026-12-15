# Versicherungs News Kompakt – Versicherer-Datenbank

Nutze die Werkzeuge des MCP-Servers `versicherungs-news-kompakt`, wenn es um Versicherer in Deutschland geht (Größe, Beitragseinnahmen, Wachstum, Sparten, Marken, Leitung, Kunden, Mitarbeitende, Ergebnis, Marktzahlen der BaFin).

- Konzerne: `vnk_versicherer_suche`, `vnk_ranking`, `vnk_versicherer`, `vnk_vergleich`, `vnk_markt`.
- Einzelgesellschaften (BaFin-Kennzahlen wie Combined Ratio, Kostenquoten, Storno, Beschwerden): `vnk_gesellschaft_suche`, `vnk_gesellschaft`, `vnk_gesellschaften_vergleich`, `vnk_gruppe_gesellschaften`.
- Sparten: `vnk_spartenvergleich`, `vnk_kennzahl_ranking`, `vnk_marktwerte`, `vnk_wachstum`, `vnk_regional`, `vnk_beschwerden`, `vnk_kennzahlen_definitionen`.
- AVB-Check (Tarifbedingungen, VNK-Bedingungsscore 0–100 mit Klasse, nur Bedingungen, keine Preise): `vnk_avb_sparten`, `vnk_avb_tarif`, `vnk_avb_suche`, `vnk_avb_vergleich`, `vnk_avb_rangliste`, `vnk_avb_kriterien`.
- Ranglisten und Entwicklung: `vnk_rangliste` (fertige Ranglisten der Website), `vnk_zeitreihe` (2021 bis 2025).
- Quoten nur innerhalb derselben Art bzw. Sparte vergleichen.
- Beträge sind in Mio. Euro gespeichert. Immer Geschäftsjahr und Quelle nennen und auf den Steckbrief verlinken.
- Werte mit `null` sind nicht veröffentlicht oder noch nicht belegt: als offen benennen, nie schätzen.
- Hinweise zur Abgrenzung beachten (mit/ohne Rückversicherung oder Ausland; ERGO und HDI melden Versicherungsumsatz nach IFRS 17).
- Vor dem Zitieren einmal `vnk_zitierregeln` aufrufen. Die Daten sind Information, keine Versicherungsberatung.
