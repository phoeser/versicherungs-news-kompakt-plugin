# Versicherungs News Kompakt – Plugin

Claude-Plugin und Gemini-CLI-Erweiterung für die [Versicherer-Datenbank](https://versicherungs-news-kompakt.de/versicherer/) von Versicherungs News Kompakt.
Verbindet den nur lesenden Remote-MCP-Server `https://mcp.versicherungs-news-kompakt.de/mcp`.

## Installation

**Claude Code**
```
/plugin marketplace add phoeser/versicherungs-news-kompakt-plugin
/plugin install versicherungs-news-kompakt@versicherungs-news-kompakt
```

**Claude.ai / Claude Desktop:** Einstellungen → Konnektoren → Eigenen Konnektor hinzufügen → URL `https://mcp.versicherungs-news-kompakt.de/mcp`

**Gemini CLI**
```
gemini extensions install https://github.com/phoeser/versicherungs-news-kompakt-plugin
```

## Werkzeuge

19 Werkzeuge, alle nur lesend:

- Konzerne: `vnk_versicherer_suche`, `vnk_versicherer`, `vnk_ranking`, `vnk_vergleich`, `vnk_markt`
- Einzelgesellschaften (alle rund 540 laut BaFin): `vnk_gesellschaft_suche`, `vnk_gesellschaft`, `vnk_gesellschaften_vergleich`, `vnk_gruppe_gesellschaften`
- Sparten und Markt: `vnk_spartenvergleich`, `vnk_kennzahl_ranking`, `vnk_marktwerte`, `vnk_wachstum`, `vnk_regional`
- Beschwerden: `vnk_beschwerden`
- Ranglisten der Website (Combined Ratio je Sparte, Solvenz, Kosten, Beschwerden): `vnk_rangliste`
- Entwicklung 2021 bis 2025 je Gesellschaft oder Markt: `vnk_zeitreihe`
- AVB-Check (Versicherungsbedingungen mit VNK-Bedingungsscore, jede Regelung mit Fundstelle): `vnk_avb_sparten`, `vnk_avb_kriterien`, `vnk_avb_tarif`, `vnk_avb_suche`, `vnk_avb_vergleich`, `vnk_avb_rangliste`; Befehl `/avb-check`
- Regeln: `vnk_zitierregeln`, `vnk_kennzahlen_definitionen`

Befehle: `/versicherer`, `/versicherer-ranking`, `/gesellschaft`, `/sparte`, `/rangliste`, `/entwicklung`

## Befehle (Claude Code)

`/versicherer <Name>` · `/versicherer-ranking [Sparte]`

Daten: jede Zahl mit Geschäftsjahr und Quelle. Information, keine Versicherungsberatung. Siehe [PRIVACY.md](PRIVACY.md).
