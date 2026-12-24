# TEVV-Fachmodell

Das XMI zeigt ein generisches Governance- und Assurance-Modell für **Testing, Evaluation, Verification und Validation (TEVV)** von IT-/KI-Systemen. Es ist als eigenständiges, erweiterbares Beispiel im BoUML-/lbDMF-XMI-Format gedacht und kein offizielles ISACA-Modell.

Der dargestellte Ablauf reicht vom TEVV-Programm und dem System unter Prüfung über Anwendungsfälle, Anforderungen und Risikobewertungen bis zu Testplänen, Testfällen und Testläufen. Ergebnisse werden getrennt als Nachweise, Evaluationen, Verifikationen, Validierungen und Feststellungen erfasst. Feststellungen können Korrekturmaßnahmen auslösen; Freigabeentscheidungen und Produktionsmonitoring bilden Governance-Schritte vor beziehungsweise nach dem Einsatz ab.

Die Struktur folgt [`../ITRevision/BOUML_XMI_MODELLIERUNGSREGELN.md`](../ITRevision/BOUML_XMI_MODELLIERUNGSREGELN.md): gleichnamige Form-/Entity-Paare, Dependencies von Form zu Entity, Formularbeziehungen mit `masterdetail_action`, sowie ungerichtete Tabellenrelationen mit `1`/`*`, Fremdschlüsselnamen und fortlaufenden `anonymous_role_N`-Enden. Das lbDMF-Profil und die verwendeten Stereotypen sind im XMI eingebettet.

## Package Properties und Versionierung

Das Package `TEVV` enthält alle Package Properties aus der `Bouml`-Extension des Musters `SecondStageModels/lbDMF Manager.xmi`. Die Logging-Einstellungen (`LoggingNamespaceName=Lollisoft`, `LoggingStrategy=client` und `LoggingImplementation=client`) sind unverändert aus dem Muster übernommen. `DataStoreBaseAddress` und `StsBaseAddress` übernehmen dessen `net.tcp`-Ports (`49381` beziehungsweise `8000`), verwenden aber `localhost` statt des Demo-Hosts und verweisen damit auf lokale Dienste. `ProductCode` und `UpgradeCode` sind individuell für dieses Modell erzeugte, getrennte GUIDs für die WiX-Verpackung. Ein neues Modell startet mit `ProductVersion` `1.0.0.0`; bei jeder Änderung der XMI-Datei wird die vierteilige Version vor dem Commit hochgezählt. Die aktuelle Modellversion ist `1.0.2.0`.

Das Package, in dem die Form-Klassen liegen, heißt ebenfalls `TEVV`, also wie die Anwendung. Die XMI-Datei bleibt `TEVV_Fachmodell.xmi`.

**Abgrenzung:** Die Modellstruktur interpretiert TEVV als Testing, Evaluation, Verification und Validation und illustriert allgemeine Governance-Konzepte. Sie behauptet nicht, die Inhalte oder das konkrete Framework aus *ISACA IT Governance 2026, Heft 44* abzubilden. Dafür wäre eine fachliche Zuordnung anhand des betreffenden Hefts erforderlich.

**Import- und Roundtrip-Status:** Die vorherige XMI-Fassung war direkt in die Anwendung und in BoUML importierbar. Die hier ergänzten Package Properties sind strukturell geprüft, aber noch nicht erneut in beiden Programmen getestet. Der BoUML-Export weist noch Fehler auf; einige davon wurden bereits behoben. Ein Roundtrip zwischen Anwendung und BoUML funktioniert deshalb derzeit noch nicht. BoUML-Export und Roundtrip bleiben offene Punkte.
