# Durchgespieltes Beispiel · Migration persistenter Daten

[English](DATA-MIGRATION.md) · [Freigabevermerk](../templates/GATE-RECORD.de.md)

**Status: illustratives Durchspielen.** Kandidatenbezeichnungen, Testdatenumfang, Zeiten und Entscheidungen beschreiben einen fiktiven Fall. Weder Produkt noch Migration, Wiederherstellung oder Produktionssystem wurden geprüft.

Eine Anwendung führt eine neue eindeutige externe Kennung ein. Das ausrollbare Release ändert das Schema und befüllt die Kennung für vorhandene Daten. Die im Beispiel geltende Produktregel verlangt für den Release-Kandidaten eine erfolgreiche dokumentierte Wiederherstellungsprobe an einer repräsentativen isolierten Kopie. Die Freigabe betrifft eine Einsatzklasse, in der Schreibvorgänge für die Änderung pausieren. Der Betriebsverantwortliche muss sehen können, dass genau die vorgesehene Sicherung wiederhergestellt wurde, Datensatzanzahl und repräsentative Inhalte dem vorherigen Stand entsprechen und die alte Anwendung innerhalb von 15 Minuten wieder nutzbar ist. Neue Schreibvorgänge werden vor Erstellung dieser Sicherung angehalten.

| Lokales Kriterium | Gate und geplanter Nachweis |
| --- | --- |
| MIG-01 · Mit definiertem Migrationsablauf beginnen | A · Ausgangs- und Zielschema, Dateninvarianten, nicht unterstützte Upgrade-Pfade, Schreibpause, Abbruchbedingungen, Betriebszuständigkeiten und Wiederherstellungsplan festhalten. Frühere Anwendungs- und Datenbankversionen sowie die Prüfung sauberer, älterer und unterbrochener Zustände festlegen. |
| MIG-02 · Sichere Integration | B · Migration und Betriebsanweisungen prüfen. An einer repräsentativen Kopie mit 500 synthetischen Datensätzen testen. Kennungen und Integrität im Erfolgsfall prüfen, doppelte Altwerte vor Wirksamwerden ausdrücklich ablehnen sowie Unterbrechung und sichere Wiederholung oder sicheren Stopp gemäß Migrationsablauf prüfen. Anwendungskompatibilität prüfen und das in der Produktregel verlangte Review einholen. |
| MIG-03 · Wiederherstellung für das Release | C · Für das identifizierte Artefakt Upgrade und Wiederherstellung nach einem Fehler mit geplanter Sicherung, Wiederherstellungsweg und repräsentativer Umgebung proben. Den wiederhergestellten Zustand unabhängig prüfen, die alte Anwendung starten und einen kritischen Lese- und Schreibvorgang in der isolierten Kopie ausführen. Dauer und Grenzen der Probe festhalten. |

**A · PROCEED** im Beispielvermerk. Der Produktverantwortliche erlaubt Implementierung und isolierte Prüfungen gemäß MIG-01. **B · PROCEED** nach der Beispielregel ausschließlich für den Merge. Der Maintainer hat MIG-02 für den geprüften Integrationsstand angenommen. Der Merge löst im Beispiel keinen Rollout aus. Die Release-Wiederherstellungsprobe steht noch aus.

## Release-Entscheidung durchspielen

| Kandidat und beobachteter Nachweis im Szenario | MIG-03 | Entscheidung C und Behandlung |
| --- | --- | --- |
| rc-1. Die Upgrade-Tests sind grün. Eine Sicherung wurde erstellt, die Wiederherstellung jedoch nie versucht. | **OPEN** · Pflichtnachweis fehlt | **HOLD**. Der Betriebsverantwortliche fordert die Wiederherstellungsprobe. |
| rc-1. Die Wiederherstellung meldet Erfolg, die unabhängige Prüfung findet nur 499 von 500 Datensätzen. | **FAIL** · nachgewiesener Verlust in der Probe | **HOLD**. Negatives Ergebnis erhalten, Ursache untersuchen und Wiederherstellungsverfahren korrigieren. Der erfolgreiche Programmabschluss reicht als Nachweis nicht aus. |
| rc-2. Wiederherstellungsverfahren und paketierte Migration haben sich geändert. Das frühere Upgrade-Ergebnis wurde dem Kandidaten noch nicht zugeordnet oder erneut geprüft. | **OPEN** · Kandidat geändert, FAIL von rc-1 bleibt dokumentiert | **HOLD**. Betroffene Migrations- und Wiederherstellungsprüfungen für rc-2 wiederholen. Der Kandidatenwechsel erteilt keine Freigabe. |
| rc-2. In der fiktiven Probe sind Upgrade-Prüfungen grün. Nach Wiederherstellung stimmen alle 500 Datensätze sowie die festgelegten geprüften Inhalte mit dem vorherigen Stand überein. Die alte Anwendung führt kritischen Lese- und Schreibvorgang innerhalb von insgesamt 11 Minuten aus. | **PASS** · beispielhafter Nachweis für Kandidat und Einsatzklasse | **HOLD**, bis der Betriebsverantwortliche den vollständigen C-Vermerk einschließlich Kandidatenidentität, übrigen Pflichtprüfungen und Restrisiko geprüft hat. |
| rc-2. Der Betriebsverantwortliche akzeptiert den dokumentierten Umfang und erteilt nach den übrigen anwendbaren Release-Prüfungen die Freigabe. | **PASS** im angegebenen Umfang | **PROCEED** für dieses Release. Für den eigentlichen Rollout gelten weiter die gesonderte Betriebsfreigabe, Schreibpause und Abbruchregel. |
| Ein Rollout für eine zweite Einsatzklasse ohne Schreibpause wird vorgeschlagen. Der Betriebsverantwortliche lehnt den Vorschlag ab. | Für die vorgeschlagene Klasse **OPEN**. Die isolierte Probe mit Schreibpause deckt sie nicht ab. | **STOP** für den vorgeschlagenen erweiterten Umfang. Eine erneute Prüfung braucht einen eigenen Migrationsentwurf, Schutzmaßnahmen und Wiederherstellungsnachweis. |

Der Entscheidungsweg nutzt die bestehende Wiederherstellungsanforderung und den Release-Vermerk. Die Beispielregel lässt hierfür keine Ausnahme zu. Bei geändertem Artefakt, geänderter unterstützter Umgebung oder anderen Wiederherstellungsvoraussetzungen sind die betroffenen Nachweise erneut zu beurteilen. Ein Ergebnis mit synthetischen Testdaten allein belegt keine Wiederherstellung in jeder Produktionsumgebung.
