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
