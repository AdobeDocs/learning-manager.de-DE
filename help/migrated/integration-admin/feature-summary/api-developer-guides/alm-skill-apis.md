---
title: Adobe Learning Manager Skill APIs - Entwicklerhandbuch
description: Lesen Sie Qualifikationsdefinitionen und -stufen, verfolgen Sie den Kenntnisfortschritt von Teilnehmern und verwalten Sie die Interessen der Teilnehmer an Qualifikationen in Ihren Anwendungen.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: skill
endpoint_count: 8
http_methods:
  - GET
  - POST
  - DELETE
source-git-commit: ec9f7b8592f2b85937b45ed504c2c1465c9f8977
workflow-type: tm+mt
source-wordcount: '10727'
ht-degree: 1%
---

# Adobe Learning Manager Skill APIs - Entwicklerhandbuch

**URLs für regionale Anforderungen:** Die Anforderungsbeispiele in diesem Handbuch verwenden die Region USA. Bestätigen Sie die Region Ihres Kontos und verwenden Sie die entsprechenden URLs für regionale Anforderungen. Die Beispiele wurden in einem US-Regionalkonto getestet und nicht separat in den anderen Regionen getestet.

**Antworten und Grenzwerte, die für jeden Vorgang in diesem Handbuch gelten**

- **Fehlerformat.** Eine API-Fehlerantwort enthält den HTTP-Status, eine `title` auf Englisch und eine `source.info`-Meldung mit den Details. Ein `code`-Feld wird nur für Fehler &quot;Objekt ist nicht vorhanden&quot; zurückgegeben. Übereinstimmung mit dem Status und `title`.
- **Unerwartete Fehler.** Ein unerwarteter serverseitiger Fehler gibt HTTP 400 mit dem Titel `Generic Error. Check your input.` zurück.
- **Zugriffstoken abgelehnt.** Eine Anforderung mit einem ungültigen, abgelaufenen oder unzureichenden Zugriffstoken wird vom Autorisierungsdienst mit HTTP 401 und dem Titel &quot;`Execution Error`&quot; abgelehnt, bevor sie die API erreicht.
- **Zu viele Anforderungen.** Die in der API-Referenz angezeigten Anforderungsraten sind informative Labels. Der erzwungene Preis wird von Adobe Learning Manager konfiguriert und kann je nach Konto, Anwendung oder Benutzer unterschiedlich sein. Vorgänge ohne eigene Rate können ein Anforderungsbudget für jeden Benutzer und jede HTTP-Methode gemeinsam nutzen. Eine Anforderung, die den Grenzwert überschreitet, wird mit HTTP 429 und dem `{"message":"429 Too many requests"}`-Textkörper abgelehnt, der nicht dem oben angegebenen Fehlerformat entspricht. Die Antwort enthält `Retry-After` (die Anzahl der zu wartenden Sekunden), `x-rate-limit` (die konfigurierte Rate) und `x-burst` (den konfigurierten Burst). Warten Sie auf `Retry-After`, und versuchen Sie es dann langsamer und mit geringerer Parallelität erneut.

**In diesem Handbuch verwendete Fehlernamen.** Wenn in diesem Handbuch ein Fehlername in Großbuchstaben verwendet wird, suchen Sie in der Antwort nach dem entsprechenden `title`. Einige Fehler enthalten keinen englischen Text und geben den Namen in Großbuchstaben selbst als Titel zurück (z. B. `FORBIDDEN`).

| In diesem Leitfaden verwendeter Name | `title` in der Antwort |
| --- | --- |
| `UNAUTHORIZED_ACCESS` | `Unauthorized Access` (HTTP 401) |
| `USER_MISMATCH` | `User mismatch` |
| `OBJECT_DOESNT_EXIST` | `Object doesn't exist` (auch als `code` zurückgegeben) |
| `PAGE_LIMIT_OVER_MAX` | `Page limit exceeded` |
| `INCORRECT_FIELD_VALUE` | `Incorrect field value` |
| `FIELD_TYPE_INCORRECT` | `Field Type incorrect` |
| `BAD_REQUEST` | `Bad request. Check url, params and headers` |
| `ERROR_INTERNAL`, `ERROR_OTHER` | `An internal error occurred` |
| `MODEL_PATH_DOESNT_EXIST` | `Model path doesn't exist` |
| `TOO_LONG_MODEL_PATH` | `Model path too long` |

Adobe Learning Manager-Skills in eigenen Programmen einbringen. Mit den Kenntnis-APIs können Sie die von Ihrem Unternehmen definierten Kenntnisse anzeigen, den Fortschritt jedes Teilnehmers in Bezug auf Kenntnisstufen anzeigen und den Teilnehmern die Kenntnisse aufzeichnen lassen, die sie entwickeln möchten, damit Ihre Erfahrung relevantes Lernen vorschlagen kann.

In diesem Handbuch werden die acht Vorgänge in der Gruppe **Kenntnisse** des API-Verweises sowohl für den Teilnehmer- als auch den Administratorzugriff erläutert. Für jeden Vorgang finden Sie die Berechtigungen, Parameter, Anforderungs- und Antwortbeispiele, zugehörige Informationen, die Sie bei `include` anfordern können, Einrichtungsanforderungen und Schritte zur Fehlerbehebung.

**Bevor Sie beginnen:** Registrieren Sie Ihre Anwendung und erhalten Sie ein Zugriffstoken mit den erforderlichen Berechtigungen. Testen Sie Anforderungen, die Kompetenzinteressen in einem Testkonto hinzufügen oder entfernen, bevor Sie sie mit Teilnehmerdaten verwenden.

