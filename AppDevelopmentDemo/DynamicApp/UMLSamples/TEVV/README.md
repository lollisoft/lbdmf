# TEVV-Fachmodell

Das XMI zeigt ein generisches Governance- und Assurance-Modell für **Testing, Evaluation, Verification und Validation (TEVV)** von IT-/KI-Systemen. Es ist als eigenständiges, erweiterbares Beispiel im BoUML-/lbDMF-XMI-Format gedacht und kein offizielles ISACA-Modell.

Der dargestellte Ablauf reicht vom TEVV-Programm und dem System unter Prüfung über Anwendungsfälle, Anforderungen und Risikobewertungen bis zu Testplänen, Testfällen und Testläufen. Ergebnisse werden getrennt als Nachweise, Evaluationen, Verifikationen, Validierungen und Feststellungen erfasst. Feststellungen können Korrekturmaßnahmen auslösen; Freigabeentscheidungen und Produktionsmonitoring bilden Governance-Schritte vor beziehungsweise nach dem Einsatz ab.

Die Struktur folgt [`../ITRevision/BOUML_XMI_MODELLIERUNGSREGELN.md`](../ITRevision/BOUML_XMI_MODELLIERUNGSREGELN.md): gleichnamige Form-/Entity-Paare, Dependencies von Form zu Entity, Formularbeziehungen mit `masterdetail_action`, sowie ungerichtete Tabellenrelationen mit `1`/`*`, Fremdschlüsselnamen und fortlaufenden `anonymous_role_N`-Enden. Das lbDMF-Profil und die verwendeten Stereotypen sind im XMI eingebettet.

**Abgrenzung:** Die Modellstruktur interpretiert TEVV als Testing, Evaluation, Verification und Validation und illustriert allgemeine Governance-Konzepte. Sie behauptet nicht, die Inhalte oder das konkrete Framework aus *ISACA IT Governance 2026, Heft 44* abzubilden. Dafür wäre eine fachliche Zuordnung anhand des betreffenden Hefts erforderlich. Das XMI wurde strukturell geprüft; Import und Verarbeitung durch BoUML sowie durch die konkrete Anwendung stehen noch aus.
