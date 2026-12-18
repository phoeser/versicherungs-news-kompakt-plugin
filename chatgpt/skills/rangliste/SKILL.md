---
name: rangliste
description: Fertige Rangliste der Versicherer (Combined Ratio, Solvenz, Kosten, Beschwerden) oder Verzeichnis aller Ranglisten. Nutzen, wenn der Nutzer danach fragt (Angabe: <Stichwort, z. B. "Kfz-Haftpflicht Combined Ratio", "Solvenz Leben", "Beschwerden Kfz" – leer für alle>).
---

Wenn die Angabe des Nutzers leer ist: rufe `vnk_rangliste` ohne Angabe auf und zeige alle Ranglisten nach Thema mit den ersten drei Plätzen. Sonst rufe `vnk_rangliste` mit rangliste die Angabe des Nutzers auf und zeige die besten zehn und die letzten fünf Plätze als Tabelle (Platz, Gesellschaft, Wert, Vorjahr, Beiträge), dazu den Marktwert, die Auswahlregel und ausgeblendete Ausreißer. Nenne Jahr und Quelle und verlinke die Ranglistenseite.
