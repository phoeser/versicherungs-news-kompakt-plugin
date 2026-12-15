---
description: Versicherungsbedingungen eines Tarifs oder einer Sparte im AVB-Check von Versicherungs News Kompakt
argument-hint: <Tarif, z. B. "ADAC Exklusiv", oder Sparte, z. B. "Privathaftpflicht">
---
Wenn "$ARGUMENTS" ein Tarif ist, rufe `vnk_avb_tarif` auf und fasse zusammen: VNK-Bedingungsscore, Klasse (oder „vorläufig“), Rang, Stärken und Lücken je Gruppe mit Fundstelle, Bedingungsstand und Link. Ist es eine Sparte, rufe `vnk_avb_rangliste` auf und nenne die besten Tarife. Werte `null` als „noch nicht erfasst“ benennen, nicht als „nicht versichert“. Hinweis ergänzen: Der Score bewertet nur die Bedingungen, nicht Preis oder Service, und ersetzt keine Beratung.
