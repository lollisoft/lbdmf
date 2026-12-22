# IT-Revision: BoUML-XMI-Beispiele

Die beiden Dateien sind eigenständige Anschauungsmodelle im UML-2.1/XMI-2.1-Format des bereitgestellten BoUML-Musters. Das Fachmodell folgt auch den lbDMF-Konventionen aus den Repository-Beispielen: Formular-Klassen tragen `form`, Tabellen-Klassen tragen `entity` und haben exakt denselben Klassennamen. Jede Formular-Klasse hat eine einfache Dependency zur gleichnamigen Entity-Klasse. Tabellenbeziehungen sind ungerichtete Assoziationen mit den Kardinalitäten `1` und `*`; Fremdschlüssel und Formverknüpfungen verwenden die Stereotypen `fk`, `relationship` und `masterdetail_action` sowie die zugehörigen Tabellen-/Quellspalten-Tags:

- `ITRevision_Fachmodell.xmi` bildet einen risikoorientierten Prüfungsauftrag von Plan und Umfang über Ziele, Risiken, Kontrollen, Prüfungshandlungen und Nachweise bis zu Feststellungen, Maßnahmen, Nachprüfung und Bericht ab.
- `ITRevision_Ablauf.xmi` zeigt den Prüfungsablauf als UML-Aktivität mit einer Rückschleife für zusätzliche Prüfungshandlungen, wenn Nachweise noch nicht ausreichen.

Die Inhalte sind eigenständig und generisch formuliert. Sie sind keine offizielle ISACA-Vorlage, geben keine ISACA-Publikation wieder und ersetzen weder verbindliche Standards noch fachliche Prüfungsvorgaben. Die XMI-Dateien enthalten UML-Modellelemente, jedoch keine BoUML-spezifischen Diagrammkoordinaten; nach dem Import kann die Darstellung in BoUML angeordnet werden.
