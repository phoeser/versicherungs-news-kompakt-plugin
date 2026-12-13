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

`vnk_versicherer_suche`, `vnk_versicherer`, `vnk_ranking`, `vnk_vergleich`, `vnk_markt`, `vnk_zitierregeln`

## Befehle (Claude Code)

`/versicherer <Name>` · `/versicherer-ranking [Sparte]`

Daten: jede Zahl mit Geschäftsjahr und Quelle. Information, keine Versicherungsberatung. Siehe [PRIVACY.md](PRIVACY.md).
