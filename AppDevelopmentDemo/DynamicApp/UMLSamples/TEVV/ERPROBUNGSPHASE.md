# Erste Erprobungsphase des TEVV-Modells

**Stand:** 24. Dezember 2026

**Modell:** [`TEVV_Fachmodell.xmi`](TEVV_Fachmodell.xmi)

Dieses Dokument fasst die für die erste praktische Erprobung relevanten Entscheidungen und Ergebnisse aus dem Modellierungsverlauf zusammen. Es hält sowohl die wiederverwendbaren XMI-Konventionen als auch den vom Nutzer bestätigten Stand in der Anwendung fest.

## Ziel und fachliche Abgrenzung

Das Beispiel modelliert TEVV als *Testing, Evaluation, Verification und Validation* für IT-/KI-Systeme. Es wurde im Hinblick auf einen möglichen ISACA-Beitrag erstellt. Eine konkrete fachliche Zuordnung zu den Inhalten von *ISACA IT Governance 2026, Heft 44* ist damit nicht belegt; das Modell ist ein generisches, erweiterbares Beispiel.

## Übernommene lbDMF-/BoUML-Modellierungsregeln

Das maßgebliche Referenzmuster ist `SecondStageModels/lbDMF Manager.xmi`. Im Verlauf wurden die XMI-Konventionen anhand dieses Musters präzisiert:

- Form-Klassen tragen das lbDMF-Stereotyp `form`; ihre jeweils gleichnamigen Tabellenklassen tragen `entity`. Die Zuordnung von Form zu Entity ist eine UML-Dependency.
- Formularbeziehungen verwenden `masterdetail_action`. Name der Beziehung und Name des Zielelements entsprechen dem Zielformular; Multiplizitäten werden hierfür nicht gesetzt.
- Tabellenbeziehungen tragen `relationship` an beiden Enden und sind ungerichtet. Die Fremdschlüsselseite hat Multiplizität `1` und den konkreten Fremdschlüsselnamen; die Gegenseite hat `*` und einen fortlaufenden Namen `anonymous_role_N`.
- Namespace-Präfixe im XMI sind `xmi`, `uml` und `lbDMF`.
- Das Package mit den Form-Klassen heißt wie die Anwendung. Für dieses Modell heißen sowohl das Anwendungspackage als auch das Formularpackage `TEVV`; der Dateiname bleibt `TEVV_Fachmodell.xmi`.

Die ausführlicheren, für weitere Modelle wiederverwendbaren Regeln stehen in [`../ITRevision/BOUML_XMI_MODELLIERUNGSREGELN.md`](../ITRevision/BOUML_XMI_MODELLIERUNGSREGELN.md).

## Einlernphase und Zeitvergleich

Die folgende Chronologie fasst die Schritte zusammen, in denen die lbDMF-XMI-Konventionen gemeinsam aus Nutzerfeedback, Referenzvergleich und Modellkorrekturen herausgearbeitet und festgehalten wurden. Zeiten sind UTC und stammen von Git-Commits; sie sind **Kalender-Meilensteine**, keine Messung der aktiven Arbeitszeit einer Person.

