# BoUML-/lbDMF-XMI-Modellierungsregeln

Diese Regeln halten die beim IT-Revision-Fachmodell verwendeten lbDMF-Konventionen fest. Als maßgebliches XMI-Beispiel dient `../SecondStageModels/lbDMF Manager.xmi`; ergänzend enthält `ITRevision_Fachmodell.xmi` ein kleineres Beispiel mit diesen Regeln. Bei Abweichungen zwischen dieser Beschreibung und einem aktuelleren, nachweislich funktionierenden BoUML-Modell hat das funktionierende Muster Vorrang.

## Formulare und Tabellen

- Das Package, das die Form-Klassen enthält, heißt wie die Anwendung selbst (zum Beispiel `TEVV`), nicht mit einem Zusatz wie `_Forms`. Der Dateiname der XMI-Datei darf weiterhin einen beschreibenden Zusatz wie `_Fachmodell` enthalten.
- Eine Formular-Klasse trägt in der BoUML-Erweiterung das Stereotyp `lbDMF:form`.
- Die zugehörige Tabellenklasse trägt das Stereotyp `entity`.
- Formular und Tabelle haben exakt denselben Klassennamen.
- Die Abbildung des Formulars auf seine Tabelle ist eine einfache UML-Dependency: `client` verweist auf die Form-Klasse, `supplier` auf die gleichnamige Entity-Klasse. Dafür keine Assoziation verwenden.

## Formular-zu-Formular-Beziehungen

- Die Beziehung wird als navigierbare Eigenschaft am Quellformular modelliert: ein `ownedAttribute` mit `association` und einem `type`, das per `xmi:idref` auf die Ziel-Form-Klasse zeigt.
- Der Name der Eigenschaft und der Name der zugehörigen UML-Association entsprechen dem Klassennamen des Zielformulars. Dieser Beziehungsname wird von der Anwendung beispielsweise als Menüeintrag verwendet.
- Das Eigenschaftsende trägt `lbDMF:masterdetail_action` in der BoUML-Extension; zusätzlich gibt es eine top-level Anwendung `<lbDMF:masterdetail_action ... base_Element="ID_DER_EIGENSCHAFT" />`.
- Die Anwendung enthält `sourcecolumn` mit dem passenden Quellfeld, über das Master und Detail verknüpft werden.
- An dieser Formularbeziehung keine `lowerValue`- oder `upperValue`-Multiplizitäten eintragen.
- Die Association verweist per `memberEnd` auf das Eigenschaftsende und auf ihr rückwärtiges, association-owned `ownedEnd`. Das Rückende verweist auf die Quellklasse und hat `isNavigable="false"`.

## Tabellenbeziehungen

- Eine Tabellenbeziehung ist eine ungerichtete UML-Association mit zwei Enden, die als `ownedAttribute` in den jeweiligen Tabellenklassen liegen. Die Association enthält zwei `memberEnd`-Referenzen auf diese Eigenschaften; sie besitzt für dieses Muster kein eigenes `ownedEnd`.
- Beide Eigenschaftsenden tragen `lbDMF:relationship` in der BoUML-Extension und jeweils eine top-level `<lbDMF:relationship ... base_Element="ID_DES_ENDES" />`-Anwendung.
- Die Association und beide Enden sind nicht navigierbar. In den Eigenschaftsenden `isNavigable` nicht setzen. `aggregation="none"` verwenden.
- Das Ende mit Multiplizität `1` liegt in der Fremdtabelle und ist nach dem konkreten Fremdschlüsselfeld benannt, zum Beispiel `PruefungsplanId`. Sein `type` verweist auf die referenzierte Elterntabelle.
- Das Ende mit Multiplizität `*` liegt in der Elterntabelle und verweist typmäßig auf die Fremdtabelle. Es wird `anonymous_role_1`, `anonymous_role_2` usw. benannt. Die Nummerierung läuft innerhalb des Modells fortlaufend und ohne Wiederverwendung.
- Für dieses Modellmuster die Multiplizitäten auf den jeweiligen Eigenschaftsenden als `1`/`1` beziehungsweise `*`/`*` serialisieren; `lowerValue` und `upperValue` erhalten dafür unterschiedliche, global eindeutige `xmi:id`-Werte.
- Am `*`-Ende enthält das `relationship`-Stereotyp die Metadaten `order="-1"`, `table="<Fremdtabellenname>"` und `sourcecolumn="ID"`. Am `1`-Ende sind diese drei Werte leer. Die inline Tagged Values und die top-level Stereotyp-Anwendung müssen dieselben Werte enthalten.

## lbDMF-Profil und Stereotyp-Anwendungen

