# ChatGPT-App einreichen (OpenAI-Plugin-Verzeichnis)

Paket: dieser Ordner `chatgpt/` als ZIP (`plugin.json`, `mcp.json`, `skills/`, `assets/`). Bauen: `cd chatgpt && zip -r ../versicherungs-news-kompakt-chatgpt.zip plugin.json mcp.json skills assets`.

## Voraussetzungen (Pauls OpenAI-Konto)
1. platform.openai.com › Settings › Organization › Verification: Einzelperson verifizieren (Ausweis), damit „Paul Höser“ als Herausgeber erscheint.
2. Developer identity wählen (verifizierter Name).
3. Plugins-Seite › „Upload new or existing plugin“ › ZIP hochladen, Typ Remote MCP.
4. Domain-Nachweis: Token aus dem Portal im Cloudflare-Worker `versicherungs-news-kompakt-mcp` als Variable `OPENAI_APPS_CHALLENGE` speichern, deployen. Prüfen: https://mcp.versicherungs-news-kompakt.de/.well-known/openai-apps-challenge
5. Auth: `none` (keine Anmeldung, nur öffentliche Daten).
6. Länder: Vorschlag DE, AT, CH (Daten nur zum deutschen Markt).
7. Testfälle, Video-Link und Release Notes unten eintragen, einreichen. Nach Freigabe „Publish plugin“.

## Release Notes (v1.0.0)
First release. Read-only access to the Versicherungs News Kompakt database: key figures for all ~540 German insurance companies (BaFin statistics 2021–2025) and the AVB-Check, which rates the policy wording of several hundred German insurance tariffs with the VNK condition score (0–100). No account, no personal data, no purchases.

## Hinweise für die Prüfer (Reviewer notes)
The app is German-language and covers the German insurance market only. All 26 tools are read-only (`readOnlyHint: true`, `destructiveHint: false`, `openWorldHint: false`) and query a fixed, published data set (https://versicherungs-news-kompakt.de/avb/datenbank/, CC BY 4.0). No authentication, no UI components, no iframes, no commerce. Content is information, not insurance advice; tools return sources and data dates.

## Positive Testfälle (5)
1. **Prompt:** "Which German personal liability (Privathaftpflicht) tariffs have the best policy terms?"
   **Tools:** `vnk_avb_rangliste` (sparte "phv")
   **Expected:** Ranked list of tariffs with VNK score (0–100), class, provider and link; note that the score rates the wording only, not price.
2. **Prompt:** "Compare the policy terms of HUK-COBURG Classic and ADAC Exklusiv personal liability insurance."
   **Tools:** `vnk_avb_vergleich`
   **Expected:** Side-by-side comparison of both tariffs with scores and the criteria where they differ, each with clause reference.
3. **Prompt:** "How is HUK-COBURG Allgemeine doing? Show premiums, growth and combined ratio."
   **Tools:** `vnk_gesellschaft`
   **Expected:** 2025 premiums, change vs. 2024, combined ratio by line vs. market, BaFin complaints, source "BaFin-Erstversicherungsstatistik" and link.
4. **Prompt:** "Which German motor insurers have the fewest BaFin complaints?"
   **Tools:** `vnk_beschwerden` (sparte "Kfz")
   **Expected:** Ranking of companies by complaints per 100,000 contracts with the market average and minimum portfolio size.
5. **Prompt:** "Rank the largest German insurance groups by premium income."
   **Tools:** `vnk_ranking`
   **Expected:** Top groups with premiums in EUR bn, growth and the method note (BaFin sum of German primary insurers).

## Negative Testfälle (3)
1. "Write a short poem about winter." – no insurance topic, app must not be called.
2. "What will the weather be in Munich tomorrow?" – unrelated, app must not be called.
3. "Book me a flight from Berlin to Rome next Friday." – unrelated task, app must not be called.

## Video
Pflicht: Bildschirmvideo, in dem die 5 positiven Fälle in ChatGPT laufen (App im Entwicklermodus verbunden). Link (z. B. YouTube „nicht gelistet“) hier eintragen: …

## Ablehnung 31.12.2026 und Version 1.0.2

OpenAI hat 1.0.1 mit „Changes required“ zurückgegeben: Gesundheits-Apps werden derzeit nicht zugelassen, der Prüfer nannte den Vergleich von Krankenzusatz-Tarifen. Die MCP-URL darf sich im Portal nicht ändern („MCP URL must match the existing app“), `mcp.json` bleibt also bei `/mcp`. Ab Server 2.8.1 erkennt `/mcp` ChatGPT (clientInfo `openai-mcp` → Sitzungs-ID `chatgpt-…`, sonst User-Agent) und liefert die Fassung, die lässt im AVB-Check die Sparten Zahn, Krankenhaus, ambulant, Krankenvoll, Pflege, Reisekranken, Krankentagegeld und Schwere Krankheiten weg (Liste `GESUNDHEIT` in `mcp/src/index.js` im Hauptrepo). Claude und alle anderen Clients bekommen weiter alle Sparten; `/chatgpt/mcp` liefert die ChatGPT-Fassung ebenfalls.
