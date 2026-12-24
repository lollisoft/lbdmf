# Compliance Management für KMU

Dieses XMI-Beispiel modelliert zwei Werkzeuge in einer Anwendung:

1. **Compliance-Einführung planen:** ein KMU erfasst sein Compliance-Programm, relevante Anforderungen und deren Anwendbarkeit, Risiken, Umsetzungsmassnahmen sowie die zugehörigen Nachweise.
2. **Eingangsrechnungen prüfen:** ein konkreter, bewusst einfacher Prozess dokumentiert Prüfschritte, Freigabe, Abweichungen und Belegreferenzen für Eingangsrechnungen.

Das zweite Werkzeug ist als Beispiel für die Umsetzung einer vom Unternehmen festgelegten internen Richtlinie gedacht. Es bildet keine vollständige steuerliche oder rechtliche Rechnungsprüfung ab und behauptet nicht, gesetzliche Anforderungen abschließend zu bestimmen. Fachliche Prüfkriterien, Zuständigkeiten, Aufbewahrung, Freigabegrenzen und Rechtsgrundlagen müssen für das jeweilige Unternehmen mit qualifizierten Fachleuten festgelegt und gepflegt werden.

## Buchreferenz und Abgrenzung

Die fachliche Anregung ist Martin R. Schultz, *Compliance Management im Unternehmen (Recht, Wirtschaft, Steuern)*, 3. Auflage. Das Modell ist eine eigenständige, generische Umsetzungsidee und keine Wiedergabe oder Zusammenfassung einzelner Buchkapitel. Eine Aussage, dass die konkrete Struktur oder der Rechnungsprozess genau dem Buch folgt, wird nicht getroffen. Für eine engere fachliche Zuordnung wären konkrete, vom Nutzer bereitgestellte Bezugspunkte oder Seitenangaben erforderlich.

## Modellstruktur

Das XMI [`ComplianceKMU_Fachmodell.xmi`](ComplianceKMU_Fachmodell.xmi) enthält zehn Form-/Entity-Paare:

| Werkzeug | Formulare |
| --- | --- |
| Einführung planen | `ComplianceProgramm`, `ComplianceAnforderung`, `ComplianceRisiko`, `Umsetzungsmassnahme`, `ComplianceNachweis` |
| Eingangsrechnungen prüfen | `Eingangsrechnung`, `Rechnungspruefschritt`, `Rechnungsfreigabe`, `ComplianceAbweichung`, `Belegreferenz` |

Formular-zu-Formular-Navigation nutzt `masterdetail_action`; Tabellenrelationen sind ungerichtet und verwenden `relationship` mit `1`-/`*`-Multiplizitäten. Das Formular-Package heißt wie die Anwendung `ComplianceKMU`. Die wiederverwendbaren Serialisierungsregeln sind in [`../ITRevision/BOUML_XMI_MODELLIERUNGSREGELN.md`](../ITRevision/BOUML_XMI_MODELLIERUNGSREGELN.md) dokumentiert.

## Package Properties und Versionierung

Das Anwendungspackage enthält Package Properties nach dem lbDMF-Demoformat. Die Logging-Werte entsprechen der Referenz (`Lollisoft`, `client`, `client`); die Service-Endpunkte zeigen auf `localhost` mit den Referenzports `49381` und `8000`. `ProductCode` und `UpgradeCode` wurden individuell für dieses Modell erzeugt. Als neues Modell startet es mit `ProductVersion=1.0.0.0`. Vor jedem Commit mit einer Änderung am XMI ist die vierteilige Produktversion zu erhöhen.

## Validierungsstatus

Das XMI wurde strukturell erzeugt und auf XML-Parsing, eindeutige IDs sowie auflösbare interne `idref`- und `base_Element`-Referenzen geprüft. Das Modell wurde noch nicht in der konkreten lbDMF-Anwendung oder in BoUML importiert. Die praktische Verwendbarkeit der Forms, Generierung und des SQLite-Schemas ist daher noch offen.
