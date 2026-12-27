# Durchgespieltes Beispiel · lesendes CLI-Werkzeug

[English](READ-ONLY-CLI.md) · [Freigabevermerk](../templates/GATE-RECORD.de.md)

**Status: illustratives Durchspielen.** Issue, PR, Revisionsbezeichnungen, Ergebnisse und menschliche Entscheidungen sind fiktiv. Für dieses Beispiel wurde kein Werkzeug implementiert oder ausgeführt.

Ein vorhandenes internes Python-CLI zählt Zeilen mit dem exakten Inhalt `OK` in einem lokalen UTF-8-Testbericht. Die Änderung ergänzt Berichte mit CRLF-Zeilenenden. Ein Maintainer arbeitet mit entbehrlichen Testdateien ohne Netz, erhöhte Rechte oder Schreibzugriff auf Eingaben. Im Repository gibt es bereits ein Issue, einen PR und ein Testprotokoll. Für das Beispiel gelten die Projektabnahmekriterien. Eine SDS- oder RDS-Konformität wird nicht beansprucht.

## Was in die bestehenden Vermerke kommt

**A · Issue example-12.** Der Maintainer beauftragt CRLF-Unterstützung für Python 3.13 unter Debian. Bei `OK`, `ERROR`, `OK` mit CRLF-Zeilenenden soll das Ergebnis 2 sein. Bei LF bleibt das Ergebnis 2. Fehlt die Datei, endet der Aufruf mit Fehlerstatus und Diagnose. Die Eingabe bleibt unverändert. Neue Optionen, Formate, unterstützte Plattformen und Verteilung liegen außerhalb des Umfangs. Das Issue hält Sollverhalten, Risiko und Arbeitsfreigabe fest. Beispielentscheidung an Tag 1: Maintainer **PROCEED** für diese Änderung.

**B · Bestehender PR example-4, beispielhafter Kurzvermerk an Tag 2.**

```text
Umfang: example-12, Head cli-r2 auf Integrationsstand cli-i2, Python 3.13/Debian.
Nachweise: vorhandenes Testprotokoll und Diff-Review im PR. Exakte Zählwerte
für CRLF und LF jeweils 2, fehlende Datei mit Exitcode 1 samt Diagnose und
Eingabebytes unverändert (PASS).
Der Maintainer prüfte Umfang und lesendes Verhalten. Datenmigration N/A:
keine Änderung gespeicherter Formate oder Daten. Keine offenen Pflichtprüfungen,
Ausnahmen oder wesentlichen Restrisiken im genannten Testbericht-Einsatz.
Entscheidung: PROCEED für diesen Merge, Maintainer, Tag 2. Bei verändertem Stand erneut prüfen.
```

**C · Für dieses Arbeitspaket nicht anwendbar.** Die Arbeit endet mit dem Merge im internen Repository. Paketverteilung, Rollout und Installation sind nicht beauftragt. Eine für die tatsächliche Nutzung erforderliche Prüfung bleibt einschlägig.

## Entscheidungswege durchspielen

| Variante | Kriteriumsstatus | Entscheidung und nächster Schritt |
| --- | --- | --- |
| Die exakte CRLF-Prüfung wurde nie ausgeführt, der LF-Regressionstest ist grün. | CRLF **OPEN**, LF **PASS** | B **HOLD**. Vorgeschriebene CRLF-Prüfung am Kandidaten ausführen. |
| Die vorgeschriebene CRLF-Prüfung liefert den Zählwert 0. | CRLF **FAIL** | B **HOLD**. Korrigieren, betroffene Tests wiederholen und ursprüngliches Ergebnis erhalten. |
| Die Tests für cli-i2 sind grün. Ein Assistent empfiehlt den Merge, der Maintainer hat noch nicht entschieden. | **PASS** für die genannten Tests | B **HOLD**. Menschliche Entscheidung abwarten. |
| Der nachweislich zuständige Maintainer genehmigt cli-i2 nach den bestehenden Regeln. | **PASS** für die anwendbaren Kriterien | B **PROCEED** für cli-i2. Umfang und Befugnisse eines späteren Release ergeben sich aus dessen eigener Entscheidung. |

Das bestehende Issue und der PR tragen Umfang, Abnahme, Nachweis und Entscheidung. SQG ergänzt den kurzen Verweis darauf, was für welchen Stand geprüft wurde und wer den Merge freigab. Bei einem ausdrücklich übernommenen RDS-R1-Pilot wäre zusätzlich die tatsächlich vereinbarte Kombination aus CORE und R1 für Arbeit und Übergabe maßgeblich.
