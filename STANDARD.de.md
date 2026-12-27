# SQG-Gate-Modell

[English](STANDARD.md) · [Abgrenzung und Quellen](BOUNDARIES.de.md) · [Vorlage](templates/GATE-RECORD.de.md)

**Status: CANDIDATE (Vorschlag).** Die Kennungen A, B und C bezeichnen drei Entscheidungspunkte dieses Arbeitsentwurfs. Bestehende Projektfreigaben und Pflichten behalten ihre Geltung. Das Modell lässt sich an einzelnen Änderungen erproben und bei verändertem Umfang oder veränderten Nachweisen erneut anwenden.

## Was jedes Gate entscheidet

| Gate | Entscheidung und Gegenstand | Fragen für die Entscheidung |
| --- | --- | --- |
| A · Vor Implementierung | Darf die beschriebene Arbeit für den vereinbarten Einsatzzweck beginnen? Issue, Arbeitsvereinbarung oder Anforderungsstand benennen. | Sind Ziel, Umfang, Ausschlüsse und beobachtbare Abnahmekriterien klar? Sind wesentliche Architekturentscheidungen, Schnittstellen, Abhängigkeiten sowie Sicherheits-, Datenschutz- und andere Risiken für diesen Schritt ausreichend geklärt? Wer darf die Arbeit freigeben, und welche Nachweise brauchen spätere Entscheidungen? Ein abgegrenztes Experiment kann eine eigene Entscheidung mit Zweck, Isolation, Grenzen und Abbruchpunkt erhalten. |
| B · Vor Merge | Darf die geprüfte Änderung in den Zielbranch oder den Integrationsstand übernommen werden? Quellrevision, Ziel und den geprüften Integrationsstand benennen, soweit dieser das Ergebnis beeinflusst. | Erfüllt die tatsächliche Änderung die anwendbaren Kriterien einschließlich Fehlerfällen und Regressionen? Wurden Code, Architektur, Dokumentation, betroffene Schnittstellen, Kompatibilität, Sicherheit und Datenänderungen soweit relevant geprüft? Liegen vorgeschriebene Repository-Prüfungen und Reviews für die anwendbare Revision vor? |
| C · Vor Release | Darf der identifizierte Release-Kandidat in den genannten Umgebungen verteilt, installiert oder ausgerollt werden? Quellstand und Artefakt oder eine gleichwertig unveränderbare Deployment-Grundlage benennen. | Können Nutzer und Betreiber den Kandidaten im vorgesehenen Rahmen installieren, verwenden und betreuen? Liegen die erforderlichen Nachweise für Kompatibilität, Abhängigkeiten, Sicherheit, Migration und Wiederherstellung vor? Stimmen bekannte Fehler, Lizenzinformationen und Release-Dokumentation mit der Auslieferung überein? Welchen Kanal, Nutzerkreis und welche Umgebung deckt die Entscheidung ab? |

Für bestehenden Projektstart, Betriebsübergang und Stilllegung gilt der zuständige Prozess. Bei einer internen Einmalnutzung ohne Integration und Verteilung wird begründet, weshalb B und C entfallen. Für den vorgesehenen Einsatz bleiben die praktische Prüfung und die Regeln der zugrunde liegenden Arbeitsvereinbarung maßgeblich. Eine interne Verteilung oder Änderung an produktiven Systemen kann selbst eine Release- oder Betriebsfreigabe erfordern.

## Prüftiefe nach Änderung und Auswirkung wählen

Ausgangspunkt ist die geltende Projektgrundlage. Verwende die bestehende SDS-Qualitätsstufe und ihre Profile oder die ausdrücklich übernommene Revision aus RDS CORE und Profil, soweit anwendbar. Halte anwendbare Produkt-, Repository- und externe Pflichten sichtbar. Berücksichtige Datenintegrität und Vertraulichkeit, Schreibzugriff und Berechtigungen, betroffene Nutzer und Systeme, Abhängigkeiten und Kompatibilität, Reichweite, Umkehrbarkeit und Fehlerfolgen. Benenne wesentliche Unsicherheit und kläre sie auf oder beschränke den zulässigen Umfang. Auch eine kleine destruktive Änderung kann einen Wiederherstellungsnachweis und eine unabhängige Prüfung erfordern.

Bei einer eng abgegrenzten Änderung können wenige Zeilen im bestehenden Issue oder PR die nötigen Prüfungen und die Freigabe verknüpfen. Ergänze Details, wenn Auswirkungen, Pflichten oder Unsicherheit getrennte Nachweise, Fachprüfung oder eine Wiederherstellungsprobe erfordern. Bewerte Umfang, Einsatzzweck, Risiko und Regeln bei Veränderungen erneut. Bei einer Neueinstufung bleiben vorhandene Befunde und anwendbare Pflichten sichtbar. SQG schlägt keine zusätzliche Profilskala, Gesamtpunktzahl oder allgemeine Testanzahl vor.

## Kriterien und Nachweise getrennt bewerten

Wähle jedes Kriterium aus einer benannten Quelle und Revision, einschließlich der Produktabnahmekriterien. Halte Verbindlichkeit und Bedeutung für diese Entscheidung fest. Ein informativer Check oder Kandidat bleibt beratend, solange er nicht ausdrücklich für den betroffenen Bereich übernommen wurde. Bei einem Konflikt anwendbarer Pflichten die Zuständigen benennen und die betroffene Entscheidung bis zur Klärung eskalieren. Eine Empfehlung und ihre Begründung bleiben sichtbar, wenn sie das Restrisiko betreffen.