| Datum/Zeit (UTC) | Schritt |
| --- | --- |
| 22.12.2026 16:22:50 | Erstes IT-Revision-XMI erstellt ([Commit](https://github.com/lollisoft/lbdmf/commit/645267c7)). |
| 22.12.2026 16:41:29 | Form-/Entity-Stereotypen an lbDMF-Konventionen angepasst ([Commit](https://github.com/lollisoft/lbdmf/commit/6dbde9f5)). |
| 22.12.2026 16:54:11 | Ungerichtete Tabellenbeziehungen `1:N` und Form-zu-Entity-Dependencies umgesetzt ([Commit](https://github.com/lollisoft/lbdmf/commit/afc9bee7)). |
| 22.12.2026 17:04:14 | Form-Relationen und Stereotypsemantik angepasst ([Commit](https://github.com/lollisoft/lbdmf/commit/90fabd86)). |
| 22.12.2026 17:16:26–17:42:54 | Mehrere Abgleiche mit dem lbDMF-Manager-Muster; Beziehungsnamen, Multiplizitäten, Fremdschlüssel- und Rollenbenennung präzisiert ([Änderungsschritte](https://github.com/lollisoft/lbdmf/commits/copilot/it-revision-xmi/AppDevelopmentDemo/DynamicApp/UMLSamples/ITRevision/ITRevision_Fachmodell.xmi)). |
| 22.12.2026 17:48:45 | lbDMF-Profildefinition und Stereotypen in das XMI eingebettet ([Commit](https://github.com/lollisoft/lbdmf/commit/3ec768ae)). |
| 22.12.2026 18:17:38 | Wiederverwendbare Modellierungsregeln in einer Markdown-Datei dokumentiert ([Commit](https://github.com/lollisoft/lbdmf/commit/f3a365dd)). |
| 22.12.2026 18:28:00–18:32:35 | TEVV-Beispiel erstellt und Namespace-Präfixe `xmi`, `uml`, `lbDMF` an das Referenzformat angeglichen ([Modell](https://github.com/lollisoft/lbdmf/commits/copilot/it-revision-xmi/AppDevelopmentDemo/DynamicApp/UMLSamples/TEVV/TEVV_Fachmodell.xmi)). |

Vom ersten beobachtbaren XMI-Commit bis zur Namespace-Korrektur des TEVV-Modells vergingen **2 Stunden 9 Minuten 45 Sekunden**. Die späteren TEVV-Anpassungen am 24. Dezember (Package Properties, localhost-Endpunkte und Anwendungsname des Form-Packages) sind nicht in dieses Zeitfenster eingerechnet.

Beim Compliance-Beispiel am 24. Dezember wurden die Regeln wiederverwendet: vom ersten Modellierungs-Prompt um 05:05:34.990 bis zum Commit der getrennten Modelle um 05:19:01 vergingen **13 Minuten 26 Sekunden**; bis zu den Screenshot-Aufnahmen um 05:39:09–05:39:16 insgesamt **33 Minuten 34–41 Sekunden**. Details und Einschränkungen dieses Vergleichs stehen in der [Compliance-Beschreibung](../ComplianceManagement/README.md#zeitvergleich-mit-der-einlernphase).

Diese Werte vergleichen dokumentierte Kalenderfenster, nicht aktive Nettozeiten. Nutzerzeiten außerhalb der protokollierten Chat- und Commit-Meilensteine – insbesondere fachliche Vorbereitung, Warten auf Generierung, SQLite-Anwendung und manuelle Tests – sind nicht als Dauer erfasst und können daher nicht seriös in die Summe eingerechnet werden. Die Einlernphase und die Compliance-Beispiele haben außerdem unterschiedlichen Umfang; die letzteren profitieren von den zuvor etablierten Regeln.

## Package Properties und Versionsregeln

Die Package Properties orientieren sich an der `Bouml`-Extension der Referenz:

- `LoggingNamespaceName=Lollisoft`, `LoggingStrategy=client` und `LoggingImplementation=client` werden unverändert übernommen.
- `DataStoreBaseAddress` und `StsBaseAddress` verwenden die Referenzports `49381` und `8000`, aber `localhost` als Host.
- `ProductCode` und `UpgradeCode` sind individuell für das Modell erzeugte, voneinander verschiedene GUIDs.
- Ein neues Modell startet bei `ProductVersion=1.0.0.0`. Vor jedem Commit mit einer XMI-Änderung wird die vierteilige Produktversion erhöht. Der derzeit dokumentierte Modellstand ist `1.0.2.0`.

## Ergebnisse der praktischen Erprobung

Der Nutzer hat bestätigt, dass die Modellierung aus GitHub-Prompts bis in die Anwendung funktioniert: Das Modell wurde mit einer XSLT-Templatebasis von ungefähr 250 Dateien verarbeitet, und mindestens das erste Formular ließ sich öffnen. Das Datenbankmodell wurde auf SQLite angewendet; die Datenbank wurde dabei angelegt.

Der Screenshot zeigt die laufende TEVV-Anwendung mit den Formularaktionen in der Anwendungsleiste und dem geöffneten Formular `TEVVProgramm`. In dessen Tabelle ist ein Datensatz sichtbar. Damit ist der Anwendungspfad für diese erste Erprobung praktisch bestätigt; dies ist keine Aussage über den erfolgreichen Import jedes Formulars oder über alle Modellfunktionen.

![TEVV-Anwendung mit geöffnetem Formular TEVVProgramm](TEVV_In_action.png)

*Abbildung 1: TEVV-Anwendung während der ersten Erprobung; Formularaktionen und das geöffnete Formular `TEVVProgramm` sind sichtbar.*

## Einordnung und nächste Verwendung

Die Erprobung zeigt, dass die XMI-Modellierung über den generierten Anwendungspfad bis zu einem geöffneten Formular und einer angelegten SQLite-Datenbank gelangen kann. Die festgehaltenen Modellierungsregeln sollen als wiederverwendbarer Kontext dienen, um weitere Modelle künftig schneller und konsistenter zu erstellen.

Ein BoUML-Roundtrip ist derzeit kein notwendiges Erfolgskriterium. Der BoUML-Export kann separat weiter untersucht werden, wenn er für einen späteren Arbeitsschritt relevant wird.
