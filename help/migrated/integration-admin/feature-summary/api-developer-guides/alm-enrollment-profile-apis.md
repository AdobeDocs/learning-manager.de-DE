---
title: Adobe Learning Manager-Registrierungsprofil-APIs - Entwicklerhandbuch
description: Erstellen Sie externe Registrierungsprofile, integrieren Sie externe Teilnehmer und verschieben Sie Teilnehmer zwischen Profilen.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: enrollment profile
guide_version: v3
endpoint_count: 7
http_methods:
  - GET
  - POST
  - PATCH
source-git-commit: 3c82d70e8e5056291636b22f0f03fc926236caca
workflow-type: tm+mt
source-wordcount: '12353'
ht-degree: 4%
---

# Adobe Learning Manager-Registrierungsprofil-APIs

**URLs für regionale Anforderungen:** Die Anforderungsbeispiele in diesem Handbuch verwenden die Region USA. Bestätigen Sie die Region Ihres Kontos und verwenden Sie die entsprechenden URLs für regionale Anforderungen. Die Beispiele wurden in einem US-Regionalkonto getestet und nicht separat in den anderen Regionen getestet.

**Antworten und Grenzwerte, die für jeden Vorgang in diesem Handbuch gelten**

- **Fehlerformat.** Eine API-Fehlerantwort enthält den HTTP-Status, eine `title` auf Englisch und eine `source.info`-Meldung mit den Details. Ein `code`-Feld wird nur für Fehler &quot;Objekt ist nicht vorhanden&quot; zurückgegeben. Übereinstimmung mit dem Status und `title`.
- **Unerwartete Fehler.** Ein unerwarteter serverseitiger Fehler gibt HTTP 400 mit dem Titel `Generic Error. Check your input.` zurück.
- **Zugriffstoken abgelehnt.** Eine Anforderung mit einem ungültigen, abgelaufenen oder unzureichenden Zugriffstoken wird vom Autorisierungsdienst mit HTTP 401 und dem Titel &quot;`Execution Error`&quot; abgelehnt, bevor sie die API erreicht.
- **Zu viele Anforderungen.** Die in der API-Referenz angezeigten Anforderungsraten sind informative Labels. Der erzwungene Preis wird von Adobe Learning Manager konfiguriert und kann je nach Konto, Anwendung oder Benutzer unterschiedlich sein. Vorgänge ohne eigene Rate können ein Anforderungsbudget für jeden Benutzer und jede HTTP-Methode gemeinsam nutzen. Eine Anforderung, die den Grenzwert überschreitet, wird mit HTTP 429 und dem `{"message":"429 Too many requests"}`-Textkörper abgelehnt, der nicht dem oben angegebenen Fehlerformat entspricht. Die Antwort enthält `Retry-After` (die Anzahl der zu wartenden Sekunden), `x-rate-limit` (die konfigurierte Rate) und `x-burst` (den konfigurierten Burst). Warten Sie auf `Retry-After`, und versuchen Sie es dann langsamer und mit geringerer Parallelität erneut.

Verknüpft Kunden, Partner, Lieferanten und andere externe Teilnehmer mit Adobe Learning Manager. Mit Registrierungsprofil-APIs können Sie externe Registrierungsprofile erstellen, ihre Einstellungen verwalten, Teilnehmer hinzufügen und Teilnehmer zwischen Profilen verschieben.

In diesem Handbuch werden sieben Vorgänge in der API-Familie des **Registrierungsprofils** behandelt. Alle sieben benötigen ein OAuth-Token im Administratorkontext. Sie verwalten die externe Registrierung, nicht die Registrierung für Kurse oder Lernpfade.

**Bevor Sie beginnen:** Verwenden Sie ein Testkonto und genehmigte Testidentitäten für Änderungen. Profileinstellungen können sich auf die Registrierung, den Teilnehmerstatus, Managerzuweisungen und Benachrichtigungen auswirken. Lesen Sie die aktuellen Einstellungen vor dem PATCH und lesen Sie das Ergebnis nach jeder Änderung zurück.

