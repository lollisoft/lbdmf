# Compliance Management für KMU

Die beiden Werkzeuge liegen in separaten XMI-Dateien und sind eigenständige lbDMF-Anwendungen:

1. **Compliance-Einführung planen:** [`ComplianceKMU_Fachmodell.xmi`](ComplianceKMU_Fachmodell.xmi) modelliert Programm, Anforderungen und Anwendbarkeit, Risiken, Umsetzungsmassnahmen sowie Nachweise.
2. **Eingangsrechnungen prüfen:** [`Eingangsrechnungspruefung_Fachmodell.xmi`](Eingangsrechnungspruefung_Fachmodell.xmi) dokumentiert Prüfschritte, Freigabe, Abweichungen und Belegreferenzen.

Das zweite Werkzeug ist als Beispiel für die Umsetzung einer vom Unternehmen festgelegten internen Richtlinie gedacht. Es bildet keine vollständige steuerliche oder rechtliche Rechnungsprüfung ab und behauptet nicht, gesetzliche Anforderungen abschließend zu bestimmen. Fachliche Prüfkriterien, Zuständigkeiten, Aufbewahrung, Freigabegrenzen und Rechtsgrundlagen müssen für das jeweilige Unternehmen mit qualifizierten Fachleuten festgelegt und gepflegt werden.

## Buchreferenz und Abgrenzung

Die fachliche Anregung ist Martin R. Schultz, *Compliance Management im Unternehmen (Recht, Wirtschaft, Steuern)*, 3. Auflage. Das Modell ist eine eigenständige, generische Umsetzungsidee und keine Wiedergabe oder Zusammenfassung einzelner Buchkapitel. Eine Aussage, dass die konkrete Struktur oder der Rechnungsprozess genau dem Buch folgt, wird nicht getroffen. Für eine engere fachliche Zuordnung wären konkrete, vom Nutzer bereitgestellte Bezugspunkte oder Seitenangaben erforderlich.

## Modellstruktur

Jedes XMI enthält fünf Form-/Entity-Paare:

| Modell | Formulare |
| --- | --- |
| `ComplianceKMU_Fachmodell.xmi` | `ComplianceProgramm`, `ComplianceAnforderung`, `ComplianceRisiko`, `Umsetzungsmassnahme`, `ComplianceNachweis` |
| `Eingangsrechnungspruefung_Fachmodell.xmi` | `Eingangsrechnung`, `Rechnungspruefschritt`, `Rechnungsfreigabe`, `ComplianceAbweichung`, `Belegreferenz` |

Formular-zu-Formular-Navigation nutzt `masterdetail_action`; Tabellenrelationen sind ungerichtet und verwenden `relationship` mit `1`-/`*`-Multiplizitäten. Das jeweilige Formular-Package heißt wie die Anwendung: `ComplianceKMU` beziehungsweise `Eingangsrechnungspruefung`. Die `anonymous_role_N`-Nummerierung beginnt in jedem unabhängigen Modell bei 1. Die wiederverwendbaren Serialisierungsregeln stehen in [`../ITRevision/BOUML_XMI_MODELLIERUNGSREGELN.md`](../ITRevision/BOUML_XMI_MODELLIERUNGSREGELN.md).

## Package Properties und Versionierung

Beide Anwendungspackages enthalten Package Properties nach dem lbDMF-Demoformat. Die Logging-Werte entsprechen der Referenz (`Lollisoft`, `client`, `client`); die Service-Endpunkte zeigen auf `localhost` mit den Referenzports `49381` und `8000`. `ProductCode` und `UpgradeCode` sind pro Anwendung individuell und voneinander verschieden. Die bestehende Planung wurde beim Aufteilen auf `ProductVersion=1.0.1.0` erhöht; die getrennte Rechnungsprüfung startet als neues Modell bei `1.0.0.0`. Vor jedem weiteren Commit mit einer Änderung an einer XMI-Datei ist die jeweilige vierteilige Produktversion zu erhöhen.

## Validierungsstatus

Beide XMI-Dateien wurden auf XML-Parsing, eindeutige IDs, auflösbare interne Referenzen, vollständige Form-/Entity-Zuordnungen und Beziehungen geprüft. Die Modelle wurden noch nicht in der konkreten lbDMF-Anwendung oder in BoUML importiert. Die praktische Verwendbarkeit der Forms, Generierung und SQLite-Schemas ist daher noch offen.