[Öffnen Sie die Swagger-API-Referenz für Ihre Kontoregion](#test-in-the-swagger-api-reference).

## Inhaltsverzeichnis

1. [Umfang und Ressourcen-Map](#scope-and-resource-map)
2. [Kurzreferenz und Rollenmatrix](#quick-reference-and-role-matrix)
3. [Abhängigkeiten bei der Einrichtung von Administratoren, Autoren und Integrationen](#admin-author-and-integration-setup-dependencies)
4. [Authentifizierung, Regionen, Datenschutz und Schreibsicherheit](#authentication-regions-privacy-and-write-safety)
5. [Konventionen, Identifizierungen, Seitenumbrüche und Einschränkungen](#conventions-identifiers-pagination-and-limits)
6. [Ressourcenfeld und Beziehungsreferenz](#resource-field-and-relationship-reference)
7. [Endpunkt 1: GET/skills](#endpoint-1)
8. [Endpunkt 2: GET /skills/{id}](#endpoint-2)
9. [Endpunkt 3: GET /skillInterest/search](#endpoint-3)
10. [Endpunkt 4: GET /users/{userId}/skillInterests](#endpoint-4)
11. [Endpunkt 5: POST /users/{userId}/skillInterest/{id}](#endpoint-5)
12. [Endpunkt 6: DELETE /users/{userId}/skillInterest/{id}](#endpoint-6)
13. [Endpunkt 7: GET /users/{userId}/userSkills](#endpoint-7)
14. [Endpunkt 8: GET /users/{userId}/userSkills/{id}](#endpoint-8)
15. [Fehlerbehebung](#troubleshoot-errors)
16. [Wichtige Hinweise zur Verwendung](#important-usage-notes)
17. [Häufige Workflows erstellen](#build-common-workflows)
18. [Beheben von Problemen und Vorbereiten des Starts](#resolve-issues-and-prepare-for-launch)
19. [Häufig gestellte Fragen](#faq)
20. [Weitere Informationsquellen](#additional-resources)

Genaue JSON-Schlüssel und eine schrittweise Erweiterung der zugehörigen Informationen finden Sie unter [Verwenden von include zum Abrufen der zugehörigen Informationen](#use-include-to-retrieve-related-information).

## Umfang und Ressourcen-Map

Die Gruppe **Kenntnisse** in der API-Referenz vereint drei Arten von Informationen. Speichern Sie sie getrennt in Ihrer Anwendung, da jede Anwendung eine andere Frage beantwortet.

| Bereich | Betrieb | Fragen, die beantwortet werden |
| --- | --- | --- |
| Qualifikationsdefinitionen | `GET /skills`, `GET /skills/{id}` | Welche Kenntnisse und Stufen sind in der Organisation definiert, und welche Anforderungen gelten für die einzelnen Stufen? |
| Kompetenzinteressen | `GET /skillInterest/search`, `GET /users/{userId}/skillInterests`, `POST` und `DELETE /users/{userId}/skillInterest/{id}` | Welche Fähigkeiten möchte ein Teilnehmer entwickeln? |
| Benutzerkenntnisse | `GET /users/{userId}/userSkills`, `GET /users/{userId}/userSkills/{id}` | Wie weit ist ein Teilnehmer in Richtung einer Kenntnisstufe fortgeschritten und wurde die Stufe erreicht? |

### Wichtige Terminologie

- **Kenntnisse (`skill`)**: eine von einem Administrator erstellte Kenntnisdefinition, z. B. &quot;Datenvisualisierung&quot;. Es hat einen Namen, eine optionale Beschreibung, einen Status und eine oder mehrere Ebenen. Eine Kenntnisdefinition ist keine Aufzeichnung des Fortschritts eines Teilnehmers.
- **Kenntnisstufe (`skillLevel`)**: eine Kenntnisstufe mit einem Namen, einer Ebenennummer, den dafür erforderlichen Credits (`maxCredits`) und einem optionalen Abzeichen. In der Admin-App können Kenntnisse bis zu drei Stufen haben.
- **Benutzerkenntnisse (`userSkill`)**: einen Teilnehmerdatensatz für eine Kenntnisstufe. Es werden die Credits angezeigt, die der Teilnehmer erworben hat (`pointsEarned`), wann der Datensatz erstellt wurde und wann die Stufe erreicht wurde. Teilnehmer werden Kenntnissen über die Lernaktivität zugeordnet, für die sie registriert sind, oder wenn ein Administrator Kenntnisse zuweist.
- **Kompetenzinteresse (`userSkillInterest`)**: eine Qualifikation, die ein Teilnehmer entwickelt haben möchte. Bei einem Interesse werden keine Credits vergeben, der Teilnehmer wird nicht für eine Aktivität registriert und es wird nicht nachgewiesen, dass eine Qualifikation erreicht wurde.
- **Von Administratoren definierte Kenntnisse (`ADMIN_DEFINED`)**: Kenntnisse, die in Ihrem Adobe Learning Manager-Konto definiert sind, einschließlich Kenntnisse, die von einem Inhaltsanbieter in die Kenntnisliste des Kontos importiert wurden.
- **Branchenspezifische Kenntnisse (`INDUSTRY_ALIGNED`)**: eine Qualifikation aus der branchenspezifischen Qualifikationsliste, die Adobe Learning Manager für Qualifikationsinteressen und Empfehlungen verwendet. Er ist nicht Teil der Kenntnisdefinitionen des Kontos und wird daher nie in `GET /skills` angezeigt. Branchenspezifische Qualifikationen müssen für das Konto aktiviert werden, bevor Sie sie verwenden können.
- **Credits**: die Kenntnisgutschriften, die ein Teilnehmer erhält, indem er eine Schulung abschließt, die einer Kenntnisstufe zugeordnet ist. Qualifikationsgutschriften sind keine Gamification-Punkte.

## Kurzreferenz und Rollenmatrix

Alle Pfade sind relativ zum regionalen Host, gefolgt von **/primeapi/v2**. Bei Pfaden und Parameternamen wird zwischen Groß- und Kleinschreibung unterschieden. &quot;Nicht veröffentlicht&quot; bedeutet, dass in der API-Referenz keine Rate für diese Rolle aufgeführt ist. Das bedeutet nicht, dass der Betrieb unbegrenzt ist.

| # | Vorgang | Teilnehmerkontext | Admin-Kontext | Teilnehmerrate | Hauptbeschränkung |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /skills` | Teilnehmer:read | admin:read | 50 U/min | Gibt Definitionen zurück, nicht die Kenntnisse eines Teilnehmers |
| 2 | `GET /skills/{id}` | Teilnehmer:read | admin:read | 20 U/min | Kenntnisse müssen im Konto vorhanden sein und mindestens eine Stufe haben. |
| 3 | `GET /skillInterest/search` | Teilnehmer:read | admin:read | 15 U/min | Erforderliche Zinsart; nur aktive Qualifikationen; Cursor-Paging |
| 4 | `GET /users/{userId}/skillInterests` | Teilnehmer:read | admin:read | 15 U/min | Erforderliche Zinsart; Teilnehmer können nur ihre eigenen |
| 5 | `POST /users/{userId}/skillInterest/{id}` | Teilnehmer:write | admin:write | 15 U/min | Nur Abfrageparameter, kein Haupttext; Teilnehmer können nur ihre eigenen hinzufügen |
| 6 | `DELETE /users/{userId}/skillInterest/{id}` | Teilnehmer:write | admin:write | 15 U/min | Nur Abfrageparameter, kein Haupttext; das Ergebnis mit einem Lesezeichen bestätigen |
| 7 | `GET /users/{userId}/userSkills` | Teilnehmer:read | admin:read | 20 U/min | Teilnehmer können nur ihre eigenen Inhalte lesen; IDs müssen zum Pfadbenutzer gehören. |
| 8 | `GET /users/{userId}/userSkills/{id}` | Teilnehmer:read | admin:read | 15 U/min | Die Benutzerkenntnisse-ID muss zum Pfadbenutzer gehören. |

Die API-Referenz veröffentlicht nur die Teilnehmerraten. Für diese Vorgänge wird keine Administratorrate veröffentlicht. Konto-, Anwendungs- und Gateway-Beschränkungen können weiterhin gelten.

### Nicht offensichtliche Autorisierungsregeln

- **Beide Rollen werden für jeden Vorgang aufgelistet, aber die Administratorrolle ist keine Übermenge der Teilnehmerrolle.** Jede Rolle wird separat geprüft. Ein Teilnehmer-Token kann einen Vorgang nicht über Administratorberechtigungen aufrufen und ein Administrator-Token entsperrt nicht das Verhalten, das nur Teilnehmer enthält.
- **Teilnehmeranrufe sind eigenständig**, um auf Qualifikationsinteressen und Benutzerkenntnisse hinzuweisen. Die `userId` im Pfad muss die eigene Benutzer-ID des angemeldeten Teilnehmers sein. Verwenden Sie `GET /user`, um es zu finden.
- **Administratoraufrufe können für jeden Benutzer im Konto** gelten, aber die von Ihnen übergebenen Datensatz-IDs müssen weiterhin dem Benutzer im Pfad gehören.
- **`filter.excludeSkillInterest`auf `GET /skills` verwendet immer die eigenen Interessen des Anrufers.** Mit einem Administrator-Token bezieht es sich auf die Interessen des Administrators, nicht auf die eines Teilnehmers, an dem Sie arbeiten.
- **Bereiche sind OAuth-Berechtigungen, die Ihrer Anwendung gewährt werden, keine Kontorollen.** Eine Person, die die Administratorrolle in der Admin-App innehat, benötigt weiterhin ein Zugriffstoken mit den Administratorbereichen für Administratoraufrufe.

## Abhängigkeiten bei der Einrichtung von Administratoren, Autoren und Integrationen

### Einrichten von Kenntnissen

1. **Administrator:** Wählen Sie in der Admin-App im linken Bereich **Kenntnisse** aus. Erstellen Sie jede Qualifikation mit **Hinzufügen > Qualifikationen hinzufügen**, geben Sie ihr einen Namen und eine Beschreibung, fügen Sie bis zu drei Ebenen hinzu, legen Sie die Credits für jede Ebene fest und wählen Sie optional ein Abzeichen für jede Ebene aus. Kenntnisse ohne Stufen werden von diesen APIs nicht zurückgegeben.
2. **Administrator:** Verwenden Sie die Registerkarten **Aktiv** und **Eingestellt** auf der Seite &quot;Kenntnisse&quot;, um den Qualifikationslebenszyklus zu verwalten. Eine eingestellte Qualifikation kann nicht mit neuen Kursen oder Arbeitshilfen verknüpft oder Teilnehmern zugewiesen werden, bis sie erneut veröffentlicht wird. Bestehende Assoziationen sind davon nicht betroffen. Es können nur eingestellte Kenntnisse ohne zugeordnete Teilnehmer, Kurse oder Arbeitshilfen gelöscht werden.
3. **Autor:** Weisen Sie Kursen und anderen Lernobjekten Kenntnisstufen und Credits zu. Verwenden Sie in einem Kurs **Einstellungen > Kurskenntnisse**. Teilnehmer erhalten Qualifikationsgutschriften, wenn sie eine Schulung abschließen, die einer Qualifikationsstufe zugeordnet ist.
4. **Administrator:** Weisen Sie Teilnehmern oder Benutzergruppen optional auf der Seite &quot;Kenntnisse&quot; Kenntnisse direkt zu.
5. **Administrator:** Wenn Kenntnisse von einem Inhaltsanbieter importiert werden (**Einstellungen > Allgemein > Kenntnisimport**), werden die importierten Kenntnisse den vom Administrator definierten Kenntnissen des Kontos hinzugefügt. Es handelt sich nicht um branchenspezifische Fertigkeiten.
6. **Administrator:** Überprüfen Sie, ob branchenorientierte Kenntnisse für das Konto aktiviert sind, bevor Ihre Anwendung den `INDUSTRY_ALIGNED`-Interessenbereich anbietet. Wenn Sie sich nicht sicher sind, wenden Sie sich an Ihren Adobe Learning Manager-Supportmitarbeiter.
7. **Integrationsadministrator:** Registrieren Sie die Anwendung nur mit den erforderlichen Bereichen: Teilnehmer:read und Teilnehmer:write für ein Lernerlebnis mit Teilnehmern oder Administrator:read und Administrator:write für ein vertrauenswürdiges administratives Backend.

### Abhängigkeitszuordnung von Konfiguration zu API

| Eigentümer/Einstellung | API-Auswirkungen | Integrationsregel |
| --- | --- | --- |
| Administrator: Qualifikationen und Stufen | Welche Kenntnisse, Stufen, Credits und Abzeichen werden in `/skills` angezeigt? | Lesen Sie Definitionen aus der API, anstatt sie hartkodieren zu müssen. Kenntnisse ohne Stufen werden nicht zurückgegeben |
| Administrator: Aktiver/Eingestellter Status | Zurückgestellte Kenntnisse werden von `GET /skills` zurückgegeben, es sei denn, Sie senden `filter.activeSkillsOnly=true`. | Nach aktiven Kenntnissen filtern, wenn Sie Teilnehmern eine Auswahl bieten |
| Administrator: Stufenabzeichen | `skillLevel.relationships.badge` und der Teilnehmer hat `userBadge` verdient | Ein konfiguriertes Abzeichen ist keine verdiente Auszeichnung |
| Autor: Kurskenntnisse und Credits | Credits, die Teilnehmer für `userSkill.pointsEarned` verdienen | Bitten Sie den Autor, Credits zu überprüfen, wenn ein Teilnehmer keine Stufe erreicht |
| Administrator: Zuweisung von Kenntnissen an Teilnehmer | Welche `userSkill` Datensätze ein Teilnehmer hat | Benutzerkenntnisse können vorhanden sein, bevor Credits erworben werden |
| Administrator: branchenspezifische Qualifizierung | Ob `INDUSTRY_ALIGNED` Anforderungen erfolgreich sind | Wenn diese Option deaktiviert ist, gibt jede `INDUSTRY_ALIGNED`-Anforderung einen Fehler zurück, einschließlich Lesevorgängen. |
| Administrator: Import von Kenntnissen von einem Inhaltsanbieter | Importierte Kenntnisse verhalten sich als vom Administrator definierte Kenntnisse. | `ADMIN_DEFINED` für diese Kenntnisse verwenden |
| Integrationsadministrator: Anwendungsbereiche | Welche Rollen-Vorgänge Ihr Token aufrufen kann | Nur die Bereiche anfordern, die die Anwendung benötigt |

### UI- und API-Grenzen

Diese APIs lesen Qualifikationsdefinitionen und Qualifikationsdatensätze für Teilnehmer und verwalten Qualifikationsinteressen. Es werden keine Kenntnisse erstellt, bearbeitet, eingestellt oder gelöscht, Stufen oder Credits geändert, den Teilnehmern Kenntnisse zugewiesen oder Credits vergeben. Verwenden Sie für diese Aufgaben die Admin-App und die Autoren-App.

## Authentifizierung, Regionen, Datenschutz und Schreibsicherheit

Jeder Vorgang in diesem Handbuch verwendet ein OAuth-Bearer-Token. Für Lesevorgänge ist Teilnehmer :read oder Administrator :read erforderlich, und für das Hinzufügen und Entfernen von Vorgängen ist Teilnehmer :write oder Administrator:write erforderlich, wie für jeden Endpunkt gezeigt. Die Rolle, die Sie in der API-Referenz auswählen, ändert die angezeigten Vorgänge und Beschreibungen. Die Berechtigungen eines vorhandenen Tokens werden dadurch nicht geändert.

### Testen in der Swagger-API-Referenz

Öffnen Sie die Referenz für die Region, die Ihr Adobe Learning Manager-Konto hostet. Verwenden Sie für Autorisierungs- und API-Anfragen denselben regionalen Host. Wenn Sie sich nicht sicher sind, welche Region Sie verwenden sollen, bitten Sie Ihren Administrator, die Anmelderegion Ihres Kontos zu bestätigen.

| Kontobereich | Swagger-API-Referenz | API-Host |
| --- | --- | --- |
| USA | [US Swagger-API-Referenz öffnen](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| EU | [Öffnen Sie die EU Swagger-API-Referenz](https://learningmanagereu.adobe.com/docs/primeapi/v2/). | `https://learningmanagereu.adobe.com` |
| APAC | [APAC Swagger-API-Referenz öffnen](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| Frankreich | [Öffnen Sie die Frankreich-Swagger-API-Referenz](https://learningmanagerfr.adobe.com/docs/primeapi/v2/). | `https://learningmanagerfr.adobe.com` |

Die Qualifikationsvorgänge, Parameter und Modelle sind in allen drei Regionen gleich.

1. Wählen Sie in **Rolle auswählen** die Option **Teilnehmer** oder **Administrator**, wie für den Endpunkt angegeben. Wählen Sie **Autorisieren** aus und melden Sie sich beim entsprechenden Konto an. Durch Auswahl einer Rolle in der API-Referenz ändern sich die angezeigten Endpunkte. der Anwendung werden keine zusätzlichen Berechtigungen erteilt.
2. Erweitern Sie **Kenntnisse** und öffnen Sie den Endpunkt, den Sie testen möchten. Geben Sie den erforderlichen Pfad und die Abfragewerte ein. Bei keinem der Kenntnisvorgänge wird eine JSON-Anforderungstexte akzeptiert.
3. Wählen Sie **Testen!** , um die Anforderung zu senden. Überprüfen Sie die **Anforderungs-URL**, den generierten **Curl**-Wert sowie den Antwortstatus und den Text auf derselben Seite. Vergewissern Sie sich, dass die Anforderungs-URL den regionalen Host Ihres Kontos verwendet.
4. Entfernen Sie Zugriffstoken und personenbezogene Daten aus der Anforderungs-URL, dem Curl-Wert oder der Antwort, bevor Sie sie freigeben.

**Wichtig:** Verwenden Sie ein Testkonto und einen Testteilnehmer für die POST- und DELETE-Vorgänge. **Testen!** sendet eine echte Anfrage und ändert die Interessen der Teilnehmer an ihren Qualifikationen.

### Kopfzeilen

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Kein Vorgang in dieser Gruppe sendet einen Anforderungstext, sodass Sie keinen `Content-Type`-Header benötigen.

### Datenschutz und minimale Rechte

- Verwenden Sie Teilnehmertoken für angemeldete Teilnehmer und behalten Sie den Zugriff jedes Teilnehmers für sich. Verwenden Sie kein gemeinsames Teilnehmertoken, um die Daten anderer Personen zu verarbeiten.
- Administratortoken auf einem vertrauenswürdigen Backend beibehalten Legt keinen Endpunkt, der eine Benutzer-ID akzeptiert, und leitet diese mit einem Administratortoken weiter.
- Die Fähigkeiten, Fortschritte und Interessen eines Teilnehmers sind personenbezogene Informationen. Zeigen Sie sie nur dem Teilnehmer und den Personen an, die Ihr Unternehmen autorisiert hat, und führen Sie die Protokolle auf ein Minimum aus.
- Fehlerantworten können die Anforderungs-URL in `source.debugInfo` enthalten. Entfernen Sie Benutzer-IDs und Token, bevor Sie die Diagnose freigeben.

### Sichere Behandlung von Veränderungen

Durch Hinzufügen oder Entfernen von Kenntnisinteressen wird das Profil des Teilnehmers geändert, und die Empfehlungen des Teilnehmers können geändert werden.

- Keine der beiden Anforderungen verfügt über einen Schlüssel zum Verhindern von Duplikaten. Wenn Sie ein Interesse zweimal hinzufügen, wird ein Fehler zurückgegeben (&quot;Dieses Interesse für Kenntnisse wurde bereits für den Benutzer hinzugefügt&quot;), und wenn Sie ein nicht vorhandenes Interesse entfernen, wird ebenfalls ein Fehler zurückgegeben.
- Lesen Sie nach einem Timeout oder einem nicht eindeutigen Ergebnis die Interessen des Teilnehmers bei `GET /users/{userId}/skillInterests`, bevor Sie die Änderung erneut senden.
- Ein erfolgreiches DELETE gibt HTTP 200 mit einem leeren Textkörper zurück, aber diese Antwort allein beweist nicht, dass das Interesse entfernt wurde. Bestätigen Sie das Ergebnis immer mit einem Lesevorgang.
- Eine HTTP 400-Antwort beschreibt ein Problem mit der Anforderung oder den Daten. Korrigieren Sie dies, bevor Sie die Anforderung erneut senden.

## Konventionen, Identifizierungen, Seitenumbrüche und Einschränkungen

### Identifizierungen und Ressourcenrahmen

Verwenden Sie Zeichenfolgen-IDs genau so, wie sie von der API zurückgegeben werden. Die Ressourcen für Fachkenntnisse verwenden die folgenden ID-Formulare:

| Ressource | ID-Formular | Beispiel |
| --- | --- | --- |
| `skill` (vom Administrator definiert) | Numerische Zeichenfolge | `"41002"` |
| `skill` (Branchenspezifisch, innerhalb einer Beziehung) | `external:`, gefolgt von einer Zahl | `"external:903417"` |
| `skillLevel` | Qualifikations-ID und -stufe, verbunden mit einem Unterstrich | `"41002_1"` |
| `userSkill` | Benutzer-ID, Kenntnisse-ID und Stufe, verbunden mit Unterstrichen | `"10234567_41002_1"` |
| `userSkillInterest` | Die Qualifikations-ID ohne Präfix | `"41002"` oder `"903417"` |
| `skillInterestSearchResult` | Die von der Suche zurückgegebene ID der Kenntnisse | `"41002"` |
| `learningObject` (in einer Beziehung zwischen Benutzer und Kenntnissen) | Präfix und Nummer eingeben | `"course:5503321"`, `"learningProgram:88012"` |

Kopieren Sie IDs aus Antworten, anstatt sie zu erstellen. Insbesondere ist der Pfad &quot;`{id}`&quot; zum Hinzufügen oder Entfernen eines Interesses die reine Kenntnisnummer. Fügen Sie das Präfix &quot;`external:`&quot; nicht hinzu. Die API fügt sie für branchenorientierte Kenntnisse hinzu.

Eine typische Einzelressourcenantwort sieht wie folgt aus:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/skills/41002"
  },
  "data": {
    "id": "41002",
    "type": "skill",
    "attributes": {
      "name": "Data Visualization",
      "description": "Present data clearly with charts and dashboards.",
      "state": "Active"
    },
    "relationships": {
      "levels": {
        "data": [
          {"id": "41002_1", "type": "skillLevel"},
          {"id": "41002_2", "type": "skillLevel"}
        ]
      }
    }
  }
}
```

Listenantworten geben `data` als Array zurück. Attribute ohne Wert werden in der Antwort ausgelassen und nicht als `null` zurückgegeben. Behandeln Sie daher jedes Attribut als optional.

### Stellen anfordern

Bei keinem der acht Vorgänge wird ein JSON-Anforderungstext akzeptiert.

| Vorgang | Anforderungsformat | Wichtige Regel |
| --- | --- | --- |
| `POST /users/{userId}/skillInterest/{id}` | Pfadwerte und ein Abfrageparameter; **Kein Text** | `filter.skillInterestTypes` ist erforderlich |
| `DELETE /users/{userId}/skillInterest/{id}` | Pfadwerte und ein Abfrageparameter; **Kein Text** | `filter.skillInterestTypes` ist erforderlich |
| Alle GET-Vorgänge | Pfadwerte und Abfrageparameter **Kein Text** | Abfrageparameter nicht in einen Textkörper verschieben |

### Paginierung

| Liste | Fortsetzung | Standardsortierung | Hinweise |
| --- | --- | --- | --- |
| `GET /skills` | `page[offset]` und `page[limit]` | `name` | `ids` gibt die angeforderten Kenntnisse ohne Paging zurück. |
| `GET /skillInterest/search` | `page[cursor]` und `page[limit]` | Vom Suchdienst festgelegt (kein `sort`-Parameter) | Cursor von `links.next` zurückgeben |
| `GET /users/{userId}/skillInterests` | `page[offset]` und `page[limit]` | `dateCreated` | Erforderliche Zinsart |
| `GET /users/{userId}/userSkills` | `page[offset]` und `page[limit]` | `dateAchieved` | `ids` gibt die angeforderten Datensätze ohne Paging zurück. |

Das Paginierungsschema ist für Teilnehmer- und Administratortoken in jeder Liste in dieser Gruppe identisch.

- **Offset-Listen:** folgen `links.next`, wenn sie vorhanden sind. Ein `next`-Link wird immer dann zurückgegeben, wenn eine Seite voll ist. Wenn also die Gesamtsumme ein exaktes Vielfaches der Seitengröße ist, gibt der letzte `next`-Link eine leere Seite zurück. Behandeln Sie ein leeres `data`-Array als Ende. Wenn `ids` gesendet wird, wird kein `next`-Link zurückgegeben.
- **Cursorliste (Suche):** folgen `links.next` oder übergeben den `page[cursor]`-Wert unverändert zurück. Der Cursor ist undurchsichtig. erstellen oder bearbeiten Sie sie nicht.
- Behalte beim Lesen der restlichen Seiten die Filter für Sortierung, Übernahme von Pfaden und Seitengröße bei. Wenn du einen dieser Filter änderst, fange von der ersten Seite an.
- **Ein Cursor oder Offset ist keine gespeicherte Synchronisationsposition.** Starten Sie eine neue Sequenz für jeden geplanten Run, entfernen Sie Duplikate nach Ressourcentyp und ID, und gehen Sie nicht davon aus, dass eine sich ändernde Liste jeden Datensatz genau einmal zurückgibt. Beenden Sie diesen Vorgang, wenn derselbe Cursor oder `next`-Link zweimal zurückgegeben wird.

### Seitenlimits, Stapellimits und Rateneinheiten

- Der API-Verweis gibt einen Standardwert und maximal 10 für &quot;`page[limit]`&quot; an. Verwenden Sie `page[limit]=10` als Standardseitengröße.
- Die Offsetlisten in dieser Gruppe akzeptieren auch bis zu 100 Datensätze pro Seite, wenn `include` nicht verwendet wird. Jede Anforderung mit `include` ist auf 10 beschränkt. Ein größerer Wert gibt `PAGE_LIMIT_OVER_MAX` zurück (&quot;Seitenlimit überschritten&quot;). Halten Sie für den Suchvorgang die Zahl 10 ein, da größere Seiten nicht bestätigt wurden.
- `page[offset]` und `page[limit]` dürfen nicht negativ sein. Für diese Listen wird keine feste Offset-Obergrenze veröffentlicht, die Scans bleiben jedoch begrenzt.
- `ids` akzeptiert maximal 10 durch Kommas getrennte Werte für `GET /skills` und `GET /users/{userId}/userSkills`. Ein wiederholter Wert zählt erneut. Größere Stapel geben &quot;Die maximale Anzahl von IDs, die gleichzeitig übergeben werden können, beträgt 10&quot; zurück. Bei einer größeren Seitengröße wird diese Grenze nicht heraufgesetzt.
- Jeder `include`-Pfad kann maximal sieben durch Punkte getrennte Segmente enthalten.
- `restrictPageLimitIncludes` auf `GET /users/{userId}/userSkills` hat keine Auswirkungen. Lassen Sie es ungesetzt.
- Bei zulässigen Werten wird zwischen Groß- und Kleinschreibung unterschieden. `ADMIN_DEFINED` funktioniert; `admin_defined` wurde abgelehnt.

In jedem Endpunktabschnitt wird die Teilnehmerrate aufgeführt. **U/min** bedeutet Anfragen pro Minute. Das Fehlen einer veröffentlichten Administratorrate bedeutet nicht, dass eine unbegrenzte Nutzung erfolgt. Berücksichtigen Sie `Retry-After`, wenn es zurückgegeben wird, reduzieren Sie die Parallelität, und verwenden Sie für die Drosselung eine eingeschränkte Rückkopplung.

### Zugehörige Informationen einschließen

Verwenden Sie die Beziehungsnamen in `include`. Kenntnisse haben `levels`; eine Kenntnisstufe hat `skill` und `badge`; eine Benutzerkenntnis hat `skill`, `skillLevel`, `learningObject`, `learnerBadge` und `user`; ein Kenntnisinteresse hat `skill`, `user` und `userSkills`.

```text
/skills/41002?include=levels
/skills?page[limit]=10&include=levels,levels.badge
/users/10234567/userSkills?page[limit]=10&include=skill,skillLevel
/users/10234567/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[limit]=10&include=skill,userSkills
```

In jeder Zeile wird nur die URL-Änderung angezeigt. Für jede Anforderung sind weiterhin der Autorisierungsheader und der richtige Teilnehmer- oder Administratorkontext erforderlich.

### Mit include können Sie zugehörige Informationen abrufen.

**Hinweis:** Beispiele verwenden Beispiel-IDs und gekürzte Antworten. Ersetzen Sie die IDs durch Werte aus Ihrem Konto. Die Felder und die zugehörigen Informationen, die Sie erhalten, hängen von den Berechtigungen des Anrufers und den Kontoeinstellungen ab.

#### Vor dem Hinzufügen eines Includes zu lesende JSON-Schlüssel

| Frage | Antwort auf eine einzelne Ressource | Listenantwort |
| --- | --- | --- |
| Wo ist die primäre Ressource? | **Daten** | Jeder Eintrag in **data[]**; data[0] ist nur ein Beispiel, nicht das gesamte Ergebnis. |
| Was ist das für eine Ressource? | **data.type** | **Daten[Index].Typ** |
| Wo ist seine ID? | **data.id** | **Daten[Index].id** |
| Wo befinden sich normale Feldwerte? | **data.attributes** | **Daten[Index].Attribute** |
| Wo ist die Verbindung einer Beziehung? | `data.relationships.<relationship>.data` | `data[index].relationships.<relationship>.data` |
| Wo sind die vollständigen Ressourcen? | **auf oberster Ebene enthalten[]** | Derselbe **der obersten Ebene enthalten[]**, der von allen primären Datensätzen gemeinsam genutzt wird |
| Wo ist die nächste Seite? | Nicht zutreffend | **links.next**, sofern vorhanden |

Die `data`-Eigenschaft einer Beziehung kann ein `{type, id}`-Objekt, ein Array solcher Objekte oder ein fehlendes Objekt sein. Ein Verknüpfungsobjekt ist nicht die vollständige zugehörige Ressource. Suchen Sie zum Lesen der Felder der verwandten Ressource den Eintrag in `included`, dessen Typ **und ID mit der Verknüpfung** übereinstimmen, und lesen Sie dann den Eintrag `attributes`. Verlassen Sie sich nicht auf die Position von Einträgen in `included`.

#### Beginnen Sie mit einem unvoreingenommenen Anruf und erweitern Sie dann absichtlich

1. Rufen Sie den Endpunkt &quot;**&quot; ohne &quot;include**&quot; auf, und bestätigen Sie die Rolle, die primäre `data.type`, die benötigten Attribute und die zurückgegebene Beziehungsverknüpfung.
2. Überprüfen Sie die Parametertabelle des Endpunkts, um zu bestätigen, dass `include` für Ihre Rolle akzeptiert wird.
3. Fügen Sie **einen**-Beziehungsnamen hinzu, z. B. `include=levels` für Kenntnisse. Behalten Sie die vorhandenen Filter, die Sortierung und das Seitenformat bei. Verwenden Sie `?include=`, wenn die URL keine Abfragezeichenfolge hat, und `&include=`, wenn sie bereits eine hat.
4. Lesen Sie `relationships.<name>.data` in der primären Ressource, ordnen Sie jede Verknüpfung mit `included` durch **(Typ, ID)** zu, und lesen Sie die `attributes` der entsprechenden Ressource.
5. Um noch einen Schritt weiter zu gehen, sehen Sie sich die eigenen Beziehungen der übereinstimmenden Ressource an und erweitern Sie den Pfad mit einem Punkt und dem Namen der **nächsten Beziehung**, z. B. `levels.badge`. Verwenden Sie nur Beziehungsnamen, keine Typen, IDs oder Attributnamen.
6. Wiederholen Sie diesen Vorgang nur für die erforderlichen Informationen. Jeder Pfad kann maximal sieben Segmente enthalten.

Die Antwort bleibt **flach**: Ein tiefer liegender Pfad fügt dem gleichen Array der obersten Ebene `included` weitere Einträge hinzu. Eine Kenntnisstufe ist nicht in ihren Kenntnissen verschachtelt.

#### Pfadgrammatik: nur Beziehungsnamen

| Wert einschließen | Bedeutung |
| --- | --- |
| **Stufen** | Aus Kenntnissen geben Sie ihre Kenntnisstufen zurück |
| **Ebenen,Ebenen.Abzeichen** | Gibt die Ebenen und das für jede Ebene konfigurierte Abzeichen zurück. |
| **skill,skillLevel** | Zwei gleichrangige Beziehungen aus Benutzerkenntnissen |
| **skillLevel.badge** | Befolgen Sie bei Kenntnissen von Benutzern die Stufe und dann das konfigurierte Kennzeichen der Stufe |
| **learnerBadge.badge** | Folgen Sie bei Kenntnissen von Benutzern dem erworbenen Abzeichen des Teilnehmers und anschließend seiner Abzeichendefinition. |
| **userSkills.skillLevel** | Befolgen Sie bei Kenntnisinteresse die Benutzerkenntnisse des Teilnehmers und dann jede Stufe |
| **data.relations.levels** | Falsch: Antworttasten umfassen keine Segmente. |
| **levels.attributes.maxCredits** | Falsch: `maxCredits` ist ein Attribut, das nach dem Auflösen der Ebene gelesen werden muss. |
| **SkillLevels** | Falsch: Die Beziehung für Kenntnisse hat den Namen `levels`. |

Ein Komma bedeutet &quot;auch diesen separaten Pfad einschließen&quot;. Ein Punkt bedeutet &quot;dieser Beziehung folgen&quot;.

#### Unterstützung für alle 8 Qualifikationsvorgänge einschließen

| # | Vorgang | Akzeptierte Inhalte einschließen für | Erste und tiefere Erweiterungen | JSON-Verknüpfung zur Überprüfung |
| --- | --- | --- | --- | --- |
| 1 | GET/skills | Teilnehmer und Administrator | `levels` dann `levels.badge` | data[].relations.levels.data[] |
| 2 | GET /skills/{id} | Teilnehmer und Administrator | `levels` dann `levels.badge` | data.relations.levels.data[] |
| 3 | GET /skillInterest/search | Keine der beiden Rollen akzeptiert | No include; Jedes Ergebnis hat nur `id`, `type` und `name`. | data[].attributes.name |
| 4 | GET /users/{userId}/skillInterests | Teilnehmer (selbst) und Administrator | `skill`, `userSkills` dann `userSkills.skillLevel`, `skill.levels` | data[].relations.skill.data und userSkills.data[] |
| 5 | POST /users/{userId}/skillInterest/{id} | Nicht akzeptiert | No include; die Erfolgsantwort leer ist | Ergebnis mit Vorgang 4 lesen |
| 6 | DELETE /users/{userId}/skillInterest/{id} | Nicht akzeptiert | No include; die Erfolgsantwort leer ist | Ergebnis mit Vorgang 4 lesen |
| 7 | GET /users/{userId}/userSkills | Teilnehmer (selbst) und Administrator | `skill`, `skillLevel`, `learningObject`, `learnerBadge` dann `skillLevel.badge`, `learnerBadge.badge` | data[].relations.skillLevel.data |
| 8 | GET /users/{userId}/userSkills/{id} | Teilnehmer (selbst) und Administrator | Wie Vorgang 7 | data.relations.skillLevel.data |

Beim Suchvorgang wird ein `include`-Wert ignoriert und nicht abgelehnt. Verlassen Sie sich nicht darauf.

#### Beispiel für Kenntnisse A: eine klare Kompetenz lesen

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills/41002
Authorization: Bearer <learner-or-admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Die Antwort ist die in [Identifizierungen und Ressourcenumschlägen](#identifiers-and-resource-envelopes) angezeigte Qualifikation. Lesen Sie **data.type = skill** und **data.attributes.name**. Die Ebenen werden nur als Verknüpfung in **data.relations.levels.data[]** aufgelistet. Daher können Sie ihre Credits noch nicht lesen.

#### Beispiel für Kenntnisse B: Levels auflösen

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills/41002?include=levels
Authorization: Bearer <learner-or-admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "41002",
    "type": "skill",
    "attributes": {
      "name": "Data Visualization",
      "state": "Active"
    },
    "relationships": {
      "levels": {
        "data": [
          {"id": "41002_1", "type": "skillLevel"},
          {"id": "41002_2", "type": "skillLevel"}
        ]
      }
    }
  },
  "included": [
    {
      "id": "41002_1",
      "type": "skillLevel",
      "attributes": {
        "level": "1",
        "name": "Beginner",
        "maxCredits": 10
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}},
        "badge": {"data": {"id": "7701", "type": "badge"}}
      }
    },
    {
      "id": "41002_2",
      "type": "skillLevel",
      "attributes": {
        "level": "2",
        "name": "Proficient",
        "maxCredits": 25
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}}
      }
    }
  ]
}
```

Suchen Sie für jeden Eintrag in **data.relations.levels.data[]** den `included`-Eintrag mit **type = skillLevel** und der gleichen **id**. Lesen Sie dann `attributes.name` und `attributes.maxCredits`. Ebene 2 hat keine `badge`-Beziehung, da kein Abzeichen dafür konfiguriert ist.

#### Beispiel für Kenntnisse C: die konfigurierten Abzeichen hinzufügen

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills/41002?include=levels,levels.badge
Authorization: Bearer <learner-or-admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Die Antwort fügt einen Eintrag mit **type = badge** und **id = 7701** zu `included` mit Attributen wie `name`, `imageUrl` und `state` hinzu. Befolgen Sie die Kette **→ Stufen → Abzeichen**, die bei jedem Schritt mit (Typ, ID) übereinstimmen. Dieses Abzeichen ist das konfigurierte Abzeichen der Ebene. Dies bedeutet nicht, dass ein Teilnehmer es verdient hat; Das verdiente Abzeichen eines Teilnehmers ist die `learnerBadge`-Beziehung für die Benutzerkenntnisse.

#### Beispiel für Benutzerkenntnisse: die Lernstufe und den Lernfortschritt

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills?page[offset]=0&page[limit]=10&include=skillLevel,skillLevel.skill,learningObject
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

1. Lesen Sie für jeden **data[]**-Eintrag (Typ `userSkill`) `attributes.pointsEarned` und `attributes.dateAchieved`.
2. Folgen Sie **relations.skillLevel.data** auf `skillLevel` in `included`, und lesen Sie `maxCredits`, um den Fortschritt zu vergleichen.
3. Befolgen Sie von dieser Ebene aus **relations.skill.data** bis `skill`, und lesen Sie `name`.
4. **beziehungen.learningObject.data** ist ein Array von `learningObject` Verknüpfungen. Verschiedene Lerntypen teilen sich diesen einen Typ, sodass das ID-Präfix (`course:` oder `learningProgram:`) und die `attributes.loType` der enthaltenen Ressource Ihnen sagen, welche Art jeder Typ ist.

#### Beispiel für Kompetenz-Interesse: zwei Formen derselben Kenntnisbeziehung

Die `skill`-Beziehung für einen Zinssatz verweist auf eine `skill`-Ressource in beiden Zinssatztypen, aber die Ressource sieht anders aus:

| Zinsart | `relationships.skill.data.id` | Was `include=skill` zurückgibt |
| --- | --- | --- |
| `ADMIN_DEFINED` | `"41002"` | Die Kontokenntnisse mit `name`, `description`, `state` und `levels` |
| `INDUSTRY_ALIGNED` | `"external:903417"` | Kenntnisse nur mit `name`; Es hat keine Stufen und ist keine Kontokenntnisse. |

Ordnen Sie die Verknüpfung nach (Typ, ID) zu und überprüfen Sie, welche Attribute vorhanden sind, anstatt die vom Administrator definierte Form anzunehmen. `userSkills` wird nur für vom Administrator definierte Interessen zurückgegeben.

#### Fehlende Daten und nicht unterstützte Includes

- Eine saubere Antwort ohne `included`-Schlüssel ist normal.
- Ein unbekannter Beziehungsname gibt `MODEL_PATH_DOESNT_EXIST` zurück (&quot;Modellpfad ist nicht vorhanden&quot;). Ein Pfad mit mehr als sieben Segmenten gibt `TOO_LONG_MODEL_PATH` zurück (&quot;Modellpfad zu lang&quot;).
- Jede Anforderung mit `include` ist auf 10 Datensätze pro Seite beschränkt.
- Wenn eine zugehörige Ressource nicht geladen werden kann, kann die Antwort dennoch erfolgreich sein. Diese Verknüpfung kann weggelassen werden, oder die Verknüpfung kann ohne `included`-Eintrag beibehalten und einen `meta.errors`-Eintrag hinzufügen (`FEW_RESOURCE_LOAD_FAILED`, &quot;Einige Ressourcen konnten nicht geladen werden&quot;). Vergleichen Sie jede Verknüpfung mit `included`, bevor Sie sich darauf verlassen.
- Ein gültiger Include-Pfad gewährt keine zusätzlichen Berechtigungen. `include=user` folgt beispielsweise weiterhin der Rolle des Aufrufers und den Datenschutzregeln.

## Ressourcenfeld und Beziehungsreferenz

Die Ressourcenmodelle sind für Teilnehmer- und Administratortoken identisch. Ein im Modell aufgeführtes Feld kann in einer bestimmten Antwort immer noch fehlen. Behandeln Sie daher jedes Attribut als optional. Keines dieser Felder kann über die Kenntnisse-APIs geändert werden.

### Kenntnisse (`skill`)

| Attribut | Typ | Verfügbar für | Beschreibung |
| --- | --- | --- | --- |
| `name` | Zeichenfolge | Beide | Name der Kenntnisse |
| `description` | Zeichenfolge | Beide | Beschreibung der Kenntnisse; fehlt, wenn die Kenntnis keine Beschreibung enthält |
| `state` | Zeichenfolge | Beide | Aktueller Status der Kenntnisse, einschließlich Aktiv, Eingestellt oder Gelöscht für beibehaltene Definitionen. Überprüfen Sie den zurückgegebenen Status, bevor Sie Kenntnisse zur Auswahl anbieten |

| Beziehung | Ziel/Beschreibung |
| --- | --- |
| `levels` | skillLevel[]: die für die Kenntnisse definierten Stufen |

### Kenntnisstufe (`skillLevel`)

| Attribut | Typ | Verfügbar für | Beschreibung |
| --- | --- | --- | --- |
| `level` | Zeichenfolge | Beide | Die Ebenennummer als Zeichenfolge, z. B. `"1"` |
| `name` | Zeichenfolge | Beide | Name der Kenntnisstufe |
| `maxCredits` | Tage | Beide | Credits, die zum Erreichen des Levels erforderlich sind. Kann ein Dezimalwert sein |
| `type` | Zeichenfolge | Beide | In der API-Referenz aufgeführt, aber derzeit nicht zurückgegeben |

| Beziehung | Ziel/Beschreibung |
| --- | --- |
| `skill` | Kenntnisse: die Kenntnisse, zu denen diese Stufe gehört |
| `badge` | Abzeichen: das für diese Ebene konfigurierte Abzeichen, wenn ein |

### Benutzerkenntnisse (`userSkill`)

| Attribut | Typ | Verfügbar für | Beschreibung |
| --- | --- | --- | --- |
| `pointsEarned` | Tage | Beide | Kenntnisse, die der Benutzer für diese Stufe erworben hat. Keine Gamification-Punkte |
| `dateCreated` | Zeichenfolge | Beide | Als der Datensatz für die Benutzerkenntnisse erstellt wurde, im Format ISO 8601. Die API-Referenz beschreibt es als ein &quot;Erstellungsdatum für Kenntnisse&quot;, es gehört jedoch zu den Kenntnissen des Benutzers |
| `dateAchieved` | Zeichenfolge | Beide | Wenn der Benutzer die Stufe erreicht hat, im Format ISO 8601. Abwesend, wenn die Stufe nicht erreicht wurde |

| Beziehung | Ziel/Beschreibung |
| --- | --- |
| `skill` | Kenntnisse: die |
| `skillLevel` | skillLevel: die Ebene, die dieser Datensatz verfolgt |
| `user` | Benutzer: der Benutzer, zu dem der Datensatz gehört |
| `learningObject` | learningObject[]: Kurse und Lernprogramme, die dieser Kenntnisstufe zugeordnet sind, für die sich der Benutzer registriert hat |
| `learnerBadge` | userBadge: das Abzeichen, das der Benutzer für diese Stufe erworben hat, wenn ein |

### Kenntnisinteresse (`userSkillInterest`)

| Attribut | Typ | Verfügbar für | Beschreibung |
| --- | --- | --- | --- |
| `dateCreated` | Zeichenfolge | Beide | Als das Interesse hinzugefügt wurde, im Format ISO 8601 |
| `externalSkillName` | Zeichenfolge | Beide | Name der branchenorientierten Kenntnisse. Nur für `INDUSTRY_ALIGNED` Interessen und nicht immer für Administratortoken zurückgegeben; `include=skill` als Fallback verwenden |
| `source` | Zeichenfolge | Beide | Wie das Interesse hinzugefügt wurde. Anzeigen als zurückgegeben; die zulässigen Werte werden nicht veröffentlicht. |

| Beziehung | Ziel/Beschreibung |
| --- | --- |
| `skill` | Kenntnisse: Interessante Kenntnisse (`external:` Präfix für branchenorientierte Kenntnisse) |
| `user` | Benutzer: der Teilnehmer, der das Interesse hat |
| `userSkills` | userSkill[]: die Benutzerkenntnisse des Teilnehmers für diese Kenntnis. Nur vom Administrator definierte Interessen kann leer sein |

### Suchergebnis für Kompetenzinteresse (`skillInterestSearchResult`)

| Attribut | Typ | Verfügbar für | Beschreibung |
| --- | --- | --- | --- |
| `name` | Zeichenfolge | Beide | Name der entsprechenden Kenntnisse |

Diese Ressource hat keine Beziehungen. Verwenden Sie den `id`-Pfad als `{id}`-Pfadwert, wenn Sie Interesse hinzufügen.

### Interpretationsnotizen

- **Eine Kenntnisdefinition ist kein Teilnehmerdatensatz.** `GET /skills` listet die Kenntnisse im Konto für jeden Anrufer, einschließlich der Teilnehmer, auf. Es wird nicht angezeigt, welche Kenntnisse ein Teilnehmer hat. Verwenden Sie dafür `userSkills`.
- **Fortschritt versus Leistung.** Vergleichen Sie `userSkill.pointsEarned` mit der Ebene `maxCredits`, um den Fortschritt anzuzeigen. Ein vorhandenes `dateAchieved` bedeutet, dass die Stufe erreicht wurde.
- **Ein Interesse ist keine Leistung.** Ein vom Administrator definiertes Interesse kann eine leere `userSkills`-Beziehung haben, und ein branchenspezifisches Interesse hat nie eines.
- **Ein konfiguriertes Abzeichen ist kein erworbenes Abzeichen.** `skillLevel.badge` ist die Badge-Definition der Ebene. `userSkill.learnerBadge` ist der verdiente Preis des Teilnehmers.
- **Eingestellte und gelöschte Definitionen können sichtbar bleiben.** `GET /skills` schließt diese Status nicht standardmäßig aus. `filter.activeSkillsOnly=true` für Auswahl verwenden; eine lesbare Definition ist nicht unbedingt für ein neues Interesse in Betracht zu ziehen.

## Endpunkt 1

**GET /skills**

Listen Sie die Kenntnisdefinitionen im Konto mit ihren Stufen auf Anfrage auf. Verwenden Sie sie, um Kompetenzkataloge, Filter und Interessenwähler zu erstellen.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Teilnehmer:read | 50 U/min |
| Administration | admin:read | Nicht veröffentlicht |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `include` | Abfrage/Zeichenfolge | Optional | Beide | Zugehörige Ressourcen, die zurückgegeben werden sollen, z. B. `levels` und `levels.badge` |
| `page[offset]` | Abfrage/Ganzzahl | Optional. `0` | Beide | Startindex der zurückzugebenden Datensätze |
| `page[limit]` | Abfrage/Ganzzahl | Optional. `10` | Beide | Datensätze pro Seite. Die API-Referenz gibt maximal 10 an. Bis zu 100 werden ohne `include` akzeptiert. |
| `sort` | Abfrage/Zeichenfolge | Optional. `name` | Beide | Zulässig: `name`, `-name` |
| `ids` | Abfrage/Array | Optional | Beide | Bis zu 10 Kompetenz-IDs. Paging wird nicht angewendet, wenn `ids` gesendet wird. |
| `filter.excludeSkillInterest` | query / boolean | Optional | Beide | `true` lässt Kenntnisse aus, die der **Anrufer** als Interessen markiert hat |
| `filter.activeSkillsOnly` | query / boolean | Optional. `false` | Beide | `true` gibt nur aktive Kenntnisse zurück, ausgenommen eingestellte und gelöschte Kenntnisse. |

### Verhalten und Abhängigkeiten

- Beide Rollen erhalten die gleichen Definitionen von Kontokenntnissen. Ein Teilnehmertoken ist nicht auf die eigenen Kenntnisse des Teilnehmers beschränkt.
- **Eingestellte und gelöschte Kenntnisse können standardmäßig eingeschlossen werden.** Senden Sie `filter.activeSkillsOnly=true`, wenn Sie Kenntnisse zur Auswahl anbieten. Der Filter gilt auch, wenn Sie `ids` senden. Verwenden Sie den zurückgegebenen &quot;`state`&quot;, nicht den Namen, um festzustellen, ob Kenntnisse aktiv sind.
- **Es werden nur Kenntnisse mit mindestens einer Stufe zurückgegeben.**
- **Branchenspezifische Kenntnisse werden nicht zurückgegeben.** Verwenden Sie `GET /skillInterest/search` mit `INDUSTRY_ALIGNED`, um sie zu finden.
- **`filter.excludeSkillInterest=true`verwendet die eigenen Interessen des Aufrufers.** Mit einem Teilnehmertoken erhalten Sie &quot;Kenntnisse, die ich noch nicht ausgewählt habe&quot;, was für einen Interessenwähler nützlich ist. Mit einem Administrator-Token werden die Interessen des Administrators verwendet, um also eine Auswahl für einen anderen Teilnehmer zu erstellen, die Interessen dieses Teilnehmers zu lesen und die Liste in Ihrer Anwendung zu filtern. Dieser Filter wird nicht angewendet, wenn `ids` gesendet wird.
- **`ids`:** unbekannte IDs, nicht numerische IDs, IDs von einem anderen Konto und Kenntnisse ohne Stufen werden ohne Fehler aus dem Ergebnis ausgeschlossen. Die Antwort kann ein leeres Array sein. Die Ergebnisse werden nach Namen sortiert.
- In der API-Referenz wird die Sortierung nach Empfehlungswerten für einige Lernobjekte erwähnt. Dies gilt nicht für Kenntnisse und Fertigkeiten. Nur `name` und `-name` sind verfügbar.

**Erfolg:** HTTP 200 mit `skill` Array, `links.self` und `links.next`, wenn die Seite voll ist. **Typische Fehler:** eine Seitengröße über dem Grenzwert, mehr als 10 IDs, ein nicht unterstützter Sortierwert, ein ungültiger Include-Pfad oder ein Token ohne den erforderlichen Umfang.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus und die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors).
2. Wenn eine erwartete Kenntnis fehlt, bitten Sie den **Administrator**, die Kenntnis auf der Seite **Kenntnisse** zu überprüfen: bestätigen Sie, dass es in diesem Konto vorhanden ist, dass es mindestens eine Stufe hat und ob es sich auf der Registerkarte **Eingestellt** befindet.
3. Es ist keine Autorenänderung erforderlich, um Kenntnisdefinitionen aufzulisten.

### Beispiele

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills?page[offset]=0&page[limit]=10&sort=name&filter.activeSkillsOnly=true&include=levels
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills?ids=41002,41017&filter.activeSkillsOnly=false
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Beispielantwort (gekürzt)**

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/skills?page[offset]=0&page[limit]=2&sort=name",
    "next": "https://learningmanager.adobe.com/primeapi/v2/skills?page[offset]=2&page[limit]=2&sort=name"
  },
  "data": [
    {
      "id": "41002",
      "type": "skill",
      "attributes": {"name": "Data Visualization", "state": "Active"},
      "relationships": {"levels": {"data": [{"id": "41002_1", "type": "skillLevel"}]}}
    },
    {
      "id": "41017",
      "type": "skill",
      "attributes": {"name": "Negotiation", "state": "Retired"},
      "relationships": {"levels": {"data": [{"id": "41017_1", "type": "skillLevel"}]}}
    }
  ]
}
```

## Endpunkt 2

**GET /skills/{id}**

Lesen Sie eine Qualifikationsdefinition. Fügen Sie `include=levels` hinzu, um die Ebenennamen, Credits und konfigurierten Abzeichen zu lesen.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Teilnehmer:read | 20 U/min |
| Administration | admin:read | Nicht veröffentlicht |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `id` | Pfad/Zeichenfolge | Erforderlich | Beide | Die Kenntnis-ID, z. B. `41002` |
| `include` | Abfrage/Zeichenfolge | Optional | Beide | Zugehörige Ressourcen, die zurückgegeben werden sollen, z. B. `levels` und `levels.badge` |

### Verhalten und Abhängigkeiten

- Dieser Vorgang hat keinen reinen aktiven Filter und kann beibehaltene eingestellte oder gelöschte Definitionen zurückgeben. Überprüfen Sie `state`, bevor Sie eine zurückgegebene Qualifikation zur Auswahl anbieten.
- Eine unbekannte ID, eine ID von einem anderen Konto, eine nicht numerische ID oder eine Kenntnis ohne Stufen gibt HTTP 400 mit `code` `OBJECT_DOESNT_EXIST` zurück (&quot;Objekt ist nicht vorhanden&quot;). 404 oder ein leeres `data` wird nicht zurückgegeben.
- Verwenden Sie die reine numerische ID. Branchenspezifische Kenntnisse (`external:` IDs) sind keine Kontokenntnisse und können mit diesem Vorgang nicht gelesen werden.

**Erfolg:** HTTP 200 mit einer `skill`-Ressource und `included`, wenn angefordert.

### Anforderungsfehler lösen

1. Kopieren Sie für `OBJECT_DOESNT_EXIST` die ID aus einer `GET /skills`-Antwort für dasselbe Regionalkonto, und wiederholen Sie den Vorgang.
2. Bitten Sie den **Administrator**, auf der Seite **Kenntnisse** zu bestätigen, dass die Kenntnisse vorhanden sind, mindestens eine Stufe besitzen und nicht gelöscht wurden.
3. Weitere Fehler finden Sie unter [Fehlerbehebung](#troubleshoot-errors).

### Beispiele

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills/41002?include=levels,levels.badge
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Eine Beispielantwort finden Sie im [Kenntnisbeispiel B](#skill-example-b-resolve-the-levels).

## Endpunkt 3

**GET /skillInterest/search**

Suchen Sie nach aktiven Kenntnissen anhand des Namens, sodass ein Teilnehmer Kenntnisse auswählen kann, die als Interessen hinzugefügt werden sollen.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Teilnehmer:read | 15 U/min |
| Administration | admin:read | Nicht veröffentlicht |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `filter.skillInterestTypes` | Abfrage/Zeichenfolge | Erforderlich | Beide | Zulässig: `ADMIN_DEFINED`, `INDUSTRY_ALIGNED` |
| `nameStartsWith` | Abfrage/Zeichenfolge | Optional | Beide | Text, nach dem in Kenntnisnamen gesucht werden soll |
| `page[cursor]` | Abfrage/Zeichenfolge | Optional | Beide | Cursor aus `links.next` der vorherigen Seite |
| `page[limit]` | Abfrage/Ganzzahl | Optional. `10` | Beide | Datensätze pro Seite. Verwenden Sie 10 oder weniger |

### Verhalten und Abhängigkeiten

- Für beide Interessenarten werden nur **aktive** Kenntnisse zurückgegeben. Eingestellte Kenntnisse werden nicht angezeigt.
- `ADMIN_DEFINED` durchsucht die Kenntnisse des Kontos. `INDUSTRY_ALIGNED` durchsucht die branchenspezifische Qualifikationsliste und erfordert, dass branchenspezifische Qualifikationen für das Konto aktiviert werden; Andernfalls wird HTTP 400 mit der Meldung &quot;Branchenspezifische Kenntnisse sind für dieses Konto nicht aktiviert&quot; zurückgegeben. Wenden Sie sich an Ihren Administrator.&quot; (wird als zurückgegeben geschrieben).
- Der API-Verweis beschreibt die Zuordnung als Namen, die den Text enthalten, während der Parameter den Namen `nameStartsWith` hat. Der Suchdienst führt den Abgleich durch, testet also mit eigenen Namen für Kenntnisse und sendet immer mindestens ein paar Zeichen, anstatt auf das Ergebnis einer leeren Suche zurückzugreifen.
- Die Ergebnisse umfassen nur `id`, `type` (`skillInterestSearchResult`) und `name`. Es ist kein `include`-Parameter vorhanden.
- Fahren Sie mit `links.next` fort. Ein `next`-Link wird nur zurückgegeben, wenn der Suchdienst eine andere Seite meldet. Der Cursor ist deckend.
- Für `ADMIN_DEFINED` Ergebnisse ist `id` die ID der Kontokenntnisse. Für `INDUSTRY_ALIGNED` Ergebnisse übergeben Sie die zurückgegebene `id` an den Add-Vorgang genau wie zurückgegeben, und bestätigen Sie das Format in Ihrem Testkonto, bevor Sie darauf aufbauen.

**Erfolg:** HTTP 200 mit einem `skillInterestSearchResult`-Array, das leer sein kann. **Typische Fehler:** Zinssatztyp fehlt oder falsch geschrieben, branchenorientierte Kenntnisse sind nicht aktiviert, oder ein Token ohne den erforderlichen Umfang.

### Anforderungsfehler lösen

1. Senden Sie für &quot;Fehlender Parameter&quot; oder &quot;`FIELD_TYPE_INCORRECT`&quot; &quot;`filter.skillInterestTypes=ADMIN_DEFINED`&quot; oder &quot;`INDUSTRY_ALIGNED`&quot; in Großbuchstaben.
2. Bitten Sie den **Administrator**, für die branchenorientierte Nachricht zu bestätigen, dass branchenorientierte Kenntnisse für das Konto aktiviert sind. Verwenden Sie `ADMIN_DEFINED`, bis sie sich befinden.
3. Wenn eine erwartete, vom Administrator definierte Kenntnis nicht gefunden wird, bitten Sie den **Administrator**, zu überprüfen, ob sie auf der Seite **Kenntnisse** aktiv ist.

### Beispiele

```http
GET https://learningmanager.adobe.com/primeapi/v2/skillInterest/search?filter.skillInterestTypes=ADMIN_DEFINED&nameStartsWith=Data&page[limit]=10
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Beispielantwort**

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/skillInterest/search?filter.skillInterestTypes=ADMIN_DEFINED&nameStartsWith=Data&page[limit]=10"
  },
  "data": [
    {"id": "41002", "type": "skillInterestSearchResult", "attributes": {"name": "Data Visualization"}},
    {"id": "41055", "type": "skillInterestSearchResult", "attributes": {"name": "Data Governance"}}
  ]
}
```

## Endpunkt 4

**GET /users/{userId}/skillInterests**

Listen Sie die Kenntnisse auf, die ein Benutzer als Interessen ausgewählt hat, und zwar jeweils für einen Interessentyp.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Teilnehmer:read | 15 U/min |
| Administration | admin:read | Nicht veröffentlicht |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `userId` | Pfad/Zeichenfolge | Erforderlich | Beide | Der Benutzer, dessen Interessen Sie verfolgen möchten. Teilnehmer müssen ihre eigene ID verwenden |
| `filter.skillInterestTypes` | Abfrage/Zeichenfolge | Erforderlich | Beide | Zulässig: `ADMIN_DEFINED`, `INDUSTRY_ALIGNED` |
| `include` | Abfrage/Zeichenfolge | Optional | Beide | Zugehörige Ressourcen wie `skill`, `userSkills` und `userSkills.skillLevel` |
| `page[offset]` | Abfrage/Ganzzahl | Optional. `0` | Beide | Startindex der zurückzugebenden Datensätze |
| `page[limit]` | Abfrage/Ganzzahl | Optional. `10` | Beide | Datensätze pro Seite. Die API-Referenz gibt maximal 10 an. Bis zu 100 werden ohne `include` akzeptiert. |
| `sort` | Abfrage/Zeichenfolge | Optional. `dateCreated` | Beide | Zulässig: `dateCreated` (älteste zuerst), `-dateCreated` (neueste zuerst) |

### Verhalten und Abhängigkeiten

- **Ein Typ pro Anforderung.** Admin-definierte und branchenorientierte Interessen werden niemals vermischt. Um beide anzuzeigen, senden Sie zwei Anforderungen.
- Der `INDUSTRY_ALIGNED`-Typ erfordert, dass branchenorientierte Kenntnisse für das Konto aktiviert werden. Diese Prüfung findet vor jeder anderen Prüfung statt, sodass die Anforderung auch dann nicht erfolgreich ist, wenn ein Teilnehmer seine eigenen Interessen liest.
- **Teilnehmertoken sind eigenständig.** Die ID eines anderen Benutzers gibt `USER_MISMATCH` zurück (&quot;Benutzerkonflikt&quot;).
- **Administratortoken:** Eine unbekannte oder inaktive Benutzer-ID wird nicht als Fehler gemeldet. Die Antwort ist ein leeres Array. Bestätigen Sie den Benutzer mit den Benutzer-APIs, wenn ein leeres Ergebnis unerwartet eintritt.
- Der Datensatz &quot;`id`&quot; ist die Kenntnis-ID. `relationships.skill.data.id` ist die ID der Kontokenntnisse für vom Administrator definierte Interessen und `external:<number>` für branchenorientierte Interessen.
- Interesse an eingestellten Qualifikationen werden weiterhin zurückgegeben. Überprüfen Sie die Kenntnisse `state` mit `include=skill`, wenn Sie sie ausblenden müssen.
- `userSkills` verknüpft die Benutzerkenntnisse des Teilnehmers für dieselbe Kenntnis. Es wird nur für vom Administrator definierte Interessen zurückgegeben und kann leer sein, wenn der Teilnehmer noch keinen Fortschritt hat.
- `externalSkillName` wird für branchenorientierte Interessen an Teilnehmerantworten zurückgegeben, kann jedoch in Administratorantworten fehlen. Verwenden Sie `include=skill`, und lesen Sie die `name` der enthaltenen Kenntnisse als Fallback.
- In der API-Referenz wird die Sortierung nach Empfehlungswerten für einige Lernobjekte erwähnt. Das gilt hier nicht.

**Erfolg:** HTTP 200 mit einem `userSkillInterest`-Array, das leer sein kann. **Typische Fehler:** fehlender Interessentyp, nicht aktivierte branchenorientierte Kenntnisse, die ID eines anderen Benutzers mit einem Teilnehmertoken, Seitengröße oder Include-Fehler.

### Anforderungsfehler lösen

1. Fügen Sie für &quot;Fehlender Parameter&quot; oder &quot;`FIELD_TYPE_INCORRECT`&quot; `filter.skillInterestTypes=ADMIN_DEFINED` oder `INDUSTRY_ALIGNED` hinzu.
2. Rufen Sie für `USER_MISMATCH` `GET /user` mit demselben Teilnehmertoken an und verwenden Sie diese ID.
3. Bitten Sie den **Administrator**, für die branchenorientierte Nachricht zu bestätigen, dass branchenorientierte Kenntnisse für das Konto aktiviert sind.
4. Wenn das Administratorergebnis unerwartet leer ist, bitten Sie den **Administrator**, den Benutzer in **Benutzer** zu bestätigen und zu bestätigen, dass der Teilnehmer Interessen dieses Typs hinzugefügt hat.

### Beispiele

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[offset]=0&page[limit]=10&sort=-dateCreated&include=skill,userSkills
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/skillInterests?filter.skillInterestTypes=INDUSTRY_ALIGNED&page[limit]=10&include=skill
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Beispielantwort (vom Administrator definiert, gekürzt)**

```json
{
  "data": [
    {
      "id": "41002",
      "type": "userSkillInterest",
      "attributes": {
        "dateCreated": "2026-03-04T09:15:00.000Z"
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}},
        "user": {"data": {"id": "10234567", "type": "user"}},
        "userSkills": {"data": [{"id": "10234567_41002_1", "type": "userSkill"}]}
      }
    }
  ],
  "included": [
    {
      "id": "41002",
      "type": "skill",
      "attributes": {"name": "Data Visualization", "state": "Active"}
    },
    {
      "id": "10234567_41002_1",
      "type": "userSkill",
      "attributes": {"pointsEarned": 4, "dateCreated": "2026-02-11T08:00:00.000Z"}
    }
  ]
}
```

**Beispielantwort (Branchenspezifisch, gekürzt)**

```json
{
  "data": [
    {
      "id": "903417",
      "type": "userSkillInterest",
      "attributes": {
        "dateCreated": "2026-05-20T14:02:11.000Z",
        "externalSkillName": "Cloud Security"
      },
      "relationships": {
        "skill": {"data": {"id": "external:903417", "type": "skill"}},
        "user": {"data": {"id": "10234567", "type": "user"}}
      }
    }
  ]
}
```

## Endpunkt 5

**POST /users/{userId}/skillInterest/{id}**

Kenntnisse zu den Interessen eines Benutzers hinzufügen. Teilnehmer können Interessen für sich selbst hinzufügen. Administratoren können sie einem Benutzer im Konto hinzufügen.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Teilnehmer:write | 15 U/min |
| Administration | admin:write | Nicht veröffentlicht |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `userId` | Pfad/Zeichenfolge | Erforderlich | Beide | Der Benutzer, für den das Interesse hinzugefügt werden soll. Teilnehmer müssen ihre eigene ID verwenden |
| `id` | Pfad/Zeichenfolge | Erforderlich | Beide | Die bloße numerische Kenntnis-ID ohne Präfix `external:` |
| `filter.skillInterestTypes` | Abfrage/Zeichenfolge | Erforderlich | Beide | Zulässig: `ADMIN_DEFINED`, `INDUSTRY_ALIGNED` Die Kenntnisse in `id` müssen übereinstimmen. |

**Anforderungstext: none.** Diese POST verwendet Pfadwerte und einen Abfrageparameter. Senden Sie keine JSON-Nachricht.

### Validierungsauftrag

Die folgenden Prüfungen werden in dieser Reihenfolge ausgeführt. Der erste Fehler bestimmt den Fehler.

1. **Erforderlicher Abfrageparameter:** Ein fehlender `filter.skillInterestTypes` gibt &quot;Fehlender Parameter&quot; zurück.
2. **Berechtigungen und zulässige Werte:** Ein Token ohne den erforderlichen Umfang gibt `UNAUTHORIZED_ACCESS` zurück (HTTP 401). Ein Zinssatztyp, der nicht einer der zulässigen Werte ist, gibt `FIELD_TYPE_INCORRECT` zurück.
3. **Branchenspezifische Kenntnisse aktiviert:** nur für `INDUSTRY_ALIGNED`. Fehler: &quot;Branchenspezifische Kenntnisse sind für dieses Konto nicht aktiviert. Wenden Sie sich an Ihren Administrator.&quot;
4. **Selbstüberprüfung des Teilnehmers:** Ein Teilnehmertoken mit der ID eines anderen Benutzers gibt `USER_MISMATCH` zurück.
5. **Bereits hinzugefügt:** &quot;Dieses Kenntnisinteresse wurde bereits für den Benutzer hinzugefügt&quot;.
6. **Kenntnisse vorhanden:** &quot;Ungültige Kenntnisse-ID&quot;, wenn die ID keine Kenntnisse im Konto (vom Administrator definiert) oder in der branchenspezifischen Kenntnisliste (branchenspezifisch ausgerichtet) ist.
7. **Verarbeitung:**, wenn die Zinsen nicht gespeichert werden können, lautet die Antwort: &quot;Der Benutzer darf keine Qualifikationsinteressen hinzufügen&quot;, &quot;Es ist ein interner Fehler beim Registrieren der Qualifikationsinteressen für den angegebenen Benutzer vorhanden&quot;, &quot;Dieses Qualifikationsinteresse wird für den Benutzer nicht hinzugefügt&quot; oder HTTP 401 mit &quot;Die Verwendung ist nicht autorisiert, die Qualifikationsinteressen zu registrieren&quot; (als zurückgegeben geschrieben).

Alle diese Fehler geben HTTP 400 zurück, mit Ausnahme der Berechtigungsfehler, die HTTP 401 zurückgeben.

### Verhalten und Abhängigkeiten

- **Eingestellte und gelöschte, vom Administrator definierte Kenntnisse können nicht als neue Interessen hinzugefügt werden.** Die Anforderung wird mit HTTP 400 abgelehnt. Wählen Sie aktive IDs von `GET /skillInterest/search` oder `GET /skills?filter.activeSkillsOnly=true` aus.
- Verwenden Sie den gleichen Interesse-Typ, den Sie verwendet haben, um nach Kenntnissen zu suchen. Eine mit `INDUSTRY_ALIGNED` gesendete, vom Administrator definierte Kenntnisse-ID wird stattdessen mit der branchenspezifischen Kenntnisliste verglichen und kann fehlschlagen oder auf andere Kenntnisse verweisen.
- Die API bestätigt nicht separat, dass der Zielbenutzer eines Administrators vorhanden und aktiv ist. Bestätigen Sie den Benutzer mit den Benutzer-APIs, bevor Sie Interessen für sie hinzufügen.
- Es gibt keinen Schlüssel zur Vermeidung von Duplikaten, und die Anforderung ist nicht idempotent: Wenn Sie es erneut senden, nachdem der Erfolg &quot;bereits hinzugefügt&quot; zurückgegeben hat.

**Erfolg:** HTTP 200 mit einem **leeren Textkörper**. Die Antwort enthält nicht das neue Interesse.

### Interesse für einen Testteilnehmer hinzufügen

**Vor dem Testen:**

- **Rolle und Berechtigung:** Wählen Sie **Teilnehmer** mit einem Teilnehmer:write-Token für die eigene ID des Teilnehmers oder **Administrator** mit einem Admin:write-Token aus.
- **zu ersetzende IDs:** Ersetzen von `10234567` durch die Benutzer-ID des Testteilnehmers (von `GET /user` für ein Teilnehmertoken) und von `41002` durch eine ID für aktive Kenntnisse von `GET /skillInterest/search`.
- **Voraussetzungen:** die Kenntnisse sind im Konto aktiv, der Teilnehmer hat dieses Interesse noch nicht, und für `INDUSTRY_ALIGNED` hat der Administrator bestätigt, dass branchenorientierte Kenntnisse aktiviert sind.

Die Beispiel-IDs sind Platzhalter und funktionieren in Ihrem Konto nicht wie geschrieben.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/10234567/skillInterest/41002?filter.skillInterestTypes=ADMIN_DEFINED
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Kein Anforderungstext.

**Bestätigen Sie das Ergebnis:** Aufruf `GET /users/10234567/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&sort=-dateCreated&page[limit]=10` und suchen Sie nach einem Eintrag, dessen `id` `41002` ist. Verwenden Sie &quot;`filter.skillInterestTypes=INDUSTRY_ALIGNED`&quot; und suchen Sie nach &quot;`relationships.skill.data.id` `external:<id>`&quot;, um ein branchenspezifisches Interesse zu erhalten.

### Anforderungsfehler lösen

1. Lesen Sie für &quot;bereits hinzugefügt&quot; die Interessen des Teilnehmers; das Interesse ist bereits vorhanden und es sind keine Änderungen erforderlich.
2. Kopieren Sie für &quot;Ungültige Kenntnisse-ID&quot; die ID von `GET /skillInterest/search` mit demselben Zinssatztyp. Bitten Sie den **Administrator** zu bestätigen, dass die vom Administrator definierten Kenntnisse in diesem Konto vorhanden sind.
3. Verwenden Sie für `USER_MISMATCH` die eigene ID des Teilnehmers aus `GET /user`.
4. Bitten Sie den **Administrator**, für die branchenorientierte Nachricht zu bestätigen, dass branchenorientierte Kenntnisse für das Konto aktiviert sind.
5. Für HTTP 400 mit dem Titel &quot;FORBIDDEN&quot; und `source.info` &quot;Der Benutzer darf keine Kompetenzinteressen hinzufügen&quot; bitten Sie den **Administrator** zu überprüfen, ob die Option &quot;Kenntnisse erschließen&quot; für die Auswahl von Teilnehmerinteressen aktiviert ist. Bitten Sie für die HTTP 401-Verarbeitungsmeldung den **Integrationsadministrator**, die Berechtigungen der Anwendung zu überprüfen.
6. Überprüfen Sie für HTTP 400 mit dem Titel &quot;Ein interner Fehler ist aufgetreten&quot; und `source.info` &quot;Dieses Kenntnisinteresse wird für den Benutzer nicht hinzugefügt&quot;, ob die ausgewählte vom Administrator definierte Kenntnis aktiv ist. keine unveränderten eingestellten oder gelöschten Kenntnisse erneut versuchen. Bei anderen Verarbeitungsfehlern sollten Sie die Interessen des Teilnehmers lesen, bevor Sie entscheiden, ob er den Vorgang wiederholen möchte.

## Endpunkt 6

**DELETE /users/{userId}/skillInterest/{id}**

Kenntnisse aus den Interessen eines Benutzers entfernen.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Teilnehmer:write | 15 U/min |
| Administration | admin:write | Nicht veröffentlicht |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `userId` | Pfad/Zeichenfolge | Erforderlich | Beide | Der Benutzer, dem die Zinsen entzogen werden sollen. Teilnehmer müssen ihre eigene ID verwenden |
| `id` | Pfad/Zeichenfolge | Erforderlich | Beide | Die bloße numerische Kenntnis-ID ohne Präfix `external:` |
| `filter.skillInterestTypes` | Abfrage/Zeichenfolge | Erforderlich | Beide | Zulässig: `ADMIN_DEFINED`, `INDUSTRY_ALIGNED` |

**Anforderungstext: none.**

### Validierungsauftrag

1. `filter.skillInterestTypes` fehlt: &quot;Fehlender Parameter&quot;.
2. Berechtigungen und zulässige Werte: `UNAUTHORIZED_ACCESS` (HTTP 401) oder `FIELD_TYPE_INCORRECT`.
3. Branchenspezifische Kenntnisse aktiviert (`INDUSTRY_ALIGNED`).
4. Selbstprüfung für Teilnehmer: `USER_MISMATCH`
5. Gegenwärtiges Interesse: &quot;Dieses Kenntnisinteresse wird dem Benutzer nicht hinzugefügt&quot;, wenn der Benutzer dieses Interesse nicht hat.
6. Kenntnisse vorhanden: &quot;Ungültige Kenntnisse-ID&quot;.

### Verhalten und Abhängigkeiten

- Das Entfernen eines Interesses ändert nicht die Benutzerkenntnisse, Credits, Abzeichen oder Registrierungen des Teilnehmers.
- **HTTP 200 mit einem leeren Textkörper wird zurückgegeben, sobald die Prüfungen bestanden haben, selbst wenn die Entfernung danach nicht abgeschlossen werden konnte.** Bestätigen Sie das Ergebnis immer mit einem Lesevorgang.
- Wenn Sie die Anforderung nach einer erfolgreichen Entfernung erneut senden, wird &quot;Dieses Kenntnisinteresse wird für den Benutzer nicht hinzugefügt&quot; zurückgegeben.

### Interesse für einen Testteilnehmer entfernen

**Verwenden Sie vor dem Testen:** die gleiche Rolle, die gleichen Berechtigungen und die gleichen ID-Regeln wie beim Hinzufügen. Ersetzen Sie `10234567` durch die ID des Testteilnehmers und `41002` durch eine Interessen-ID von `GET /users/{userId}/skillInterests`.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/10234567/skillInterest/41002?filter.skillInterestTypes=ADMIN_DEFINED
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Kein Anforderungstext.

**Bestätigen Sie das Ergebnis:** Lesen Sie die Interessen des Teilnehmers mit dem gleichen Interessentyp und überprüfen Sie, ob `41002` nicht mehr aufgeführt ist. Wenn es noch aufgelistet ist, warten Sie kurz und lesen Sie es erneut, bevor Sie das DELETE wiederholen.

### Anforderungsfehler lösen

1. Lesen Sie unter &quot;Dieses Kenntnisinteresse wird nicht für den Benutzer hinzugefügt&quot; die Interessen des Teilnehmers. Das Interesse ist nicht vorhanden, sodass keine Änderung erforderlich ist; Überprüfen Sie auch, ob Sie den richtigen Zinssatztyp verwendet haben.
2. Kopieren Sie für &quot;Ungültige Kenntnisse-ID&quot; die ID aus der Interessensliste des Teilnehmers.
3. Führen Sie für `USER_MISMATCH` oder die branchenorientierte Nachricht dieselben Schritte aus wie für den Vorgang zum Hinzufügen.

## Endpunkt 7

**GET /users/{userId}/userSkills**

Listen Sie die Qualifikationsdatensätze eines Benutzers auf, einen pro Qualifikationsstufe, mit den gesammelten Credits und den Abschlussdaten.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Teilnehmer:read | 20 U/min |
| Administration | admin:read | Nicht veröffentlicht |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `userId` | Pfad/Zeichenfolge | Erforderlich | Beide | Der Benutzer, dessen Kenntnisse Sie benötigen. Teilnehmer müssen ihre eigene ID verwenden |
| `include` | Abfrage/Zeichenfolge | Optional | Beide | Zugehörige Ressourcen wie `skill`, `skillLevel`, `learningObject` und `learnerBadge` |
| `page[offset]` | Abfrage/Ganzzahl | Optional. `0` | Beide | Startindex der zurückzugebenden Datensätze |
| `page[limit]` | Abfrage/Ganzzahl | Optional. `10` | Beide | Datensätze pro Seite. Die API-Referenz gibt maximal 10 an. Bis zu 100 werden ohne `include` akzeptiert. |
| `sort` | Abfrage/Zeichenfolge | Optional. `dateAchieved` | Beide | Zulässig: `dateAchieved` (älteste zuerst), `-dateAchieved` (neueste zuerst) |
| `ids` | Abfrage/Array | Optional | Beide | Bis zu 10 Benutzerkenntnisse-IDs, die dem Pfadbenutzer gehören. Paging wird nicht angewendet, wenn `ids` gesendet wird. |
| `restrictPageLimitIncludes` | query / boolean | Optional. `false` | Beide | Hat keine Wirkung. Nicht fixieren. |

### Verhalten und Abhängigkeiten

- **Teilnehmertoken sind eigenständig.** Die ID eines anderen Benutzers gibt `USER_MISMATCH` zurück (&quot;Benutzerkonflikt&quot;).
- **Jede ID in `ids` muss mit der ID des Pfadbenutzers** für beide Rollen beginnen. Andernfalls wird `INCORRECT_FIELD_VALUE` mit &quot;Einige der IDs gehören nicht zum Benutzer&quot; zurückgegeben. IDs, die den richtigen Benutzer haben, aber nicht vorhanden sind, werden ohne Fehler ausgelassen.
- **Ein Datensatz pro Kenntnisstufe.** Ein Benutzer kann einen Datensatz für eine Stufe haben, für die noch keine Credits oder ein Abschlussdatum vorliegen. Datensätze ohne `dateAchieved` werden nach den datierten Datensätzen aufgelistet.
- **Administratortoken:** Eine Administratorlistenanforderung für einen Benutzer, der nicht im Konto enthalten ist, kann `OBJECT_DOESNT_EXIST` zurückgeben. Anforderungen mit `ids` überprüfen den Benutzer nicht.
- In der API-Referenz wird die Sortierung nach Empfehlungswerten für einige Lernobjekte erwähnt. Das gilt hier nicht.

**Erfolg:** HTTP 200 mit einem `userSkill`-Array, das für einen Benutzer ohne Kenntnisse leer sein kann. **Typische Fehler:** die ID eines anderen Benutzers mit einem Teilnehmertoken, IDs, die zu einem anderen Benutzer gehören, mehr als 10 IDs, Seitengröße oder Include-Fehler.

### Anforderungsfehler lösen

1. Rufen Sie für `USER_MISMATCH` `GET /user` mit dem Teilnehmertoken auf und verwenden Sie diese ID.
2. Kopieren Sie unter &quot;Einige der IDs gehören nicht zum Benutzer.&quot; die IDs aus der eigenen Listenantwort dieses Benutzers.
3. Wenn erwartete Kenntnisse fehlen, bitten Sie den **Administrator**, zu überprüfen, ob die Kenntnisse dem Teilnehmer zugewiesen sind oder dem Lernen zugeordnet sind, für das der Teilnehmer registriert ist, und bitten Sie den **Autor**, **Einstellungen > Kurskenntnisse** für den Kurs zu überprüfen.

### Beispiele

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills?page[offset]=0&page[limit]=10&sort=-dateAchieved&include=skill,skillLevel
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills?ids=10234567_41002_1,10234567_41002_2
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Beispielantwort (gekürzt)**

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills?page[offset]=0&page[limit]=10&sort=-dateAchieved&include=skill,skillLevel"
  },
  "data": [
    {
      "id": "10234567_41002_1",
      "type": "userSkill",
      "attributes": {
        "pointsEarned": 10,
        "dateCreated": "2026-02-11T08:00:00.000Z",
        "dateAchieved": "2026-04-02T16:45:10.000Z"
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}},
        "skillLevel": {"data": {"id": "41002_1", "type": "skillLevel"}},
        "user": {"data": {"id": "10234567", "type": "user"}},
        "learningObject": {"data": [{"id": "course:5503321", "type": "learningObject"}]}
      }
    },
    {
      "id": "10234567_41002_2",
      "type": "userSkill",
      "attributes": {
        "pointsEarned": 6.5,
        "dateCreated": "2026-04-02T16:45:10.000Z"
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}},
        "skillLevel": {"data": {"id": "41002_2", "type": "skillLevel"}},
        "user": {"data": {"id": "10234567", "type": "user"}},
        "learningObject": {"data": [{"id": "learningProgram:88012", "type": "learningObject"}]}
      }
    }
  ],
  "included": [
    {"id": "41002", "type": "skill", "attributes": {"name": "Data Visualization", "state": "Active"}},
    {"id": "41002_1", "type": "skillLevel", "attributes": {"level": "1", "name": "Beginner", "maxCredits": 10}},
    {"id": "41002_2", "type": "skillLevel", "attributes": {"level": "2", "name": "Proficient", "maxCredits": 25}}
  ]
}
```

Der erste Datensatz hat eine `dateAchieved`, daher wird Stufe 1 erreicht. Der zweite hat 6,5 der 25 Credits erhalten, die für Stufe 2 erforderlich sind, und hat keine `dateAchieved`, daher wird er gerade ausgeführt.

## Endpunkt 8

**GET /users/{userId}/userSkills/{id}**

Lesen Sie einen Datensatz für die Benutzerkenntnisse.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Teilnehmer:read | 15 U/min |
| Administration | admin:read | Nicht veröffentlicht |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `userId` | Pfad/Zeichenfolge | Erforderlich | Beide | Der Benutzer, zu dem der Datensatz gehört. Teilnehmer müssen ihre eigene ID verwenden |
| `id` | Pfad/Zeichenfolge | Erforderlich | Beide | Die Benutzerkenntnisse-ID, z. B. `10234567_41002_1` |
| `include` | Abfrage/Zeichenfolge | Optional | Beide | Zugehörige Ressourcen wie `skill`, `skillLevel`, `learningObject` und `learnerBadge` |

### Verhalten und Abhängigkeiten

- Der erste Teil von `id` muss der Pfad `userId` sein. Andernfalls gibt die Anforderung auch für Administratortoken `USER_MISMATCH` zurück.
- Teilnehmertoken können nur ihre eigenen Datensätze lesen. Die ID eines anderen Benutzers gibt `USER_MISMATCH` zurück.
- Eine wohlgeformte ID, die für diesen Benutzer nicht vorhanden ist, gibt HTTP 400 mit `code` `OBJECT_DOESNT_EXIST` zurück.
- Kopieren Sie die ID aus einer Listenantwort. Erstellen Sie es nicht aus Kenntnissen und Ebenen-IDs, es sei denn, Sie haben bestätigt, dass der Datensatz vorhanden ist.

**Erfolg:** HTTP 200 mit einer `userSkill`-Ressource und `included`, wenn angefordert.

### Anforderungsfehler lösen

1. Überprüfen Sie für `USER_MISMATCH`, dass die ID mit derselben Benutzer-ID wie der Pfad beginnt und für ein Teilnehmertoken, dass es sich um die ID des Aufrufers von `GET /user` handelt.
2. Für `OBJECT_DOESNT_EXIST` listen Sie die Kenntnisse des Benutzers auf und kopieren Sie eine vorhandene ID.
3. Wenn der Teilnehmer diese Stufe haben soll, bitten Sie den **Administrator**, die Qualifikationszuweisung des Teilnehmers zu überprüfen, und den **Autor**, die Credits zu überprüfen, die dem entsprechenden Lernen zugewiesen sind.

### Beispiele

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills/10234567_41002_1?include=skillLevel,skillLevel.badge,learnerBadge
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Wenn der Teilnehmer das Abzeichen für die Stufe erworben hat, verknüpft `data.relationships.learnerBadge.data` eine `userBadge`. Lesen Sie die Datei über `included` und behalten Sie die ID genau wie zurückgegeben bei. `skillLevel.badge` gibt die konfigurierte Abzeichendefinition zurück, die unabhängig davon vorhanden ist, ob der Teilnehmer sie erworben hat.

## Fehlerbehebung

Überprüfen Sie den Antwortstatus und die Fehlerdetails. Fehler geben ein JSON-Objekt mit `status`, `title` und normalerweise `source.info` zurück. Nur `OBJECT_DOESNT_EXIST` legt auch `code` fest. Antworten, die von einem Gateway vor der API kommen, können einen anderen Body oder gar kein JSON haben.

Die API gibt HTTP 400 für jeden Fehler zurück, mit Ausnahme von Berechtigungs- und Anmeldeproblemen, die HTTP 401 zurückgeben. Statuswerte wie 403, 404, 405, 406, 415, 429 und 5xx werden vom Gateway bereitgestellt.

**Wichtig:** Eine 400-Antwort beschreibt ein Problem mit der Anforderung oder den Daten. Wenn Sie es erneut unverändert senden, wird dasselbe Ergebnis zurückgegeben. Korrigieren Sie zuerst die Anfrage und lesen Sie für POST oder DELETE die Interessen der Teilnehmer, bevor Sie es erneut versuchen.

### Zugriffstoken- oder Berechtigungsproblem (`UNAUTHORIZED_ACCESS`, HTTP 401)

1. Überprüfen Sie, ob die Anforderung `Authorization: Bearer <access-token>` sendet, ob das Token nicht abgelaufen ist und für das Konto und die Region, die Sie aufrufen, ausgestellt wurde.
2. Überprüfen Sie die Berechtigungstabelle des Endpunkts. Ein Teilnehmertoken kann einen Vorgang mit Administratorberechtigungen nicht aufrufen und ein Administratortoken kann ihn nicht mit Teilnehmerberechtigungen aufrufen. Ein Token, dem nur Lesebereiche gewährt wurden, kann keine Interessen hinzufügen oder entfernen.
3. Bitten Sie den **Integrationsadministrator**, **Anwendungen** zu öffnen, wählen Sie Ihre Anwendung aus und bestätigen Sie die Teilnehmer- oder Administratorbereiche. Bitten Sie den **Administrator** zu bestätigen, dass die Person, die die Anwendung autorisiert hat, über die erforderliche Rolle und ein aktives Konto verfügt.
4. Rufen Sie `GET /user` mit dem Token an, um zu bestätigen, wer angemeldet ist. Es ist keine Änderung des Autors erforderlich.

### Erforderlicher Zinssatztyp fehlt (fehlender Parameter)

1. `filter.skillInterestTypes=ADMIN_DEFINED` oder `filter.skillInterestTypes=INDUSTRY_ALIGNED` hinzufügen. Sie ist für die Such-, Interessenliste-, Hinzufügen- und Entfernen-Vorgänge erforderlich. Der Parametername wird in `source.info` angezeigt.
2. Es sind keine Änderungen an der Administrator- oder Autoren-Benutzeroberfläche erforderlich.

### Ein Wert ist keiner der zulässigen Werte (`FIELD_TYPE_INCORRECT`).

1. Lesen Sie `source.info`, um den Parameter und die gesendeten Werte anzuzeigen.
2. Verwenden Sie die zulässigen Werte aus der Endpunkttabelle genau im selben Buchstabenfall: `ADMIN_DEFINED` und `INDUSTRY_ALIGNED` für Interessenarten und `name`/`-name`, `dateCreated`/`-dateCreated` oder `dateAchieved`/`-dateAchieved` für die Sortierung.
3. Keine Änderung der Benutzeroberfläche kann einen Wert aktivieren, der nicht aufgeführt ist.

### Branchenspezifische Kenntnisse sind nicht aktiviert (&quot;branchenspezifische Kenntnisse sind für dieses Konto nicht aktiviert...&quot;).

1. Verwenden Sie `ADMIN_DEFINED` vorerst oder blenden Sie die branchenorientierte Option in Ihrer Anwendung aus.
2. Bitten Sie den **Administrator** zu bestätigen, ob branchenorientierte Kenntnisse für das Konto aktiviert sind. Sollte dies der Fall sein, kann sich der Administrator an den Adobe Learning Manager-Support wenden.
3. Wiederholen Sie die Anforderung, nachdem der Administrator die Änderung bestätigt hat. Im Kontomodell des API-Verweises ist auch `enableExternalSkills` aufgeführt, sodass die Anwendung entscheiden kann, ob die Option angezeigt werden soll.

### Der Benutzer stimmt nicht überein (`USER_MISMATCH`).

1. Rufen Sie für ein Teilnehmertoken `GET /user` auf und verwenden Sie diese ID im Pfad. Teilnehmeranfragen nach Interessen und Benutzerkenntnissen sind reine Selbsttests.
2. Überprüfen Sie für `GET /users/{userId}/userSkills/{id}`, dass die ID mit derselben Benutzer-ID wie der Pfad für beide Rollen beginnt.
3. Bitten Sie den **Administrator**, den gewünschten Teilnehmer in **Benutzer** zu bestätigen. Es ist keine Änderung des Autors erforderlich.

### Einige IDs gehören nicht zum Benutzer (`INCORRECT_FIELD_VALUE`).

1. Kopieren Sie die IDs der Benutzerkenntnisse aus der Listenantwort desselben Benutzers. Jeder muss mit der Benutzer-ID des Pfads beginnen.
2. Entfernen Sie die IDs anderer Benutzer und senden Sie die Anforderung erneut. Eine Änderung der Benutzeroberfläche ist nicht erforderlich.

### Der Datensatz ist nicht verfügbar (`OBJECT_DOESNT_EXIST`, HTTP 400).

1. Überprüfen Sie den Host und das Konto der Region und kopieren Sie die ID aus einer Antwort auf eine autorisierte Liste. Ein fehlender Datensatz gibt HTTP 400 zurück, nicht 404.
2. Wenn Sie Kenntnisse benötigen, bitten Sie den **Administrator**, auf der Seite **Kenntnisse** zu bestätigen, dass sie in diesem Konto vorhanden sind, mindestens eine Ebene besitzen und nicht gelöscht wurden.
3. Bei Benutzerkenntnissen listen Sie die Kenntnisse des Benutzers auf und überprüfen Sie, ob der Datensatz vorhanden ist. Bitten Sie den **Administrator**, den Benutzer in **Benutzer** zu bestätigen, um eine Administratorlistenanforderung zu erhalten.

### Die Kenntnisse sind ungültig (&quot;ungültige Kenntnisse-ID&quot;).

1. Verwenden Sie die reine numerische ID und denselben Interessentyp, den Sie zum Auffinden der Kenntnisse verwendet haben. Senden Sie das Präfix &quot;`external:`&quot; nicht.
2. Kopieren Sie die ID von `GET /skillInterest/search` für eine Hinzufügung oder von der Teilnehmerinteressenliste für eine Entfernung.
3. Bitten Sie den **Administrator** zu bestätigen, dass eine vom Administrator definierte Kenntnis in diesem Konto vorhanden ist. Eine nicht numerische ID kann auch den Wert &quot;Generischer Fehler&quot; zurückgeben. Überprüfen Sie Ihre Eingaben.&quot;; die ID zu korrigieren, anstatt es erneut zu versuchen.

### Die Zinsen sind bereits vorhanden oder nicht vorhanden.

1. &quot;Dieses Kenntnisinteresse wurde bereits für den Benutzer hinzugefügt&quot; bedeutet, dass das Hinzufügen nicht erforderlich ist. &quot;Dieses Kenntnisinteresse wird nicht für den Benutzer hinzugefügt&quot; bedeutet, dass das Interesse nicht vorhanden ist oder Sie einen anderen Interessentyp verwendet haben.
2. Lesen Sie die Interessen des Teilnehmers bei jedem Interessentyp, um den aktuellen Status zu bestätigen.
3. Eine Änderung der Benutzeroberfläche ist nicht erforderlich.

### Das Interesse konnte nicht gespeichert werden (&quot;der Benutzer darf keine Kompetenzinteressen hinzufügen&quot;, &quot;es ist ein interner Fehler aufgetreten, die Kompetenzinteressen für den angegebenen Benutzer zu registrieren&quot; oder &quot;die Verwendung ist nicht berechtigt, die Kompetenzinteressen zu registrieren&quot;).

1. Lesen Sie die Interessen der Teilnehmer, um zu überprüfen, ob die Interessen gespeichert wurden.
2. Bitten Sie den **Integrationsadministrator**, den Schreibbereich der Anwendung zu bestätigen, und den **Administrator**, zu bestätigen, dass der Zielbenutzer im Konto aktiv ist.
3. Wenn die interne Fehlermeldung für einen gültigen, aktiven Benutzer und Kenntnisse weiterhin besteht, wenden Sie sich mit der geschwärzten Anfrage und Antwort an den Adobe Learning Manager-Support.

### Die Seitengröße ist zu groß (`PAGE_LIMIT_OVER_MAX`).

1. Legen Sie `page[limit]=10` fest und versuchen Sie es erneut. Anforderungen mit `include` sind auf 10 beschränkt. Anforderungen ohne `include` akzeptieren bis zu 100 in den Offsetlisten.
2. Keine Administrator- oder Autorenänderung kann das Limit erhöhen.

### Zu viele IDs (BAD_REQUEST, &quot;die maximale Anzahl von IDs, die gleichzeitig übergeben werden können, beträgt 10&quot;)

1. Senden Sie maximal 10 durch Kommas getrennte IDs pro Anforderung, wobei wiederholte Werte gezählt werden.
2. Größere Lookups in Stapeln aufteilen. Keine Benutzeroberflächeneinstellung erhöht diese Grenze.

### Ein negativer Seitenwert (BAD_REQUEST, &quot;ungültige Anforderung. check url, params and headers&quot;)

1. Verwenden Sie ganze Zahlen von null oder mehr für `page[offset]` und `page[limit]`.
2. Überprüfen Sie die URL-Kodierung der Klammern in `page[offset]` und `page[limit]`, wenn sie von Ihrem Tool geändert werden.

### Ein Include-Pfad ist ungültig (`MODEL_PATH_DOESNT_EXIST` oder `TOO_LONG_MODEL_PATH`).

1. Entfernen Sie `include`, und bestätigen Sie, dass der einfache Aufruf funktioniert.
2. Fügen Sie mithilfe der Namen in [Unterstützung für alle 8 Kenntnisvorgänge einschließen](#include-support-for-all-8-skill-operations) einen Beziehungsnamen nach dem anderen hinzu. Verwenden Sie `levels` für Kenntnisse, nicht `skillLevels`.
3. Behalten Sie jeden Pfad bei maximal sieben Segmenten. Wenn ein gültiger Pfad keine verknüpften Daten zurückgibt, bitten Sie den **Administrator**, die Stufen und Abzeichen der Kenntnisse zu überprüfen.

### Anforderungen sind eingeschränkt (HTTP 429, vom Gateway)

1. Halten Sie an, und folgen Sie `Retry-After`, wenn es zurückgegeben wird. Die Teilnehmerrate beträgt pro Minute.
2. Bitten Sie den **Integrationsadministrator**, nach parallelen Aufträgen und anderen Anwendungen zu suchen, die dasselbe Konto verwenden.
3. Wiederholen Sie den Vorgang mit einer begrenzten Verzögerung. Lesen Sie für POST und DELETE die Interessen der Teilnehmer, bevor Sie die Änderung erneut senden.

### Die Anforderung konnte nicht abgeschlossen werden (HTTP 5xx, `ERROR_INTERNAL` oder `ERROR_OTHER`).

1. Notieren Sie den Status, die Nachricht und die Anforderungszeit. Entfernen Sie Token und persönliche Daten, bevor Sie Diagnosen freigeben.
2. Lesen Sie für POST und DELETE die Interessen der Teilnehmer, um zu sehen, ob die Änderung wirksam wurde, bevor Sie sie wiederholen.
3. Wenn das Problem weiterhin besteht, wenden Sie sich mit der geschwärzten Anfrage und Antwort an den Adobe Learning Manager-Support.

### Ergebnisse sind leer oder Kenntnisse fehlen

1. Für `GET /skills` überprüfen Sie `filter.activeSkillsOnly` und `filter.excludeSkillInterest`. Branchenspezifische Kenntnisse und Fertigkeiten ohne Stufen werden nie aufgeführt.
2. Überprüfen Sie bei Interessen die Zinsart. jede Anforderung gibt nur einen Typ zurück. Bestätigen Sie bei einer Administratoranforderung die Benutzer-ID, da ein unbekannter Benutzer eine leere Liste zurückgibt.
3. Für Benutzerkenntnisse bitten Sie den **Administrator**, die Qualifikationszuweisung des Teilnehmers zu überprüfen, und den **Autor**, die in **Einstellungen > Kurskenntnisse** zugewiesenen Credits zu überprüfen. Wenn ein Teilnehmer einen Kurs abgeschlossen hat, aber keine Stufe erreicht hat, vergleichen Sie die erworbenen Credits mit den erforderlichen Credits der Stufe, z. B. in einem Teilnehmertranskriptbericht, der Kenntnisdaten enthält.

### Beispiel für Antwort

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {
    "info": "41099",
    "debugInfo": "RequestId : <request-id> : RequestUrl : <request-url>"
  }
}
```

Erfolgreiche POST- und DELETE-Antworten haben einen leeren Textkörper. Analysieren Sie sie nicht als JSON.

## Wichtige Hinweise zur Verwendung

1. **Definitionen, Fortschritt und Interessen sind unterschiedliche Ressourcen.** Verwenden Sie `skills` für Definitionen, `userSkills` für Fortschritt und Leistung und `skillInterests` für das, was ein Teilnehmer entwickeln möchte.
2. **Die Administratorrolle ist keine Übermenge der Teilnehmerrolle.** Jeder Vorgang überprüft die Rolle des Aufrufers und den Benutzer im Pfad separat.
3. **Teilnehmeranrufe sind eigenständig**, um Interessen und Benutzerkenntnisse zu berücksichtigen. Verwenden Sie `GET /user`, um die ID des Anrufers abzurufen.
4. **Eingestellte Kenntnisse werden standardmäßig** in `GET /skills` und `GET /skills/{id}` zurückgegeben und können als Interessen hinzugefügt werden. Filtern Sie mit `filter.activeSkillsOnly=true`, oder verwenden Sie den Suchvorgang, der nur aktive Kenntnisse zurückgibt.
5. **Kenntnisse ohne Stufen werden von keinem Kenntnisvorgang zurückgegeben**.
6. **Branchenspezifische Kenntnisse sind keine Kontokenntnisse.** Sie werden nie in `/skills` angezeigt, verwenden `external:` IDs in Beziehungen und benötigen die Kontoeinstellung.
7. **Von einem Inhaltsanbieter importierte Kenntnisse sind vom Administrator definierte Kenntnisse.**
8. **`filter.excludeSkillInterest`verwendet die Interessen des Aufrufers,**, und wird ignoriert, wenn `ids` gesendet wird.
9. **Senden Sie die ID für die bloße Kenntnis**, um ein Interesse hinzuzufügen oder zu entfernen. Die API fügt das Präfix `external:` hinzu.
10. **Ein erfolgreiches DELETE ist kein Entfernungsnachweis.** Bestätigen Sie mit einem Lesevorgang.
11. **Interessen verfügen über keinen Schlüssel zur Vermeidung doppelter Elemente.** Liest den aktuellen Status nach einem unklaren Ergebnis.
12. **`pointsEarned`ist ein Kenntnisnachweis,** nicht die Gamification-Punkte des Teilnehmers.
13. **`dateAchieved`ist nicht vorhanden, bis die Stufe erreicht ist.**
14. **Ein Abzeichen der Stufe ist kein erworbenes Abzeichen.** Verwenden Sie `learnerBadge` für den verdienten Preis.
15. **Seitengrößen:** verwenden 10. Bis zu 100 funktioniert in den Offsetlisten ohne `include`. any include begrenzt die Seite auf 10.
16. **Batch-IDs:** höchstens 10 pro Anforderung.
17. **Cursor und Offsets sind keine Synchronisationscheckpunkte.**
18. **Fehlende Datensätze geben HTTP 400** zurück, nicht 404, und Fehler sind nicht immer in `meta` vorhanden.
19. **Der Administrator liest für einen unbekannten Benutzer kann eine leere Liste** anstelle eines Fehlers zurückgeben.

### Hinweise zur API-Referenz

| Thema | API-Referenztext | Tatsächliches Verhalten |
| --- | --- | --- |
| Maximal `page[limit]` | 10 | 10 mit `include`; bis zu 100 ohne `include` in den Offsetlisten |
| Suchabgleich | &quot;enthält den Namen der Eingabeabfrage&quot; | Der Parameter ist `nameStartsWith`; Abgleich erfolgt durch den Suchdienst |
| `filter.excludeSkillInterest` | Interessenten an Kenntnissen ausschließen | Schließt die eigenen Interessen des Anrufers aus; Ignoriert mit `ids` |
| Filterung zum Kenntnisstand | Nicht beschrieben | Eingestellte Kenntnisse werden zurückgegeben, es sei denn `filter.activeSkillsOnly=true` |
| Kenntnisse ohne Stufen | Nicht beschrieben | Nie zurückgegeben |
| `restrictPageLimitIncludes` | Platzhalterbeschreibung | Hat keine Auswirkung |
| `userSkill.dateCreated` | &quot;Erstellungsdatum für Qualifikationszinsen&quot; | Erstellungsdatum des Datensatzes &quot;user-skill&quot; |
| `externalSkillName` | &quot;mit einem Lernobjekt verknüpft&quot; | Name der branchenbezogenen Kenntnisse in einem Interesse |
| `skillLevel.type` | Aufgelistet | Nicht zurückgegeben |
| Sortierbeschreibungen | Erwähnen Sie den Empfehlungswert | Es gelten nur die aufgeführten Datums- oder Namenssortierungen |
| Fehlermodell | `meta.error` und `meta.detail` | `status` auf oberster Ebene, `title`, `source` und manchmal `code` |
| DELETE erfolgreich | 200 | 200 mit leerem Körper, auch wenn das Entfernen nicht abgeschlossen werden konnte |

### Verhalten von UI und API

| UI-Beobachtung | API-Interpretation | Richtige Aktion |
| --- | --- | --- |
| Die Seite &quot;Kenntnisse&quot; verfügt über die Registerkarten Aktiv und Eingestellt | `GET /skills` gibt standardmäßig beides zurück | `filter.activeSkillsOnly=true` für aktive Kenntnisse verwenden |
| Ein Teilnehmer sieht &quot;In Bearbeitung&quot; und &quot;2 von 10 erreicht&quot; | `pointsEarned` mit `maxCredits` verglichen, ohne `dateAchieved` | Fortschritt anhand dieser beiden Werte berechnen |
| Eine Ebene zeigt ein Abzeichenbild an | `skillLevel.badge` ist das konfigurierte Kennzeichen. | `userSkill.learnerBadge` für das erworbene Abzeichen verwenden |
| Importierte LinkedIn Learning- oder Go1-Kenntnisse werden auf der Seite Kenntnisse angezeigt | Dies sind vom Administrator definierte Kenntnisse. | `ADMIN_DEFINED` verwenden |
| Die Admin-App kann Kenntnisse erstellen, einstellen und löschen. | Die Kenntnisse-APIs sind für Definitionen schreibgeschützt | Definitionsänderungen in der Admin-App vornehmen |

## Häufige Workflows erstellen

### Dashboard für Teilnehmerkenntnisse

1. Rufen Sie `GET /user` mit dem Teilnehmertoken an und behalten Sie die zurückgegebene Benutzer-ID bei.
2. Rufen Sie `GET /users/{userId}/userSkills?page[limit]=10&sort=-dateAchieved&include=skill,skillLevel` an und folgen Sie `links.next`, bis Sie eine leere Seite erreichen.
3. Lösen Sie `skillLevel` und `skill` für jeden Datensatz in `included` durch (Typ, ID) auf. Zeigen Sie den Kenntnisnamen, den Ebenennamen und `pointsEarned` für `maxCredits` an.
4. Markieren Sie eine Stufe nur als erreicht, wenn `dateAchieved` vorhanden ist.
5. Um das zugehörige Lernen anzuzeigen, fügen Sie dem Include &quot;`learningObject`&quot; hinzu und lesen den Namen und Typ jedes Lernobjekts von &quot;`included`&quot;.

**Abhängigkeiten:** Kenntnisse mit Stufen und Credits, Lernressourcen, die Kenntnisstufen zugeordnet sind, und die Registrierungen des Teilnehmers. **Vermeiden Sie es:**, Gamification-Punkte als Qualifikationsgutschriften zu behandeln oder `GET /skills` als die eigenen Kenntnisse des Teilnehmers aufzulisten.

### Auswahl für Teilnehmerinteresse

1. Lesen Sie die aktuellen Interessen des Teilnehmers für jeden Typ, den Sie unterstützen: `ADMIN_DEFINED` und `INDUSTRY_ALIGNED` nur, wenn sie für das Konto aktiviert ist.
2. Rufen Sie &quot;`GET /skillInterest/search`&quot; mit &quot;`nameStartsWith`&quot; und dem ausgewählten Typ an, während die Teilnehmer tippen. Blenden Sie die Ergebnisse aus, die der Teilnehmer bereits hat.
3. Wenn der Teilnehmer ein Ergebnis auswählt, rufen Sie &quot;`POST /users/{userId}/skillInterest/{id}`&quot; mit dem Ergebnis &quot;`id`&quot; und demselben Typ auf. Es wird keine Leiche geschickt.
4. Lesen Sie die Interessenten erneut, um die Änderung zu bestätigen und den Bildschirm zu aktualisieren.
5. Rufen Sie &quot;`DELETE`&quot; mit dem Typ &quot;`id`&quot; für die Zinsen an, um eine Interesse zu entfernen, und lesen Sie dann erneut, um dies zu bestätigen.

Für eine einfache, vom Administrator definierte Auswahl kann ein Teilnehmertoken auch `GET /skills?filter.activeSkillsOnly=true&filter.excludeSkillInterest=true` verwenden, um aktive Kenntnisse aufzulisten, die der Teilnehmer noch nicht ausgewählt hat.

**Abhängigkeiten:** aktive Kenntnisse und die branchenspezifische Einstellung für `INDUSTRY_ALIGNED`. **Vermeiden Sie:** Senden des Präfixes &quot;`external:`&quot;, Senden eines Textkörpers oder unter der Annahme, dass eine Antwort auf ein DELETE bedeutet, dass das Interesse entfernt wurde.

### Verwaltungskompetenzbericht

1. Mit einem Administratortoken auf einem vertrauenswürdigen Backend können Sie Kenntnisdefinitionen mit `GET /skills?page[limit]=10&include=levels` auflisten.
2. Listen Sie für jeden Benutzer im Bereich die Benutzerkenntnisse mit &quot;`page[limit]=10`&quot; und &quot;include&quot; oder mit bis zu 100 pro Seite auf, ohne dass ein &quot;include&quot; und eine separate Suche auf Ebene aus Schritt 1 erforderlich ist.
3. Fügen Sie Benutzerkenntnisse zu Stufen um `relationships.skillLevel.data.id` und zu Kenntnissen um `relationships.skill.data.id` hinzu.
4. Starten Sie für jeden geplanten Durchlauf einen neuen Scan, entfernen Sie Duplikate nach Typ und ID, und wiederholen Sie die Anforderung.
5. Beschränken Sie, wer den Bericht sehen kann, und entfernen Sie persönliche Daten aus Protokollen.

**Abhängigkeiten:** admin:read, die Liste der Benutzer aus den Benutzer-APIs. **Vermeiden Sie:** das Speichern von Offsets als Synchronisationspositionen und das leg des Backends zu beliebigen Benutzer-IDs.

### Interesse für einen Teilnehmer aus einem administrativen Backend ableiten

1. Bestätigen Sie den Zielbenutzer mit den Benutzer-APIs und bestätigen Sie die genehmigte Kenntnisliste.
2. Lesen Sie die aktuellen Interessen des Teilnehmers, damit Sie nur fehlende Interessen hinzufügen.
3. Rufen Sie den Vorgang &quot;POST&quot; einmal pro Kenntnisstand mit dem Administrator &quot;:write&quot; auf. Behandeln Sie &quot;bereits hinzugefügt&quot; als nicht erforderlich.
4. Lies die Interessen noch einmal und notiere das Ergebnis.

**Abhängigkeiten:** ein genehmigter Geschäftsgrund, Administrator:write, aktive Kenntnisse. **Vermeiden Sie:**, Interesse an eingestellten Kenntnissen hinzuzufügen, oder wiederholen Sie den Vorgang nach einer Zeitüberschreitung, ohne vorher zu lesen.

## Beheben von Problemen und Vorbereiten des Starts

### Fehlerbehebungstabelle

| Symptom | Wahrscheinliche Erklärung/Aktion |
| --- | --- |
| Ein Teilnehmer kann die Kenntnisse eines anderen Teilnehmers nicht lesen | Interessen und Benutzerkenntnisse sind nur für Teilnehmertoken verfügbar |
| Eingestellte Kenntnisse werden in einer Auswahl angezeigt | `filter.activeSkillsOnly=true` senden oder den Suchvorgang verwenden |
| Kenntnisse sind in der Admin-App vorhanden, werden aber nicht zurückgegeben | Es hat keine Stufen, es wurde gelöscht, oder es ist eine branchenorientierte Fähigkeit |
| `GET /skills/{id}` gibt 400 für eine gültige ID zurück. | Die Qualifikation hat keine Stufen, gehört zu einem anderen Konto oder ist nicht vorhanden. |
| `excludeSkillInterest` blendet die Interessen eines Teilnehmers für einen Administrator nicht aus | Sie nutzt die Interessen des Anrufers; Filter in Ihrer Anwendung |
| `excludeSkillInterest` hat keine Auswirkungen auf `ids`. | Es wird ignoriert, wenn `ids` gesendet wird. |
| Jede branchenorientierte Anforderung schlägt fehl. | Branchenspezifische Kenntnisse sind für das Konto nicht aktiviert. |
| Das Hinzufügen eines Zinssatzes ergibt &quot;Ungültige Kompetenz-ID&quot;. | Falscher Interessentyp, `external:`-Präfix gesendet, oder die Kenntnisse sind nicht in der Konto- oder Branchenliste enthalten. |
| Zinserträge &quot;bereits addiert&quot; hinzufügen | das Interesse besteht; keine Änderung erforderlich |
| DELETE hat 200 zurückgegeben, aber die Zinsen sind noch aufgeführt | Die Entfernung konnte nicht abgeschlossen werden. Lesen Sie es erneut und versuchen Sie es erneut |
| Ein branchenorientiertes Interesse hat keine `externalSkillName`. | Verwenden Sie `include=skill` und lesen Sie den Namen der enthaltenen Kenntnisse. |
| Ein Interesse hat keine `userSkills`. | Der Teilnehmer hat noch keinen Fortschritt in Bezug auf diese Fähigkeit, oder das Interesse ist branchenbezogen |
| Benutzerkenntnisse haben Credits, aber keine `dateAchieved` | Die Stufe wird gerade ausgeführt. |
| Ein Teilnehmer hat einen Kurs abgeschlossen, aber keine Stufe erreicht. | Verdiente Credits liegen unter den erforderlichen Credits der Stufe. |
| `PAGE_LIMIT_OVER_MAX` mit `include` | Anforderungen mit `include` sind auf 10 beschränkt. |
| Der letzte `next`-Link gibt eine leere Seite zurück. | Erwartet, wenn die Gesamtgröße ein Vielfaches der Seitengröße ist |
| Eine Administratorinteressenliste ist leer. | Die Benutzer-ID ist möglicherweise falsch. Für einen unbekannten Benutzer wird kein Fehler zurückgegeben. |
| Eine leere POST- oder DELETE-Antwort unterbricht die JSON-Analyse | Erfolgsantworten haben keinen Text |

### Bevor Sie den Live-Betrieb aufnehmen

Verwenden Sie die folgende Checkliste in einem Testkonto, das Ihre Teilnehmer- und Administrator-Workflows darstellt.

- [ ] Korrigieren Sie den regionalen Host, die Anwendungsbereiche für jede Rolle und ein Teilnehmertoken für jeden Testteilnehmer.
- [ ] Kenntnisse mit einer, zwei und drei Stufen; Kenntnisse im Ruhestand; und Kenntnisse mit einem Kenntnisabzeichen.
- [ ] `GET /skills` mit und ohne `filter.activeSkillsOnly`, mit `ids` (einschließlich einer unbekannten ID) und mit `include=levels,levels.badge`.
- [ ] `GET /skills/{id}` für eine aktive Kenntnis, eine eingestellte Kenntnis und eine unbekannte ID.
- [ ] Suche mit beiden Interessenarten, kurzer und längerer Text und mindestens zwei Seiten.
- [ ] Interessenliste für jeden Typ, mit der ID eines Teilnehmers und der ID eines anderen Benutzers sowie einer Administratoranforderung für einen unbekannten Benutzer.
- [ ] Interesse für beide Typen hinzufügen und entfernen; zweimal addieren; zweimal entfernen; jede Änderung mit einem Lesezeichen bestätigen.
- [ ] Branchenspezifische Anforderungen mit aktivierter und deaktivierter Einstellung, wenn beide Status verfügbar sind.
- [ ] Benutzerkenntnisse mit erreichten und in Bearbeitung befindlichen Stufen, `ids` Stapel mit der ID eines anderen Benutzers und der Detailvorgang mit einer nicht übereinstimmenden ID.
- [ ] Seitengröße 10 mit `include`, größere Seiten ohne `include`, leere letzte Seiten und Erkennung wiederholter Verknüpfungen.
- [ ] Fehlerbehandlung für HTTP 400- und 401-Body, Gatewayfehler ohne JSON, leere Erfolgsbody und `Retry-After`.
- [ ] Keine Tokens, Clientgeheimnisse oder Teilnehmerdaten im Clientcode, in Protokollen, URLs oder in Analysen.

## Häufig gestellte Fragen

**Gibt `GET /skills` die Kenntnisse zurück, die einem Teilnehmer zugewiesen wurden?**
Anzahl Es gibt die Kenntnisdefinitionen des Kontos für jeden Anrufer zurück. Verwenden Sie `GET /users/{userId}/userSkills` für die Kenntnisse eines Teilnehmers.

**Warum ist eine eingestellte Qualifikation in meinen Ergebnissen enthalten?**
Eingestellte Kenntnisse werden standardmäßig zurückgegeben. Senden Sie `filter.activeSkillsOnly=true`, oder verwenden Sie den Suchvorgang, der nur aktive Kenntnisse zurückgibt.

**Warum fehlen Kenntnisse in der Admin-App?**
Kenntnisse ohne Stufen werden nicht zurückgegeben, und branchenorientierte Kenntnisse sind nie Teil von `/skills`. Bitten Sie den Administrator, die Stufen und den Status der Kenntnisse zu überprüfen.

**Was ist der Unterschied zwischen `ADMIN_DEFINED` und `INDUSTRY_ALIGNED`?**
Administratordefinierte Kenntnisse sind die Kenntnisse des Kontos, einschließlich der von einem Inhaltsanbieter importierten. Branchenspezifische Qualifikationen stammen aus der branchenspezifischen Qualifikationsliste, benötigen die Kontoeinstellung und sind mit einem Präfix &quot;`external:`&quot; in Beziehungen gekennzeichnet.

**Kann ich ein Interesse mit einem JSON-Textkörper oder in einem Massenvorgang hinzufügen?**
Anzahl Jede POST fügt ein Interesse mit Pfadwerten und dem erforderlichen Abfrageparameter ohne body hinzu.

**Erhält das Hinzufügen eines Interesses den Teilnehmern Credits oder registriert sie?**
Anzahl Die Interessen ändern keine Credits, Registrierungen, Benutzerkenntnisse oder Abzeichen.

**Warum hat DELETE 200 zurückgegeben, aber das Interesse ist immer noch vorhanden?**
Die Erfolgsantwort wird zurückgegeben, sobald die Prüfungen bestanden haben, auch wenn das Entfernen nicht abgeschlossen werden konnte. Lesen Sie die Interessen erneut und versuchen Sie es bei Bedarf erneut.

**Kann ein Administrator `filter.excludeSkillInterest` für einen Teilnehmer verwenden?**
Anzahl Es nutzt immer die eigenen Interessen des Anrufers. Lesen Sie die Interessen der Teilnehmer und filtern Sie in Ihrer Anwendung.

**Wie zeige ich den Fortschritt in Richtung einer Ebene an?**
Vergleichen Sie `userSkill.pointsEarned` mit der Ebene `maxCredits`. Die Stufe wird erreicht, wenn `dateAchieved` vorhanden ist.

**Sind `pointsEarned` die Gamification-Punkte des Teilnehmers?**
Anzahl Es handelt sich um die für diese Stufe erworbenen Kenntnisse.

**Wie finde ich das Abzeichen, das ein Teilnehmer für eine Stufe erworben hat?**
Fügen Sie `learnerBadge` (und `learnerBadge.badge` für die Definition) in die Benutzerkenntnisse ein. `skillLevel.badge` ist nur das konfigurierte Kennzeichen.

**Kann ich selbst eine Benutzerkenntnisse-ID erstellen?**
Kopieren von IDs aus Antworten Die ID kombiniert Benutzer, Kenntnisse und Ebene, aber ein Datensatz ist nur vorhanden, wenn der Benutzer diese Ebene hat.

**Kann ich einen Cursor oder einen Offset verwenden, um nur Änderungen seit meiner letzten Ausführung abzurufen?**
Anzahl Starten Sie für jeden Durchlauf einen neuen Scan und entfernen Sie Duplikate nach Typ und ID.

**Warum erhalte ich HTTP 400 anstelle von HTTP 404 für einen fehlenden Datensatz?**
Die API meldet fehlende Datensätze als HTTP 400 mit `code` `OBJECT_DOESNT_EXIST`.

## Weitere Informationsquellen

Erweitern Sie Ihre Integration mit diesen Adobe Learning Manager-Ressourcen weiter:

- [Entwicklerhandbuch: Authentifizierung, API-Modelle, Parameter und Beispiele](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual).
- [Swagger-API-Referenz nach Region](#test-in-the-swagger-api-reference). Wählen Sie die Rolle aus, die Ihrer Anwendung entspricht.
- [Kenntnisse und Stufen erstellen und ändern](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/skills-levels).
- [Kenntnisse und Stufen für Teilnehmer](https://experienceleague.adobe.com/en/docs/learning-manager/using/learner/skills-levels).
- [Kenntnisse aus externen Quellen importieren](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/import-skills-external-sources).
- [Kenntnisse können nach Abschluss eines Kurses nicht erreicht werden](https://experienceleague.adobe.com/en/docs/learning-manager/using/knowledge-base/skill-not-achieved).

Bei einem dauerhaften Fehler wenden Sie sich an den Adobe Learning Manager-Support mit dem Endpunkt, den betroffenen Konto- und Datensatz-IDs, dem Antwortstatus und den geschwärzten Fehlerdetails. Fügen Sie niemals Zugriffstoken oder Clientgeheimnisse hinzu.