| Kriteriumsstatus | Bedeutung |
| --- | --- |
| PASS | Ausreichende Nachweise belegen die Erfüllung des anwendbaren Kriteriums für Umfang und Stand. |
| FAIL | Beobachtete Ergebnisse zeigen, dass das anwendbare Kriterium nicht erfüllt ist. Befund und Behandlung dokumentieren. |
| OPEN | Anwendbarkeit oder ausreichende Nachweise sind offen. Ursache und nächsten Schritt benennen, etwa nicht ausgeführt, blockiert, uneindeutig, unzugänglich oder veraltet. |
| N/A | Eine bekannte Anwendbarkeitsbedingung trifft nicht zu. Den konkreten Grund festhalten. |

Teile ein zusammengesetztes Kriterium auf, wenn seine Teile unterschiedlich anwendbar sind oder unterschiedliche Ergebnisse haben. Ein bekanntes FAIL bleibt neben Teilprüfungen mit OPEN sichtbar. Bewahre überholte Nachweise mit ihrem früheren Status auf. Ein vorhandenes Ergebnis ist wiederverwendbar, wenn Kriterium, Umfang, Revision oder belegte Gleichwertigkeit, Umgebung und Nachweis weiterhin passen. Ein neuer Quell- oder Zielstand, ein neu gebautes Artefakt, wesentlich geänderte Konfiguration, Umgebung oder Pflichten sowie eine abgelaufene Ausnahme können Nachweise oder Entscheidungen entkräften. Prüfe die Auswirkungen, setze den betroffenen Punkt bei unzureichendem Nachweis auf OPEN und wiederhole die notwendigen Prüfungen. Ein erfolgreicher Wiederholungslauf allein klärt einen früheren unerklärten Fehler nicht.

Unterscheide automatisierte Prüfungen, manuelle Fachprüfung und empirische Validierung. Benenne Methode, geprüften Stand und Umgebung, beobachtetes Ergebnis und wesentliche Grenzen. Ein erfolgreicher CI-Job deckt seine tatsächlich ausgeführten Prüfungen ab. Ein Test-Dummy kann eine enge technische Aussage stützen. Native Barrierefreiheit, tatsächlicher Betrieb oder empirische Aussagen können andere Nachweise erfordern. Verlinke sensible Ergebnisse zugriffsgeschützt und sichere oder ersetze Nachweise, die vor ihrem benötigten Einsatz ablaufen.

## Entscheidung dokumentieren

Dokumentiere ein Ergebnis für das anwendbare Gate und den konkreten Gegenstand:

| Entscheidung | Wann sie eingetragen wird |
| --- | --- |
| PROCEED | Die befugte Person hat den Vermerk geprüft, anwendbare Pflichtkriterien sind erfüllt oder durch gültige genehmigte Ausnahmen abgedeckt, und das Restrisiko ist für den dokumentierten Umfang vertretbar. |
| HOLD | Nachweis, Anwendbarkeit, Konfliktklärung, Korrektur oder befugte Entscheidung stehen aus. Hindernis und nächsten Schritt benennen. Auch bei einer Freigabeempfehlung kann die Genehmigung ausstehen. |
| STOP | Die befugte Person lehnt den vorgeschlagenen Schritt oder Umfang ab. Grund und gegebenenfalls Weg zur erneuten Prüfung festhalten. |

Eine Ausnahme wird getrennt dokumentiert. Das tatsächliche FAIL oder OPEN bleibt sichtbar. Kläre zuerst die Anwendbarkeit und bewerte die bekannte Lücke und ihr Risiko. Eine Ausnahme kann das Kriterium nur abdecken, wenn die maßgebliche Regel die konkrete Abweichung ausdrücklich zulässt und die zuständige Stelle sie für den vorgesehenen Umfang genehmigt. Verknüpfe Regel und Genehmigung, Begründung, Schutzmaßnahmen mit Nachweisen, Restrisiko, Verantwortlichen, Ablauf oder Wiedervorlage und geplante Erledigung. Für Schutzmaßnahmen, von denen der genehmigte Umfang abhängt, müssen vor dem Weitergehen ausreichende Nachweise vorliegen. Eine abgelaufene oder sachlich unpassende Ausnahme trägt keine Entscheidung. Die Beschränkung auf einen sicheren Umfang setzt eine ausdrückliche Neubewertung voraus und erhält den früheren Befund.

Die zuständige Person dokumentiert Datum, Identität oder Rolle, Gegenstand, Entscheidung und Geltungsgrenzen. Ein Einzelentwickler kann im Rahmen seiner Befugnis entscheiden, wenn die maßgeblichen Regeln es erlauben und vorgeschriebene Prüfbedingungen erfüllt sind. Agenten und CI können Nachweise und Empfehlungen liefern. Prüfung und Ausführung unterliegen den jeweils geltenden Freigabe- und Betriebsbefugnissen. Ändert sich ein bereits freigegebener Gegenstand vor Ausführung wesentlich, ist die betroffene Entscheidung erneut zu prüfen.