[Öffnen Sie die Swagger-API-Referenz für Ihre Kontoregion](#test-in-the-swagger-api-reference).

## Inhaltsverzeichnis

1. [Umfang und Ressourcen-Map](#scope-and-resource-map)
2. [Kurzreferenz und Rollenmatrix](#quick-reference-and-role-matrix)
3. [Abhängigkeiten bei der Einrichtung von Administratoren und Integrationen](#admin-and-integration-setup-dependencies)
4. [Authentifizierung, Regionen, Datenschutz und Schreibsicherheit](#authentication-regions-privacy-and-write-safety)
5. [Anforderungen, Seitenumbruch, Sortierung und Grenzwerte](#requests-pagination-sorting-and-limits)
6. [Ressourcenfelder und Identifizierung-Referenz](#resource-fields-and-identifier-reference)
7. [Endpunkt 1: GET /externalProfiles](#endpoint-1)
8. [Endpunkt 2: POST /externalProfiles](#endpoint-2)
9. [Endpunkt 3: GET /externalProfiles/{id}](#endpoint-3)
10. [Endpunkt 4: PATCH /externalProfiles/{id}](#endpoint-4)
11. [Endpunkt 5: GET /externalProfiles/{id}/users](#endpoint-5)
12. [Endpunkt 6: POST /externalProfiles/{id}/users](#endpoint-6)
13. [Endpunkt 7: POST /externalProfiles/{id}/users/{userId}](#endpoint-7)
14. [Verwandte Ressourcen und Einführung](#related-resources-and-include-walkthrough)
15. [Fehlerbehebung](#troubleshoot-errors)
16. [Wichtige Hinweise zur Verwendung](#important-usage-notes)
17. [Häufige Workflows erstellen](#build-common-workflows)
18. [Vorbereitung für den Start](#prepare-for-launch)
19. [Häufig gestellte Fragen](#faq)
20. [Weitere Informationsquellen](#additional-resources)

## Umfang und Ressourcen-Map

Ein externes Registrierungsprofil vereint einen Registrierungslink, einen Profilmanager, die Sitzzuweisung, den Ablauf und die Registrierungseinstellungen für eine externe Zielgruppe. Ein Profil kann für viele Teilnehmer nützlich sein. Durch das Erstellen eines Profils wird kein Teilnehmer erstellt und es werden keine Lerninhalte zugewiesen.

| Ressource oder Konzept | Bedeutung | Wichtiger Unterschied |
| --- | --- | --- |
| Externes Registrierprofil | Die von dieser Familie zurückgegebene `externalProfile`-Ressource | Nicht das `profile`-Jobtitelattribut für `user` |
| Externe(r) Teilnehmende(r) | Ein ALM `user`, das einem externen Registrierungsprofil zugeordnet ist | Kein anonymer Besucher und keine Ressource für die Kursregistrierung |
| Profil-Manager | Der Teilnehmer, der von der Profilmanager-E-Mail identifiziert wird, wenn der entsprechende Benutzer vorhanden ist | Beim Erstellen eines Profilbenutzers keine Managermodifikation senden |
| Registrierungs-URL | Die generierte `url` für ein Profil | Material für die sensible Registrierung; kein OAuth-Zugriffstoken |
| Zugriffstaste | Die generierte `accessKey`, die mit der Registrierungs-URL verwendet wird | nicht die Profil-ID; kann nicht über das Profil-PATCH gedreht werden |
| Maximale Anzahl Lizenzen | Die von `seatLimit` festgelegte Profilzuweisung | Kein Sitzplatzlimit für Kursinstanzen |
| Anzahl der Registrierungen | Die Anzahl der dem Profil zugeordneten aktiven Benutzer | Nicht eine Anzahl von Kursregistrierungen oder jeder Benutzerstatus |
| Aktiviert | Steuert die Verfügbarkeit des Profils und nimmt an der Aktivierung/Aussetzung des Teilnehmers teil | Anders als beim Anhalten einer neuen Registrierung |
| Angehalten | Stoppt die neue Registrierung über dieses Profil | Führt die profilweite Aktivierungs-/Aufhebungsaktion von `enabled` nicht aus. |
| Ablauf | Das Ablaufdatum des Profils | Abgelaufene Profilverarbeitung kann das Profil deaktivieren und seine Benutzer aussetzen |

### Grenzen dieser Familie

Diese sieben Vorgänge bieten keine Möglichkeiten zum Löschen eines Profils, zum GET eines einzelnen Mitglieds unter dem Profilpfad, zum Verschieben mehrerer Benutzer, zur Kennwortverwaltung, zur API-Anmeldung, zum Abschluss der E-Mail-Verifizierung oder zur Verwaltung der Kursregistrierung. Verwenden Sie für diese Aufgaben die unterstützte Admin-Benutzeroberfläche oder die separat dokumentierte API-Familie. Ziehen Sie keine öffentlichen Endpunkte von UI-Aktionen ab.

## Kurzreferenz und Rollenmatrix

Die Pfade in diesem Leitfaden sind relativ zu Ihrem regionalen Host, gefolgt von `/primeapi/v2`. Bei Namen und Werten wird zwischen Groß- und Kleinschreibung unterschieden. OAuth-Geltungsbereiche sind Anwendungszuweisungen und nicht einfach die Rollen, die eine Person in der ALM-Schnittstelle auswählen kann.

| # | Vorgang | Teilnehmerkontext | OAuth-Admin-Grant | Erfolgsantwort |
| --- | --- | --- | --- | --- |
| 1 | `GET /externalProfiles` | Nicht unterstützt | `admin:read` | `200` `data` Array von `externalProfile` |
| 2 | `POST /externalProfiles` | Nicht unterstützt | `admin:write` | `200` ein `externalProfile` |
| 3 | `GET /externalProfiles/{id}` | Nicht unterstützt | `admin:read` | `200` ein `externalProfile` |
| 4 | `PATCH /externalProfiles/{id}` | Nicht unterstützt | `admin:write` | `200` ein `externalProfile` |
| 5 | `GET /externalProfiles/{id}/users` | Nicht unterstützt | `admin:read` | `200` `data` Array von `user` |
| 6 | `POST /externalProfiles/{id}/users` | Nicht unterstützt | `admin:write` | `200` ein `user` |
| 7 | `POST /externalProfiles/{id}/users/{userId}` | Nicht unterstützt | `admin:write` | `201` No-Response-Body |

Der Teilnehmer-API-Verweis kann das Modell &quot;`externalProfile`&quot; anzeigen, ohne diese Vorgänge legen. Eine Modelldefinition ist keine Berechtigung zum Aufrufen eines Endpunkts. Der Benutzeroberflächenzugriff für Autoren, Manager oder Integrationsadministratoren ersetzt nicht das erforderliche Administrator-Kontext-Token und die OAuth-Erlaubnis. Der Administratorzugriff ist keine universelle Übermenge der Teilnehmer-APIs. die Berechtigungsregeln jeder API-Familie befolgen.

Für diese sieben Vorgänge wird keine numerische endpunktspezifische Admin-Anforderungsrate aufgeführt. Wenden Sie keine Rate aus der Benutzer-API-Familie oder von den Teilnehmerendpunkten an. Befolgen Sie die Anweisungen zur Antwortbehandlung im Abschnitt &quot;[Anforderungen, Paginierung, Sortierung und Einschränkungen](#requests-pagination-sorting-and-limits)&quot;, um die Anforderungsparallelität zu begrenzen.

## Abhängigkeiten bei der Einrichtung von Administratoren und Integrationen

### Integration vorbereiten

1. Der Integrationsadministrator registriert die Anwendung in **Anwendungen** und wählt die erforderlichen Lese-/Schreibberechtigungen des Administrators aus. Rufen Sie ein Administrator-Kontext-Token für das beabsichtigte Konto ab.
2. Der Administrator bestätigt die Kontoregion, die externe Zielgruppe und die beabsichtigte E-Mail-Adresse des Profilmanagers. Verwenden Sie genehmigte Test-E-Mail-Adressen, bevor Sie Teilnehmerbenachrichtigungen senden.
3. Überprüfen Sie in **Admin > Users > External** vorhandene Profile, ihren Status, ihr Ablaufdatum, Registrierungseinstellungen und **Verwendete Lizenzen**. Verwenden Sie ein vorhandenes entsprechendes Profil erneut, anstatt doppelte Namen zu erstellen.
4. Überprüfen Sie, ob für das Konto eine eindeutige Identifizierung des Benutzers erforderlich ist. Stimmen Sie zu, welches Identitätssystem diesen Wert bereitstellt und welche aktiven Felder für externe Teilnehmer aktiviert sind.
5. Legen Sie separat fest, ob das Profil aktiviert werden soll, ob die Registrierung angehalten werden soll, ob eine E-Mail-Verifizierung erforderlich ist und welche E-Mail-Domänen sich registrieren können.
6. Notieren Sie die aktuelle Bild-URL und die Inaktivitätseinstellung vor dem PATCH des Profils. Wenn Sie diese Einstellungen auslassen, können sie gelöscht werden.

### Erstellen oder Auswerten eines Profils in der Admin-Benutzeroberfläche

Der Administrator kann **Benutzer > Extern > Hinzufügen** öffnen, um ein externes Registrierungsprofil zu erstellen. Die Profileinstellungen umfassen **Profilname**, **Manager-E-Mail**, **Sitzbeschränkung** und **Ablauf**. Die Image-Option und **Erweiterte Einstellungen** stellen das Profilbild, die Anmeldeanforderung, die zulässigen Domänen und die Einstellung für die E-Mail-Verifizierung bereit.

Die Seite &quot;Externe Benutzer&quot; enthält auch die Statussteuerung, die Registrierungs-URL und **Aktionen > Anhalten/Fortsetzen**. Wählen Sie **Verwendete Lizenzen** aus, um Teilnehmer zu überprüfen. Um einen ausgewählten Teilnehmer in die Benutzeroberfläche zu verschieben, verwenden Sie **Aktionen > Profil ändern**.

### Abhängigkeitszuordnung von Konfiguration zu API

| Eigentümer und Einstellung | API-Auswirkungen | Integrationsberatung |
| --- | --- | --- |
| Integrationsadministrator: Anwendungsberechtigungen und -token | Steuert den autorisierten API-Zugriff | Wählen Sie den erforderlichen OAuth-Zuschuss aus. Das Ändern einer Referenzrollenauswahl ändert kein Token. |
| Administrator: profilaktivierter Status | Bei der Benutzererstellung werden deaktivierte Profile abgelehnt. Ändern des Status kann Profilbenutzer aktivieren oder aussetzen | Überprüfen Sie die Auswirkungen der Teilnehmer, bevor Sie `enabled` ändern |
| Administrator: pausieren/fortsetzen | Angehaltene Profile werden bei der Benutzererstellung abgelehnt | Verwenden Sie `paused` zum Verwalten neuer Registrierungen, nicht als Ersatz für eine Entscheidung über den aktivierten Status. |
| Administrator: Sitzverteilung | Betrifft neue Benutzer und wechselt in das Profil | Inspect **Verwendete Lizenzen** und die unterschiedlichen Zählregeln in Abschnitt 5 |
| Administrator: Profilablauf | Betrifft die Registrierung und die Lebenszyklusverarbeitung abgelaufener Profile | Durch die Verlängerung des Datums werden die ausgesetzten Benutzer nicht erneut aktiviert. |
| Administrator: Manager-E-Mail-Adresse und Mitgliedschaft | Auswirkungen auf die Berichtsbeziehungen; Manager-Änderungen erfordern ein berechtigtes bestehendes Profilmitglied | Überprüfen Sie die Elementliste, bevor Sie `managerEmail` ändern. |
| Administrator: Zulässige Domänen | Beschränkt die E-Mail-Domänen neuer Benutzer | Exakte genehmigte Domänenwerte verwenden, z. B. `@example.com` |
| Administrator: E-Mail-Überprüfung | Wirkt sich auf Verifizierungstoken und Teilnehmerbenachrichtigungen aus | Das Erstellen eines Benutzers ist kein Beweis dafür, dass der Teilnehmer die E-Mail-Adresse verifiziert hat |
| Administrator: Inaktivitätseinstellung | Steuert das automatische Löschen inaktiver externer Teilnehmer; siehe Warnung in Abschnitt 6 | Beibehalten des aktuellen `loginRequired`-Werts beim Aktualisieren einer anderen Einstellung. Legen Sie keinen Wert fest, es sei denn, das Löschen inaktiver Teilnehmer wird genehmigt. |
| Administrator: Profilbild | Ein weggelassener PATCH-Bildwert kann das vorhandene Bild entfernen. | Aktuelles `imageUrl` beibehalten, wenn das Bild erhalten bleiben muss |
| Administrator: Konto-UUID und Konfiguration des aktiven Felds | Betrifft erforderliche eindeutige Identifizierungen und akzeptierte externe Benutzerfelder | Gehen Sie nicht davon aus, dass die Identitätseinstellungen eines Kontos für ein anderes gelten |
| Administrator: Gamification-Einstellungen | Die Profilteilnahme hängt auch von der Kontokonfiguration ab. | `gamificationEnabled` für diese Ressource ist eine Profileinstellung, keine Möglichkeit, die Kontokonfiguration zu umgehen |

Ein Autor besitzt keine Einstellungen für externe Profile und kann einen OAuth-Grant-, Token- oder JSON-Formatfehler nicht über Authoring-Steuerelemente korrigieren. Profilverwaltung und Content-Authoring sind separate Aufgaben.

## Authentifizierung, Regionen, Datenschutz und Schreibsicherheit

Verwenden Sie den Host, der Ihrem ALM-Konto für Autorisierungs- und API-Anforderungen zugewiesen ist. Wählen Sie keinen anderen Bereich aus, um ein Autorisierungs- oder Datensichtbarkeitsproblem zu umgehen.

### Testen in der Swagger-API-Referenz

| Kontobereich | Swagger-API-Referenz | API-Host |
| --- | --- | --- |
| USA | [US Swagger-API-Referenz öffnen](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| EU | [Öffnen Sie die EU Swagger-API-Referenz](https://learningmanagereu.adobe.com/docs/primeapi/v2/). | `https://learningmanagereu.adobe.com` |
| APAC | [APAC Swagger-API-Referenz öffnen](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| Frankreich | [Öffnen Sie die Frankreich-Swagger-API-Referenz](https://learningmanagerfr.adobe.com/docs/primeapi/v2/). | `https://learningmanagerfr.adobe.com` |

1. Öffnen Sie die Referenz für die Region Ihres Kontos. Wählen Sie in **Rolle auswählen** **Administrator** für die sieben Vorgänge in diesem Handbuch aus. Durch Auswählen von **Teilnehmer** werden die Vorgänge nicht für ein Teilnehmertoken verfügbar gemacht.
2. Wählen Sie **Autorisieren** aus und verwenden Sie das entsprechende Konto und die genehmigten Anwendungsberechtigungen. Tokens und Anwendungsgeheimnisse sollten geschützt sein.
3. Erweitern Sie **Registrierungsprofil**, öffnen Sie den Vorgang, und geben Sie den Pfad und die Abfragewerte ein. Verwenden Sie für einen JSON-body-Vorgang das Beispiel für einen separaten Anforderungstext im Endpunktabschnitt, nachdem Sie die Dummy-Werte ersetzt haben.
4. Wählen Sie **Testen!** , um die Anforderung zu senden. Inspect **Anforderungs-URL**, der generierte **Curl**-Wert, der HTTP-Status und der Antworttext. Der Curl-Wert wird durch die Referenz angezeigt. Dieses Handbuch erfordert kein Kopieren oder Ausführen.
5. Bestätigen Sie den regionalen Host und das beabsichtigte Konto. Schwärzen Sie Zugriffstoken, persönliche Informationen, Registrierungsschlüssel und Registrierungs-URLs, bevor Sie die Anfrage oder Antwort freigeben.

**Testen! Eine echte Anforderung wird gesendet.** Verwenden Sie ein Testkonto für Erstellung, Profiländerungen, Benutzererstellung und Verschiebungen. In den folgenden Beispielen werden Platzhalter-IDs, E-Mails und eindeutige Identifizierungen verwendet. Ersetzen Sie sie durch genehmigte Werte aus Ihrem Konto. In den Beispielwerten wird nicht festgelegt, dass eine Anforderung erfolgreich ist. Antwortbeispiele sind verkürzte Illustrationen, keine Kontoexporte oder eine Garantie dafür, dass jedes optionale Attribut angezeigt wird.

### Kopfzeilen

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Verwenden Sie für die drei JSON-Textkörper außerdem Folgendes:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

Die POST zum Verschieben von Benutzern hat **keinen Haupttext**. Ersetzen Sie den erforderlichen `targetEPId`-Abfrageparameter nicht durch ein JSON-Attribut.

### Datenschutz und minimale Rechte

- Administratortoken auf einem vertrauenswürdigen Backend beibehalten Es wird kein Weiterleitungsendpunkt gelegt, über den ein Browser unter Ihren Administratoranmeldeinformationen beliebige Profile oder Benutzer-IDs übermitteln kann.
- Profil-Manager-E-Mails, Mitgliederlisten, aktive Felder, Metadaten und Berichtsbeziehungen können persönliche oder organisatorische Informationen enthalten. Abrufen und Archivieren nur, was Ihre Anwendung benötigt.
- Behandeln Sie `accessKey` und generierte `url` als Material für die Registrierung. Geben Sie eine gültige Registrierungs-URL nur für die gewünschte Zielgruppe frei. nicht in öffentlichen Protokollen oder Analysen abgelegt.
- Eine Registrierungs-URL ist keine Berechtigung zum Aufrufen administrativer APIs. Hängen Sie beim Freigeben eines Registrierungslinks keine Trägertoken an.
- Verwenden Sie Profil- und Benutzer-IDs, die für das beabsichtigte Konto zurückgegeben werden. Versuchen Sie nicht, Benutzer zwischen Konten mit diesem Arbeitsablauf zu verschieben.

### Sichere Behandlung von Schriften

Lesen Sie das Ziel vor dem Aktualisieren oder Verschieben. Speichern Sie die beabsichtigten Änderungen und ursprünglichen Einstellungen im Vorgangsdatensatz Ihrer Integration. Diese Anforderungen stellen keinen dokumentierten Schlüssel zum Verhindern von Duplikaten bereit.

Eine Profilmanager-Änderung kann abgeschlossen werden, bevor ein anderes bereitgestelltes PATCH-Feld abgelehnt wird. Die Erstellung externer Benutzer umfasst auch Nachbearbeitungs-Updates. Lesen Sie nach einem Fehler, einer Zeitüberschreitung oder einer unterbrochenen Antwort das Profil oder den Benutzerstatus, bevor Sie entscheiden, ob Sie den Vorgang wiederholen möchten. Gehen Sie nicht davon aus, dass eine fehlgeschlagene Antwort bedeutet, dass keine Änderung erfolgt ist.

Versuchen Sie bei einer `201`-Verschiebungsantwort ohne Text nicht, eine leere Zeichenfolge als JSON zu analysieren. Bestätigen Sie das Ergebnis mit einem separaten Lesevorgang.

## Anforderungen, Seitenumbruch, Sortierung und Grenzwerte

### Anforderungsformate

| Vorgang | Anforderungsformat | Wichtige Regel |
| --- | --- | --- |
| `POST /externalProfiles` | `data.type` und `data.attributes` | Typ `externalProfile`; vier erforderliche Attribute |
| `PATCH /externalProfiles/{id}` | `data.id`, `data.type` und `data.attributes` | Body ID muss dasselbe Profil wie der Pfad identifizieren. Einstellungen beibehalten, die nicht gelöscht werden dürfen |
| `POST /externalProfiles/{id}/users` | `data.type` und `data.attributes` | Typ `user`; Name und E-Mail erforderlich; Keine `data.id` oder Manager-Überschreibung |
| `POST /externalProfiles/{id}/users/{userId}` | Pfad- und Abfrageparameter | Erforderlich `targetEPId`; **Kein Text** |
| Alle GET-Vorgänge hier | Pfad und unterstützte Abfrageparameter | Kein Anforderungstext |

Verwenden Sie das äußere `data`-Objekt genau wie in den Schreibbeispielen gezeigt. Ein Antwortfeldinventar ist keine Liste mit beschreibbaren Feldern. Kopieren Sie keine vollständige GET-Antwort, keine generierte Registrierungs-URL, keinen Zugriffsschlüssel, keine Anzahl oder keine Beziehungen in eine Erstellungsanforderung.

### Seitenumbruch und Sortierung

Nur die Profilliste und die Profil-Benutzerliste werden in dieser Familie umbrochen.

| Parameter oder Verhalten | Profilliste | Profil-Benutzerliste |
| --- | --- | --- |
| `page[offset]` | nichtnegative Ganzzahl; Standard `0` | nichtnegative Ganzzahl; Standard `0` |
| `page[limit]` | Standard `10`; bis zu `100` ohne `include` | Standard `10`; bis zu `100` ohne `include` |
| `page[cursor]` | Nicht unterstützt | Nicht unterstützt |
| `ids`-Batchfilter | Nicht unterstützt | Nicht unterstützt |
| `sort`, für die Anforderungssteuerung | Nicht unterstützt; werden nach aufsteigendem Namen aufgelistet | Nicht unterstützt; sind nicht von einer stabilen Mitgliederordnung abhängig |
| `include` | Keine Erweiterung für verwandte Ressourcen | Keine Erweiterung für verwandte Ressourcen |

Beginnen Sie mit `page[limit]=10`. Verwenden Sie zum Scannen ein positives Seitenformat. Ein nicht leerer `include`-Wert senkt die Validierung der Seitenbegrenzung auf `10`, aktiviert jedoch nicht die Erweiterung für diese Endpunkte. `include` frei lassen.

Für eine größere No-Include-Seite:

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles?page[offset]=0&page[limit]=100
```

Behalten Sie für die nächste Offset-Seite Konto, Rolle, Filter und Seitengröße bei. Bevorzugen Sie eine zurückgegebene `links.next`, wenn vorhanden. Wenn die Anwendung den Versatz selbst fortsetzt, müssen Sie die angeforderte Seitengröße ändern, sich wiederholende Seiten verhindern und die Ergebnisse nach Ressourcentyp und ID abstimmen.

Die Listen sind kein dauerhafter Änderungs-Feed und kein stabiler Snapshot. Gleichzeitige Registrierungen, Verschiebungen, Statusänderungen oder Ausschlüsse können einen Scan verändern. Speichern Sie einen Offset nicht als dauerhaften Synchronisierungs-Checkpoint. Cursor von anderen ALM-Endpunkten sind ebenfalls keine dauerhaften Synchronisationscheckpunkte und werden nicht in diese Listen eingegeben.

### Benutzerstatus und Anzahl der Lizenzen

| Wert oder Aktion | Benutzer gezählt oder zurückgegeben |
| --- | --- |
| Profil `enrollmentCount` | Aktive Profilbenutzer |
| Mitgliederliste ohne `filter.userStates` | `ACTIVE`, `DELETED` und `SUSPENDED` |
| Mitgliederliste mit `filter.userStates=ACTIVE` | Nur aktive Benutzer |
| Prüfung der Profilkapazität neuer Benutzer | Aktive Anzahl im Vergleich zur Sitzplatzbeschränkung |
| In ein Zielprofil verschieben | Aktive und ausgesetzte Zielbenutzer verbrauchen die von der Bewegung überprüfte Kapazität |

Die Standardlänge der Memberliste kann daher nicht mit `enrollmentCount` oder der verfügbaren Verschiebungskapazität ausgetauscht werden. Bereinigte Benutzer werden von den Mitgliederergebnissen ausgeschlossen, und Ausschlüsse können eine Seite verkürzen. Eine leere Liste ist kein Beweis dafür, dass das angegebene Profil vorhanden ist.

### Limits und Response Handling

| Eingabe oder Verhalten | Regel |
| --- | --- |
| Profilname | Höchstens `25` Zeichen; Verwenden eines aussagekräftigen zugeschnittenen Werts |
| `seatLimit` | Integrierte JSON-Nummer von `1` bis `99998` |
| Übermittelter Profilablauf | Zukünftiges Datum strikt vor `2032-12-31T18:29:59.999Z` |
| Profil und Zielkennung verschieben | Numerische Zeichenfolgen, die durch Profillesen oder Erstellen abgerufen werden |
| Mitgliederverlagerung | Ein Pfadbenutzer pro Anforderung, kein Array oder Batch |
| Seitengröße ohne `include` | Bis zu `100`; Standard `10` |
| Verschachtelte Elemente in dieser Familie | Nicht unterstützt; keine Berücksichtigung der Tiefe |
| Endpunktspezifische Administratorrate | Es wird keine numerische Rate angegeben. |

Senden Sie Datumsangaben in dem angezeigten Zeitstempelformular im UTC-Stil, z. B. `2028-12-31T18:29:59.000Z`. Wählen Sie einen zukünftigen Wert innerhalb der zulässigen Grenze aus, anstatt ein altes Beispieldatum erneut zu verwenden. Senden von Zahlen und booleschen Zahlen als JSON-Nummern und boolesche Zahlen, nicht in Anführungszeichen stehende Zeichenfolgen.

Behandeln Sie das Fehlen einer numerischen Endpunktrate nicht als unbegrenzte Nutzung. Bei einer HTTP `429`-Antwort berücksichtigen Sie `Retry-After`, wenn diese bereitgestellt wurde, und reduzieren Sie die Parallelität. Abstimmen der Schreibergebnisse vor dem erneuten Versuch; begrenzte Wiederholungen nur dann verwenden, wenn der Vorgang und das Fehlschlagen dies angemessen erscheinen lassen. Beheben Sie Eingabefehler, bevor Sie sie erneut senden.

## Ressourcenfelder und Identifizierung-Referenz

### externalProfile-Attribute

Eine Profilantwort platziert ihre Identifizierung und ihren Ressourcentyp in `data.id` und `data.type`. Die folgenden Felder befinden sich unter `data.attributes`. Optionale Werte können fehlen. Erstellungsantworten ersetzen keine Follow-up-GET, wenn gespeicherte Standardwerte bestätigt werden.

| Attribut | JSON-Typ | Bedeutungs- und Schreibanleitung |
| --- | --- | --- |
| `name` | Zeichenfolge | Erforderlich bei der Erstellung; maximal 25 Zeichen; kann aktualisiert werden |
| `managerEmail` | Zeichenfolge | Erforderlich bei der Erstellung; Wenn Sie sie später ändern, ist ein berechtigtes vorhandenes aktives Mitglied des aktivierten Profils erforderlich. |
| `seatLimit` | Ganzzahl | Erforderlich bei der Erstellung; zulässige Werte `1` bis `99998`; kann aktualisiert werden |
| `expiry` | String timestamp | Erforderlich bei der Erstellung; ein neuer Wert muss in die Zukunft datiert sein und unter der oberen Grenze liegen. |
| `enabled` | Boolesche Wert | Standardmäßig ist &quot;`true`&quot; für ein neues Profil festgelegt, wenn es nicht angegeben wird. Änderungen können sich auf den Mitgliedstaat auswirken |
| `paused` | Boolesche Wert | Neue Profile werden nicht angehalten. Änderung durch PATCH nach der Erstellung, nicht durch Abhängigkeit von einem Erstellungswert |
| `allowedDomains` | Zeichenfolgen-Array | Genehmigte E-Mail-Suffixe wie `@example.com`. Eine E-Mail-Adresse wird akzeptiert, wenn sie mit einem der aufgeführten Werte endet. Der Vergleich berücksichtigt die Groß- und Kleinschreibung. Fügen Sie immer die vorangestellten `@` hinzu: Ein Wert wie `example.com` akzeptiert ebenfalls `user@notexample.com` und `@example.com` akzeptiert keine Unterdomänen wie `user@mail.example.com`. Ein leeres Array entfernt die Domänenbeschränkung. |
| `verifyEmail` | Boolesche Wert | Standardmäßig ist &quot;`false`&quot; für ein neues Profil festgelegt. Aktiviert den E-Mail-Verifizierungs-Workflow, wenn &quot;true&quot; |
| `gamificationEnabled` | Boolesche Wert | Standardmäßig ist &quot;`false`&quot; für ein neues Profil festgelegt. Die Profilteilnahme funktioniert mit der Kontokonfiguration |
| `loginRequired` | Ganzzahl | Zeitraum für die automatische Löschung in Tagen; Der gespeicherte Bereich liegt zwischen 0 und 65535. Sie gilt nur, wenn sie größer als 0 ist, und ein weggelassener Wert bedeutet keine Begrenzung. Siehe die Warnung unten. Wird sie von PATCH ausgelassen, wird die aktuelle Einstellung gelöscht. |
| `imageUrl` | String URL | Profilbildreferenz Wenn Sie es von der PATCH weglassen, kann das aktuelle Bild entfernt werden. |
| `enrollmentCount` | Ganzzahl | Anzahl der aktiven Benutzer Die angegebenen Werte werden bei der Profilerstellung und beim PATCH ignoriert. |
| `accessKey` | Zeichenfolge | Zugriffsschlüssel für die Registrierung generiert; kann nicht über PATCH geändert werden |
| `url` | String URL | Generierte Registrierungs-URL Verwenden Sie den zurückgegebenen Wert, anstatt einen Wert zu erstellen |

>[!WARNING]
>
>`loginRequired` steuert das automatische Löschen.** Wenn ein Profil aktiviert ist und `loginRequired` größer als 0 ist, löscht ein geplanter Prozess die aktiven externen Teilnehmer des Profils, die keine zusätzliche Rolle haben und deren letzte aufgezeichnete Anmeldung älter als diese Tage ist. Legen Sie `loginRequired` nur fest, wenn der Administrator das Löschen inaktiver Teilnehmer genehmigt hat. Lassen Sie sie weg, wenn Sie kein automatisches Löschen wünschen, und kopieren Sie keinen Wert aus einem Beispiel oder aus einem anderen Profil.

Die Profilressource verfügt über keine Beziehungen, die erweitert werden können. `data.type = externalProfile`; verwenden &quot;`attributes.type`&quot; nicht als Registrierungseinstellung oder alternativen Ressourcendiskriminator hinzufügen.

### Regeln für die Beibehaltung des PATCH-Profils

| Feld | Wenn von PATCH ausgelassen | Absichtliche Änderung |
| --- | --- | --- |
| `name`, `managerEmail`, `expiry` | Aktueller Wert beibehalten; Leere Zeichenfolgen behalten sie ebenfalls bei | Geben Sie den neuen Wert ein und erfüllen Sie die Validierungsregeln. |
| `seatLimit` | Aktueller Wert beibehalten | Zulässige Ganzzahl bereitstellen |
| `accessKey` | Aktueller Wert beibehalten; eine leere Zeichenfolge behält sie ebenfalls bei. | Drehung wird nicht unterstützt; Ein anderer nicht leerer Schlüssel wird abgelehnt. |
| `allowedDomains` | Aktuelle Liste beibehalten | Geben Sie die Ersatzliste an. `[]` entfernt Einschränkung. |
| `enabled`, `paused`, `verifyEmail`, `gamificationEnabled` | Aktueller Wert beibehalten | `true` oder `false` absichtlich bereitstellen |
| `imageUrl` | Aktuelles Bild kann entfernt werden | Aktuelle URL kopieren, wenn das Bild erhalten bleiben muss |
| `loginRequired` | Aktuelle Inaktivitätseinstellung ist gelöscht | Aktuellen Tageswert kopieren, wenn er erhalten bleiben muss |
| `enrollmentCount` | Keine schreibgeschützte Einstellung | Nicht senden |

>[!IMPORTANT]
>
>Lesen Sie zuerst das Profil. Behalten Sie die aktuelle Bild-URL und den Inaktivitätszeitraum bei, wenn Sie ein nicht zugehöriges Feld aktualisieren. Wenn dieselben Feldnamen beibehalten werden, verhalten sich nicht alle ausgelassenen Felder wie bei einer normalen teilweisen Aktualisierung.

### Benutzerantwortfelder

Mitgliederlisten und Erstellungsantworten geben `user` zurück, nicht `externalProfile` und keine zusammengesetzte Profilbenutzerressource. `data` ist ein Array für eine Memberliste und ein Objekt für die Benutzererstellung.

| Attribut oder Beziehung | JSON-Typ | Bedeutung |
| --- | --- | --- |
| `attributes.name`, `attributes.email` | Zeichenfolgen | Identität und Anzeigename des Teilnehmers |
| `attributes.userUniqueId` | Zeichenfolge | Kontendefinierter eindeutiger Identitätswert nicht `data.id` |
| `attributes.userType`, `attributes.state` | Zeichenfolgen | Benutzerpopulation und aktueller Benutzerstatus; Erstellen von Eingaben verwenden `EXTERNAL` und `ACTIVE` |
| `attributes.profile` | Zeichenfolge | Benutzerprofil/Tätigkeitsbezeichnung; keine externe Profil-ID |
| `attributes.avatarUrl`, `attributes.bio` | Zeichenfolgen | Avatareferenz und Biografie |
| `attributes.uiLocale`, `attributes.contentLocale`, `attributes.timeZoneCode` | Zeichenfolgen | Benutzeranzeige, Voreinstellungen für Inhaltssprache und Zeitzone |
| `attributes.fields`, `attributes.metadata` | Objekte | Konfigurierte aktive Felder und Benutzer-Metadaten |
| `attributes.roles` | Zeichenfolgen-Array | Benutzerrollenbeschriftungen keine OAuth-Zuschüsse |
| `attributes.lastLoginDate` | Zeitstempelzeichenfolge | Aufgezeichnetes Anmeldedatum, wenn zurückgegeben |
| `attributes.pointsEarned`, `attributes.pointsRedeemed` | Ganzzahlen | Gamification-Punktwerte, wenn zurückgegeben |
| `attributes.gamificationEnabled` | Boolesche Wert | Gamification-Wert für Benutzer, wenn zurückgegeben |
| `attributes.enrollOnClick` | Boolesche Wert | Benutzerregistrierungsvoreinstellung |
| `attributes.preferredResolution` | Zeichenfolge | Voreinstellung für die Benutzerauflösung |
| `attributes.binUserId` | Zeichenfolge | Identifizierung des binären Benutzers, wenn zurückgegeben; nicht die Benutzer-ID des numerischen Pfads |
| `relationships.account.data` | Resource-Identifizierung-Objekt | Kontoverknüpfung mit `type=account` und `id` |
| `relationships.manager.data` | Resource-Identifizierung-Objekt | Managerverknüpfung mit `type=user` und `id`, wenn zurückgegeben |

Dies ist ein Antwortfeldinventar, keine Berechtigung zum Senden all dieser Werte während der Benutzererstellung. Verwenden Sie die dokumentierten Erstellungseingaben in [Endpunkt 6](#endpoint-6) und die separat dokumentierten Benutzer-APIs für andere Benutzerverwaltungsaufgaben.

### Bezugsquellen für jede Identifizierung

| In diesem Leitfaden verwendeter Wert | Bezugsquellen | Und so funktioniert&#39;s |
| --- | --- | --- |
| Quellprofil-ID, z. B. `22001` | `GET /externalProfiles` -> jeweils `data[].id` oder `POST /externalProfiles` -> `data.id` | Profildetail-/PATCH-Pfad und Quellprofil für Mitgliederaufrufe |
| Zielprofil-ID, z. B. `22002` | die gleiche Profilliste oder die Erstellungsantwort des Zielprofils; mit `GET /externalProfiles/{id}` bestätigen | `targetEPId` Abfragewert für eine Verschiebung |
| Mitgliedsbenutzer-ID, z. B. `74002` | `GET /externalProfiles/{id}/users` -> jede `data[].id` oder Membererstellung -> `data.id` | Der `{userId}`-Verschiebepfad und die `GET /users/{id}`-Suche |
| Profil-Manager-Benutzer-ID, z. B. `74001` | Die Benutzerliste des Profils oder die `relationships.manager.data.id`-Antwort eines autorisierten Benutzers | Separate Suche nach Benutzern; die richtige Manager-E-Mail identifizieren und keine irreguläre Erstellung |
| Konto-ID, z. B. `1001` | Autorisierte Benutzerantwort -> `relationships.account.data.id` | Zuordnen einer eingeschlossenen Kontoressource es ist kein Eingabeparameter zu diesen sieben Endpunkten |
| `userUniqueId` vorhanden | Autorisiert `GET /users/{id}` -> `data.attributes.userUniqueId` | Identitätsabstimmung nie durch numerische `data.id` ersetzen |
| `userUniqueId` für neuen Teilnehmer | Das Identitätssystem, das für den genehmigten eindeutigen Wert des neuen Teilnehmers verantwortlich ist | Lieferung, wenn das Zielkonto dies erfordert; Ein neuer Benutzer hat keine ALM-Benutzer-ID zum Nachschlagen vorhanden. |
| Manager-E-Mail für eine Änderung | Von einem vorhandenen aktiven Mitglied wurde `attributes.email` zurückgegeben. bei Bedarf eine autorisierte `GET /users/{id}` verwenden | Geben Sie `managerEmail` nur nach Überprüfung der Mitgliedschaft und des Profilstatus an. |

Speichern Sie IDs genau wie zurückgegeben, als Zeichenfolgen. Richten Sie keine Benutzer-ID von einer Registrierungs-URL ab, erstellen Sie keine ID aus einer E-Mail, teilen Sie keine unabhängigen Ressourcen-IDs auf, oder verwechseln Sie einen Zugriffsschlüssel mit einer Profil-ID. Für diese Vorgänge werden keine Kurs-, Lernpfad-, Zertifizierungs-, Modul- oder Kursregistrierungs-IDs verwendet.

## Endpunkt 1

**GET /externalProfiles**

Listen Sie die externen Registrierungsprofile für das Konto des authentifizierten Administrators auf. Verwenden Sie diesen Vorgang, um Profil-IDs zu ermitteln und Registrierungseinstellungen zu überprüfen, bevor Sie eine Änderung vornehmen.

| Zugriff oder Verhalten | Wert |
| --- | --- |
| Teilnehmerkontext | Nicht unterstützt |
| OAuth-Admin-Grant | `admin:read` |
| Endpunktspezifische Rate | Es ist keine numerische Administratorrate aufgeführt. |
| Anforderungstext | Ohne |
| Erfolgreich | `200` `data` Array von `externalProfile` Ressourcen |
| Paginierung | Versatz Standardoffset `0`, Grenzwert `10` |
| Paginierung | Profilname aufsteigend; Kein unterstützter `sort`-Abfrageparameter |
| Einschließen | Keine Erweiterung für verwandte Ressourcen |

### Parameter

| Parameter | Standort | Erforderlich | Standardeingabe und akzeptierte Eingabe |
| --- | --- | --- | --- |
| `page[offset]` | Abfrage | Nein | `0` nichtnegative Ganzzahl |
| `page[limit]` | Abfrage | Nein | `10` einen positiven Wert bis `100` ohne `include` verwenden |

Es ist kein Parameter für die Konto-ID erforderlich: der authentifizierte Kontext bestimmt das Konto. Für diesen Vorgang werden keine `ids`-, `page[cursor]`-, Namenssuche- oder anfragegesteuerten Sortiereingaben unterstützt.

### Anforderung ohne Include

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles?page[offset]=0&page[limit]=10
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Abgekürzte Antwort

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/externalProfiles?page[offset]=0&page[limit]=10"
  },
  "data": [
    {
      "id": "22001",
      "type": "externalProfile",
      "attributes": {
        "name": "Partner Academy",
        "managerEmail": "casey.chen@example.com",
        "seatLimit": 50,
        "enrollmentCount": 0,
        "expiry": "2028-12-31T18:29:59.000Z",
        "enabled": false,
        "paused": false,
        "allowedDomains": ["@example.com"],
        "verifyEmail": true,
        "gamificationEnabled": false
      }
    }
  ]
}
```

Kopieren Sie `data[].id` für einen späteren Profillesevorgang, eine PATCH, eine Elementliste oder eine Quell-/Zielverschiebung. Lesen Sie `enrollmentCount` als Anzahl aktiver Benutzer, nicht die Größe eines Mitgliederexports mit allen Status. Behandeln Sie jeden zurückgegebenen Zugriffsschlüssel und jede Registrierungs-URL als sensibel, obwohl sie in diesem Beispiel ausgelassen werden.

### Seitenumbruch, Fehler und Einschränkungen

`links.next` folgen, wenn zurückgegeben, wobei der gleiche Anforderungskontext beibehalten wird. Eine leere Kontoprofilliste ist ein gültiges Ergebnis. Verwenden Sie weder die Seitenreihenfolge noch einen Offset als Synchronisationsprüfpunkt.

Negative Offsets, ungültige Zahlenformate und überhöhte Seitengrenzwerte führen zu Eingabefehlern. Eine Seite über der akzeptierten Obergrenze erzeugt `400` mit dem Titel `Page limit exceeded`. Eine nicht autorisierte Rolle erstellt `401` mit Titel `Unauthorized Access`. Verwenden Sie den Abschnitt [Fehlerbehebung](#troubleshoot-errors) für geordnete Lösungsschritte.

Wenn keine erwarteten Profile vorhanden sind, bestätigen Sie zuerst den Konto- und Tokenkontext, und bitten Sie dann den Administrator, **Benutzer > Extern** zu überprüfen. Wenn Sie zu einem Teilnehmertoken wechseln oder `include=users` hinzufügen, wird die Profilliste nicht zu einer Teilnehmer- oder Mitgliederlisten-API.

## Endpunkt 2

**POST /externalProfiles**

Erstellen Sie ein externes Registrierungsprofil und rufen Sie dessen Profil-ID und generierte Registrierungs-URL ab. Dies erstellt seinen Manager nicht als Benutzer oder registriert niemanden für Lerninhalte.

| Zugriff oder Verhalten | Wert |
| --- | --- |
| Teilnehmerkontext | Nicht unterstützt |
| OAuth-Admin-Grant | `admin:write` |
| Endpunktspezifische Rate | Es ist keine numerische Administratorrate aufgeführt. |
| Anforderungstext | Erforderliches JSON-Objekt mit dem äußeren `data` |
| Erfolgreich | `200` eine `externalProfile`-Ressource |
| Seitenumbruch, Sortierung, Einschließen | Nicht zutreffend; keine Erweiterung um verwandte Ressourcen |

### Zu ersetzende Voraussetzungen und Werte

1. Der Integrationsadministrator stellt ein genehmigtes Administrator-Kontext-Token mit `admin:write` bereit.
2. Der Administrator überprüft **Benutzer > Extern** auf ein vorhandenes Profil mit dem gewünschten Namen und überprüft die angeforderte Sitzzuweisung. Profilnamen müssen innerhalb des Kontos eindeutig sein.
3. Wählen Sie eine genehmigte Manager-E-Mail- und Domäneneinstellungen aus. Die Manager-E-Mail muss einen bereits erstellten Teilnehmer zum Zeitpunkt der Profilerstellung nicht identifizieren. Wenn Sie dieses Profil erstellen, wird dieser Teilnehmer nicht erstellt.
4. Ersetzen Sie den Beispielnamen, die E-Mail-Adresse, die Domäne, den Ablauf, die Anzahl der Lizenzen und die optionalen Einstellungen durch die gewünschten Testwerte. Der Name muss 25 Zeichen enthalten und der Ablauftermin muss innerhalb der unterstützten Grenze liegen.
5. In diesem Beispiel wird explizit ein **deaktives**-Profil erstellt, sodass seine Einstellungen überprüft werden können, bevor es aktiviert wird. Wenn &quot;`enabled`&quot; ausgelassen wird, wird standardmäßig ein neues Profil &quot;`true`&quot; verwendet.

### Anforderungsfelder

| Feld | Erforderlich | Eingaberegel |
| --- | --- | --- |
| `data.type` | Ja | Literal `externalProfile` |
| `data.attributes.name` | Ja | Nicht leere Zeichenfolge, maximal 25 Zeichen |
| `data.attributes.managerEmail` | Ja | Gültige E-Mail-Zeichenfolge |
| `data.attributes.expiry` | Ja | Zukünftiger Zeitstempel strikt vor `2032-12-31T18:29:59.999Z` |
| `data.attributes.seatLimit` | Ja | Integrierte JSON-Nummer von `1` bis `99998` |
| `data.attributes.enabled` | Nein | Boolesche Wert; Standard `true` |
| `data.attributes.allowedDomains` | Nein | Array zulässiger Domänensuffixzeichenfolgen Abwesend/leer bedeutet keine Domänenbeschränkung |
| `data.attributes.verifyEmail` | Nein | Boolesche Wert; Standard `false` |
| `data.attributes.gamificationEnabled` | Nein | Boolesche Wert; Standard `false` |
| `data.attributes.loginRequired` | Nein | Zeitraum für die automatische Löschung in Tagen; siehe Warnung in Abschnitt 6. Lassen Sie sie aus, es sei denn, Sie beabsichtigen eine automatische Löschung. |
| `data.attributes.imageUrl` | Nein | vorhandene genehmigte Profil-Bild-Referenz, sofern verwendet; kein Bild-Upload |

Senden Sie `data.id`, `enrollmentCount`, `accessKey` oder `url` nicht als Erstellungseinstellungen. Das Profil startet unangehalten. Wenden Sie bei Bedarf eine Pause über das PATCH nach der Erstellung an.

### Methode und Pfad

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalProfiles
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

### JSON-Anforderungstext

```json
{
  "data": {
    "type": "externalProfile",
    "attributes": {
      "name": "Partner Academy",
      "managerEmail": "casey.chen@example.com",
      "expiry": "2028-12-31T18:29:59.000Z",
      "seatLimit": 50,
      "enabled": false,
      "allowedDomains": ["@example.com"],
      "verifyEmail": true,
      "gamificationEnabled": false
    }
  }
}
```

### Abgekürzte Antwort

Der unten stehende Schlüssel und die URL sind bewusst unbrauchbare Beispielwerte. Verwenden Sie die tatsächlich zurückgegebenen Werte nur in Ihrem Arbeitsablauf für die genehmigte Registrierung.

```json
{
  "data": {
    "id": "22001",
    "type": "externalProfile",
    "attributes": {
      "name": "Partner Academy",
      "managerEmail": "casey.chen@example.com",
      "expiry": "2028-12-31T18:29:59.000Z",
      "seatLimit": 50,
      "enabled": false,
      "accessKey": "example-access-key-not-valid",
      "url": "https://learningmanager.adobe.com/eplogin?groupid=22001&accesskey=example-access-key-not-valid"
    }
  }
}
```

### Ergebnis bestätigen

1. Aufzeichnen des zurückgegebenen `data.id`; sie nicht anhand des Namens oder der Registrierungs-URL berechnen.
2. Rufen Sie `GET /externalProfiles/{id}` mit dieser ID und einem `admin:read`-Token auf. Bestätigen Sie den Namen, die Manager-E-Mail, das Ablaufdatum, die Lizenzen, den aktivierten Status, die Domänenliste, die Verifizierungseinstellung und den Zeitraum für Inaktivität.
3. Überprüfen Sie in **Admin > Users > External** das neue Profil und seine Einstellungen. Das Beispiel bleibt deaktiviert, bis eine absichtliche Änderung des aktivierten Status erfolgt.
4. Aktivieren Sie sie über die unterstützte PATCH- oder Admin-Benutzeroberfläche nur, wenn Sie bereit zur Registrierung sind. Prüfen Sie die zurückgegebene/aktuelle URL, bevor Sie sie für die genehmigte Zielgruppe freigeben.

### Fehler und Vorbehalte

Fehlende erforderliche Attribute ergeben `400` mit Titel `Field Missing`; Das Detail identifiziert ein fehlendes Feld. Ungültige Attributtypen ergeben `Field Type incorrect`. Die Validierung von Name/E-Mail-Adresse/Datum, doppelten Profilnamen und Prüfungen der Kontositzzuweisung können die Anforderung ablehnen. Die Ganzzahl-Sitzreihe ist enger als die Akzeptanz einer positiven Zahl.

Die Validierung der vier angegebenen Werte erfolgt über Name, Manager-E-Mail, Ablaufdatum und Sitzplatzbeschränkung, nachdem die Anforderungsfelder analysiert wurden. Festlegen aller erforderlichen Werte machen eine Anwendung nicht von der Reihenfolge mehrerer Fehler in fehlenden Feldern abhängig. Siehe Abschnitt [Fehlerbehebung](#troubleshoot-errors).

Wenn Sie ein Profil aktivieren, können Benachrichtigungen an den Profil-Manager ausgelöst werden. Wenn eine Antwort unterbrochen wird, lies die Profilliste und gleiche den gewünschten Datensatz ab, bevor du einen neuen erstellst. Geben Sie die Profilerstellung nach einem Timeout nicht automatisch wieder.

## Endpunkt 3

**GET /externalProfiles/{id}**

Rufen Sie die Einstellungen für ein externes Registrierungsprofil ab. Verwenden Sie diesen Aufruf vor dem PATCH, vor dem Freigeben einer Registrierungs-URL und vor dem Auswählen eines Verschieben-Ziels.

| Zugriff oder Verhalten | Wert |
| --- | --- |
| Teilnehmerkontext | Nicht unterstützt |
| OAuth-Admin-Grant | `admin:read` |
| Endpunktspezifische Rate | Es ist keine numerische Administratorrate aufgeführt. |
| Anforderungstext | Ohne |
| Erfolgreich | `200` eine `externalProfile`-Ressource |
| Seitenumbruch, Sortierung, Einschließen | Nicht zutreffend; keine Erweiterung um verwandte Ressourcen |

### Parameter

| Parameter | Standort | Erforderlich | Eingabe und Quelle |
| --- | --- | --- | --- |
| `id` | Pfad | Ja | Numerische Profil-ID von `GET /externalProfiles` -> `data[].id` oder Profilerstellung -> `data.id` |

### Anforderung ohne Include

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Abgekürzte Antwort

```json
{
  "data": {
    "id": "22001",
    "type": "externalProfile",
    "attributes": {
      "name": "Partner Academy",
      "managerEmail": "casey.chen@example.com",
      "seatLimit": 50,
      "enrollmentCount": 0,
      "expiry": "2028-12-31T18:29:59.000Z",
      "enabled": false,
      "paused": false,
      "allowedDomains": ["@example.com"],
      "verifyEmail": true,
      "gamificationEnabled": false
    }
  }
}
```

### So verwenden Sie das Ergebnis

Lesen Sie `data.attributes`, nicht `data.relationships.manager` oder einen generischen `model`-Schlüssel. Der Profilmanager wird durch das E-Mail-Attribut dargestellt. Die Elementliste ist ein separater Endpunkt.

Behalten Sie vor dem PATCH die aktuelle Bild-URL (falls vorhanden) und den aktuellen `loginRequired`-Wert bei. Inspect `enabled`, `paused` und `expiry` separat: Ein aktivierter Wert bricht eine Pause oder ein abgelaufenes Registrierungsdatum nicht ab.

### Fehler und Vorbehalte

Eine nicht numerische Profil-ID generiert `400` mit dem Titel `Incorrect field value`. Eine nicht vorhandene numerische ID (z. B. auf `GET /externalProfiles/{id}`) erstellt HTTP `404` mit dem generischen Titel `An internal error occurred`. es gibt keinen speziellen Titel, der nicht gefunden wurde. Eine nicht autorisierte Rolle erstellt `401` mit Titel `Unauthorized Access`. Wenn eine angegebene ID nicht abgerufen werden kann, suchen Sie das Profil mit der Profilliste des Kontos erneut und lassen Sie den Administrator **Benutzer > Extern** überprüfen.

Eine leere Antwort von `GET /externalProfiles/{id}/users` ersetzt diese Existenz-/Einstellungsprüfung nicht. Optionale Attribute und Verknüpfungen können in gekürzten Antworten ausgelassen werden. keine Manager-Benutzer-ID von `managerEmail` oder eine Bildeinstellung von einem nicht zugehörigen Benutzeravatar ableiten.

## Endpunkt 4

**PATCH /externalProfiles/{id}**

Aktualisieren Sie die Registrierungseinstellungen eines Profils, einschließlich des Status &quot;Aktiviert/Angehalten&quot;, der Lizenzen, des Ablaufdatums, der zulässigen Domänen, der Überprüfung, der Inaktivitätseinstellung, der Bildreferenz oder des berechtigten Profil-Managers.

| Zugriff oder Verhalten | Wert |
| --- | --- |
| Teilnehmerkontext | Nicht unterstützt |
| OAuth-Admin-Grant | `admin:write` |
| Endpunktspezifische Rate | Es ist keine numerische Administratorrate aufgeführt. |
| Anforderungstext | Erforderliches JSON-Objekt mit `data.id`, `data.type` und beabsichtigten Attributen |
| Erfolgreich | `200` eine `externalProfile`-Ressource |
| Seitenumbruch, Sortierung, Einschließen | Nicht zutreffend; keine Erweiterung um verwandte Ressourcen |

**Lesen Sie vor dem PATCH:** Wenn `imageUrl` ausgelassen wird, kann das vorhandene Image einschließlich des gespeicherten Image-Assets entfernt werden. Durch das Weglassen von `loginRequired` wird die Inaktivitätseinstellung gelöscht. Kopieren Sie ihre aktuellen Werte in die Anforderung, wenn sie erhalten bleiben müssen. Für andere Felder gelten die separaten Beibehaltungsregeln im Abschnitt [PATCH-Beibehaltungsregeln für Profile](#profile-patch-preservation-rules).

### Parameter und Identifizierungen

| Parameter oder Feld | Standort | Erforderlich | Eingabe und Quelle |
| --- | --- | --- | --- |
| `id` | Pfad | Ja | Numerische Profil-ID aus der Profilliste oder der Erstellungsantwort |
| `data.id` | JSON-Körper | Ja | Dieselbe Profil-ID wie der Pfad, als Zeichenfolge. |
| `data.type` | JSON-Körper | Ja | Literal `externalProfile` |
| `data.attributes` | JSON-Körper | Ja bei einer Einstellungsänderung | Beabsichtigte Einstellungen, wobei Bild-/Inaktivitätswerte bei Bedarf beibehalten werden |

Für diesen JSON-Textkörper gibt es keinen reinen Abfrageaustausch. Verwenden Sie die zulässigen Attribute und feldspezifischen Regeln in Abschnitt 6, anstatt die gesamte GET-Antwort zu kopieren.

### Zu ersetzende Voraussetzungen und Werte

1. `admin:write` für die Änderung und `admin:read` für die Vorher-/Nachher-Prüfungen abrufen.
2. Lesen Sie `GET /externalProfiles/22001`, und ersetzen Sie `22001` durch die zurückgegebene ID des beabsichtigten Testprofils. Behalten Sie die aktuellen Einstellungen bei und überprüfen Sie die Auswirkungen mit dem Administrator.
3. Dieser erste Textkörper richtet sich an das **bildfreie Testprofil, das in Endpunkt 2** erstellt wurde und keine Inaktivitätsperiode aufweist. Dieses Profil wird umbenannt und aktiviert. Im Text &quot;`loginRequired`&quot; ist nicht enthalten. Das automatische Löschen bleibt für dieses Profil daher deaktiviert.
4. Ersetzen Sie bei allen anderen Profilen den Namen und die Einstellungen absichtlich. Wenn ein Bild vorhanden ist, fügen Sie &quot;`imageUrl`&quot; mit der exakten aktuell zurückgegebenen URL hinzu, um es beizubehalten. Wenn ein Inaktivitätszeitraum vorliegt, fügen Sie &quot;`loginRequired`&quot; mit seinem genauen aktuellen Wert hinzu, um ihn beizubehalten. Durch Weglassen wird der Punkt gelöscht.
5. Durch Aktivieren oder Deaktivieren eines vorhandenen gefüllten Profils kann sich der Teilnehmerstatus ändern. Der Administrator soll **Benutzer > Extern > Verwendete Lizenzen** überprüfen, bevor `enabled` geändert wird.

### Methode und Pfad

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

### JSON-Anforderungstext

```json
{
  "data": {
    "id": "22001",
    "type": "externalProfile",
    "attributes": {
      "name": "Partner Academy East",
      "enabled": true
    }
  }
}
```

### Abgekürzte Antwort

```json
{
  "data": {
    "id": "22001",
    "type": "externalProfile",
    "attributes": {
      "name": "Partner Academy East",
      "managerEmail": "casey.chen@example.com",
      "seatLimit": 50,
      "expiry": "2028-12-31T18:29:59.000Z",
      "enabled": true
    }
  }
}
```

Bei einer Aktualisierungsantwort können Attribute ausgelassen werden, die nicht angegeben wurden, selbst wenn die gespeicherte Einstellung unverändert bleibt. Lesen Sie das Profil erneut, um alle Einstellungen zu bestätigen, einschließlich Bild, Domäneneinschränkung, Bestätigung, Anhaltestatus und Anzahl der aktuellen aktiven Benutzer.

### Profilverwaltung ändern

Eine Manager-E-Mail-Änderung wird unterstützt, wenn das Profil aktiviert ist und der vorgeschlagene Manager ein vorhandenes aktives Mitglied desselben Profils ist. Eine neue willkürliche E-Mail ist nicht ausreichend.

1. Verwenden Sie `GET /externalProfiles/22001/users?filter.userStates=ACTIVE`, um den vorgeschlagenen Manager zu identifizieren. Bei Bedarf können Sie die E-Mail von einem autorisierten `GET /users/{id}` mit einer zurückgegebenen Benutzer-ID abrufen.
2. Bestätigen Sie das gewünschte Profil und den berechtigten Teilnehmer mit dem Administrator unter **Benutzer > Extern > Verwendete Lizenzen**. Verwenden Sie eine vom Konto genehmigte Änderung, die keinen Berichtszyklus einführt.
3. Der nächste Körper geht wieder davon aus, dass das Testprofil kein Bild und keine Inaktivitätsperiode aufweist. Ersetzen Sie die Platzhalter-E-Mail durch die tatsächliche E-Mail-Adresse des vorhandenen aktiven Mitglieds. Wenn das Profil einen Inaktivitätszeitraum hat, fügen Sie &quot;`loginRequired`&quot; mit seinem genauen aktuellen Wert hinzu. Durch Weglassen wird der Punkt gelöscht.

Methode und Pfad: `PATCH https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001` Erforderlicher OAuth-Zuschuss: `admin:write` die oben gezeigten JSON-Header beibehalten.

```json
{
  "data": {
    "id": "22001",
    "type": "externalProfile",
    "attributes": {
      "managerEmail": "morgan.patel@example.com"
    }
  }
}
```

Geben Sie anschließend die GET des Profils an, um `managerEmail` zu bestätigen. Lesen Sie die betroffenen Benutzer über autorisierte Benutzer-API-Suchläufe, um die Berichtsbeziehungen zu bestätigen, und lassen Sie den Administrator die Mitgliederdetails überprüfen.

**Wichtig:** Eine Manageränderung kann wirksam werden, bevor eine spätere Zugriffstaste, ein Name, ein Ablaufdatum oder eine Sitzüberprüfung fehlschlägt. Sofern praktikabel, sollten Manageränderungen und nicht zugehörige Änderungen voneinander getrennt bleiben. Lesen Sie das Profil nach einer fehlgeschlagenen oder unterbrochenen Manager-Aktualisierung erneut, bevor Sie es erneut versuchen.

### Ergebnis bestätigen

1. Geben Sie dieselbe Profil-ID mit `admin:read` ein, und vergleichen Sie jede beabsichtigte Einstellung mit dem Vorstatus.
2. Bestätigen Sie, dass die Einstellungen, die Sie beibehalten möchten, weiterhin vorhanden sind, insbesondere `imageUrl` und `loginRequired`.
3. Bei Änderungen des aktivierten Status sollte der Administrator die Teilnehmerstatus im Profil überprüfen lassen. Wenn Sie einen Managerwechsel vornehmen möchten, überprüfen Sie die E-Mail-Adresse des Managers und die Beziehungen zu den betroffenen Berichten.
4. Prüfen Sie die aktuelle Registrierungs-URL und die entsprechenden Benachrichtigungen, bevor Sie die Registrierung für die Zielgruppe öffnen.

### Fehler, Validierungsreihenfolge und Einschränkungen

Der Pfad muss numerisch sein, die Body ID muss dasselbe Profil identifizieren und jeder angegebene Name, Manager-E-Mail-Adresse, Ablaufdatum oder Sitzwert muss seinen Validierungsregeln entsprechen. Ein nicht leerer, bereitgestellter `accessKey` muss dem vorhandenen Schlüssel entsprechen. ein ausgelassener oder leerer Wert wird beibehalten. Dieser Vorgang kann den Schlüssel nicht drehen. `enrollmentCount` wird als Schreibeinstellung ignoriert.

Nach dem Analysieren und Abgleichen des Profils erfolgt die Manager-Validierung/Änderung vor der Validierung des Zugriffsschlüssels, des Namens, des Ablaufdatums und der Sitzplatzbeschränkung. Aus diesem Grund darf ein späterer Eingabefehler nicht als Rollback der Manageränderung behandelt werden.

Zu den allgemeinen `400`-Details gehören `Incorrect id supplied in the body`, `accessKey can not be updated` und `Given Email does not belong to a valid user for the given external profile`. Ein deaktiviertes Profil, eine ungültige Manager-Mitgliedschaft oder die Bedingung eines Berichtszyklus können eine Manageränderung ablehnen. Verwenden Sie den Abschnitt [Fehlerbehebung](#troubleshoot-errors), um die fehlerspezifischen Schritte und die Eigentümerschaft anzuzeigen.

Verwenden Sie `paused` für die Einstellung zum Anhalten/Fortsetzen der Registrierung. Durch das Erweitern eines Ablauftermins werden suspendierte Teilnehmer nicht selbst wieder aktiviert. die Ergebnisse der aktivierten Status- und Mitgliedsstaaten getrennt zu überprüfen. Das Umbenennen eines gefüllten Profils wirkt sich auch auf die verknüpften Profil-/Gruppeninformationen aus. Koordinieren Sie daher die Änderung mit dem Administrator.

## Endpunkt 5

**GET /externalProfiles/{id}/users**

Listen Sie die Benutzer auf, die einem externen Registrierungsprofil zugeordnet sind. Verwenden Sie die zurückgegebenen Benutzer-IDs zum Lesen autorisierter Benutzerdetails oder für einen Wechsel zu einem anderen Profil. Dieser Endpunkt listet Plattformbenutzer auf, nicht ihre Kursregistrierungen.

| Zugriff oder Verhalten | Wert |
| --- | --- |
| Teilnehmerkontext | Nicht unterstützt, einschließlich eines externen Teilnehmers, der ein eigenes Profil anfordert |
| OAuth-Admin-Grant | `admin:read` |
| Endpunktspezifische Rate | Es ist keine numerische Administratorrate aufgeführt. |
| Anforderungstext | Ohne |
| Erfolgreich | `200` `data` Array von `user` Ressourcen |
| Paginierung | Versatz Standardoffset `0`, Grenzwert `10` |
| Paginierung | Kein unterstützter `sort`-Abfrageparameter; nicht von der stabilen Mitgliederreihenfolge abhängen |
| Einschließen | Keine Erweiterung für verwandte Ressourcen |

### Parameter

| Parameter | Standort | Erforderlich | Standard und Eingabe |
| --- | --- | --- | --- |
| `id` | Pfad | Ja | Profil-ID aus der Profilliste oder der Erstellungsantwort |
| `page[offset]` | Abfrage | Nein | `0` nichtnegative Ganzzahl |
| `page[limit]` | Abfrage | Nein | `10` einen positiven Wert bis `100` ohne `include` verwenden |
| `filter.userStates` | Abfrage | Nein | Kommagetrennte `ACTIVE`, `DELETED`, `SUSPENDED`; Alle drei werden ausgewählt, wenn sie nicht angegeben werden |

Verwenden Sie die genauen Werte für den Status in Großbuchstaben. Gehen Sie nicht davon aus, dass die Standardeinstellung nur aktive Benutzer ist. Es wird kein `ids`-Filter oder keine Cursoreingabe unterstützt.

### Anforderung ohne Include- oder Statusfilter bereinigen

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users?page[offset]=0&page[limit]=10
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Dieser Aufruf kann aktive, gelöschte und gesperrte Benutzer zurückgeben.

### Nur aktive Anforderung

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users?filter.userStates=ACTIVE&page[offset]=0&page[limit]=10
Authorization: Bearer <admin-read-token>
```

### Aktive und gesperrte Benutzer

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users?filter.userStates=ACTIVE,SUSPENDED&page[offset]=0&page[limit]=10
Authorization: Bearer <admin-read-token>
```

### Abgekürzte Antwort

Die Manager-Verknüpfung in diesem Beispiel setzt voraus, dass der entsprechende Profilmanager-Benutzer bereits vorhanden ist.

```json
{
  "data": [
    {
      "id": "74002",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "email": "jordan.lee@example.com",
        "userType": "External",
        "state": "ACTIVE"
      },
      "relationships": {
        "account": {
          "data": {"id": "1001", "type": "account"}
        },
        "manager": {
          "data": {"id": "74001", "type": "user"}
        }
      }
    }
  ]
}
```

Lesen Sie jeden `data[].id` als ALM-Benutzer-ID. `relationships.manager.data` ist nur eine Verknüpfung, nicht der vollständige Datensatz des Managers. Verwenden Sie zum Abrufen zugehöriger Informationen eine autorisierte Benutzer-API-Suche, wie im Abschnitt [Zugehörige Ressourcen und Exemplarische Vorgehensweise: &#x200B;](#related-resources-and-include-walkthrough) gezeigt. Durch das Hinzufügen von `include=manager` zu diesem Endpunkt des Profilmitglieds wird dieser Endpunkt nicht erweitert.

### Seitenumbruch, Fehler und Einschränkungen

`filter.userStates` und die Seitengröße während eines Scans beibehalten. Wenn vorhanden, folgen Sie Fortsetzungs-Links und schützen Sie sich vor wiederholten Seiten. Bereinigte Benutzerausschlüsse können eine Seite verkürzen, und Änderungen an gleichzeitigen Abonnements können die Ergebnisse ändern. Vergleichen Sie wichtige Mitgliedschaftsprüfungen mit neuen Profil-/Benutzer-Lesevorgängen, anstatt einen Offset-Scan als unveränderlichen Schnappschuss zu behandeln.

Eine numerische Profil-ID ohne entsprechende Mitgliedschaft kann Folgendes zurückgeben:

```json
{
  "data": []
}
```

Dies beweist nicht, dass die Profil-ID gültig ist. Bestätigen Sie das Profil separat mit `GET /externalProfiles/{id}`.

Falsche Statuswerte ergeben `400` mit Titel `Field Type incorrect`. Negative Abstände, falsch formatierte Zahlen und zu hohe Seitengrenzwerte sind ebenfalls Eingabefehler. Eine nicht numerische Profil-ID erzeugt `Incorrect field value`; Eine nicht autorisierte Rolle erstellt `401` mit dem Titel `Unauthorized Access`. Siehe Abschnitt [Fehlerbehebung](#troubleshoot-errors).

Wenn ein Teilnehmer unerwartet abwesend ist, überprüfen Sie die ausgewählten Status, jede relevante Seite und das beabsichtigte Profil. Der Administrator sollte **Benutzer > Extern > Verwendete Lizenzen** überprüfen. Behandeln Sie die reine aktive `enrollmentCount` des Profils nicht als die erwartete Größe einer Liste mit allen Status.

## Endpunkt 6

**POST /externalProfiles/{id}/users**

Erstellen Sie einen neuen externen Teilnehmer in einem vorhandenen externen Registrierungsprofil. Dies ist kein Endpunkt zum Anhängen eines vorhandenen Benutzers über die ID oder zum Konvertieren eines internen Benutzers. Ein vorhandener externer Teilnehmer kann durch Endpunkt 7 verschoben werden, wenn er berechtigt ist.

| Zugriff oder Verhalten | Wert |
| --- | --- |
| Teilnehmerkontext | Nicht unterstützt |
| OAuth-Admin-Grant | `admin:write` |
| Endpunktspezifische Rate | Es ist keine numerische Administratorrate aufgeführt. |
| Anforderungstext | Erforderliches JSON-Objekt mit dem äußeren `data` und dem Typ `user` |
| Erfolgreich | `200` eine `user`-Ressource mit ihrer ID |
| Seitenumbruch, Sortierung, Einschließen | Nicht zutreffend; keine Erweiterung um verwandte Ressourcen |

### Zu ersetzende Voraussetzungen und Werte

1. Rufen Sie `admin:write` für die Erstellung und `admin:read` für die Lesebestätigung ab.
2. Rufen Sie die Profil-ID von `GET /externalProfiles` oder der Profilerstellung ab, und stellen Sie dann die GET dieses Profils bereit. Es muss aktiviert, nicht angehalten und nicht abgelaufen sein und die Kapazität für einen neuen aktiven Teilnehmer haben.
3. Der Administrator überprüft **Benutzer > Extern**, **Verwendete Lizenzen**, zulässige Domänen und Überprüfungseinstellungen. Bestätigen Sie, dass das Konto für die Benutzererstellung verfügbar ist.
4. Verwenden Sie eine neue genehmigte E-Mail-Adresse, die noch nicht im Konto registriert ist. Überprüfen Sie vorhandene interne, externe und gelöschte Benutzerdatensätze, bevor Sie einen E-Mail-Konflikt als Problem mit der Neuregistrierung behandeln.
5. Bestätigen Sie die Anforderung an die eindeutige Identifizierung des Kontos. Verwenden Sie den Mindesttext nur, wenn für das Konto `userUniqueId` nicht erforderlich ist. Andernfalls verwenden Sie die unten stehende Variante mit der eindeutigen Identifizierung.
6. Ersetzen Sie `22001`, den Beispielnamen, die E-Mail-Adresse und jede angegebene eindeutige Identifizierung durch genehmigte Testwerte. Der Name wurde zugeschnitten und darf nicht leer oder nur Leerzeichen sein.

Das Profil bestimmt den Arbeitsablauf des Managers. Wenn Sie ein Profil mit einer Manager-E-Mail erstellen, wird der Benutzerdatensatz dieses Managers nicht erstellt. Stellen Sie bei einer aufgefüllten Managerbeziehung zunächst sicher, dass der Benutzer des beabsichtigten Managers in diesem Profil vorhanden ist.

### Parameter und Textfelder

| Parameter oder Feld | Standort | Erforderlich | Eingaberegel |
| --- | --- | --- | --- |
| `id` | Pfad | Ja | Vorhandene numerische Profil-ID aus Profillesevorgängen oder Erstellung |
| `data.type` | JSON-Körper | Ja | Literal `user` |
| `data.attributes.name` | JSON-Körper | Ja | Nicht leerer Teilnehmername |
| `data.attributes.email` | JSON-Körper | Ja | Gültige, nicht verwendete, genehmigte E-Mail-Adresse |
| `data.attributes.userType` | JSON-Körper | Nein | Wenn angegeben, exakt `EXTERNAL`; standardmäßig `EXTERNAL`, wenn nicht angegeben |
| `data.attributes.state` | JSON-Körper | Nein | Wenn angegeben, exakt `ACTIVE`; standardmäßig `ACTIVE`, wenn nicht angegeben |
| `data.attributes.userUniqueId` | JSON-Körper | Bedingt | Erforderlich, wenn das Konto dies erfordert; einen genehmigten eindeutigen Identitätswert verwenden |

`data.id`, `attributes.manager` oder eine Manager-Beziehungsüberschreibungen dürfen nicht gesendet werden. Kopieren Sie Rollen-, Fortschritts-, Punkte- oder andere Antwortfelder nicht als einen angenommenen beschreibbaren Satz in die Anforderung. In diesen Beispielen werden bewusst die dokumentierten Registrierungseingaben verwendet.

### Methode und Pfad

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

### Minimaler JSON-Körper

Verwenden Sie dieses Formular, wenn für das Konto keine separate eindeutige Identifizierung für den Benutzer erforderlich ist.

```json
{
  "data": {
    "type": "user",
    "attributes": {
      "name": "Jordan Lee",
      "email": "jordan.lee@example.com",
      "userType": "EXTERNAL",
      "state": "ACTIVE"
    }
  }
}
```

### JSON-Text, wenn eine eindeutige Identifizierung des Benutzers erforderlich ist

Methode und Pfad bleiben `POST https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users` mit `admin:write` und denselben JSON-Headern. Ersetzen Sie die Dummy-Identifizierung durch den eindeutigen Wert, der dem Identitätssystem des Teilnehmers gehört. Dies ist ein alternativer Body für dieselbe Erstellung, keine zweite Anforderung zum Senden nach dem minimalen Body.

```json
{
  "data": {
    "type": "user",
    "attributes": {
      "name": "Jordan Lee",
      "email": "jordan.lee@example.com",
      "userType": "EXTERNAL",
      "state": "ACTIVE",
      "userUniqueId": "11111111-2222-4333-8444-555555555555"
    }
  }
}
```

Wenn die Funktion für die eindeutige Identifizierung des Kontos deaktiviert ist, wird eine angegebene `userUniqueId` als Erstellungseingabe ignoriert. Sie müssen es nicht senden, um diese Kontofunktion zu aktivieren. Wenn das Feature aktiviert ist, muss ein fehlender, leerer oder doppelter Wert korrigiert werden, bevor die Erstellung erfolgreich sein kann.

### Abgekürzte Antwort

In diesem Beispiel wird davon ausgegangen, dass der Benutzer &quot;`74001`&quot; des Managers bereits im Profil vorhanden ist. Lesen Sie die tatsächlich zurückgegebenen IDs. Verwenden Sie diese Dummy-IDs nicht erneut.

```json
{
  "data": {
    "id": "74002",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee",
      "email": "jordan.lee@example.com",
      "userType": "External",
      "state": "ACTIVE"
    },
    "relationships": {
      "account": {
        "data": {"id": "1001", "type": "account"}
      },
      "manager": {
        "data": {"id": "74001", "type": "user"}
      }
    }
  }
}
```

Die Anforderung verwendet Großbuchstaben &quot;`EXTERNAL`&quot;. Ein zurückgegebener Anzeigewert kann `External` sein. Verwenden Sie den erforderlichen Anforderungswert, anstatt den Anzeigewert zurück in einen Erstellungskörper zu kopieren.

### Ergebnis bestätigen

1. Die zurückgegebene `data.id` als neue ALM-Benutzer-ID speichern. Ersetzen Sie es nicht durch `userUniqueId`.
2. Lesen Sie die Mitgliederliste des Profils, wählen Sie beim Überprüfen der neuen aktiven Mitgliedschaft `filter.userStates=ACTIVE` aus, und suchen Sie die zurückgegebene ID.
3. Verwenden Sie eine autorisierte `GET /users/{id}` für die zurückgegebene ID, um die Identität, den Status und die Managerverknüpfung zu überprüfen. Wenn eine für das Konto erforderliche eindeutige Identifizierung angegeben wurde, bestätigen Sie den zurückgegebenen Wert.
4. Der Administrator überprüft **Benutzer > Extern > Verwendete Lizenzen**. Überprüfen Sie den konfigurierten Prüf-/Benachrichtigungsarbeitsablauf. Die Erstellung weist nicht nach, dass der Teilnehmer die E-Mail-Verifizierung, die Anmeldung oder eine abgeschlossene Registrierungsinteraktion durchgeführt hat.

### Validierungsauftrag und -fehler

Die Anforderung wird auf erforderliche Felder, unzulässige Benutzer-ID-/Manager-Eingabe, zulässige Grundgesamtheit/zulässiger Status, nicht leerer Name und gültige E-Mail-Adresse überprüft. Die Registrierungsprüfungen decken dann das Vorhandensein von Profilen, die Kontenverfügbarkeit, den aktivierten Status, den Anhaltestatus, die Kapazität, den Ablauf, die Gültigkeit/Eindeutigkeit der E-Mail-Adresse, die Eindeutigkeit der eindeutigen Identifizierung, die zulässigen Domänen und die erforderliche eindeutige Identifizierung des Kontos ab.

Beispiele für zurückgegebene Fehlerinformationen sind `UserID should not be populated while creating the object.`, `UserType should be EXTERNAL only.`, `UserState should be ACTIVE only.`, `UUID is missing` und `User with this email-id is already registered`. Die gleiche `email-id provided is invalid`-Formulierung kann eine unzulässige Domäne sowie ein Problem im E-Mail-Format identifizieren. Verwenden Sie die geordneten Prüfungen im Abschnitt [Fehlerbehebung](#troubleshoot-errors).

Die Erstellung umfasst Folgeaktualisierungen von Benutzern. Ein Fehler während dieser Updates kann dazu führen, dass der Teilnehmer erstellt wird. Überprüfen Sie nach einem Timeout oder Fehler die Elementliste und den entsprechenden Benutzer, bevor Sie es erneut versuchen. Erstellen Sie keine zweite Identität und ändern Sie nicht die E-Mail-Adresse einer vorhandenen Person, nur um eine Antwort auf doppelte E-Mails zu unterdrücken.

## Endpunkt 7

**POST /externalProfiles/{id}/users/{userId}**

Verschieben Sie einen vorhandenen externen Teilnehmer aus einem externen Quellregistrierungsprofil in ein anderes Profil im beabsichtigten Konto. Dies ist keine Anforderung zum Erstellen eines Benutzers, zum Übertragen einer Identität zwischen ALM-Konten oder zum Verschieben von Kursregistrierungsdatensätzen.

| Zugriff oder Verhalten | Wert |
| --- | --- |
| Teilnehmerkontext | Nicht unterstützt |
| OAuth-Admin-Grant | `admin:write` |
| Endpunktspezifische Rate | Es ist keine numerische Administratorrate aufgeführt. |
| Anforderungstext | **Kein Text** |
| Erfolgreich | `201 Created` No-Response-Body |
| Seitenumbruch, Sortierung, Einschließen | Nicht zutreffend; keine Erweiterung um verwandte Ressourcen |

### Zu ersetzende Voraussetzungen und Werte

1. Quell- und Zielprofil-IDs von `GET /externalProfiles` abrufen. Bestätigen Sie alle bis `GET /externalProfiles/{id}` im beabsichtigten Konto.
2. Rufen Sie die Benutzer-ID des Teilnehmers aus der Mitgliederliste des Quellprofils ab, nicht von einer erraten ID, E-Mail oder einem Wert für Titel/Profil des Benutzers.
3. Vergewissern Sie sich, dass der Teilnehmer zum Quellprofil gehört und nicht sein Profilmanager ist. Die Quell- und Zielprofil-IDs müssen sich unterscheiden.
4. Der Administrator überprüft die Sitzzuweisung des Zielprofils und die aktiven/gesperrten Benutzer unter **Benutzer > Extern > Verwendete Lizenzen**. Sowohl aktive als auch ausgesetzte Zielbenutzer zählen für die durch eine Verschiebung überprüfte Kapazität.
5. Überprüfen Sie den Zielstatus aktiviert und die erwarteten Änderungen an Manager/Profil. Ein Wechsel in ein deaktiviertes Profil legt den verschobenen Teilnehmer auf `SUSPENDED` fest. Ein aktiviertes Ziel legt den Teilnehmer auf `ACTIVE` fest.
6. Ersetzen Sie Quelle `22001`, Benutzer `74002` und Ziel `22002` durch zurückgegebene IDs. Verwenden Sie einen Teilnehmer pro Anforderung.

### Parameter

| Parameter | Standort | Erforderlich | Eingabe und Quelle |
| --- | --- | --- | --- |
| `id` | Pfad | Ja | Quellprofil-ID aus der Profilliste oder der Erstellungsantwort |
| `userId` | Pfad | Ja | Numerische ALM-Benutzer-ID aus der Memberliste des Quellprofils oder der Erstellungsantwort des Benutzers |
| `targetEPId` | Abfrage | Ja | Andere Zielprofil-ID aus der Profilliste oder der Antwort auf die Zielerstellung |

### Anfrage: keine Leiche

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users/74002?targetEPId=22002
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Senden Sie keinen JSON-Text, kein `userIds`-Array oder kein `targetEPId`-Ersatzattribut. Das Ziel gehört in die Abfragezeichenfolge.

### Erfolgsantwort

```http
HTTP/1.1 201 Created
```

Es gibt keine Antwortresourcen zum Analysieren. Ein Client muss diesen leeren Erfolg ohne einen JSON-Analysefehler verarbeiten.

### Ergebnis bestätigen

1. Lesen Sie die Quell- und Ziel-Mitgliederlisten unter Verwendung der beabsichtigten Benutzerstatus und aller relevanten Seiten. Vergewissern Sie sich, dass die zurückgegebene Benutzer-ID nicht mehr Mitglied der Quelle und im Ziel vorhanden ist.
2. Verwenden Sie eine autorisierte `GET /users/74002`, um die Dummy-ID zu ersetzen und den Teilnehmerstatus und die Managerverknüpfung zu überprüfen.
3. Lassen Sie den Administrator den Wechsel zu **Benutzer > Extern > Verwendete Lizenzen** für das Zielprofil bestätigen.
4. Überprüfen Sie Benachrichtigungen und alle Berichterstellungs-, Profil-/Gruppenänderungen. Das `profile`-Attribut des Benutzers ist keine Mitgliedschafts-ID und kann einen unabhängig bearbeiteten Job-Titel-Wert beibehalten. Verwenden Sie diese Zeichenfolge nicht allein als Beweis für die Bewegung.

### Fehler und Vorbehalte

Fehlendes `targetEPId` erzeugt `400` mit Titel `Missing Parameter`. Gleiche Quell-/Zielwerte ergeben `400` mit Titel `Incorrect field value` und Detail `External profile ids can't be same.`. Nicht numerische Quell-/Zielwerte verursachen einen Eingabefehler. fehlerhafte Benutzer-IDs können zu einer generischen Antwort auf einen Eingabefehler führen.

Ein Benutzer außerhalb des Quellprofils, ein fehlendes Profil, der Quellprofil-Manager oder eine unzureichende Zielkapazität können die Verschiebung ablehnen. Die entsprechenden Prüfungen und Besitzer finden Sie im Abschnitt [Fehlerbehebung](#troubleshoot-errors).

Verschieben ist kein harmloses Verzeichnis-Label-Update: Teilnehmerstatus, Berichtsbeziehungen, Standardprofile/Gruppenwerte und Benachrichtigungen können sich ändern. Wenn die Antwort unterbrochen wird, überprüfen Sie sowohl die Mitgliedschaften als auch den Benutzer, bevor Sie den Zug erneut senden.

## Verwandte Ressourcen und Einführung

### Unterstützung nach Vorgang und Rolle einbeziehen

Die sieben Registrierungsprofilvorgänge erweitern `include` nicht. Ein externes Profil verfügt über keine Beziehungen, die erweitert werden können. Eine Memberantwort mit Benutzerverknüpfung fügt dem Memberendpunkt oder seinem Erstellungsvorgang keine Include-Unterstützung hinzu.

| Vorgang | Teilnehmerkontext | Support für Admin Include | Unterstützte Methode zum Abrufen zugehöriger Informationen |
| --- | --- | --- | --- |
| `GET /externalProfiles` | Nicht unterstützt | Keine Erweiterung | Profilattribute lesen; Verwenden des Endpunkts eines separaten Members für Benutzer |
| `POST /externalProfiles` | Nicht unterstützt | Keine Erweiterung | Zurückgegebene Profil-ID lesen |
| `GET /externalProfiles/{id}` | Nicht unterstützt | Keine Erweiterung | Profileinstellungen lesen und separate Member-/Benutzer-API-Lesevorgänge verwenden |
| `PATCH /externalProfiles/{id}` | Nicht unterstützt | Keine Erweiterung | Aktualisiertes Profil und betroffene Benutzer separat in einer GET anzeigen |
| `GET /externalProfiles/{id}/users` | Nicht unterstützt | Keine Erweiterung | Verwenden jeder zurückgegebenen Benutzer-ID in einer autorisierten Benutzerdetailanforderung |
| `POST /externalProfiles/{id}/users` | Nicht unterstützt | Keine Erweiterung | Die Verwendung hat `data.id` in einer autorisierten Benutzerdetailanforderung zurückgegeben. |
| `POST /externalProfiles/{id}/users/{userId}` | Nicht unterstützt | Keine Erweiterung; Blankoerfolg | Gespeicherte Benutzer und Mitglieder separat lesen |

Fügen Sie `include=users`, `include=manager` oder einen verschachtelten Profilpfad nicht an diese Vorgänge an, um eine zusammengesetzte Antwort abzurufen. Das generische Vorhandensein eines Modells in der API-Referenz ändert die Endpunktunterstützung nicht.

### Exakte JSON-Tasten

| Informationen | Schlüssel zur Überprüfung |
| --- | --- |
| Primärprofil einer Detail-/Erstellungs-/Aktualisierungsantwort | `data`, mit `data.type = externalProfile` |
| Profile in einer Liste | Jedes Objekt in `data[]` |
| Profileinstellungen | `data.attributes` oder `data[index].attributes` |
| Profil-Manager-E-Mail | `data.attributes.managerEmail` es handelt sich nicht um eine Beziehung zur Identifizierung des Benutzers |
| Benutzer in einer Liste von Profilmitgliedern | Jedes Objekt in `data[]` mit `type = user` |
| Neu erstellter Teilnehmer | `data`, mit `data.type = user` |
| Teilnehmermanager-Identifizierung | `data.relationships.manager.data` oder der entsprechende Pfad für jedes Listenelement |
| Identifizierung des Teilnehmerkontos | `data.relationships.account.data` oder der entsprechende Pfad für jedes Listenelement |
| Erweiterte Ressourcen einer unterstützenden Benutzer-API umfassen: | `included[]` auf oberster Ebene, mit Entsprechung sowohl `type` als auch `id` |

Ein Verknüpfungsobjekt wie `{"type":"user","id":"74001"}` ist kein vollständiger Managerdatensatz. Eine fehlende Verknüpfung ist keine Berechtigung, eine zu erfinden, und ein fehlendes `included`-Array ist für diese Familienendpunkte normal.

### Mit dem Aufruf &quot;profile-member&quot; beginnen

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users?filter.userStates=ACTIVE&page[limit]=10
Authorization: Bearer <admin-read-token>
```

Lesen Sie die `id`-Elemente der einzelnen Mitglieder. Wenn vorhanden, befindet sich ein Manager-Link bei `data[index].relationships.manager.data`, nicht bei `attributes.manager` und nicht in einem generischen `model`-Feld.

Die folgenden Erweiterungsbeispiele verwenden die **separate Benutzer-API**, keinen Endpunkt für ein Registrierungsprofil. Sie verwenden einen autorisierten `admin:read`-Kontext. Die Benutzerdetails verfügen auch über einen separat autorisierten Lesevorgang für Teilnehmer, aber die Sichtbarkeitsregeln machen die Endpunkte der Profilmitglieder für Teilnehmer nicht barrierefrei.

### Benutzer ohne Include lesen

Verwenden Sie die Benutzer-ID, die von der Mitgliederliste oder -erstellung zurückgegeben wird:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/74002
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": {
    "id": "74002",
    "type": "user",
    "attributes": {"name": "Jordan Lee"},
    "relationships": {
      "account": {
        "data": {"id": "1001", "type": "account"}
      },
      "manager": {
        "data": {"id": "74001", "type": "user"}
      }
    }
  }
}
```

Diese klare Antwort liefert Verknüpfungen, nicht die Attribute des vollständigen Managers. Verwenden Sie für den nächsten Schritt denselben Benutzer-/Kontokontext.

### Eine unterstützte Benutzer-API-Beziehung hinzufügen

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/74002?include=manager
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": {
    "id": "74002",
    "type": "user",
    "attributes": {"name": "Jordan Lee"},
    "relationships": {
      "manager": {
        "data": {"id": "74001", "type": "user"}
      }
    }
  },
  "included": [
    {
      "id": "74001",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "email": "casey.chen@example.com"
      }
    }
  ]
}
```

1. Lesen Sie `data.relationships.manager.data.type` und `.id`.
2. Suchen Sie das Objekt in `included[]` mit **beiden** `type = user` und `id = 74001`. Die Arrayposition ist nicht die Beziehung.
3. Lesen Sie die `attributes.name` des übereinstimmenden Objekts, und `attributes.email` ist zulässig. Suchen Sie nicht nach Managerattributen innerhalb des Verknüpfungsobjekts.
4. Wenn das gesamte zugehörige Objekt nicht verfügbar ist, behandeln Sie die Verknüpfung als ungelöst. Erstellen Sie keinen Namen, keine E-Mail oder keine Kontomitgliedschaft.

### Hinzufügen einer anderen Beziehung oder eines verschachtelten Benutzer-API-Pfads

So fordern Sie das Benutzerkonto auch über diesen unterstützenden Endpunkt an:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/74002?include=manager,account
Authorization: Bearer <admin-read-token>
```

Beheben Sie den Konto-Link separat: Übereinstimmung mit `relationships.account.data.type = account` und der zurückgegebenen ID, z. B. `1001`, mit einem `included[]`-Objekt vom Typ `account` mit dieser ID. Stimmen Sie nicht ausschließlich nach ID überein oder erwarten Sie das Kontoobjekt im Managerobjekt.

Wenn der zurückgegebene Manager selbst eine Beziehung zu einem autorisierten Manager hat, kann der Pfad zur Benutzer-API erweitert werden:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/74002?include=manager,manager.manager
Authorization: Bearer <admin-read-token>
```

Die zweite Manager-ID stammt aus dem eigenen `relationships.manager.data` des ersten Managers. Es wird nicht aus `74001` berechnet. Alle erweiterten Ressourcen verbleiben im flachen Array der obersten Ebene `included[]`. Beenden, wenn kein übergeordneter Manager zurückgegeben wird; Ein gültiger Include-Pfad erstellt keine Berichtsbeziehung und überschreibt keine Berechtigungen.

Beziehungsnamen in Pfaden verwenden: Komma bedeutet einen anderen angeforderten Pfad; Punkt bedeutet, der nächsten Beziehung zu folgen. `data.relationships.manager`, `manager.attributes.name` und `included.manager` sind JSON-Navigationsausdrücke, keine Einschlusspfade.

### Feste Ressourcentypen und fehlende Daten

Diese Profil-/Mitgliederstammdaten haben keine polymorphe `model`-Beziehung. `externalProfile` ist der Profiltyp. Ein Mitglied ist `user`. Die Managerverknüpfung eines Benutzers ist `user`. Die Kontoverknüpfung ist `account`. Kopieren Sie `include=model`, `modelType` oder eine Lernobjekt-Include-Kette nicht aus einer anderen API-Familie.

Das Fehlen, Null, eine leere Verknüpfung, eine ungelöste verwandte Ressource und ein nicht vorhandenes primäres Objekt sind unterschiedliche Fälle. Die Berechtigungen der unterstützenden Benutzer-API und die Feldsichtbarkeit gelten weiterhin. Das Anfordern zugehöriger Daten ist keine Autorisierung zum öffentlichen leg personenbezogener Daten oder ein Nachweis der E-Mail-Verifizierung, der Teilnehmeranmeldung, des Kursabschlusses oder einer verdienten Leistung.

## Fehlerbehebung

### Lesen Sie den HTTP-Status und die Fehlerinformationen zusammen

Eine Antwort zur Eingabevalidierung kann `status`, `title` und `source.info` der obersten Ebene verwenden. Beispiel:

```json
{
  "status": "BAD_REQUEST",
  "title": "Incorrect field value",
  "source": {
    "info": "seatLimit must be greater than 0"
  }
}
```

Der HTTP-Status für dieses Beispiel ist `400`. Ein JSON `status`-Wert ist kein Ersatz für die Überprüfung des HTTP-Status. Nicht jeder Fehler hat ein aufgefülltes Detail, `code` oder `errorId`. Sie benötigen keinen festen `meta.error`-Umschlag oder verwenden interne Fehlernamen als universelle Antwortcodes. Speichern Sie Token, persönliche Daten, Registrierungslinks und Diagnoseinformationen aus freigegebenen Protokollen.

In den Tabellen werden lokale Eingabefehler, Registrierungsfehler und andere Profil-/Verschiebungsfehler unterschieden. Eine Geschäftsregelablehnung kann `500` oder `412` verwenden, nicht nur `400`. Geben Sie einen Schreibvorgang nicht automatisch wieder, da der Status wie ein Serverfehler aussieht.

Stellen Sie zunächst bei fehlgeschlagenen Schreibvorgängen fest, ob die beabsichtigte Änderung bereits erfolgt ist. Dies ist besonders wichtig für die Benutzererstellung, Änderungen am Profil-Manager und für Verschiebungen.

### Fehler bei der Anforderung und Autorisierung

| HTTP und title | Detail oder Bedingung | Betrifft | Fehlerbehebung und Eigentümer bestellt |
| --- | --- | --- | --- |
| `401` / `Unauthorized Access` | Der Aufrufer verfügt nicht über den erforderlichen Administratorkontext. | Alle sieben Vorgänge | &#x200B;1. Entwickler: Kontobereich und Token-Kontext zu bestätigen. 2. Integrationsadministrator: **Anwendungen** und die erforderliche Admin OAuth-Zuweisung überprüfen das richtige Token abzurufen. 3. Versuchen Sie nicht, dies durch eine Autorenrolle oder durch Ändern von **Rolle auswählen** allein zu beheben. |
| `400` / `Missing Parameter` | Der erforderliche Abfrageparameter &quot;`targetEPId`&quot; fehlt. | Verschieben | &#x200B;1. Entwickler: &quot;`targetEPId`&quot; mithilfe einer Ziel-ID aus der Profilliste in die Abfragezeichenfolge einfügen. 2. Entfernen Sie einen versuchten JSON-Body-Ersatz. 3. Keine Änderung der Administrator-/Autoren-Benutzeroberfläche behebt einen fehlenden Abfrageparameter. |
| `400` / `Data object missing` | Das äußere `data`-Objekt ist nicht vorhanden. | JSON-body schreibt | &#x200B;1. Entwickler: den vollständigen `data`-Wrapper des Endpunkts verwenden. 2. Behalten Sie die richtigen `data.type` und erforderlichen Attribute bei. 3. Für diesen Formatfehler ist keine Änderung der Benutzeroberfläche des Administrators/Autors erforderlich. |
| `400` / `Field Missing` | Das Detail identifiziert ein fehlendes erforderliches Feld, z. B. `name`, `email`, `expiry`, `seatLimit` oder PATCH `id`. | JSON-body schreibt | &#x200B;1. Entwickler: die Tabelle required-field für diesen speziellen Vorgang verwenden. 2. Fügen Sie alle erforderlichen Felder mit dem richtigen JSON-Typ hinzu. 3. Keine Änderung der Benutzeroberfläche des Administrators/Autors ersetzt ein fehlendes Anfragefeld. |
| `400` / `Field Type incorrect` | Ein Attribut hat den falschen JSON-Typ. | JSON-body schreibt | &#x200B;1. Entwickler: Zahlen für Ganzzahlen und true/false für Booleans verwenden. 2. Verwenden Sie Arrays/Objekte nur dort, wo sie in der Feldtabelle angegeben sind. 3. Keine Änderung der Benutzeroberfläche des Administrators/Autors korrigiert eine zitierte Zahl oder einen falsch formatierten Feldtyp. |
| `400` / `Field Type incorrect` | Details identifiziert `filter.userStates` und die zulässigen Werte. | Mitgliederliste | &#x200B;1. Entwickler: Senden Sie nur die Großbuchstaben &quot;`ACTIVE`&quot;, &quot;`DELETED`&quot; oder &quot;`SUSPENDED`&quot;, die je nach Bedarf durch Kommas getrennt sind. 2. Lassen Sie den Filter aus, um alle drei Status anzufordern. 3. Administrator: Verwenden Sie **Benutzer > Extern > Verwendete Lizenzen** nur, um den beabsichtigten Teilnehmerstatus zu bestätigen, nicht um die Abfragesyntax zu ändern. |
| `400` / `Bad request. Check url, params and headers` | Eingabe negativer Seitenumbrüche | Die beiden Listen | &#x200B;1. Entwickler: &quot;`page[offset]`&quot; auf null oder eine positive Ganzzahl festgelegt und eine positive Scanseitengröße verwendet. 2. Behalten Sie beim Scannen die gleichen Filter/Seitengrößen bei. 3. Keine Benutzeroberflächeneinstellung für Administrator/Autor überschreibt die Validierung der Paginierungseingabe. |
| `400` / `Page limit exceeded` | Detail ist die anwendbare Obergrenze, `100` ohne `include` oder `10` mit nicht leeren `include` | Die beiden Listen | &#x200B;1. Entwickler: mit `page[limit]=10` beginnen. 2. Entfernen Sie `include`, wodurch diese Endpunkte nicht erweitert werden. 3. Verwenden Sie höchstens `100` für eine Anforderung einer Nicht-Include-Liste. keine Modifikation der Benutzeroberfläche für Administratoren/Autoren erforderlich. |
| `400` / `Incorrect field value` | Bei einer angegebenen Profil-, Quell- oder Ziel-ID schlägt die Prüfung der numerischen ID fehl. | Profildetail/PATCH/Mitgliederanrufe und Verschieben | &#x200B;1. Entwickler: Ersetzen Sie den Wert durch das exakt zurückgegebene Profil &quot;`data.id`&quot;. 2. Administrator: Bestätigen Sie das gewünschte Profil in **Benutzer > Extern**, wenn eine ID falsch ausgewählt wurde. 3. Leiten Sie es nicht von einem Namen, einem Zugriffsschlüssel oder einer Benutzer-ID ab. |
| `400` / `Invalid format supplied for attributes/body, please check your input payload` | JSON-Text kann nicht gelesen werden | JSON-body schreibt | &#x200B;1. Entwickler: Überprüfen Sie die gültige JSON-Syntax, die Objektstruktur und den erforderlichen Inhaltstyp. 2. Verwenden Sie ein vollständiges Beispiel, anstatt Alternativen zu verketten. 3. Keine Änderungen der Administrator-/Autoren-Benutzeroberfläche korrigieren ungültiges JSON. |
| `400` / `Unsupported Media Types` | Die Aushandlung des Inhaltstyps für Anforderung/Antwort schlägt fehl. | Anforderungen mit inkompatiblen Headern | &#x200B;1. Entwickler: Verwenden Sie die Kopfzeile &quot;Akzeptieren&quot; in Abschnitt 4. 2. Verwenden Sie für JSON-Textkörper auch den demonstrierten Content-Type. 3. Ändern Sie nicht die Konto- oder Autoreneinstellungen, um Überschriften zu korrigieren. |
| `400` / `Method Not Supported` | Die Methode wird für den angeforderten Pfad nicht unterstützt | Falsche Kombination aus Methode und Pfad | &#x200B;1. Entwickler: eine der sieben exakten Methoden-Pfad-Kombinationen verwenden. 2. Ziehen Sie kein öffentliches DELETE oder eine Profilbenutzer-Detailansicht-GET. 3. Administrator: die unterstützte UI-Aufgabe verwenden, wenn sich diese Aufgabe außerhalb dieser API-Familie befindet. |
| `400` / `Generic Error. Check your input.` | Ungültige Nummernkonvertierung, falsche Textform oder ein anderer generischer Anforderungsfehler | Anforderungen mit ungültiger Eingabe | &#x200B;1. Entwickler: die Anforderung auf die dokumentierte Pfad-/Abfrage-/Körperform reduzieren und IDs durch zurückgegebene Werte ersetzen. 2. Überprüfen Sie die Nummerntypen und `data.type`. Lesen Sie das Ziel, bevor Sie einen Schreibvorgang wiederholen. 3. Es gibt keinen allgemeinen Schalter in der Benutzeroberfläche des Administrators/Autors, der fehlerhafte Eingaben repariert. |

Bei einem fehlenden oder abgelaufenen Token sollte der Integrationsadministrator den unterstützten Anwendungs-/Token-Workflow verwenden. Gehen Sie nicht davon aus, dass jeder Authentifizierungsfehler den gleichen JSON-Text wie im obigen Beispiel für die Rollenüberprüfung aufweist.

### Validierung des Profilwerts

Diese Zeilen decken die Profilerstellung ab und die Werte, die beim PATCH des Profils überprüft wurden. Auf dem PATCH wird der aktuelle Wert beibehalten, wenn für `name`, `managerEmail` und `expiry` keine oder keine Zeichenfolgen angegeben wurden. Die leeren Zeichenfolgen unten beschreiben die Erstellung, nicht eine Möglichkeit, diese PATCH-Felder zu löschen. Der genaue Wortlaut der zurückgegebenen Nachricht wird beibehalten, einschließlich der Schreibweise in der Meldung für die numerische Lizenz.

| HTTP und title | Genaues Detail oder Bedingung | Fehlerbehebung und Eigentümer bestellt |
| --- | --- | --- |
| `400` / `Bad request. Check url, params and headers` | `profile name can not be left empty` | &#x200B;1. Entwickler: Geben Sie einen aussagekräftigen zugeschnittenen Namen an. 2. Administrator: Bestätigen Sie den gewünschten Profilnamen unter **Benutzer > Extern**. |
| `400` / `Bad request. Check url, params and headers` | `Maximum number of characters allowed in the profile name is 25` | &#x200B;1. Entwickler: den angegebenen Namen auf höchstens 25 Zeichen verkürzen. 2. Administrator: Genehmigen Sie den Namen und überprüfen Sie **Benutzer > Extern** auf ein Duplikat, bevor Sie erneut senden. |
| `400` / `Bad request. Check url, params and headers` | `manager email id can not be left empty` | &#x200B;1. Entwickler: Geben Sie die gewünschte nicht leere E-Mail an. 2. Administrator: Überprüfen Sie die Profilmanager-E-Mail in **Benutzer > Extern**. für eine Änderung ein berechtigtes vorhandenes aktives Mitglied aus. |
| `400` / `Bad request. Check url, params and headers` | `Email id provided is not correct` | &#x200B;1. Entwickler: Korrigieren Sie die E-Mail-Syntax und entfernen Sie unerwünschte Leerzeichen. 2. Administrator: die E-Mail-Adresse des Managers in den Profileinstellungen bestätigen; Ein Autor kann die E-Mail-Syntax nicht überschreiben. |
| `400` / `Incorrect field value` | `Only ISO-8601 date format is allowed e.g. (2032-12-31T18:29:59.999Z)` | &#x200B;1. Entwickler: Senden Sie ein echtes Datum in der angezeigten Zeitstempelform, z. B. `2028-12-31T18:29:59.000Z`. 2. Administrator: den beabsichtigten Ablauf in den externen Profileinstellungen zu genehmigen. |
| `400` / `Bad request. Check url, params and headers` | `Selected Date must be greater than the present date.` | &#x200B;1. Entwickler: den angegebenen Ablauftermin durch einen zukünftigen Wert ersetzen. 2. Administrator: Überprüfen Sie das Registrierungsfenster des Profils in **Benutzer > Extern**. |
| `400` / `Bad request. Check url, params and headers` | `Selected Date can not be greater than 2032-12-31T18:29:59.999Z` | &#x200B;1. Entwickler: einen Wert genau vor diesem Zeitstempel auswählen; Gleichheit wird ebenfalls abgelehnt. 2. Administrator: einen Ablauf im unterstützten Fenster in den Profileinstellungen zu genehmigen. |
| `400` / `Incorrect field value` | `seatLimit must be a valid numeber` | &#x200B;1. Entwickler: eine vollständige JSON-Nummer im zulässigen Bereich verwenden; Bei negativen Werten schlägt diese Prüfung ebenfalls fehl. 2. Administrator: Bestätigen Sie die beabsichtigte Zuweisung in **Benutzer > Extern**. |
| `400` / `Incorrect field value` | `seatLimit must be greater than 0` | &#x200B;1. Entwickler: Ersetzen Sie Null durch einen genehmigten Wert zwischen `1` und `99998`. 2. Administrator: Überprüfen von Profilsitzen und **Verwendete Lizenzen**. |
| `400` / `Incorrect field value` | `seatLimit must be less than 99999` | &#x200B;1. Entwickler: maximal `99998` verwenden. 2. Administrator: Überprüfen Sie die Zuweisung und alle Kapazitätseinschränkungen auf Kontoebene, bevor Sie die Änderung genehmigen. |
| `400` / `Bad request. Check url, params and headers` | `id can not be left empty` | &#x200B;1. Entwickler: die exakte, nicht leere Profil-ID verwenden, die von list/create zurückgegeben wird. 2. Administrator: Bestätigen Sie den beabsichtigten Datensatz in **Benutzer > Extern**; ersetzen Sie keinen Profilnamen. |
| `400` / `Creation failed. Check inputs.` | Bei der Profilerstellung wurde nicht die erwartete erstellte Ressource zurückgegeben. | &#x200B;1. Entwickler: Lesen Sie vor der Wiedergabe die Profilliste des Kontos nach dem gewünschten Namen. 2. Administrator: Überprüfen Sie **Benutzer > Extern** und die Erstellungseinstellungen. 3. Eskalieren Sie einen wiederholten Fehler mit geschwärzten Anforderungs-/Statusinformationen. |

Ein ungültiger numerischer JSON-Wert kann als `Field Type incorrect` zurückgewiesen werden, bevor die sitzspezifischen numerischen Prüfungen durchgeführt werden. Ein fehlender erforderlicher Erstellungswert kann als `Field Missing` abgelehnt werden, bevor der Wert überprüft wird. Hängen Sie nicht nur von einer Nachricht für jede ungültige Eingabe ab.

### Fehler bei der Erstellung externer Benutzer

Die folgenden Registrierungsnachrichten gelten für `POST /externalProfiles/{id}/users`. Wenden Sie ihre Status-/Nachrichtenzuordnung nicht wahllos auf Profil-PATCH oder -Verschiebungen an.

| HTTP und title | Genaues Detail oder Bedingung | Fehlerbehebung und Eigentümer bestellt |
| --- | --- | --- |
| `400` / `Field Unexpected` | `UserID should not be populated while creating the object.` | &#x200B;1. Entwickler: `data.id`; entfernen Dieser Aufruf erstellt einen neuen Benutzer. 2. Rufen Sie für einen vorhandenen externen Benutzer dessen ID aus der Liste der Quellmember ab, und verwenden Sie bei Bedarf den Arbeitsablauf zum Verschieben. 3. Administrator: Bestätigen Sie die Quellmitgliedschaft unter **Benutzer > Extern > Verwendete Lizenzen**. |
| `400` / `Field Unexpected` | `Manager details should not be populated while creating the object.` | &#x200B;1. Entwickler: `attributes.manager` entfernen und keine irreguläre Managerbeziehung senden. 2. Administrator: die Manager-E-Mail-Adresse und das Abonnement des externen Profils überprüfen; den Workflow für die Änderung des zuständigen Profil-Managers verwenden, falls erforderlich. |
| `400` / `Incorrect field value` | `UserType should be EXTERNAL only.` | &#x200B;1. Entwickler: exakte `EXTERNAL` verwenden oder das Feld auslassen, um seinen Standardwert zu verwenden. 2. Administrator: Bestätigen Sie, dass es sich um eine externe Registrierungsaufgabe unter **Benutzer > Extern** handelt, nicht um die Erstellung interner Benutzer. |
| `400` / `Incorrect field value` | `UserState should be ACTIVE only.` | &#x200B;1. Entwickler: `ACTIVE` verwenden oder den Status auslassen. 2. Administrator: die unterstützten Lebenszyklussteuerelemente für andere Status verwenden; Dieses Erstellungsfeld ist keine Umgehung des Zustandsmanagements. |
| `400` / `Incorrect field value` | `User name cannot be set to empty or only spaces.` | &#x200B;1. Entwickler: Geben Sie den genehmigten nicht leeren Teilnehmernamen an. 2. Keine Änderung der Benutzerberechtigung für Administrator/Autor behebt einen leeren Anforderungswert. |
| `400` / `Incorrect field value` | `Email of the user is invalid.` | &#x200B;1. Entwickler: die E-Mail-Syntax und den unbeabsichtigten Leerraum zu korrigieren. 2. Administrator: die beabsichtigte Identität bestätigen; Eine Autoreneinstellung kann die E-Mail-Validierung nicht überschreiben. |
| `400` / `Incorrect field value` | `User uuid cannot be set to empty or only spaces.` | &#x200B;1. Entwickler und Eigentümer der Identität: Verwenden Sie den beabsichtigten nicht leeren eindeutigen Wert. 2. Administrator: Bestätigen Sie die Anforderungen an die Kontoidentität und den gewünschten Teilnehmer/das gewünschte Profil, bevor Sie es erneut versuchen. |
| `400` / `Bad request. Check url, params and headers` | `UUID is missing` | &#x200B;1. Entwickler: die Körpervariante der eindeutigen Identifizierung und den genehmigten Wert des Identitätssystems verwenden. 2. Administrator: die Anforderungen an die eindeutige Identifizierung des Zielkontos und das beabsichtigte externe Profil bestätigen. 3. Erfinden Sie keine numerische ALM-Benutzer-ID und deaktivieren Sie keine Identitätsanforderungen, um einen Beispieltext wiederzuverwenden. |
| `400` / `Bad request. Check url, params and headers` | `User with this email-id is already registered` | &#x200B;1. Entwickler: die relevanten autorisierten Benutzer-/Mitgliederergebnisse nach der vorhandenen Identität durchsuchen. 2. Administrator: Überprüfen Sie **Benutzer > Extern**, **Benutzer > Intern** und **Benutzer > Benutzerbereinigung**, falls zutreffend. 3. Verwenden Sie den genehmigten Bestandskunden-, Verschiebe- oder Wiederherstellungsprozess. die E-Mail-Adresse einer echten Person nicht automatisch umbenennen. |
| `400` / `Bad request. Check url, params and headers` | `User is already registered` | &#x200B;1. Entwickler und Eigentümer der Identität: Überprüfen Sie, ob die angegebene eindeutige Identifizierung bereits einem Benutzer gehört. 2. Administrator: Überprüfen Sie den gewünschten Teilnehmer und das Konto, anstatt eine zweite Identität zu erstellen. 3. Stimmen Sie eine zuvor unterbrochene Erstellung ab, bevor Sie es erneut versuchen. |
| `400` / `Bad request. Check url, params and headers` | `email-id provided is invalid` | &#x200B;1. Entwickler: E-Mail-Format überprüfen. 2. Administrator: Überprüfen Sie **Benutzer > Extern > Profileinstellungen > Erweiterte Einstellungen** und die Liste der zulässigen Domänen. 3. Verwenden Sie eine genehmigte Domäne oder korrigieren Sie absichtlich die Profileinschränkung. Die Formulierung kann entweder eine schlechte Syntax oder eine unzulässige Domäne darstellen. |
| `400` / `Bad request. Check url, params and headers` | `External profile id is invalid` | &#x200B;1. Entwickler: erkennt das Profil mit `GET /externalProfiles` und GET der zurückgegebenen ID erneut. 2. Administrator: bestätigen Sie dieses Profil unter **Benutzer > Extern** im beabsichtigten Konto. |
| `400` / `Bad request. Check url, params and headers` | `Given external profile is disabled` | &#x200B;1. Entwickler: Lesen Sie &quot;`enabled`&quot;, bevor Sie erneut senden. 2. Administrator: Überprüfen Sie den Profilstatus in **Benutzer > Extern**, und aktivieren Sie die Option nur, wenn sie genehmigt wurde. 3. Ersetzen Sie `state=ACTIVE` nicht im Benutzertext, um ein deaktiviertes Profil zu überschreiben. |
| `400` / `Bad request. Check url, params and headers` | `Given external profile is paused` | &#x200B;1. Entwickler: den Pausenstatus des Profils zu lesen. 2. Administrator: Überprüfen Sie **Benutzer > Extern > Aktionen > Fortsetzen** und setzen Sie die Registrierung nur dann fort, wenn dies beabsichtigt ist. 3. Lassen Sie den Status &quot;Aktiviert&quot; und &quot;Anhalten&quot; als separate Prüfungen erhalten. |
| `400` / `Bad request. Check url, params and headers` | `External profile is expired` | &#x200B;1. Entwickler: GET des Profils und Überprüfen des Ablaufs und des aktuellen Status. 2. Administrator: Genehmigen Sie eine beliebige Erweiterung in **Benutzer > Extern**. 3. Deaktivierte/ausgesetzte Ergebnisse separat überprüfen; Eine Verlängerung des Datums allein führt nicht zu einer erneuten Aktivierung der Benutzer. |
| `400` / `Bad request. Check url, params and headers` | `Seat limit for the given external profile is exceeded` | &#x200B;1. Entwickler: Vergleichen Sie die aktive Anzahl mit der Profilsitzanzahl. 2. Administrator: Überprüfen Sie **Benutzer > Extern > Verwendete Lizenzen** und genehmigen Sie die Kapazität für ein anderes beabsichtigtes Profil. 3. Wiederholen Sie die Erstellung nicht mehrmals, um sich um eine Lizenz zu bewerben. |
| `400` / `Bad request. Check url, params and headers` | `Account is locked` | &#x200B;1. Entwickler: Bestätigen Sie das beabsichtigte Konto und beenden Sie die wiederholte Benutzererstellung. 2. Administrator: die Verfügbarkeit des Kontos zu bestätigen und sich mit dem Adobe-Support abzustimmen, wenn der Kontozugriff Unterstützung benötigt. 3. Keine Autoreneinstellung oder kein JSON-Feld entsperrt das Konto. |

Die E-Mail-Verifizierung ist ein separater Arbeitsablauf und kein Fehler, der durch erneutes Senden der Benutzererstellung umgangen werden muss. Wenn eine Überprüfung erforderlich ist, sollte der Administrator die konfigurierte Einstellung überprüfen und der Teilnehmer sollte die Benachrichtigung zur genehmigten Überprüfung befolgen.

### Fehler beim PATCH und Verschieben von Profilen

| HTTP und title | Detail oder Bedingung | Betrifft | Fehlerbehebung und Eigentümer bestellt |
| --- | --- | --- | --- |
| `400` / `Bad request. Check url, params and headers` | `Incorrect id supplied in the body` | PATCH | &#x200B;1. Entwickler: &quot;`data.id`&quot; entspricht der Pfadprofil-ID, wobei das aktuelle GET-Ergebnis verwendet wird. 2. Administrator: Bestätigen Sie das gewünschte Profil in **Benutzer > Extern** vor einem neuen Schreibvorgang. |
| `400` / `Bad request. Check url, params and headers` | `accessKey can not be updated` | PATCH | &#x200B;1. Entwickler: entfernen Sie den Zugriffsschlüssel aus der Änderung oder behalten Sie den exakten aktuellen Schlüssel bei, wenn er enthalten ist. 2. Administrator: Überprüfen Sie die vorhandene Registrierungs-URL. Dieser Vorgang ermöglicht keine Schlüsselrotation. |
| `400` / `Bad request. Check url, params and headers` | `Given Email does not belong to a valid user for the given external profile` | Manageränderung | &#x200B;1. Entwickler: aktive Mitglieder desselben Profils zu erhalten und die E-Mail-Adresse des gewünschten Mitglieds zu verwenden. 2. Administrator: die Mitgliedschaft und den Profilstatus über **Benutzer > Extern > Verwendete Lizenzen** bestätigen. 3. Verwenden Sie keine neue willkürliche E-Mail als Manageränderung. |
| `400` / `Bad request. Check url, params and headers` | Ein gemeldetes Detail kann `User with email id morgan.patel@example.com has a cyclic dependency and hence managerEmail can not be updated` lesen. die E-Mail veranschaulicht | Manageränderung | &#x200B;1. Entwickler: Lesen Sie das Profil erneut, um den aktuellen Manager nach der fehlgeschlagenen Anforderung einzurichten. 2. Administrator: die vorgeschlagenen Verwalter- und Berichtspflichten zu überprüfen; Wählen Sie eine gültige Anordnung ohne Zyklus. 3. Behalten Sie die Bild-/Inaktivitätseinstellungen für die korrigierte Anforderung bei. |
| `400` / `An internal error occurred` | Manageränderung wurde während der zugehörigen Managerverarbeitung abgelehnt | Manageränderung | &#x200B;1. Entwickler: Ändern Sie die Profileinstellungen, bevor Sie den Vorgang wiederholen. 2. Administrator: bestätigen, dass sie aktiviert ist und der vorgeschlagene Manager ein aktives Mitglied ist; Überprüfen Sie die Berichtsbeziehungen in den Teilnehmerdetails. 3. Eskalieren Sie einen wiederholten Fehler mit geschwärzten Vorgangsinformationen. |
| `400` / `Bad request. Check url, params and headers` | `Updation failed` | PATCH | &#x200B;1. Entwickler: Lesen Sie die aktuellen Profileinstellungen und vergleichen Sie sie mit der gewünschten Änderung. 2. Administrator: Überprüfen Sie dasselbe Profil und die betroffenen Mitglieder in **Benutzer > Extern**. 3. Gehen Sie nicht davon aus, dass die managerbezogene Arbeit zurückgesetzt wird. |
| `400` / `Incorrect field value` | `External profile ids can't be same.` | Verschieben | &#x200B;1. Entwickler: unterschiedliche Quell- und Ziel-IDs aus der Profilliste verwenden. 2. Administrator: Bestätigen Sie das gewünschte Zielprofil in **Benutzer > Extern**. |
| `400` / `Bad request. Check url, params and headers` | Benutzer gehört nicht zum angegebenen Quellprofil | Verschieben | &#x200B;1. Entwickler: die aktuelle Quell- und Zielmitgliedsliste mit der zurückgegebenen Benutzer-ID überprüfen. 2. Administrator: bestätigen Sie das aktuelle Profil des Teilnehmers über **Benutzer > Extern > Verwendete Lizenzen**. 3. Wenn ein früherer Zug abgeschlossen wurde, spielen Sie ihn nicht gegen die alte Quelle ab. |
| `412` / `An internal error occurred` | Der ausgewählte Teilnehmer ist der Quellprofil-Manager. | Verschieben | &#x200B;1. Entwickler: Beenden Sie den Umzug und identifizieren Sie den aktuellen Manager anhand der Profil-/Elementdaten. 2. Administrator: einen genehmigten Arbeitsablauf zur Managerneuzuweisung verwenden, wenn ein späterer Wechsel erforderlich ist. 3. Überprüfen Sie erneut die Mitgliedschaft und die Kapazitäten, bevor Sie einen separaten Schritt unternehmen. |
| `500` / `An internal error occurred` | Doppelter Profilname bei der Profilerstellung oder -aktualisierung | Profil erstellen/PATCH | &#x200B;1. Entwickler: Lesen Sie die Profilliste erneut, um alle vorherigen Versuche abzugleichen. 2. Administrator: Überprüfen Sie die Namen in **Benutzer > Extern**, und wählen Sie einen genehmigten eindeutigen Namen aus. 3. Geben Sie den Schreibvorgang nicht wiederholt als vorübergehenden Fehlerwiederholungsversuch wieder. |
| `500` / `An internal error occurred` | Die Profilerstellung überschreitet die Überprüfung der Kontositzzuweisung. | Profil erstellen | &#x200B;1. Entwickler: die beabsichtigte Zuweisung beibehalten und automatische Wiederholungen stoppen. 2. Administrator: die bestehenden Profilzuordnungen und die Kontenkapazität zu überprüfen. 3. Passen Sie dies nur mit Genehmigung an oder bitten Sie um Kontounterstützung. eine höhere unterstützte Kontobergrenze nicht schätzen. |
| `500` / `An internal error occurred` | Aktualisierung des Status &quot;Profil aktiviert&quot; ist blockiert, während eine andere Profilaktualisierung ausgeführt wird | PATCH | &#x200B;1. Entwickler: Aktuelles Profil wird GET, und der angeforderte Status wird abgeglichen. 2. Administrator: Überprüfen Sie das Profil und die laufenden Aktivitäten in **Benutzer > Extern**. 3. Wiederholen Sie den Vorgang erst, nachdem die laufende Änderung behoben und der beabsichtigte Zustand bestätigt wurde. |
| `500` / `An internal error occurred` | Das Zielprofil ist nicht ausreichend für den Umzug geeignet. | Verschieben | &#x200B;1. Entwickler: GET des Ziels und Zählen der aktiven Benutzer sowie der ausgesetzten Benutzer über die Mitgliederliste. 2. Administrator: Überprüfen Sie das Ziel **Verwendete Lizenzen** und die Sitzzuweisung. 3. Genehmigen Sie die Kapazität oder ein anderes Ziel und überprüfen Sie dann die Quellmitgliedschaft erneut, bevor Sie erneut senden. |
| `500` / `An internal error occurred` | Zielprofil kann während des Verschiebens nicht gefunden werden | Verschieben | &#x200B;1. Entwickler: erkennt und GET beide Profil-IDs im beabsichtigten Konto. 2. Administrator: Bestätigen Sie das Ziel unter **Benutzer > Extern**. 3. Ersetzen Sie nicht die Profil-ID eines anderen Kontos, oder wiederholen Sie das alte Ziel blind. |

Ein generischer Titel identifiziert keine eindeutige Ursache. Die obigen Zeilen geben Bedingungen für die Überprüfung des entsprechenden Vorgangs an, nicht eine Möglichkeit, jedes `500` allein anhand seines Titels zu diagnostizieren. Bewahren Sie den aktuellen HTTP-Status und die genehmigten Anforderungsinformationen auf, wenn Sie sich an den Support wenden. Ein Autor kann die Profilmitgliedschaft, die Managereinschränkungen, die Kontokapazität oder den OAuth-Zugriff nicht außer Kraft setzen.

### Ergebnis nach einem Fehler überprüfen

| Fehlgeschlagener oder unterbrochener Vorgang | Bestellte Rückforderung |
| --- | --- |
| Profilerstellung | &#x200B;1. Entwickler: die Profilliste für den gewünschten Datensatz lesen. 2. Administrator: Name/Einstellungen in **Benutzer > Extern** bestätigen. 3. Erstellen Sie erst dann erneut, wenn Sie festgestellt haben, dass das gewünschte Profil noch nicht erstellt wurde. |
| Profil-PATCH | &#x200B;1. Entwickler: GET des Profils und Vergleichen der beabsichtigten und beibehaltenen Einstellungen. 2. Administrator: Überprüfen Sie die Effekte für Manager und Teilnehmerstatus. 3. Senden Sie nur die ausstehende genehmigte Änderung, wobei Bild-/Inaktivitätswerte beibehalten werden. |
| Benutzererstellung | &#x200B;1. Entwickler: Überprüfen Sie die Profilmitglieder und alle übereinstimmenden vorhandenen Benutzer. 2. Administrator: Überprüfen Sie die externen/internen/gelöschten Benutzerdatensätze nach Bedarf. 3. Setzen Sie den genehmigten Prozess für vorhandene Benutzer fort, anstatt automatisch eine neue Identität zu erstellen. |
| Benutzerverschiebung | &#x200B;1. Entwickler: sowohl die Mitgliedschaften als auch den Benutzer lesen. 2. Administrator: Bestätigen Sie das aktuelle Profil und den Teilnehmerstatus. 3. Wiederholen Sie den Vorgang nur, wenn der Benutzer an der Quelle bleibt und alle Verschiebungsbedingungen weiterhin erfüllt sind. |

## Wichtige Hinweise zur Verwendung

- **Ein Profil ist kein Teilnehmer.** Wenn Sie eine erstellen, werden Registrierungseinstellungen und eine URL vorbereitet. Es erstellt seinen Manager nicht als Benutzer und weist auch keine Lerninhalte zu.
- **Aktiviert und angehalten sind getrennt.** Ein neues Profil wird standardmäßig aktiviert, wenn `enabled` ausgelassen wird, aber nicht angehalten wird. Bei Bedarf können Sie das PATCH nach der Erstellung anhalten.
- **Das Ablaufdatum kann sich auf vorhandene Benutzer auswirken.** Abgelaufene Profilverarbeitung kann Profile deaktivieren und ihre Benutzer aussetzen. Verwenden Sie das Ablaufdatum nicht als Versprechen einer Beeinträchtigung durch die Registrierung.
- **Die Ablauferweiterung wird nicht erneut aktiviert.** Der Status &quot;Inspect aktiviert&quot; und die betroffenen Benutzerstatus nach der Verlängerung eines Datums.
- **PATCH behält nicht jedes ausgelassene Feld bei.** `imageUrl` und `loginRequired` beibehalten, wenn sie erhalten bleiben müssen.
- **Manageränderungen können einem späteren Fehler vorausgehen.** Zurücklesen nach einem fehlgeschlagenen PATCH; eine spätere Validierungsablehnung stellt kein Rollback her.
- **Die Anzahl hat unterschiedliche Zwecke.** `enrollmentCount` ist aktive Benutzer; Die Standardmitgliedschaft umfasst drei Zustände: die Anzahl der aktiven und ausgesetzten Benutzer zu verschieben.
- **Eine leere Memberliste ist keine Existenzüberprüfung.** Bestätigen Sie das Profil über den Detailendpunkt.
- **Zurückgegebene IDs verwenden.** Die Zeichenfolge für Auftragstitel/Profil, UUID, Registrierungsschlüssel und die numerische ALM-Benutzer-ID eines Benutzers sind nicht austauschbar.
- **Hier wird keine Einschlusserweiterung bereitgestellt.** Verwandte Benutzerinformationen gehören zu separat autorisierten Benutzer-API-Lesevorgängen.
- **Lese-/Schreibberechtigungen sind separate Berechtigungen.** Lassen Sie den Integrationsadministrator die für die Bestätigung erforderlichen Leseberechtigungen bereitstellen, nicht nur die Schreibberechtigung, die zum Senden einer Änderung verwendet wurde.
- **Der Erfolg belegt keine Teilnehmeraktivität.** Bei der Benutzererstellung werden keine verifizierten E-Mails, keine erfolgreiche Anmeldung, keine Kursregistrierung, kein Lernfortschritt oder kein Abschluss eingerichtet.

## Häufige Workflows erstellen

### Neues Partnerregistrierungsprofil vorbereiten

1. Der Administrator genehmigt die Zielgruppe, die Manager-E-Mail-Adresse, die Sitzzuweisung, das Registrierungsfenster, die zulässigen Domänen und die Überprüfungseinstellungen.
2. Die Integration listet vorhandene Profile auf und sucht nach dem gewünschten Namen.
3. Erstellen Sie das Profil mit Endpunkt 2. Verwenden Sie explizit `enabled=false`, wenn der genehmigte Workflow eine deaktivierte Einrichtungsphase aufruft.
4. `data.id` speichern und das neue Profil GET. Bestätigen Sie die tatsächlichen Standardwerte/Einstellungen. hängen nicht von einem Pausenwert ab, der nur für die Erstellung gilt.
5. Behalten Sie die aktuellen Bild-/Inaktivitätseinstellungen auf der genehmigten PATCH bei, die das Profil aktivieren oder auf andere Weise aktualisieren.
6. Der Administrator bestätigt die Einstellungen von **Benutzer > Extern** und teilt nur die aktuell zurückgegebene Registrierungs-URL mit der gewünschten Zielgruppe.

### Profilmanager und andere externe Teilnehmer erstellen

1. Lesen Sie das aktivierte, nicht angehaltene, nicht abgelaufene Profil und seine Kapazität.
2. Wenn in der Manager-E-Mail noch kein Benutzer in diesem Profil vorhanden ist, schließen Sie den Arbeitsablauf für die genehmigte Registrierung/Benutzererstellung für diese Identität ab. Durch das Erstellen eines Profils allein wurde der Manager nicht erstellt.
3. Erhalten Sie für jeden neuen Teilnehmer die genehmigten Identitätswerte und die für das Konto erforderliche eindeutige Identifizierung.
4. Senden Sie eine Anforderung zur Erstellung von Membern mit dem Typ &quot;`user`&quot;, ohne Benutzer-ID und ohne Manager-Modifikation.
5. Speichern Sie die zurückgegebene ALM &quot;`data.id`&quot;, bestätigen Sie die Mitgliedschaft und den Benutzerstatus, und überprüfen Sie die Manager-Verknüpfung über die autorisierten Benutzer-API-Lesezugriffe.
6. Folgen Sie dem konfigurierten Arbeitsablauf für die Überprüfung und Benachrichtigung. Senden Sie die Erstellung nicht erneut, um eine unvollständige Überprüfungsinteraktion zu umgehen.

### Teilnehmer in ein anderes Partnerprofil verschieben

1. Entdecken Sie Quell- und Ziel-IDs aus der Profilliste des Kontos. GET für beide Profile verwenden.
2. Entdecken Sie die Teilnehmer-ID aus der Liste der Quellmitglieder. Vergewissern Sie sich, dass der Teilnehmer nicht sein Manager ist.
3. Überprüfen Sie das Ziel &quot;Aktiv&quot; plus die ausgesetzte Mitgliedschaft anhand der Zielkapazität zusammen mit dem erwarteten Effekt &quot;Aktivierter Status&quot;.
4. Senden Sie die verschobene POST nur für Abfragen mit &quot;`targetEPId`&quot;, ohne Text.
5. Akzeptieren Sie die leere `201`-Antwort, und überprüfen Sie sowohl die Mitgliedschaften als auch den aktuellen Status/die Berichtsdetails des Benutzers.
6. Führen Sie diese Lesevorgänge nach einer unterbrochenen Antwort vor einem erneuten Versuch durch. Der Administrator bestätigt das endgültige Profil über **Verwendete Lizenzen**.

### Registrierung anhalten, ohne den profilweiten aktivierten Status zu ändern

1. GET des Profils und Beibehaltung der Bild-URL und des Inaktivitätszeitraums.
2. Der Administrator genehmigt eine Pause oder setzt den Arbeitsablauf für die externe Registrierung fort.
3. Der beabsichtigte `paused`-Wert wird zusammen mit den beibehaltenen Einstellungen PATCH. `enabled` bleibt unverändert, es sei denn, es ist eine separate Statusänderung vorgesehen.
4. GET des Profils, um die Einstellungen für `paused`, `enabled`, Bild und Inaktivität zu bestätigen.

Das Anhalten der Registrierung unterscheidet sich vom Deaktivieren eines ausgefüllten Profils, das Teilnehmer aussetzen kann.

### Verlängern eines ablaufenden oder abgelaufenen Profils

1. GET des Profils und Überprüfen des Ablaufdatums, des aktivierten Status, des Bildes, der Inaktivitätseinstellung und der aktiven/ausgesetzten Mitglieder.
2. Der Administrator genehmigt einen zukünftigen Ablauf strikt innerhalb der zulässigen Grenze.
3. PATCH des genehmigten Datums unter Beibehaltung der Einstellungen, die beibehalten werden müssen.
4. Ändern Sie die GET des Profils. Überprüfen Sie den aktivierten Status und die Teilnehmerstatus separat. Die Datumserweiterung selbst aktiviert die ausgesetzten Benutzer nicht erneut.
5. Nehmen Sie jede einzelne genehmigte Änderung des aktivierten Status absichtlich vor und überprüfen Sie dann die Ergebnisse und Benachrichtigungen der Mitglieder.

### Profilverwaltung ändern

1. Bestätigen Sie, dass das Profil aktiviert ist, und suchen Sie über die Mitgliederliste nach aktiven Mitgliedern.
2. Rufen Sie die E-Mail-Adresse des vorgeschlagenen Managers aus dem entsprechenden zurückgegebenen Benutzerdatensatz ab.
3. Der Administrator überprüft die Mitgliedschaft und die Berichtsbeziehungen.
4. Senden Sie eine fokussierte Manager-E-Mail-PATCH mit beibehaltenen Bild-/Inaktivitätseinstellungen.
5. GET des Profils und der betroffenen Benutzer, um die Änderung zu bestätigen. Führen Sie dieselben Lesevorgänge nach einem Fehler durch, da die Managerarbeit vor einem weiteren Validierungsfehler abgeschlossen werden kann.

### Externe Profilmitgliedschaft abstimmen

1. Starten Sie einen neuen Profillisten-Scan für das gewünschte Konto. Setzen Sie einen gespeicherten Offset nicht als dauerhaften Prüfpunkt fort.
2. Durchsuchen Sie für jede Profil-ID Mitglieder mit einer expliziten Statusauswahl, die dem Berichtszweck entspricht.
3. Lassen Sie jede Profil-ID von der Benutzer-ID jedes Mitglieds getrennt. Ordnen Sie Datensätze nach Ressourcentyp und ID zu, nicht nach Array-Reihenfolge.
4. Die reine Aktiv-Zählung muss von der Gesamtmitgliedschaft und der Berechnung der Verschiebungskapazität getrennt bleiben.
5. Erneutes Überprüfen geänderter oder außergewöhnlicher Datensätze mit neuen Lesevorgängen und der Ansicht **Verwendete Lizenzen** des Administrators. Interpretieren Sie eine kurze oder leere Seite nicht als universellen Löschnachweis.

## Vorbereitung für den Start

Verwenden Sie diese Checkliste mit dem Administrator und dem Integrationsadministrator, bevor Sie das Schreiben in die Produktion aktivieren.

- [ ] Der zugewiesene Bereich wird für Autorisierungs-, Verweistests und API-Anforderungen verwendet.
- [ ] OAuth-Lese- und -Schreibzugriffe durch Administratoren stimmen mit den beabsichtigten Vorgängen überein.
- [ ] Teilnehmertoken werden für diese sieben administrativen Endpunkte nicht verwendet.
- [ ] Jede Profil-/Benutzer-ID stammt aus einer unterstützten Antwort für das beabsichtigte Konto.
- [ ] Beispiel-E-Mails, eindeutige Identifizierungen, IDs, Daten und Einstellungen wurden durch genehmigte Werte ersetzt.
- [ Für die ]-Profilerstellung wurden explizite Einstellungen für die Aktivierung/Überprüfung/Domäne des Workflows festgelegt.
- [ ] Profilnamen entsprechen der 25-Zeichen-Grenze und vermeiden doppelte Namen.
- [ ] Sitzplatzbeschränkungen sind Ganzzahlen von `1` bis `99998` mit entsprechenden Kapazitätsprüfungen.
- [ ] Der Ablauftermin ist zukunftsdatiert und liegt strikt vor der unterstützten Obergrenze.
- [ Auf dem ]-PATCH bleiben die Bild- und Inaktivitätseinstellungen erhalten, wenn diese beibehalten werden müssen.
- [ ] Manageränderungen verwenden ein berechtigtes vorhandenes aktives Profilmitglied und verfügen über genehmigte Berichtsbeziehungen.
- [ Bei der ]-Benutzererstellung werden die für das Konto erforderlichen Identitätswerte verwendet, ohne dass die angegebene ALM-Benutzer-ID oder der angegebene Manager überschrieben wurden.
- [ ] Verschiebt die Quell-Mitgliedschaft für die Überprüfung, Einschränkungen für Manager, Zielkapazität für aktive/ausgesetzte Kapazitäten und Effekte für den Teilnehmerstatus.
- [ ] Clients verarbeiten sowohl `200` Ressourcenantworten als auch die leere `201` Antwort der Verschiebung.
- [ ] Die Paginierung behält den Kontext bei und verfügt über Sicherheitsvorkehrungen für wiederholte Seiten/Beendigung.
- [ ] Fehlgeschlagene Schreibzugriffe werden vor Wiederholungsversuchen mit Lesezugriffen abgeglichen.
- [ ] Administratortoken, Manager-/Mitgliederdaten, Zugriffsschlüssel, Registrierungs-URLs und Diagnoseinformationen sind geschützt.
- [ ] Ein Testkonto-Arbeitsablauf hat die beabsichtigten Einstellungen und Bestätigungsschritte vor der Produktionsverwendung ausgeführt.

## Häufig gestellte Fragen

**Kann ein externer Teilnehmer diese APIs für sein eigenes Profil aufrufen?**
Anzahl Für alle sieben Vorgänge ist ein OAuth-Grant im Administratorkontext erforderlich. Die Teilnehmermodellliste gewährt keinen Endpunktzugriff.

**Erstellt das Erstellen eines Profils einen Teilnehmer oder registriert jemand einen Kurs?**
Anzahl Es werden Registrierungseinstellungen und eine generierte URL erstellt. Erstellen/Registrieren Sie Teilnehmer separat. Die Registrierung von Lerninhalten ist ein anderer API-Workflow.

**Muss userType zur Erstellung externer Benutzer angegeben werden?**
Wenn auf diesem Endpunkt nicht angegeben, wird standardmäßig &quot;`EXTERNAL`&quot; verwendet. Verwenden Sie exakte `EXTERNAL`, falls angegeben. Der Leitfaden zeigt es ausdrücklich, die beabsichtigte Bevölkerung deutlich zu machen. `ACTIVE` ist der einzige unterstützte Erstellungsstatus.

**Kann ich einen Benutzer mit einer vorhandenen Benutzer-ID oder E-Mail-Adresse erstellen?**
Geben Sie für diesen Erstellungsvorgang keine ALM-Benutzer-ID an. Eine vorhandene E-Mail-Adresse/eindeutige Identität muss mit dem genehmigten Workflow für vorhandene Benutzer abgeglichen werden. Verwenden Sie für berechtigte externe Benutzer in einem anderen Profil den Verschiebevorgang, anstatt eine doppelte Identität zu erstellen.

**Kann managerEmail geändert werden?**
Ja, für ein aktiviertes Profil und ein berechtigtes vorhandenes aktives Mitglied desselben Profils, vorbehaltlich gültiger Berichtsbeziehungen. Nach einem Fehler erneut lesen, da Änderungen, die sich auf den Manager beziehen, einem späteren Validierungsfehler vorausgehen können.

**Warum wurde ein Bild oder eine Inaktivität auf einer kleinen PATCH entfernt?**
Diese Einstellungen werden nicht automatisch beibehalten, wenn sie weggelassen werden. Lesen Sie zuerst das Profil und geben Sie die aktuellen `imageUrl`- und `loginRequired`-Werte an, wenn sie erhalten bleiben müssen.

**Aktiviert das Erweitern des Ablaufs die Teilnehmer neu?**
Nicht von selbst. Überprüfen Sie den Status &quot;Aktiviert&quot; und die Teilnehmerstatus separat und nehmen Sie alle genehmigten Änderungen zur Reaktivierung absichtlich vor.

**Warum unterscheidet sich enrollmentCount von der Memberliste oder verschiebt die Kapazität?**
Die Profilanzahl beträgt aktive Benutzer. Die Mitgliederliste setzt sich standardmäßig aus aktiven, gelöschten und gesperrten Benutzern zusammen. Die Zielkapazitätsprüfung für eine Verschiebung zählt aktiv plus ausgesetzte Benutzer.

**Kann ich include=users oder include=manager auf einem Profilendpunkt verwenden?**
Für diese sieben Vorgänge wird keine Erweiterung der zugehörigen Ressourcen bereitgestellt. Listen Sie die Mitglieder separat auf und verwenden Sie dann eine autorisierte Benutzerdetailanforderung für die unterstützte Manager-/Kontoerweiterung.

**Kann ich eine userUniqueId als userId im Verschiebungspfad verwenden?**
Anzahl Verwenden Sie die für diesen Benutzer zurückgegebene numerische ALM-Zeichenfolge &quot;`data.id`&quot;. Der kontodefinierte eindeutige Identitätswert ist ein anderes Feld.

**Ist eine leere 201-Verschiebungsantwort ein Analyseproblem?**
Anzahl Dies ist die erwartete Erfolgsform für diesen Verschiebevorgang. Analysieren Sie es nicht als JSON; das Ergebnis durch Auslesen des Quell-/Zielelements und eine Benutzersuche bestätigen.

**Kann ein Registrierungsschlüssel durch PATCH gedreht werden?**
Anzahl Ein anderer bereitgestellter `accessKey` wird abgelehnt. Verwenden Sie die aktuell generierte Registrierungs-URL und den unterstützten Arbeitsablauf für die administrative Registrierung. einen Eingabetaste nicht als neuen generierten Wert behandeln.

**Beweist eine leere Mitgliederliste, dass das Profil gültig und leer ist?**
Anzahl Eine numerische Profil-ID ohne entsprechende Mitgliedschaft kann eine leere Liste erzeugen. Bestätigen Sie das Vorhandensein und die Einstellungen über den Profildetailendpunkt.

## Weitere Informationsquellen

- [Adobe Learning Manager Developer Manual](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual)
- [Benutzer hinzufügen und verwalten, einschließlich externer Registrierungsprofile](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/user-management/add-users-user-groups)
- [Beheben von Konflikten bei der Registrierung für externe Benutzer](https://experienceleague.adobe.com/en/docs/learning-manager/using/knowledge-base/register-issue-external-user)
- [Wählen Sie Ihre regionale Swagger-API-Referenz aus und testen Sie einen Vorgang.](#test-in-the-swagger-api-reference)

Verwenden Sie die Einstellungen für externe Benutzer des Administrators für Profil- und Mitgliedschaftsaufgaben und die Anwendungseinstellungen des Integrationsadministrators für OAuth-Finanzhilfen und -Token. Verwenden Sie die separate Benutzer-API-Referenz für zusätzliche Benutzerverwaltungsvorgänge. gehen nicht davon aus, dass diese Profilendpunkte ihre Parameter oder Berechtigungen erben.