## Screenshots aus der Anwendung

![ComplianceKMU mit geöffnetem Formular ComplianceProgramm](ComplianceKMU_In_action.png)

*Abbildung 1: Das Planungsmodell ist in der Anwendung geladen; das Formular `ComplianceProgramm` zeigt einen Beispiel-Datensatz.*

![Eingangsrechnungspruefung mit geöffnetem Formular Eingangsrechnung](Eingangsrechnungspruefung_In_action.png)

*Abbildung 2: Das Rechnungsprüfungsmodell ist in der Anwendung geladen; `Eingangsrechnung` zeigt einen Beispiel-Datensatz, und die Formulare für Prüfschritt, Freigabe, Abweichung und Belegreferenz sind geöffnet.*

## Zeitvergleich mit der Einlernphase

Die Zeitangaben sind **beobachtbare Kalenderzeit in UTC**, keine Stundenzettel oder Messung aktiver Schreibzeit. Die Einlernphase wird anhand der ersten und letzten einschlägigen Git-Commit-Zeitstempel vom 22. Dezember 2026 abgegrenzt: vom ersten IT-Revision-XMI-Meilenstein um **16:22:50** bis zur TEVV-Namespace-Korrektur um **18:32:35**, also **2 Stunden 9 Minuten 45 Sekunden**. Die Modellierung und Erprobung der beiden Compliance-Modelle am 24. Dezember ist anhand der Anforderungszeitstempel, Commits und Screenshot-Dateien dokumentiert:

| Messpunkt (24.12.2026 UTC) | Zeit | Einordnung |
| --- | ---: | --- |
| Prompt für das erste Compliance-Modell | 05:05:34.990 | Start des beobachtbaren Arbeitsfensters |
| Commit des ersten zusammengeführten Modells | 05:10:59 | Enthielt beide Werkzeuge zunächst in einer XMI |
| Prompt zur Trennung der Modelle | 05:12:55.113 | Separate XMI-Dateien angefordert |
| Commit der getrennten Modelle | 05:19:01 | Beide XMI-Dateien und README aktualisiert |
| Screenshot Eingangsrechnungsprüfung erstellt | 05:39:09.398 | Sichtbarer Nachweis des Anwendungslaufs |
| Screenshot ComplianceKMU erstellt | 05:39:16.366 | Sichtbarer Nachweis des Anwendungslaufs |

Vom ersten Prompt bis zum Commit der Trennung vergingen **13 Minuten 26 Sekunden**. Bis zu beiden Screenshot-Aufnahmen vergingen **33 Minuten 34 bis 41 Sekunden**; davon liegen zwischen dem Split-Commit und den Aufnahmen rund **20 Minuten 8 bis 15 Sekunden**. Das ist verstrichene Kalenderzeit bis zum sichtbaren Anwendungsergebnis, nicht belegte aktive Nutzer- oder Rechenzeit.

Damit war das beobachtbare Arbeitsfenster bis zum Modell-Commit ungefähr **9,6-mal kürzer** als die 2:09:45 der anfänglichen IT-Revision-/TEVV-Einlernphase; bis zu den Screenshots ungefähr **3,9-mal kürzer**. Der Vergleich ist nicht vollständig „gleich gegen gleich“: Die Einlernphase umfasste das Erarbeiten und wiederholte Korrigieren der XMI-Konventionen, während die Compliance-Modelle diese Regeln wiederverwendeten; außerdem wurde das erste Compliance-XMI anschließend aufgeteilt.

Die Git-Zeitstempel zeigen nicht, wie viel Zeit der Nutzer außerhalb des Chats für fachliche Entscheidungen, Anwendungsgenerierung, SQLite oder Tests aufgewendet hat. Für den 22. Dezember sind auch keine lückenlosen Prompt- und Pausenzeitstempel überliefert. Daher lässt sich die **absolute aktive Eigenzeit des Nutzers** weder für die Einlernphase noch für die beiden Compliance-Modelle aus diesen Daten verlässlich berechnen. Die Chronologie der Einlernphase und die Quellen der Zeitwerte sind im [TEVV-Erprobungsbericht](../TEVV/ERPROBUNGSPHASE.md#einlernphase-und-zeitvergleich) festgehalten.