- Das lbDMF-Profil muss im XMI definiert und über `profileApplication` auf das UML-Modell angewendet sein. Nur die Stereotyp-Tags auf einzelnen Modellelementen einzutragen, reicht nicht.
- Die Profildefinition muss die verwendeten Stereotypen enthalten. `masterdetail_action` und `relationship` sind Relation-Stereotypen; `fk` und `pk` sind Attribut-Stereotypen.
- Jede top-level Stereotyp-Anwendung referenziert das Modellelement mit `base_Element`. Diese ID muss existieren. IDs dürfen im gesamten XMI nicht doppelt vorkommen.
- Entity-, Form-, PK- und Relationship-Anwendungen werden in den Beispielen sowohl als BoUML-Extension am Element als auch als top-level `lbDMF:`-Element serialisiert. Beide Darstellungen müssen zusammenpassen.

## Package Properties und Versionierung

- Anwendungsspezifische Package Properties liegen als `xmi:Extension extender="Bouml"` direkt im Package der Anwendung. Property-Namen und -Struktur am vorhandenen Demo-XMI ausrichten.
- `ProductCode` und `UpgradeCode` sind für WiX erforderlich. Bei jedem neuen Modell zwei individuell erzeugte, voneinander verschiedene GUIDs verwenden; keine Werte aus einem anderen Projekt übernehmen.
- Ein neues Modell startet mit `ProductVersion` `1.0.0.0`. Vor jedem Commit, der das XMI ändert, die vierteilige Produktversion erhöhen und die Änderung mit committen.
- Logging-Package-Properties gemäß Referenz-XMI übernehmen; im Referenzmodell sind `LoggingNamespaceName="Lollisoft"`, `LoggingStrategy="client"` und `LoggingImplementation="client"`.
- Service-Endpunkte aus dem Muster mit denselben `net.tcp`-Ports übernehmen, aber den Host auf `localhost` setzen (im Referenzmodell `DataStoreBaseAddress` Port `49381`, `StsBaseAddress` Port `8000`). In einer Beispiel-XMI keine externen Demo-Hosts verwenden.

## Datentypen

- Für `String`, `Integer` und `Boolean` können die UML-PrimitiveType-Referenzen aus dem UML-2.1-Namespace verwendet werden.
- Für anwendungsspezifische Typnamen vorhandene UML-`DataType`-Elemente im Modell definieren und Attribute über `<type xmi:type="uml:Class" xmi:idref="ID_DES_DATATYPES" />` referenzieren. Die Schreibweise des Datentyps muss dem vom lbDMF-XSLT erwarteten Namen entsprechen.
- Im Referenz- und Beispielbestand sind unter anderem `string`, `bigstring`, `int`, `datetime`, `double`, `date`, `float`, `bool` und `richtext` belegt. Der SQLite-Schema-Generator bildet `datetime` auf `DATETIME` und `double` auf `DOUBLE` ab.
- Kalenderdaten und Zeitstempel als `datetime` modellieren, wenn sie sortier- oder filterbar sein sollen; Freitext-Zeiträume bleiben Text. Numerische Felder wie Rechnungsbeträge nicht als `String` modellieren.
- Wenn ein Feld sowohl im Formular als auch in der Entity vorkommt, müssen beide Attribute denselben Datentyp referenzieren.

## Prüfung vor der Weitergabe

1. XML/XMI parsen und auf eindeutige `xmi:id`-Werte prüfen.
2. Alle `xmi:idref`- und `base_Element`-Referenzen auflösen.
3. Für jede Formularbeziehung prüfen: Zielklasse, Eigenschaftsname und Association-Name stimmen überein; `masterdetail_action` ist auf Eigenschaft und als top-level Anwendung vorhanden; Multiplizitäten fehlen.
4. Für jede Tabellenbeziehung prüfen: beide Enden tragen `relationship`; das Fremdschlüssel-Ende ist `1` und konkret benannt; das Gegenende ist `*` und `anonymous_role_N`; kein Ende ist navigierbar.
5. Package Properties gegen das Demo-XMI vergleichen; sicherstellen, dass Product-/Upgrade-GUIDs projektindividuell sind und die Produktversion vor einem Commit aktualisiert wurde.
6. Das Modell in BoUML importieren und die Darstellung der Beziehungen kontrollieren.
7. Anschließend die konkrete Anwendung bzw. den lbDMF-Import/-Generator prüfen. Ein parsebares XMI oder erfolgreicher BoUML-Import belegt allein noch nicht, dass die Anwendung alle Metadaten wie erwartet verarbeitet.

## Status des IT-Revision-Beispiels

`ITRevision_Fachmodell.xmi` wurde strukturell gegen die genannten Regeln geprüft. Der Import beziehungsweise die Verarbeitung durch die konkrete Anwendung steht noch aus. Erst deren Ergebnis bestätigt abschließend, dass die Anwendung die Stereotyp-Anwendungen, Formular-Menübeziehungen und Tabellenbeziehungen korrekt erkennt.
