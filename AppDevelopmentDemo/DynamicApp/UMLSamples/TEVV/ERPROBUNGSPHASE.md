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
