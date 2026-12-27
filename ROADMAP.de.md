# SQG-Roadmap

[English](ROADMAP.md) · [Entscheidungsregister](DECISIONS.de.md)

**Status: vorgeschlagene Arbeitspakete.** Jedes Paket setzt die dafür nötige Beauftragung voraus. Die illustrativen Beispiele erproben die Entscheidungslogik des Entwurfs. Eine praktische Einführung benötigt eigene Nachweise.

| Paket | Arbeit und Abnahmekriterien | Voraussetzung |
| --- | --- | --- |
| SQG-W01 · Initialisierung | Zweisprachigen Entwurf, Abgrenzung mit festen Quellenständen, eine verwendbare Vorlage und beide illustrativen Fälle vorlegen. Sprachpaare, Quellenlinks, Erhalt des Repository-Bestands und die Wege für PASS/FAIL/OPEN/N/A sowie die Entscheidungen prüfen. | Aktueller Initialisierungsauftrag |
| SQG-W02 · Erster Pilot | Eine risikoarme, lesende CLI-Änderung mit vorhandenem Issue oder PR und eindeutig festgelegten anwendbaren Regeln vereinbaren. Zuerst den üblichen Vermerk erfassen. Den kürzesten SQG-Vermerk ergänzen, der diese Nachweise verknüpft. Nach der ersten tatsächlichen Integrationsentscheidung oder bei wesentlicher Umfangsänderung beenden. Menschliche Entscheidung, Zusatzzeit oder -aufwand, erneut erhobene Nachweise und den Einfluss auf die Entscheidung festhalten. Bei offener anwendbarer Prüfung die folgende Behandlung zeigen. Gibt es keinen tatsächlichen Negativfall, diesen gekennzeichnet nachspielen. | Prüfung von W01 und SQG-D04 |
| SQG-W03 · Wiederherstellungsprobe | Eine ausdrücklich beauftragte Änderung mit persistentem Zustand und isolierten repräsentativen Daten verwenden. Bestehende Nachweise zuordnen und veraltete Kandidatennachweise, fehlende oder fehlgeschlagene Wiederherstellung sowie die erforderlichen Nachweise für eine erneute Release-Entscheidung durchspielen. Ein tatsächlicher Produktionseinsatz liegt außerhalb der Probe. Bericht, Anforderungsstand, Umgebung, Zeiten im Vergleich zu anwendbaren Grenzwerten und menschliche Entscheidung festhalten. | Befunde aus W02 und gesonderte Beauftragung der Probe |
| SQG-W04 · Richtungsentscheidung | Beide Fälle mit ihren bisherigen Abläufen vergleichen. Wiederverwendete Nachweise, doppelte Arbeit, übersehene Risiken und Aufwand benennen. Praktiken mit erkennbarem Nutzen übernehmen und Vorgaben für doppelte Vermerke entfernen. SQG-D05 entscheiden und bei geplanter Einführung einen begrenzten Änderungsvorschlag zur Prüfung durch die Betroffenen vorlegen. | Ergebnisse aus W02/W03 und deren Prüfung |

**Nächstes Paket: SQG-W02.** Der erste Pilot erfüllt seinen Zweck, wenn der Inhaber den Zusatzaufwand erkennen und beurteilen kann, ob der ergänzte Vermerk die Entscheidung verbessert. SQG zu vereinfachen oder einzustellen ist ein mögliches Ergebnis.
