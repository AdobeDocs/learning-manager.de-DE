---
title: Adobe Learning Manager-Benutzer-APIs - Entwicklerhandbuch
description: Verknüpfen Sie Teilnehmerprofile, Registrierungen, Leistungen, Kenntnisse, Benachrichtigungen und Prämien mit Ihren Anwendungen.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: user
endpoint_count: 34
http_methods:
  - GET
  - POST
  - PATCH
  - DELETE
source-git-commit: ec9f7b8592f2b85937b45ed504c2c1465c9f8977
workflow-type: tm+mt
source-wordcount: '32405'
ht-degree: 2%
---

# Adobe Learning Manager User APIs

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

Verbindet eure Mitarbeiter und Lernworkflows mit Adobe Learning Manager-User-APIs. Schaffen Sie personalisierte Lernerlebnisse, automatisieren Sie unterstützte Benutzer- und Registrierungsaufgaben und bringen Sie Leistungen, Kompetenzen, Benachrichtigungen und Prämien in Ihre Anwendungen ein.

In diesem Handbuch werden 34 Benutzer-API-Vorgänge erläutert, einschließlich Teilnehmer- und Administratorzugriff, Anforderungsbeispiele, zugehörige Informationen, Einrichtungsanforderungen und Fehlerbehebung. Verwenden Sie die Endpunktberechtigungstabellen, um den richtigen Zugriff für jede Aufgabe auszuwählen.

**Bevor Sie beginnen:** Registrieren Sie Ihre Anwendung und erhalten Sie ein Zugriffstoken mit den erforderlichen Berechtigungen. Testen Sie Benutzeränderungen, Registrierungen, Fortschrittsvorgaben, Abstufungen und Punkttransaktionen in einem Testkonto, bevor Sie sie mit Teilnehmerdaten verwenden.

[Öffnen Sie die Swagger-API-Referenz für Ihre Kontoregion](#test-in-the-swagger-api-reference).

## Inhaltsverzeichnis

1. [Umfang und Ressourcen-Map](#scope-and-resource-map)
2. [Kurzreferenz und Rollenmatrix](#quick-reference-and-role-matrix)
3. [Abhängigkeiten bei der Einrichtung von Administratoren, Autoren und Integrationen](#admin-author-and-integration-setup-dependencies)
4. [Authentifizierung, Regionen, Datenschutz und Schreibsicherheit](#authentication-regions-privacy-and-write-safety)
5. [Konventionen, Nutzdatenfamilien, Seitenumbrüche und Einschränkungen](#conventions-payload-families-pagination-and-limits)
6. [Ressourcenfeld und Beziehungsreferenz](#resource-field-and-relationship-reference)
7. [Endpunkt 1: GET /user](#endpoint-1)
8. [Endpunkt 2: GET /userGroups/{userGroupId}/users](#endpoint-2)
9. [Endpunkt 3: GET /users](#endpoint-3)
10. [Endpunkt 4: POST /users](#endpoint-4)
11. [Endpunkt 5: GET /users/{email}/accounts](#endpoint-5)
12. [Endpunkt 6: DELETE /users/{id}](#endpoint-6)
13. [Endpunkt 7: GET /users/{id}](#endpoint-7)
14. [Endpunkt 8: PATCH /users/{id}](#endpoint-8)
15. [Endpunkt 9: GET /users/{id}/enrollments](#endpoint-9)
16. [Endpunkt 10: POST /users/{id}/enrollments](#endpoint-10)
17. [Endpunkt 11 DELETE /users/{id}/enrollments/{enrollmentId}](#endpoint-11)
18. [Endpunkt 12: GET /users/{id}/enrollments/{enrollmentId}](#endpoint-12)
19. [Endpunkt 13: PATCH /users/{id}/enrollments/{enrollmentId}](#endpoint-13)
20. [Endpunkt 14: POST /users/{id}/userRedeemGamificationPoints](#endpoint-14)
21. [Endpunkt 15: GET /users/{userId}/learningObjects/{loId}/userBadges](#endpoint-15)
22. [Endpunkt 16: POST /users/{userId}/moduleResetPost](#endpoint-16)
23. [Endpunkt 17: GET /users/{userId}/skillInterests](#endpoint-17)
24. [Endpunkt 18: GET /users/{userId}/userBadges](#endpoint-18)
25. [Endpunkt 19: GET /users/{userId}/userBadges/{id}](#endpoint-19)
26. [Endpunkt 20: GET /users/{userId}/userGroups](#endpoint-20)
27. [Endpunkt 21: POST /users/{userId}/userModuleGrade](#endpoint-21)
28. [Endpunkt 22 GET /users/{userId}/userNotifications](#endpoint-22)
29. [Endpunkt 23: GET /users/{userId}/userSkills](#endpoint-23)
30. [Endpunkt 24: GET /users/{userId}/userSkills/{id}](#endpoint-24)
31. [Endpunkt 25: POST /users/externalGamificationPoint](#endpoint-25)
32. [Endpunkt 26: POST /avatar](#endpoint-26)
33. [Endpunkt 27: DELETE /avatar](#endpoint-27)
34. [Endpunkt 28: GET /users/{id}/calendar](#endpoint-28)
35. [Endpunkt 29: GET /users/userNotifications/{id}](#endpoint-29)
36. [Endpunkt 30: PATCH /users/{userId}/userNotifications/{id}](#endpoint-30)
37. [Endpunkt 31: PUT /users/{userId}/userNotificationsMarkRead](#endpoint-31)
38. [Endpunkt 32: GET /userSettings](#endpoint-32)
39. [Endpunkt 3: PATCH /userSettings](#endpoint-33)
40. [Endpunkt 34: GET /loResourceGrades/{id}](#endpoint-34)
41. [Fehlerbehebung](#troubleshoot-errors)
42. [Wichtige Hinweise zur Verwendung](#important-usage-notes)
43. [Häufige Workflows erstellen](#build-common-workflows)
44. [Beheben von Problemen und Vorbereiten des Starts](#resolve-issues-and-prepare-for-launch)
45. [Häufig gestellte Fragen](#faq)
46. [Weitere Informationsquellen](#additional-resources)

Genaue JSON-Schlüssel und Schritte zum Erweitern des sauberen Aufrufs finden Sie unter [Verwenden von include zum Abrufen zugehöriger Informationen](#use-include-to-retrieve-related-information).

## Umfang und Ressourcen-Map

Das **Benutzer**-Tag ist eine API-Referenzgruppierung und keine einheitliche Autorisierungsgrenze. Diese Vorgänge umfassen mehrere Ressourcentypen und Anwendungsworkflows.

| Bereich | Betrieb | Hauptanliegen |
| --- | --- | --- |
| Identität und Benutzerlebenszyklus | Aktueller Benutzer Benutzerliste/Details/erstellen/aktualisieren/löschen; E-Mail-Kontoerkennung | Identität, Eigentum des für diese Angaben verantwortlichen Systems, Datenschutz, Bearbeitbarkeit der Felder |
| Gruppen | Gruppenmitglieder; Benutzergruppen | Zielgruppenmitgliedschaft und Sichtbarkeit, keine automatische Registrierung |
| Registrierungen | List/create/detail/update/delete unter /users/{id}/enrollments | Administratorzuweisung und Termine für den Zugriff auf Kursinhalte |
| Anmeldedaten | Liste/Details der Abzeichen pro Benutzer und Abzeichen pro LO | Verdiente Auszeichnungen und konfigurierte Abzeichen-Definitionen |
| Kenntnisse | Kompetenzinteressen und erworbene/fortschreitende Benutzerkenntnisse | Interesse ist keine Leistung und Benutzerkenntnisse sind keine Kenntnisdefinition. |
| Benachrichtigungen | Benutzerbenachrichtigungsliste, Details, Aktualisierungen und Lesezeichen | Die Liste ist eigenständig in der API, einschließlich des Administratorkontexts. Detail, Aktualisierung und Markierungslesen sind nur für Teilnehmer verfügbar |
| Fortschritt und Einstufung | moduleResetPost; userModuleGrade | Destruktive Fortschrittsänderungen, Erreichen von Nebenwirkungen, Content-/Instanzidentität |
| Gamification | Punkte einlösen; Hinzufügen von externen Punkten | Finanzähnliche Transaktionsdisziplin und Ergebniskontrollen |
| Teilnehmer-Self-Service | Avatar; Kalender; Einstellungen für &quot;nicht stören&quot;; Ressourcenklasse eines Moduls | Nur für Teilnehmer durchgeführte Vorgänge, die für den angemeldeten Teilnehmer gelten |

### Wichtige Terminologie

- **Benutzer**: ein ALM-Kontobenutzer, der durch eine Zeichenfolgenbenutzer-ID identifiziert wird. Eine Person/E-Mail kann mehreren Konten zugeordnet werden. Ein ALM-Benutzerdatensatz ist keine Adobe-API zum Löschen der Identität.
- **Intern/Extern**: Anwendergruppen; keine OAuth-Rollen. Der Vorgang zum Erstellen eines Benutzers akzeptiert hier nur INTERNAL, obwohl die Benutzeroberfläche andere Onboarding-Workflows für externe Benutzer unterstützt.
- **Teilnehmer/Administrator**: effektiven API-Rollen. Eine Person, die beide Rollen in der Benutzeroberfläche innehat, führt nicht dazu, dass sich ein Teilnehmer-Kontext-Token als Admin-Token verhält.
- **Lernobjekt (LO)**: course, learningProgram, certification oder jobAid. Lernprogramme (auch als Lernpfade bezeichnet) behalten den API-Begriff learningProgram bei.
- **LO-Instanz**: eine konkrete Instanz/einen konkreten Zeitplan eines LO. Eine ID einer öffentlichen Instanz ist keine Benutzerregistrierungs-ID.
- **Registrierung**: die Registrierung eines bestimmten Benutzers für eine Instanz. Rückgabe-IDs müssen beibehalten werden. leiten Sie sie nicht ab, indem Sie andere IDs im Anwendungscode teilen.
- **Primäre und zusätzliche Registrierung**: Wenn ein Kurs eine mehrfache Registrierung zulässt, hat ein Teilnehmer eine primäre Registrierung für den Kurs und kann zusätzliche Registrierungen für andere Instanzen desselben Kurses haben. Jede hat eine eigene Registrierungs-ID. Die Standardregistrierungsliste gibt nur primäre Registrierungen zurück. Siehe Endpunkt 10.
- **Benutzer-Abzeichen/Benutzerkenntnisse/Kenntnisinteresse**: bzw. einen Prämiensatz, einen Datensatz zu den Kenntnissen/Fortschritten der Teilnehmer und ein Interesse der Teilnehmer. Keine ist mit der zugrunde liegenden Abzeichen-/Kenntnisdefinition austauschbar.

## Kurzreferenz und Rollenmatrix

Alle Pfade sind relativ zum regionalen Host, gefolgt von **/primeapi/v2**. Bei Pfaden und Parameternamen wird zwischen Groß- und Kleinschreibung unterschieden. &quot;Nicht unterstützt&quot; bedeutet, dass in der Swagger-API-Referenz dieser Rolle kein Eintrag vorhanden ist, nicht, dass das Hinzufügen weiterer Abfrageparameter diese Rolle autorisieren würde.

| # | Vorgang | Teilnehmerkontext | Admin-Kontext | Hauptbeschränkung |
| --- | --- | --- | --- | --- |
| 1 | `GET /user` | Teilnehmer:read | admin:read | Authentifizierter Anrufer |
| 2 | `GET /userGroups/{userGroupId}/users` | Nicht unterstützt | admin:read | Administratorgruppenmitgliedschaft gelesen |
| 3 | `GET /users` | Teilnehmer:read | admin:read | Sichtbarkeit von Teilnehmern und Gamification-Regeln |
| 4 | `POST /users` | Nicht unterstützt | admin:write | Nur interne ACTIVE-Erstellung |
| 5 | `GET /users/{email}/accounts` | Kein rollenspezifischer Umfang | Kein rollenspezifischer Umfang | Spezielle Erklärung zur Kontoermittlung (siehe Endpunkt 5) |
| 6 | `DELETE /users/{id}` | Nicht unterstützt | admin:write | 204 in API; keine permanente Säuberung |
| 7 | `GET /users/{id}` | Teilnehmer:read | admin:read | Explizites Ziel; Sichtbarkeit und Peer-Field-Einschränkungen |
| 8 | `PATCH /users/{id}` | Teilnehmer:write | admin:write | Selbstständige/bearbeitbare Teilmenge des Teilnehmers admin differiert |
| 9 | `GET /users/{id}/enrollments` | Nicht unterstützt | admin:read | Nur Administrator; LO-Standardkurs |
| 10 | `POST /users/{id}/enrollments` | Nicht unterstützt | admin:write | Administratorzuweisung Abfrageparameter, kein JSON-Text |
| 11 | `DELETE /users/{id}/enrollments/{enrollmentId}` | Nicht unterstützt | admin:write | Nur Administrator; jobAid-Abmeldung abgelehnt |
| 12 | `GET /users/{id}/enrollments/{enrollmentId}` | Nicht unterstützt | admin:read | Die Registrierung muss zum Pfadbenutzer gehören. |
| 13 | `PATCH /users/{id}/enrollments/{enrollmentId}` | Nicht unterstützt | admin:write | Kurs nur lastAccessDate |
| 14 | `POST /users/{id}/userRedeemGamificationPoints` | Nicht unterstützt | admin:write | Einlöseschreiben für Admin-Punkte |
| 15 | `GET /users/{userId}/learningObjects/{loId}/userBadges` | Nicht unterstützt | admin:read | Nur Administrator; Cursorseitenumbruch |
| 16 | `POST /users/{userId}/moduleResetPost` | Teilnehmer:write, Teilnehmer:read | admin:read, admin:write | Ändert den Teilnehmerfortschritt rollenspezifische Kontrollen |
| 17 | `GET /users/{userId}/skillInterests` | Teilnehmer:read | admin:read | Erforderlicher Zinsfilter |
| 18 | `GET /users/{userId}/userBadges` | Teilnehmer:read | admin:read | Teilnehmerversatz Admin-Cursor |
| 19 | `GET /users/{userId}/userBadges/{id}` | Teilnehmer:read | admin:read | Teilnehmer selbst Zuschlagsbesitzkontrolle |
| 20 | `GET /users/{userId}/userGroups` | Teilnehmer:read | admin:read | Teilnehmer selbst Ankündigungsfilter nur für Teilnehmer |
| 21 | `POST /users/{userId}/userModuleGrade` | Nicht unterstützt | admin:write | Modulgüte; nicht als Teilaktualisierung |
| 22 | `GET /users/{userId}/userNotifications` | Teilnehmer:read | admin:read | Selbst für Administratoren |
| 23 | `GET /users/{userId}/userSkills` | Teilnehmer:read | admin:read | Teilnehmer selbst Prüfungen der expliziten Eigentümerschaft |
| 24 | `GET /users/{userId}/userSkills/{id}` | Teilnehmer:read | admin:read | Teilnehmer selbst Eigentümer der Benutzer-Kenntnisse-ID |
| 25 | `POST /users/externalGamificationPoint` | Nicht unterstützt | admin:write | Schreiben des externen Punktereignisses des Administrators |
| 26 | `POST /avatar` | Teilnehmer:write | Nicht unterstützt | Teilnehmer selbst Das Bild wird über eine URL bereitgestellt. |
| 27 | `DELETE /avatar` | Teilnehmer:write | Nicht unterstützt | Teilnehmer selbst entfernt den Avatar |
| 28 | `GET /users/{id}/calendar` | Teilnehmer:read | Nicht unterstützt | Teilnehmerkalender Wählen Sie ein Monats-, Quartals- oder Jahresfenster |
| 29 | `GET /users/userNotifications/{id}` | Teilnehmer:read | Nicht unterstützt | eine Benachrichtigung; keine Benutzer-ID im Pfad |
| 30 | `PATCH /users/{userId}/userNotifications/{id}` | Teilnehmer:write | Nicht unterstützt | Teilnehmer selbst Lese- und Aktionszustand |
| 31 | `PUT /users/{userId}/userNotificationsMarkRead` | Teilnehmer:write | Nicht unterstützt | Teilnehmer selbst JSON-Arraykörper |
| 32 | `GET /userSettings` | Teilnehmer:read | Nicht unterstützt | Die Einstellungen des Anrufers für &quot;Bitte nicht stören&quot; |
| 33 | `PATCH /userSettings` | Teilnehmer:write | Nicht unterstützt | Teilweise Aktualisierung der Einstellungen des Anrufers |
| 34 | `GET /loResourceGrades/{id}` | Teilnehmer:read | Nicht unterstützt | Die Note muss dem Anrufer gehören. |

### Nicht offensichtliche Autorisierungsregeln

- Alle fünf /users/{id}/enrollments-Vorgänge sind **nur für Administratoren**. An anderer Stelle gibt es separate Endpunkte für die Teilnehmerregistrierung. Sie werden nicht bereitgestellt, indem Sie die eigene ID eines Teilnehmers in diesen Pfaden ersetzen.
- GET /user löst den authentifizierten Aufrufer immer auf. GET /users/{id} ist ein explizit als Zielprofil ausgewählter Lesevorgang, der der Sichtbarkeit unterliegt und nicht unbedingt ein eigenständiger Vorgang ist.
- Das PATCH von Profilen durch einen Teilnehmer ist ein reines Selbststudium mit einer eingeschränkten bearbeitbaren Teilmenge. Die Admin-PATCH ist keine Übermenge davon: die beiden Rollen können verschiedene Felder ändern (siehe Endpunkt 8).
- GET /users/{userId}/userNotifications ist selbst für ein Admin-Token **in der API** eigenständig. Der aufgeführte Administrator &quot;:read&quot; bedeutet nicht &quot;Posteingang jedes Benutzers lesen&quot;.
- Qualifikationsinteressen, Benutzerkenntnisse, Benutzerabzeichen und Benutzergruppen beschränken Teilnehmeraufrufe auf sich selbst. Admin-Lesevorgänge unterliegen den konten- und vorgangsspezifischen Prüfungen.
- `moduleResetPost` ändert den Fortschritt, obwohl der Swagger-API-Verweis Lese- und Schreibberechtigungen auflistet. Verwenden Sie sie nur in einem genehmigten Teilnehmer- oder Support-Arbeitsablauf. Bitten Sie den Integrationsadministrator, die Anwendungsberechtigungen zu bestätigen. behandeln die Aktion aufgrund einer Berechtigungsbeschriftung nicht als schreibgeschützt.
- Die E-Mail-Kontoermittlung wird in der API-Referenz als nicht authentifizierungsprüfbar beschrieben und es wird kein rollenspezifischer Umfang deklariert. Bestätigen Sie die Gateway- oder Netzwerkanforderungen, bevor Sie sie gelegt haben, und beachten Sie Endpunkt 5 hinsichtlich der geltenden Datenschutzbestimmungen.
- Die Endpunkte 26 bis 34 (Avatar, Kalender, Benachrichtigungsdetails, Aktualisierung und Markierungslesen, Einstellungen und Ressourcengrad) sind **Nur Teilnehmer**. Sie fehlen in der Admin-API-Referenz, sodass ein Administrator-Token sie nicht aufrufen kann, auch nicht mit der Teilnehmer-ID.

## Abhängigkeiten bei der Einrichtung von Administratoren, Autoren und Integrationen

### Einrichtung der Identitäts- und Benutzerverwaltung

1. Registrieren Sie die Integration/OAuth-Anwendung nur mit den erforderlichen Berechtigungen. Administratoranmeldeinformationen auf einem vertrauenswürdigen Backend beibehalten.
2. Bestätigen Sie das ALM-Regionalkonto, die Benutzergruppe, die Anforderungen an die Lizenzierung/Registrierung und das für die Daten für jedes Feld zuständige System.
3. Überprüfen Sie in der Admin-Benutzeroberfläche **Benutzer > intern/extern**, aktive/benutzerdefinierte Felder, zulässige Werte, Regeln für eindeutige Identifizierungen, Managerzuweisungen und anwendbare Kontorichtlinien.
4. Wenn eine HR-, Verzeichnis-, CSV-, SSO- oder Verbindung-Integration Benutzerdetails verwaltet, stimmen Sie zu, welches System Eigentümer jedes Werts ist. Aktualisieren Sie das verantwortliche System oder die Koordinatenänderungen, damit die nächste Synchronisierung nicht die beabsichtigten Profilwerte ersetzt.
5. Konfigurieren Sie für externe Benutzer den unterstützten Workflow für das externe **Registrierungsprofil**: Aktivierung, Lizenzbeschränkungen, Ablauf, zulässige Domänen und E-Mail-Verifizierung. POST /users ist kein Registrierungsendpunkt für externe Benutzer.
6. Konfigurieren Sie Benutzergruppen/Zielgruppenregeln und externe Registrierungsprofile, bevor Sie davon ausgehen, dass ein Teilnehmer einen anderen Teilnehmer entdecken kann oder dass ein Benutzer im gewünschten Katalog/Leaderboard angezeigt wird.
7. Testen Sie die Tests separat mit effektiven Teilnehmer-/Admin-Tokens. Die Sichtbarkeit der Benutzeroberfläche des Administrators ist kein geeigneter Test für die Sichtbarkeit von Teilnehmern.

### Abhängigkeitszuordnung von Konfiguration zu API

| Eigentümer/Einstellung | API-Auswirkungen | Integrationsregel |
| --- | --- | --- |
| Administrator: aktive Felder/benutzerdefinierte Metadaten | Schreibbare Profilfelder, zulässige Werte, Gruppierung, mögliche Eindeutigkeits-/Validierungsfehler | Verwenden Sie exakte Feldnamen und kontounterstützte Werte. Feldliste nicht von einem Konto erfinden |
| Identitätssystem des Administrators/Upstreams: E-Mail und eindeutige ID | Identitätskonflikte, Anmeldeverknüpfung, zukünftige Synchronisierung | Behandeln Sie Änderungen als Identitätsvorgänge, nicht als schreibgeschützte Bearbeitungen |
| Administrator: Benutzertyp / externes Registrierungsprofil | Benutzererkennung und Grenzen für die Peer-Sichtbarkeit von Teilnehmern | Gehen Sie nicht davon aus, dass interne und externe Teilnehmer ein globales Verzeichnis gemeinsam haben |
| Administrator: Manager und Rollen | Organisationshierarchie und Berechtigungen | Ein Antwortfeld ist kein Beweis dafür, dass jeder Anrufer es ändern kann |
| Administrator: Gamification-Aktivierung/Umfang/Vertraulichkeit | Benutzerliste und Leaderboard-Verhalten Punktepräsentation | Ergebnisse leerer/eingeschränkter Teilnehmer können absichtlich sein. Wahrung der Vertraulichkeit der Nutzer und Wettbewerb im Rahmen des Geltungsbereichs |
| Administrator: Einstellungen für Soziales Lernen und Teilnehmersichtbarkeit | Kann die Teilnehmererkennung anderer Benutzer in der Sichtbarkeitslogik beeinflussen | Verwenden Sie die Teilnehmerliste nicht als uneingeschränkten administrativen Export |
| Administrator: Gruppen/dynamische Gruppierungsregeln | Gruppenmitgliedslisten und Benutzergruppenmitgliedschaft | Die Aktualisierung von Feldern kann sich nach der Verarbeitung auf Gruppen auswirken. Die Mitgliedschaft beinhaltet nicht automatisch eine direkte Kursanmeldung |
| Autor: LO-Veröffentlichung, Module, Kenntnistags, Abzeichen | Was kann zugewiesen, zurückgesetzt, bewertet oder letztlich verdient werden | Konfiguration zuerst lesen ein Abzeichen-/Kenntnisanhang ist keine erworbene Berechtigung. |
| Administrator/Autor: Instanzen, Lizenzen, Deadlines, Registrierungstyp | Berechtigung zur Registrierung/Aufhebung der Registrierung und Instanzauswahl | Die Sichtbarkeit oder LO-ID allein reicht nicht aus, um die beabsichtigte Registrierung zu identifizieren |
| Administrator/Autor: Einstellungen für Mehrfacheinschreibung/Instanzenschalter | Mehrere Kursinstanzen und Einstufung | Wählen Sie explizit die richtige Instanz aus. allowMultiEnrollment ist kein allgemeiner Verzicht auf die Kontorichtlinie |
| Administrator/Autor: Zurücksetzen des Moduls/mehrere Versuche | Steuerelemente zum Zurücksetzen von Teilnehmern und Workflows für zulässige Versuche | Verwenden der unterstützten Player-/Reset-Semantik keine Zeitstempel für Versuche erstellen oder Sperr-/Richtlinienregeln umgehen |
| Administrator: externer Gamification-/Belohnungs-Workflow | Punktevergabe und Prüfung der Einlösungsergebnisse | Ihr eigenes Ereignis-/Einlösungsjournal verwalten; kein Schlüssel zur Vermeidung von Duplikaten durch diese Nutzdaten festgelegt wurde |
| Administrator: interne/branchenspezifische Qualifikationen | Typen von Kompetenzinteressen und verfügbare Definitionen | Branchenspezifische Interessen erfordern die entsprechende Funktion/Konfiguration. |
| Administrator: Benachrichtigungskanäle und Lokalisierung | Welche Benachrichtigungen vorhanden sind und in welcher Sprache sie gerendert wurden | Die Auflistung sendet keine Benachrichtigungen und markiert sie nicht als gelesen. |
| Administrator: Richtlinie zum Löschen/Aufbewahren von Benutzern | Lebenszyklus und nachgelagerte Effekte | DELETE /users/{id} ist ein Soft-Delete und kein Beweis für eine unwiderrufliche Bereinigung oder Löschung von jedem Adobe-System. Das Bereinigen ist ein separater Administratorschritt |

### Voraussetzungen für Registrierung und Inhalte

Vor dem Schreiben einer Registrierung sollten Sie das beabsichtigte LO und seine Instanzen über die separat dokumentierten Content-APIs lesen. Verwenden Sie für das Zielkonto zurückgegebene IDs und überprüfen Sie den LO-Typ, die Veröffentlichung/den Lebenszyklus, den Instanzstatus, die Daten und die entsprechende Registrierungsrichtlinie. Fügen Sie für die Berichterstellung die entsprechende zugehörige LO/Instanzressource hinzu, anstatt sie von einer Registrierungs-ID abzuleiten.

Bevor Sie Noten veröffentlichen oder den Fortschritt zurücksetzen, bestätigen Sie den Teilnehmer, die Registrierung, die Kursinstanz und die aktuelle Modul-/Ressourcen-ID. Bitten Sie den Autor, die Anforderungen für die Modulversion und den Abschluss zu bestätigen. Überprüfen Sie das Ergebnis anschließend, da diese Änderungen den Lernfortschritt und die zugehörigen Leistungen beeinflussen können.

### UI- und API-Grenzen

Die Admin-Benutzeroberfläche kann Massenimporte, externe Registrierung, Rollenverwaltung, Bereinigung, Berichterstellung und Benachrichtigungskonfiguration über diesen 34-Vorgänge-Satz hinaus unterstützen. Die Benutzeroberfläche des Autors verwaltet Inhalte/Instanzen und die Abschlusskonfiguration. Diese Benutzer-APIs ersetzen nicht jede UI-Aktion und richten keine Endpunkte für nicht dokumentierte Schreibvorgänge für Kenntnisse, Abzeichen, Benachrichtigungen oder die Kontoerstellung ein.

## Authentifizierung, Regionen, Datenschutz und Schreibsicherheit

Die meisten Vorgänge verwenden OAuth-Bearer-Tokens mit Teilnehmer:read, Teilnehmer:write, Administrator:read oder Administrator:write, wie pro Endpunkt angezeigt. Die E-Mail-Kontoerkennung hat eine unterschiedliche Deklaration: Die API-Referenz besagt, dass keine Authentifizierungsprüfung erforderlich ist. Siehe Endpunktabschnitt. Die Auswahl der Referenzrolle ändert die angezeigte API-Referenz, nicht die Berechtigungen eines vorhandenen Tokens.

### Testen in der Swagger-API-Referenz

Öffnen Sie die Referenz für die Region, die Ihr Adobe Learning Manager-Konto hostet. Verwenden Sie für Autorisierungs- und API-Anfragen denselben regionalen Host. Wenn Sie sich nicht sicher sind, welche Region Sie verwenden sollen, bitten Sie Ihren Administrator, die Anmelderegion Ihres Kontos zu bestätigen.

| Kontobereich | Swagger-API-Referenz | API-Host |
| --- | --- | --- |
| USA | [US Swagger-API-Referenz öffnen](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| EU | [Öffnen Sie die EU Swagger-API-Referenz](https://learningmanagereu.adobe.com/docs/primeapi/v2/). | `https://learningmanagereu.adobe.com` |
| APAC | [APAC Swagger-API-Referenz öffnen](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| Frankreich | [Öffnen Sie die Frankreich-Swagger-API-Referenz](https://learningmanagerfr.adobe.com/docs/primeapi/v2/). | `https://learningmanagerfr.adobe.com` |

1. Wählen Sie in **Rolle auswählen** die Option **Teilnehmer** oder **Administrator**, wie für den Endpunkt angegeben. Wählen Sie **Autorisieren** aus und melden Sie sich beim entsprechenden Konto an. Durch Auswahl einer Rolle in der API-Referenz ändern sich die angezeigten Endpunkte. der Anwendung werden keine zusätzlichen Berechtigungen erteilt.
2. Erweitern Sie **Benutzer**, und öffnen Sie den Endpunkt, den Sie testen möchten. Geben Sie den erforderlichen Pfad und die Abfragewerte ein. Bei Endpunkten, die einen JSON-Text akzeptieren, fügen Sie den Beispieltext in das Feld Textkörper anfordern ein, nachdem Sie die Beispielwerte durch Ihre Testkontodetails ersetzt haben.
3. Wählen Sie **Testen!** , um die Anforderung zu senden. Sie können die für Ihre Rolle und Ihr Konto verfügbaren Endpunkte ausprobieren. Überprüfen Sie **Anforderungs-URL**, den generierten **Curl**-Wert sowie den Antwortstatus und den Text auf derselben Seite. Vergewissern Sie sich, dass die Anforderungs-URL den regionalen Host Ihres Kontos verwendet.
4. Entfernen Sie alle Zugriffstoken und persönlichen Daten aus der Anforderungs-URL, dem Curl-Wert oder der Antwort, bevor Sie sie freigeben.

**Wichtig:** Verwenden Sie ein Testkonto und Testdatensätze für Anforderungen, die Daten ändern. **Testen!** sendet eine echte Anforderung und kann Profile, Registrierungen, Noten, Fortschritt oder Punkte ändern.

### Kopfzeilen

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Für JSON-Textkörper-Texte verwenden Sie außerdem:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

POST bedeutet nicht immer eine JSON-Körperschaft. Erstellen von administrativen Registrierungen und Zurücksetzen von Modulen verwenden Abfrageparameter; Ihre Beispiele dürfen nicht in eine nicht dokumentierte JSON-Stelle überführt werden.

### Datenschutz und minimale Rechte

- Verwenden Sie Teilnehmer-APIs für registrierte, angemeldete Teilnehmer. Halten Sie den individuellen Zugriff auf jeden Teilnehmer aufrecht; Verwenden Sie kein gemeinsames Teilnehmertoken, um einen anonymen Daten-Feed bereitzustellen.
- Erzwingt die Autorisierung in eurem eigenen Backend. Es wird kein Endpunkt gelegt, der willkürliche Benutzer-IDs akzeptiert, und diese werden unter einem leistungsstarken Admin-Token weitergeleitet.
- E-Mail-Adressen, Profile, benutzerdefinierte Felder, der Registrierungsverlauf, Benachrichtigungen, Qualifikationsdatensätze, Zusicherungen und die Gruppenmitgliedschaft können alle persönlich oder organisatorisch sensibel sein. Rückgabe genehmigter Daten und Minimierung der Protokollierung/Zwischenspeicherung.
- Bei der Kontosuche können Kontoverknüpfungen angezeigt werden. Wandeln Sie es nicht in eine E-Mail-Enumeration um. den umgebenden Erkennungsfluss schützen und die Geschwindigkeit begrenzen.
- Veröffentlichen Sie keine Bearer-Tokens, Clientgeheimnisse, gesamten eingeschlossenen Benutzerobjekte, signierten URLs, Benachrichtigungsinhalte oder Serverdebugdiagnosen. Beispiele und Protokolle schwärzen.
- Für die Freigabe öffentlicher Anmeldeinformationen ist eine separate Zustimmung erforderlich, ebenso wie der Umfang der Freigabereferenzen, der Ablauf/Widerruf und die Überprüfung durch den Aussteller. include=badge alone ruft den Namen des Teilnehmers nicht ab; include=learner autorisiert nicht die öffentliche Offenlegung aller zurückgegebenen Felder.

### Sichere Behandlung von Veränderungen

Bewahren Sie eine Vorgangsreferenz und das beabsichtigte Ziel in der Anwendung auf, bevor Sie eine Änderung senden. Diese Anforderungen stellen keinen dokumentierten Schlüssel zum Verhindern von Duplikaten bereit. Überprüfen Sie nach einem Timeout, ob die Aktion bereits abgeschlossen ist, bevor Sie sie erneut senden. Dies ist besonders wichtig, um Benutzer zu erstellen, Noten oder Versuche zu ändern und Punkte zu vergeben oder einzulösen. Korrigieren Sie identifizierbare Validierungsfehler, bevor Sie eine weitere Anforderung senden. Eine generische HTTP 400 identifiziert die Ursache nicht für sich selbst. Wenn ein Schreibergebnis nicht sicher ist, überprüfen Sie zuerst das Ergebnis.

Verwenden Sie ein Testkonto und eine absichtliche Operatorbestätigung für destruktive Workflows. Ein DELETE ohne Antwortkörper kann erfolgreich sein, kein JSON-Analysefehler. Verwechseln Sie nicht jede HTTP 200-Antwort mit einer JSON-Ressource und verwenden Sie keine GET-Wiederholungen als Richtlinienvorlage für alle POST-/PATCH-/DELETE-Aufrufe.

## Konventionen, Nutzdatenfamilien, Seitenumbrüche und Einschränkungen

### Identifizierungen und Ressourcenrahmen

Verwenden Sie Zeichenfolgen-IDs genau wie zurückgegeben. Eine Benutzer-ID, Gruppen-ID, Konto-ID, Registrierungs-ID, Modul-/Ressourcen-ID und Benutzer-ID, Abzeichen-/Benutzer-ID kennzeichnen verschiedene Ressourcen. Verwenden Sie einen URL-Generator zum Codieren von Pfad-/Abfragewerten. für die E-Mail-Suche das E-Mail-Pfadsegment codieren, einschließlich Sonderzeichen wie + (codiert als %2B), anstatt eine URL ohne Escapezeichen zu verketten.

Die LO-Erkennung verwendet vordefinierte öffentliche IDs wie course:77341 und learningProgram:9102. Instanzen und Registrierungen verfügen über eigene Formulare für die öffentliche ID. **Nutzlasten für Module verwenden die in ihrem Beispiel gezeigten separaten Kurs-/Modul-/Kurs-Instanz-Beziehungen**; nicht mechanisch eine learningObject- oder loResource-Identifizierung in diese Beziehungen einfügen.

Typische Ressourcenantwortstruktur:

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {"name": "Jordan Lee", "email": "jordan.lee@example.com"},
    "relationships": {
      "manager": {"data": {"id": "48001", "type": "user"}}
    }
  }
}
```

Dieses abgekürzte Verwaltungs-/Selbstprofilbeispiel ist keine Garantie dafür, dass ein Peer-Teilnehmer E-Mails/Manager lesen kann. Listet Daten normalerweise als Array zurück. Aufnehmen von Anforderungen, die zugehörige Ressourcen zurückgeben, wenn verfügbar in &quot;Aufgenommen&quot;; join durch (type, id), nicht nur die Arrayposition oder die ID. Behandeln Sie fehlende, leere, geschwärzte und teilweise nicht verfügbare zugehörige Daten.

### Anforderungsstellen sind nicht einheitlich

| Vorgang | Anforderungsformat | Wichtige Regel |
| --- | --- | --- |
| POST /users | JSON:API-style data/type/attributes | type=user; no data.id; erforderliche E-Mail-Adresse, Name, userType=INTERNAL |
| PATCH /users/{id} | JSON:API-style Daten/ID/Typ/Attribute und unterstützte Beziehungen | data.id muss der Pfad-ID entsprechen; Teilnehmer kann nicht jedes lesbare Benutzerfeld mutieren |
| POST /users/{id}/enrollments | Abfrageparameter | Erforderlich loId und loInstanceId; allowMultiEnrollment absichtlich einschließen; keine JSON-Stelle veröffentlicht |
| PATCH-Registrierung | JSON:API-style data/id/type/attributes | Nur &quot;lastAccessDate&quot; des Kurses Nicht willkürlicher Fortschritt/Punktzahl/Status-PATCH |
| POST eingelöster Punkte | Flat JSON | pointsToBeResolve; Kein Datenwrapper |
| POST moduleResetPost | Abfrageparameter | Identifizierungen für Kurse/Ressourcen Steuerelemente für Versuche von Teilnehmern; keine JSON-Einrichtung |
| POST userModuleGrade | JSON:API-style Daten/Typ/Attribute/Beziehungen | Teilnehmer, Modul, Kurs obligatorisch; courseInstance ist von der API nicht erforderlich, sendet jedoch die beabsichtigte Instanz für die instanzspezifische Einstufung. |
| POST externalGamificationPoint | Flat JSON | userId, eventTime, points, source; Kein Datenwrapper |
| POST /avatar | Flat JSON | Einzelnes Attribut `imageUrl`; Kein Datenwrapper |
| PATCH /users/{userId}/userNotifications/{id} | JSON:API-style data/id/type/attributes | `attributes.read` ist erforderlich |
| PUT /users/{userId}/userNotificationsMarkRead | JSON-Array von Benachrichtigungskennungen | `application/json` Inhaltstyp; Kein Datenwrapper |
| PATCH /userSettings | JSON:API-style data/id/type/attributes | `data.id` ist `<userId>_setting`; Nur die gesendeten DND-Werte ändern sich |
| Hier können GET/DELETE-Vorgänge ausgeführt werden | Keine veröffentlichte JSON-Anforderungsinstanz | Erfinden Sie keinen Textkörper, um Pfad-/Abfrageparameter zu ersetzen. |

Unbekannte Nutzlastschlüssel oder -attribute können in Teilen der API ignoriert werden, anstatt sie zuverlässig abzulehnen. JSON null kann auch anders behandelt werden als &quot;Dieses Feld löschen&quot;. keine Aktualisierungs-/Löschsemantik aus einer Antwort mit dem Wert 200 ableiten; endpunktspezifische Felder verwenden und die gewünschten Werte zurücklesen.

### Seitenumbruch ist rollen- und endpunktspezifisch

| Liste | API-Referenz für Teilnehmer | Admin-API-Referenz | Hinweise |
| --- | --- | --- | --- |
| /users | Versatz (Versatz verwenden; ein zurückgegebener Cursor wird nicht für Teilnehmer verwendet) | Cursor für `sort=id` oder `sort=-id` ohne `ids`; anderweitiger Versatz | Bevorzugen Sie die zurückgegebene Fortsetzung; Der Versatz ist durch eine Obergrenze (standardmäßig 500) begrenzt. können sich je nach Konto unterscheiden), und Namenssortierungen werden standardmäßig abgelehnt |
| /userGroups/{userGroupId}/users | Nicht unterstützt | Versatz | Verwendet Offset-Paging, nicht Cursor-Paging |
| /users/{id}/enrollments | Nicht unterstützt | Cursor | Default filter.loTypes=course, nicht alle vier LO-Typen |
| /users/{userId}/learningObjects/{loId}/userBadges | Nicht unterstützt | Cursor | Rolle-API-Referenz veröffentlicht hier keinen Offset |
| /users/{userId}/skillInterests | Versatz | Versatz | Erforderlicher Typfilter default sort=dateCreated |
| /users/{userId}/userBadges | **Offset** | **Cursor** | Das Fortsetzungsschema einer Rolle nicht in die andere kopieren |
| /users/{userId}/userGroups | Versatz | Versatz | Der Filter Nur Teilnehmerankündigung ist kein Admin-Parameter |
| /users/{userId}/userNotifications | Cursor | Cursor, nur Selbstauslöser | Der Cursor ist eine Ganzzahlposition. Rückgabewerte als Fortsetzung behandeln, keinen Änderungsfeed |
| /users/{id}/calendar | Nicht ausgelagert | Nicht unterstützt | Monat, Quartal, Jahr mit Monat oder aktuellem Monat statt Paging auswählen |
| /users/{userId}/userSkills | Versatz | Versatz | Default sort=dateAchieved; IDs verfügt über Eigentumsprüfungen |
| Nachschlagen von E-Mail-Konten | Kein Seitenparameter veröffentlicht | Kein Seitenparameter veröffentlicht | Paging-/Export-Schnittstelle nicht erfinden |

Starten Sie eine neue Anforderungssequenz für geplante Scans. Gibt zurückgegebene Cursors nur innerhalb desselben Anforderungskontexts zurück: Region/Konto, Rolle/Benutzer, Filter, Includes und Sortierung. Ein Cursor ist keine gespeicherte Position für eine spätere Synchronisierung, einen stabilen Schnappschuss, einen exakt einmal ausgeführten Feed oder einen Löschstream. Entfernen Sie doppelte Datensätze, und vergleichen Sie die Ergebnisse nach Ressourcentyp und ID. Mischen Sie keine Offset-/Cursorschemata oder analysieren Sie keine IDs, um einen Cursor zu erstellen.

Bei Offset-Scans sollten Sie den Dienst &quot;Nächste Links&quot; (sofern vorhanden) vorziehen. ansonsten je nach angeforderter Seitengröße fortfahren, Terminationsschutz einsetzen und Ergebnisse erneut prüfen, wenn sich die Liste ändert. Eine kurze gefilterte/teilweise geladene Seite stellt nicht universell die Vervollständigung fest; Überprüfen von Fortsetzungen und Fehlern. Weisen Sie wiederholte Cursor/Links ab, um unendliche Schleifen zu verhindern.

### Seitenlimits, Stapellimits und Rateneinheiten

- Veröffentlichte Seitenbeschreibungen verwenden in der Regel den Standardwert 10 und geben maximal 10 an. Beispiele in diesem Leitfaden verwenden 10 portabel.
- Verwenden Sie `page[limit]=10` als Standardstartpunkt. Mehrere Listenendpunkte (`/users`, Gruppenmitglieder, Registrierungen, Kompetenzinteressen, Benutzergruppen, Benutzerkenntnisse und die Abzeichenlisten) akzeptieren ebenfalls bis zu 100, wenn `include` nicht verwendet wird. jede Anforderung mit `include` ist auf 10 beschränkt. Überprüfen Sie den Endpunkt in der Swagger-API-Referenz, bevor Sie eine größere Seite verwenden.
- Für Benachrichtigungsanforderungen sollten Sie eine Seitengröße von 10 verwenden. Kopieren Sie keine Einstellung für ein größeres Seitenformat von einem anderen Listenendpunkt.
- Benutzerkenntnisse veröffentlichen `restrictPageLimitIncludes`. Es ist reserviert und hat keine Wirkung, lassen Sie es also unentschieden. Behandeln Sie PAGE\_LIMIT\_OVER\_MAX und greifen Sie auf 10 zurück.
- Explizite ID-Stapel werden bei der gemeinsamen Standardvalidierung für diese Vorgänge auf 10 begrenzt, wobei sie als durch Kommas getrennte Werte gezählt werden (eine wiederholte ID wird erneut gezählt). Bei größeren Nicht-Include-Seiten wird die ID-Obergrenze nicht erhöht. IDs können normale Seitenumbrüche umgehen oder einen direkten Nachschlagepfad verwenden. gehen nicht davon aus, dass die normale Semantik von Seiten, Sortieren und Filtern identisch bleibt.
- Jeder einzelne Include-Pfad ist auf 7 durch Punkte getrennte Segmente beschränkt. Die Begrenzung gilt pro Pfad, nicht für die gesamte durch Kommas getrennte Include-Zeichenfolge.
- Benutzer-/Gruppenmitgliedslisten werden in der API-Referenz standardmäßig nach id / -id sortiert. name / -name veraltet sind und abgelehnt werden, es sei denn, die alte Namenssortierung ist für das Konto aktiviert. Machen Sie einen Client nicht von der Namenssortierung abhängig, die nicht in den aktuellen zulässigen Werten liegt.
- Der Offset &quot;`/users`&quot; hat eine Decke: 500 als Standard, und ein Konto kann einen anderen Wert haben. Ein größerer Versatz gibt `BAD_REQUEST` mit der Meldung &quot;Unterstützter Seitenversatzwert ist N&quot; zurück, wobei N die anwendbare Obergrenze ist. Verwenden Sie Cursor-Paging (Admin, `sort=id`) für tiefere Scans.

Jeder Endpunktabschnitt listet seine eigenen angegebenen Raten auf. **rpm** bedeutet Anfragen pro Minute und **rph** Anfragen pro Stunde. Mehrere Admin-Benutzer-/Registrierungs-GET-Vorgänge veröffentlichen 500 rph-Werte statt 500 rpm. Das Fehlen einer veröffentlichten Nummer ist nicht unbegrenzt. Möglicherweise gelten Beschränkungen für Konten, Anwendungen und gemeinsam genutzte Gateways. Berücksichtigen Sie bei der Bereitstellung die Wiederholung (Retry-After), reduzieren Sie die Parallelität, und verwenden Sie für geeignete Drosselungs-/vorübergehende Fehler einen begrenzten Back-Off mit Jitter.

### Zugehörige Informationen einschließen

Verwenden Sie die Beziehungsnamen in `include`. Ein Benutzer hat beispielsweise `manager` und `account`. eine Registrierung hat `learningObject` und `loInstance`; Ein Benutzerabzeichen hat `badge`, `learner` und `model`. &quot;Hinzufügen&quot; enthält nur, wenn der Endpunkt den Parameter auflistet. Das Lesen von Benachrichtigungen unterstützt sie nicht, der Kalender veröffentlicht die Beziehungen `course`, `containerLO`, `instructors` und `room`, und die Gruppenliste des Benutzers ignoriert sie.

```text
/user?include=manager,account
/users/48213/enrollments?include=learningObject,loInstance
/users/48213/userBadges?include=badge,model
/users/48213/userSkills?include=skill,skillLevel
```

Für jedes Beispiel sind weiterhin die entsprechende Rolle und der entsprechende Benutzerkontext erforderlich. Durch das Anfordern eines Benutzers über eine andere Ressource werden die Einschränkungen hinsichtlich Datenschutz/Feldsichtbarkeit nicht entfernt. Ausgewählte Felder, die vom freigegebenen Framework unterstützt werden, sind keine Autorisierungsgrenze und stellen nicht sicher, dass alle nicht angegebenen/erzwungenen Daten verschwinden. Jedes Include sollte zielgerichtet sein. Graf mit großen Beziehungen erhöhen die Kosten und die Ausfallfläche.

### Mit include können Sie zugehörige Informationen abrufen.

**Hinweis:** Beispiele verwenden Beispiel-IDs und gekürzte Antworten. Ersetzen Sie IDs durch Werte aus Ihrem Konto. Verfügbare Felder und zugehörige Informationen hängen von den Berechtigungen des Anrufers und den Kontoeinstellungen ab.

#### Vor dem Hinzufügen eines Includes zu lesende JSON-Schlüssel

| Frage | Antwort auf eine einzelne Ressource | Listenantwort |
| --- | --- | --- |
| Wo ist die primäre Ressource? | **Daten** | Jeder Eintrag in **data\[]**; data\[0] ist nur ein Beispiel, nicht das gesamte Ergebnis. |
| Was ist das für eine Ressource? | **data.type** | **Daten\[Index].Typ** |
| Wo ist seine ID? | **data.id** | **Daten\[Index].id** |
| Wo befinden sich normale Feldwerte? | **data.attributes** | **Daten\[Index].attribute** |
| Wo ist die Verbindung einer Beziehung? | `data.relationships.<relationship>.data` | `data[index].relationships.<relationship>.data` |
| Wo sind die entsprechenden Ressourcen vollständig enthalten? | **auf oberster Ebene enthalten\[]** | Derselbe **der obersten Ebene enthalten\[]**, der von allen primären Datensätzen gemeinsam genutzt wird |
| Wo ist der Verdienstmodellhinweis für einen Abzeichen-Award? | **data.attributes.modelType** | **Daten\[Index].attributes.modelType** |
| Wo ist die exakte Identifizierung des Ertragsmodells? | **data.relations.model.data** bei Rückgabe | **Daten\[Index].relations.model.data**, wenn zurückgegeben |

**Das Modell ist kein universeller JSON-Schlüssel.** Es handelt sich um eine Beziehung zu userBadge. Ein Benutzerprofil verwendet Beziehungen wie Manager/Konto. eine Registrierung learningObject/loInstance verwendet; Ein LO verwendet Kenntnisse/Instanzen/SubLOs. BenachrichtigungsmodellIds/modelTypes/modelNames-Attribute sind keine generischen Beziehungen.model, die Sie mit include=model erweitern können.

Die Daten einer Beziehung können ein **{type,id}**-Objekt, ein Array solcher Objekte oder null/leer sein. Ein Typ/ID-Verknüpfungsobjekt ist nicht das vollständige zugehörige Objekt. Die vollständigen Attribute werden, wenn sie zurückgegeben werden, durch Übereinstimmungen von **Typ und ID** in Included gefunden, nicht durch Verwendung von included\[0].

#### Beginnen Sie mit einem unvoreingenommenen Anruf und erweitern Sie dann absichtlich

1. Rufen Sie den unterstützten Endpunkt &quot;**&quot; ohne &quot;include**&quot; auf, und bestätigen Sie die Rolle/das Konto, den primären Datentyp, die benötigten Attribute und jede tatsächlich zurückgegebene Beziehungsverknüpfung.
2. Wenn die gewünschte Beziehung fehlt, schließen Sie nicht sofort, dass kein zugehöriger Datensatz vorhanden ist. Bei einigen standardmäßigen/teilweisen Antworten entfällt die Verknüpfung. Inspect das Ressourcenmodell im Verweis unter der **gleichen Rolle** und bestätigen Sie, dass die vom Endpunkt veröffentlichten Inhalte enthalten sind.
3. Fordern Sie einen gültigen Beziehungsnamen an, z. B. include=model auf einem userBadge oder include=manager auf einem Benutzer. Vorhandene Filter, Sortierung, Seitengröße und Rolle unverändert lassen. **?include= verwenden...**, wenn keine Abfrageparameter vorhanden sind; **\&amp;include= verwenden...**, wenn bereits eine Abfragezeichenfolge vorhanden ist.
4. Lesen Sie die `relationships.<name>.data` der primären Ressource. Lösen Sie jede Verknüpfung für das flache eingeschlossene Array durch das Paar **(type,id)** auf, und lesen Sie dann die Attribute der übereinstimmenden Ressource.
5. Inspect die eigenen Beziehungen der zugeordneten Ressource oder die Feldliste an. Erweitern Sie den ursprünglichen Include-Pfad um einen Punkt und den Namen der **nächsten Beziehung**, nicht um den Typ, die ID oder den Attributnamen.
6. Wiederholen Sie diesen Vorgang nur für die Informationen, die Sie tatsächlich benötigen. Die Tiefe &quot;Pfad einschließen&quot; ist auf sieben Segmente begrenzt. Ein syntaktisch gültiger Pfad überschreibt immer noch keine Berechtigungen, nicht verfügbaren Daten, Endpunktbeschränkungen oder Funktionskonfigurationen.

In den Beispielen werden zur besseren Lesbarkeit die übergeordneten Pfade und die tiefer liegenden Pfade explizit aufgeführt. Verlassen Sie sich nicht auf eine angenommene Bestellung im Lieferumfang. Eine tiefere zusammengesetzte Antwort bleibt **flach auf oberster Ebene enthalten**; ALM muss nicht das gesamte skill-Objekt in das vollständige skillLevel-Objekt verschachteln.

#### Pfadgrammatik: nur Beziehungsnamen

| Wert einschließen | Interpretation |
| --- | --- |
| **badge,model** | Zwei gleichrangige Beziehungen vom primären userBadge |
| **model.skill** | Folgen Sie dem Modell, und wählen Sie dann die Qualifikationsbeziehung der eingeschlossenen skillLevel aus. |
| **skills.skillLevel.skill** | Befolgen Sie die LO-Kenntnisse, dann learningObjectSkill.skillLevel, dann skillLevel.skill |
| **manager.manager** | Folgen Sie &quot;user.manager&quot; und anschließend dem Manager des Benutzers, sofern sichtbar. |
| **data.relations.model** | Falsch: JSON-Antwortcontainerschlüssel sind keine Include-Path-Segmente |
| **model.attributes.name** | Falsch: name ist ein Attribut, das nach dem Auflösen des zugehörigen Objekts gelesen werden soll |
| **included.model** | Falsch: eingeschlossen ist ein Antwort-Container, keine Beziehung |
| **model.skillLevel** | Keine Möglichkeit zur Auswahl des Modelltyps. den tatsächlich zurückgegebenen Ressourcentyp und seine Beziehungsliste verwenden |

Komma bedeutet &quot;schließen Sie auch diesen separaten Pfad ein&quot;. Punkt bedeutet &quot;entlang dieser Beziehungskette fortfahren&quot;. Eine **modelType**-Zeichenfolge ist ein Hinweis auf die Modellressourcenform. es selbst ist keine Beziehung oder ein Include-Segment.

#### Includes hinzufügen, ohne die Anforderung zu ändern

Beim Hinzufügen von &quot;`include`&quot; bleiben die ursprünglichen Filter, die Sortierung und die Seitengröße erhalten. Beginnen Sie bei der Änderung der Include-Pfade auf der ersten Seite. Behalten Sie beim Lesen der restlichen Seiten die Änderungen bei.

#### Fehlende Daten und nicht unterstützte Includes

- Kein enthaltener Schlüssel bei einer sauberen Antwort ist normal. Keine Beziehungsverknüpfung bei einer sauberen Antwort ist keine universelle Garantie dafür, dass es keine Beziehung gibt.
- Wenn eine Beziehung explizit null/leer ist, ist in diesem Kontext möglicherweise kein zugehöriger Datensatz vorhanden. Wenn eine gültige Verknüpfung vorhanden ist, aber ihr gesamtes Objekt fehlt, behandeln Sie sie als ungelöst, anstatt vorzugeben, dass ihre Attribute vorhanden sind.
- Ein Modell mit Beziehungen beweist nicht selbst, dass **dieser Endpunkt/diese Rolle** Include unterstützt. Überprüfen Sie zuerst die Endpunktparametertabelle.
- Erstellen Sie keine Anschlussendpunkte durch Pluralisieren von Typ oder Splitting-IDs. Verwenden Sie nur separat dokumentierte Detail-APIs für die zurückgegebene Ressourcenfamilie und die zulässige Rolle oder einen unterstützten verwandten Link. Bevor Sie ein Bearer-Token an eine zurückgegebene URL senden, erzwingen Sie Ihre genehmigte Ursprungs- und Autorisierungsrichtlinie.
- Ungültige Beziehungsnamen können MODEL\_PATH\_DOESNT\_EXIST; Über-Deep-Pfade können zu TOO\_LONG\_MODEL\_PATH führen. Andere Endpunktbeschränkungen können als BAD\_REQUEST fehlschlagen. Inspect-Fehlerfelder enthalten eine Standardeigenschaft für Fehler, anstatt anzunehmen, dass jede Antwort eine Standardfehlereigenschaft aufweist.
- &quot;Einschließen&quot; reduziert eine zulässige größere Seite auf die normale 10-Datensatz-Obergrenze. Beginnen Sie mit Seite\[limit]=10, und behalten Sie den normalen Seitenumbruch bei. , einschließlich einer zugehörigen Sammlung, ist nicht der Nachweis, dass jeder zugehörige Datensatz ohne seine eigenen Grenzen zurückgegeben wird.
- Ein Fehler beim Laden einer eingeschlossenen Ressource führt nicht immer zu einer Fehlerantwort. `included` kann partiell sein. Vergleichen Sie alle Verknüpfungen in `data` mit `included`, bevor Sie sich auf das Ergebnis verlassen.
- Hierbei handelt es sich um exemplarische Vorgehensweisen in Form von Lesevorgängen, nicht um den Nachweis des abgeschlossenen Lernprozesses, einer erworbenen Berechtigung, der aktuellen Berechtigung oder der Berechtigung, die Daten öffentlich legen.

#### Unterstützung für alle 34 Benutzervorgänge einbeziehen

Die Zahlen stimmen mit der Endpunktreferenz überein. &quot;Nicht veröffentlicht&quot; bedeutet, dass **sich nicht auf include für diesen Vorgang verlassen**, nicht, dass jeder Server notwendigerweise die gleiche Ablehnung für einen unbekannten Abfrageparameter zurückgibt. Eine Erstellungs-/PATCH-Antwort mit Beziehungen fügt diesem Schreiben keinen nicht dokumentierten Include-Parameter hinzu.

| # | Vorgang | Veröffentlichte einschließen für | Erste/tiefere Erweiterung oder unterstützte Alternative | JSON-Verknüpfung/Schlüssel zur Überprüfung |
| --- | --- | --- | --- | --- |
| 1 | GET /user | Teilnehmer/Administrator | Manager, Konto; dann, sofern zulässig, manager.manager | data.relations.manager.data |
| 2 | GET /userGroups/{userGroupId}/users | Administration | Manager; then manager.manager | data\[].relations.manager.data |
| 3 | GET /users | Teilnehmer/Administrator | Manager, Konto; dann, sofern zulässig, manager.manager | data\[].relations.manager.data |
| 4 | POST /users | Nicht veröffentlicht | No include; folgen Sie einer autorisierten GET /users/{id} nach der Erstellung | Erstellungsdaten sind keine Include-Anforderung. |
| 5 | GET /users/{email}/accounts | Nicht veröffentlicht | Keine Berücksichtigung bei der Kontensuche | data\[].attributes; keine generische Modellbeziehung ableiten |
| 6 | DELETE /users/{id} | Nicht veröffentlicht | No include; Leer-Erfolg kann normal sein | Keine Erweiterung der zugehörigen Ressourcen auf dem DELETE |
| 7 | GET /users/{id} | Teilnehmer/Administrator | Manager, Konto; dann, sofern zulässig, manager.manager | data.relations.manager.data |
| 8 | PATCH /users/{id} | Nicht veröffentlicht | No include; mit unterstütztem GET /users/{id} zurücklesen | Schreibbare Nutzlastfelder sind getrennt von &quot;read includes&quot; |
| 9 | GET /users/{id}/enrollments | Administration | learningObject; dann learningObject.skills.skillLevel.skill | data\[].relations.learningObject.data |
| 10 | POST /users/{id}/enrollments | Nicht veröffentlicht | No include; zurückgegebene Registrierungs-ID in der unterstützten GET verwenden | Unveränderte Parameter für erforderliche Registrierungsabfragen beibehalten |
| 11 | DELETE /users/{id}/enrollments/{enrollmentId} | Nicht veröffentlicht | Keine Aufnahme bei Aufhebung der Registrierung | Keine Antwort auf verwandte Ressourcen erforderlich |
| 12 | GET /users/{id}/enrollments/{enrollmentId} | Administration | learningObject, loInstance; dann loInstance.badge | data.relations.loInstance.data |
| 13 | PATCH /users/{id}/enrollments/{enrollmentId} | Nicht veröffentlicht | No include; die unterstützte GET für die Registrierung für die Erweiterung verwenden | Der lastAccessDate-Kurs ist keine Beziehungsabfrage. |
| 14 | POST /users/{id}/userRedeemGamificationPoints | Nicht veröffentlicht | No include; Flachpunkt-Nutzlast beibehalten | Für den Erfolg ist kein JSON:API-Ressourcenkörper erforderlich. |
| 15 | GET /users/{userId}/learningObjects/{loId}/userBadges | Administration | Abzeichen, Teilnehmer, Modell; dann model.skills.skillLevel.skill für ein LO-Modell | data\[].relations.model.data |
| 16 | POST /users/{userId}/moduleResetPost | Nicht veröffentlicht | Keine Berücksichtigung bei Zurücksetzen; Verwendung separat autorisierter Fortschritts-/Detailangaben | Die Rücksetzantwort ist ein unformatierter Servicetext, möglicherweise JSON oder leer, kein enthaltener Graf. |
| 17 | GET /users/{userId}/skillInterests | Teilnehmer/Administrator | userSkills; dann userSkills.skillLevel.skill | data\[].relations.userSkills.data\[]; Erforderlichen Interessenfilter beibehalten |
| 18 | GET /users/{userId}/userBadges | Teilnehmer selbst/Administrator | Abzeichen, Teilnehmer, Modell; model.skill oder model.skills nach dem tatsächlichen Modelltyp auswählen | data\[].relations.model.data |
| 19 | GET /users/{userId}/userBadges/{id} | Teilnehmer selbst/Administrator | Abzeichen, Teilnehmer, Modell; vor dem Erweitern die Form der tatsächlichen Ressource auswählen | data.relations.model.data |
| 20 | GET /users/{userId}/userGroups | Nicht veröffentlicht | Keine Einbeziehung in diesen Mitgliedschaftsvorgang; ein Einschlusswert wird ignoriert. | data\[].attributes; keine Benutzerliste zum Erweitern mit include=users |
| 21 | POST /users/{userId}/userModuleGrade | Nicht veröffentlicht | No include; Gradationsbeziehungen sind Eingangs-/Echosignale, keine Erweiterungssteuerungen. | Überprüfen des Ergebnisses durch unterstützte autorisierte Registrierungs-/Bewertungskorrekturen |
| 22 | GET /users/{userId}/userNotifications | Nicht veröffentlicht | No include; modelIds/modelTypes/modelNames sind Attribute | data\[].attributes.modelIds / modelTypes / modelNames |
| 23 | GET /users/{userId}/userSkills | Teilnehmer selbst/Administrator | skill, skillLevel; Dann skillLevel.skill; oder learnerBadge.badge | data\[].relations.skillLevel.data |
| 24 | GET /users/{userId}/userSkills/{id} | Teilnehmer selbst/Administrator | skill, skillLevel; Dann skillLevel.skill; oder learnerBadge.badge | data.relations.skillLevel.data |
| 25 | POST /users/externalGamificationPoint | Nicht veröffentlicht | No include; keep flat event JSON | Es wurde keine zurückgegebene Ressourcen- oder Transaktions-ID zugesagt. |
| 26 | POST /avatar | Nicht veröffentlicht | No include; Die Antwort ist die Benutzerressource. | data.attributes.avatarUrl |
| 27 | DELETE /avatar | Nicht veröffentlicht | No include; Die Antwort ist die Benutzerressource. | data.attributes.avatarUrl |
| 28 | GET /users/{id}/calendar | Teilnehmer | Kurs, containerLO, Instruktoren, Raum | data\[].relations.course.data |
| 29 | GET /users/userNotifications/{id} | Nicht veröffentlicht | No include; modelIds/modelTypes/modelNames sind Attribute | data.attributes.modelIds / modelTypes / modelNames |
| 30 | PATCH /users/{userId}/userNotifications/{id} | Nicht veröffentlicht | No include; mit Endpunkt 29 zurücklesen | Der Schreibvorgang hat keine Antwort auf verwandte Ressourcen. |
| 31 | PUT /users/{userId}/userNotificationsMarkRead | Nicht veröffentlicht | No include; mit der Benachrichtigungsliste zurücklesen | Der Schreibvorgang hat keine Antwort auf verwandte Ressourcen. |
| 32 | GET /userSettings | Nicht veröffentlicht | Kein Einbeziehen | data.attributes.dndSetting |
| 33 | PATCH /userSettings | Nicht veröffentlicht | No include; mit Endpunkt 32 zurücklesen | data.attributes.dndSetting |
| 34 | GET /loResourceGrades/{id} | Nicht veröffentlicht | No include; der loResource-Verknüpfung mit dem LO-Detail folgen | data.relations.loResource.data |

Alle Selbstüberwachungs-/Peer-Sichtbarkeitseinschränkungen für Teilnehmer und die Einschränkungen für das Administratorkonto gelten weiterhin. Der Graf der Feldliste zeigt, wie ein Pfad erstellt wird. sie verspricht nicht, dass die private Verwalterkette oder Nutzerdaten einer anderen Person verfügbar sind. Für skillInterests wird **filter.skillInterestTypes=ADMIN\_DEFINED** oder der andere unterstützte erforderliche Typ beibehalten, und für Listen wird der korrekte Seitenumbruch der Rolle beibehalten.

#### Benutzerbeispiel A: ein sauberes Profil gelesen

Die nächsten Beispiele für die Managerkette verwenden einen **autorisierten Administrator:read-Kontext** für den Zielbenutzer. Ein Teilnehmer kann /user für sich selbst verwenden und eine zulässige Managerbeziehung anfordern, aber der Manager des nächsten Peers kann geschwärzt werden. Ein gültiger Pfad zu manager.manager kann diese Einschränkung nicht umgehen.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    }
  }
}
```

Lesen Sie **data.type = user** und die Attribute des Profils. Diese Antwort hat keine generische Modellbeziehung und lässt eine Managerverknüpfung bewusst aus. Die Benutzerfeldliste veröffentlicht den Manager, und die Benutzerdetailveröffentlichungen von GET schließen ein. Die Anforderung &quot;**include=manager**&quot; folgt.

#### Benutzerbeispiel B: den direkten Manager auflösen

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    },
    "relationships": {
      "manager": {
        "data": {
          "id": "48001",
          "type": "user"
        }
      }
    }
  },
  "included": [
    {
      "id": "48001",
      "type": "user",
      "attributes": {
        "name": "Casey Chen"
      }
    }
  ]
}
```

Lesen Sie **data.relations.manager.data**, dann match type=user/id=48001 in included und lesen Sie **attributes.name**. Erwarten Sie kein vollständiges Benutzerobjekt unter data.attributes.manager oder data.relations.manager.data.attributes.

#### Benutzerbeispiel C: Manager anfordern

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager,manager.manager
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    },
    "relationships": {
      "manager": {
        "data": {
          "id": "48001",
          "type": "user"
        }
      }
    }
  },
  "included": [
    {
      "id": "48001",
      "type": "user",
      "attributes": {
        "name": "Casey Chen"
      },
      "relationships": {
        "manager": {
          "data": {
            "id": "47001",
            "type": "user"
          }
        }
      }
    },
    {
      "id": "47001",
      "type": "user",
      "attributes": {
        "name": "Morgan Rivera"
      }
    }
  ]
}
```

Das erste Segment beginnt mit dem primären Profil. Der zweite Manager ist eine Beziehung des entsprechenden 48001, kein zweites Managerfeld für den primären Benutzer. Beide Manager-Ressourcen bleiben separate Einträge.

Null-/Fehlende-/geschwärzte Verknüpfung muss von einem vollständig aufgelösten Benutzer in der Anwendung unterscheidbar bleiben. Erstellen Sie keinen Namen, gehen Sie davon aus, dass global kein Manager vorhanden ist, oder geben Sie Peer-Felder frei, nur weil sie in derselben öffentlichen Feldliste aufgeführt sind.

#### Registrierungsbeispiel A: saubere administrative Registrierungsliste

Dieser Benutzerregistrierungspfad ist nur auf Administratorebene verfügbar. Wenn Sie die eigene ID des Teilnehmers anfordern, wird sie nicht zu einem Teilnehmeranruf.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": [
    {
      "id": "course:77341_81401_48213",
      "type": "learningObjectInstanceEnrollment",
      "attributes": {
        "state": "ENROLLED"
      }
    }
  ]
}
```

Der primäre Datentyp ist **learningObjectInstanceEnrollment**, nicht learningObject. Die **learningObject**-Beziehung verweist auf die Inhaltsdefinition. Beginnen mit:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&include=learningObject
Authorization: Bearer <admin-read-token>
```

Lösen Sie dann data\[index].relations.learningObject.data nach Typ/ID auf und lesen Sie die entsprechenden LO-Attribute.localizedMetadata für einen Anzeigetitel. Verwenden Sie nicht include=model: Das Registrierungsmodell verfügt über learningObject/loInstance, keine generische Modellbeziehung.

#### Registrierungsbeispiel B: von der Anmeldung zu den Kurskenntnissen

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&include=learningObject,learningObject.skills,learningObject.skills.skillLevel,learningObject.skills.skillLevel.skill
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": [
    {
      "id": "course:77341_81401_48213",
      "type": "learningObjectInstanceEnrollment",
      "attributes": {
        "state": "ENROLLED"
      },
      "relationships": {
        "learningObject": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        }
      }
    }
  ],
  "included": [
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "state": "Published",
        "localizedMetadata": [
          {
            "locale": "en_US",
            "name": "Spreadsheet Foundations"
          }
        ]
      },
      "relationships": {
        "skills": {
          "data": [
            {
              "id": "course:77341_410",
              "type": "learningObjectSkill"
            }
          ]
        }
      }
    },
    {
      "id": "course:77341_410",
      "type": "learningObjectSkill",
      "attributes": {
        "credits": 10
      },
      "relationships": {
        "skillLevel": {
          "data": {
            "id": "410_2",
            "type": "skillLevel"
          }
        }
      }
    },
    {
      "id": "410_2",
      "type": "skillLevel",
      "attributes": {
        "name": "Advanced",
        "level": "2"
      },
      "relationships": {
        "skill": {
          "data": {
            "id": "410",
            "type": "skill"
          }
        }
      }
    },
    {
      "id": "410",
      "type": "skill",
      "attributes": {
        "name": "Spreadsheet Analysis"
      }
    }
  ]
}
```

Folgen Sie der exakten Reihenfolge:

1. Primäre Registrierung **beziehungen.learningObject.data** -> vollständige learningObject ist enthalten.
2. Die **relations.skills.data\[]** -> vollständigen learningObjectSkill-Datensätze dieses LO sind enthalten.
3. Die **beziehungen.skillLevel.data** -> skillLevel jedes Skill-Tags.
4. **relations.skill.data** -> skill definition jeder Ebene; die Datei &quot;attributes.name&quot;.

Dieser Pfad hat vier Beziehungssegmente. Keines der Segmente ist ein Attribut, eine ID, Daten, Beziehungen oder eingeschlossen. Ordnen Sie bei jedem Schritt die verknüpften `type` und `id` dem entsprechenden Objekt in `included` zu. Die Reihenfolge der Objekte kann variieren.

Eine andere Verzweigung ist zum Beispiel **include=loInstance,loInstance.badge** auf einer unterstützten GET für die administrative Registrierung. Ein konfiguriertes Abzeichen ist keine verdiente Auszeichnung. die Beziehung &quot;learnerBadge&quot; der Registrierung, sofern verfügbar und zulässig, auf ein tatsächliches &quot;userBadge&quot; verweist.

#### Sauberere Aufrufe und bewusstere Ergänzungen

```text
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills?page[offset]=0&page[limit]=10
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills?page[offset]=0&page[limit]=10&include=skillLevel,skillLevel.skill

GET https://learningmanager.adobe.com/primeapi/v2/users/48213/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[limit]=10
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[limit]=10&include=userSkills,userSkills.skillLevel,userSkills.skillLevel.skill
```

Diese gepaarten Zeilen veranschaulichen die URL-Änderung, nicht eine einzelne kombinierte HTTP-Anforderung. Verwenden Sie die Autorisierungs-Header des Endpunkts und korrigieren Sie den Kontext von Teilnehmer selbst/Administrator. Ein Interesse muss nicht über eine verdiente userSkill verfügen, sodass die Verzweigung userSkills leer sein kann. userSkill ist nicht die Skill-Definition. folgen Sie den Beziehungen zwischen &quot;skill/skillLevel&quot;.

Überprüfen Sie bei userBadge-Datensätzen **attributes.modelType** und **relations.model.data.type**, bevor Sie sie erweitern. Verwenden Sie **model.skill** für ein skillLevel-Modell oder **model.skills.skillLevel.skill** für ein learningObject-Modell. Es gelten die gleichen Regeln zur Auflösung von Verknüpfungen wie in den Beispielen für sauber, modell und tief.

#### Wenn die Antwort modelIds, aber keinen include-Parameter enthält

Benachrichtigungen veröffentlichen **attribute.modelIds**, **modelTypes** und **modelNames** für Nachrichtenverweise. Diese Arrays sind keine generische JSON:API-Beziehungsverknüpfung, und diese Benachrichtigungs-GET veröffentlicht Include nicht. Fügen Sie weder include=model hinzu, noch erstellen Sie beliebige Folge-URLs aus diesen Typen. Verwenden Sie die bereits zurückgegebenen zulässigen Anzeigedaten oder eine separat dokumentierte autorisierte Detail-API für die tatsächliche Ressourcenfamilie, wenn der Workflow eine unterstützt.

Die Gruppenliste des Benutzers (Endpunkt 20) ignoriert `include`, und die E-Mail-/Kontosuche unterstützt sie nicht. Verwenden Sie für einen Schreibvorgang die dokumentierte Nutzlast und folgen Sie einem separat unterstützten Lesevorgang, wenn Sie weitere zugehörige Informationen benötigen. Fügen Sie `include` nicht zu einer Anforderung für eine Stufe, Punkte, Zurücksetzen, Erstellen oder Löschen hinzu, es sei denn, der Endpunkt listet diesen Parameter auf.

## Ressourcenfeld und Beziehungsreferenz

In den folgenden Tabellen werden die Hauptantwortfelder für den Teilnehmer- und Administratorzugriff beschrieben. Ein lesbares Feld ist nicht automatisch beschreibbar. Behandeln Sie fehlende oder leere Werte, und folgen Sie beim Senden von Änderungen dem Anforderungsbeispiel des Endpunkts.

### Benutzerprofil (`user`)

| Attribut | Typ | Verfügbar für | Beschreibung |
| --- | --- | --- | --- |
| `avatarUrl` | Zeichenfolge | Beide | Die URL des Benutzeravatars |
| `binUserId` | Zeichenfolge | Beide | UserId im Binärformat |
| `bio` | Zeichenfolge | Beide | Bio des Benutzers |
| `contentLocale` | Zeichenfolge | Beide | Die vom Benutzer verwendete bevorzugte Inhaltssprache |
| `email` | Zeichenfolge | Beide | E-Mail-ID des Benutzers |
| `enrollOnClick` | boolesch | Beide | Ob das Klicken auf ein Modul den Benutzer registriert und das LO startet |
| `fields` | Einspruch | Beide | Die Gruppe von Benutzerfeldern, die pro Konto definiert sind |
| `gamificationEnabled` | boolesch | Beide | Boolesche Wert-Flag, das angibt, ob Gamification für den Benutzer aktiviert ist oder nicht |
| `lastLoginDate` | Zeichenfolge | Beide | Letzte Anmeldezeit des Benutzers |
| `metadata` | Einspruch | Beide | Die Gruppe von Benutzerattributen, die keine gruppierbaren Attribute bilden |
| `name` | Zeichenfolge | Beide | Name des Benutzers |
| `pointsEarned` | Ganzzahl | Beide | Vom Benutzer gesammelte Punkte |
| `pointsRedeemed` | Ganzzahl | Beide | Vom Benutzer eingelöste Punkte |
| `preferredResolution` | Zeichenfolge | Beide | Bevorzugte Auflösung des Benutzers. Mögliche Werte sind AUTO, 1080px, 720px, 480px, 360px, 240px, 144px |
| `profile` | Zeichenfolge | Beide | Benutzerprofil in der Organisation |
| `roles` | Feld | Beide | Rollen, die dem Benutzer in Adobe Learning Manager zugewiesen sind. Mögliche Werte in einer Antwort sind Administrator, Autor, Manager, Teilnehmer und Integrationsadministrator. Die Rollennamen, die eine Anforderung akzeptiert, unterscheiden sich. siehe Endpunkt 8 |
| `state` | Zeichenfolge | Beide | Zurückgegebener Benutzerlebenszykluswert, z. B. AKTIV oder GELÖSCHT; Konservierung der Hülle. Creation akzeptiert nur ACTIVE und PATCH ignoriert dieses Feld. |
| `timeZoneCode` | Zeichenfolge | Beide | Zeitzone des Benutzers, der in Adobe Learning Manager registriert ist |
| `uiLocale` | Zeichenfolge | Beide | Die bevorzugte Sprache, die vom Benutzer für die Benutzeroberfläche verwendet wird |
| `userType` | Zeichenfolge | Beide | Typ des Benutzers als intern oder extern |
| `userUniqueId` | Zeichenfolge | Beide | Eindeutige ID des Benutzers |

| Beziehung | Ziel/Beschreibung |
| --- | --- |
| `account` | Konto: Konto-ID des Benutzers |
| `manager` | Benutzer: Benutzer-ID des Managers des Benutzers |

### Registrierung (`learningObjectInstanceEnrollment`)

| Attribut | Typ | Verfügbar für | Beschreibung |
| --- | --- | --- | --- |
| `completionDeadline` | Zeichenfolge | Beide | Abschlussdatum der Lernobjektregistrierung |
| `dateCompleted` | Zeichenfolge | Beide | Datum, an dem die Lernobjektregistrierung abgeschlossen ist. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `dateEnrolled` | Zeichenfolge | Beide | Registrierungsdatum des Lernobjekts. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `dateStarted` | Zeichenfolge | Beide | Startdatum der Lernobjektregistrierung. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `enrollmentSource` | Zeichenfolge | Beide | Quelle der Lernobjektregistrierung. Mögliche Werte sind SELF\_ENROLL, ADMIN\_ENROLL, MGR\_ENROLL, MGR\_APPROVAL, AUTO\_ENROLL und LMS\_MIGRATION. |
| `hasPassed` | boolesch | Beide | \[erzwungen] Ob die Lernobjektregistrierung bestanden wurde |
| `lastAccessDate` | Zeichenfolge | Beide | Letztes Datum, bis zu dem auf Inhalte zugegriffen werden kann (gilt nur für Kurse) |
| `previousExpiryDate` | Zeichenfolge | Beide | \[erzwungen] vorheriges Ablaufdatum der Zertifizierung |
| `previousState` | Zeichenfolge | Beide | \[erzwungen] vorheriger Zertifizierungsstatus |
| `progressPercent` | Ganzzahl | Beide | \[erzwungen] Prozentsatz des Fortschritts bei der Lernobjektregistrierung |
| `purchasedPrice` | Tage | Beide | Erworbener Preis für ein Lernobjekt |
| `rating` | Tage | Beide | \[erzwungen] Bewertung eines vom Teilnehmer bereitgestellten Lernobjekts |
| `score` | Tage | Beide | \[erzwungen] Punktzahl in dieser Lernobjektregistrierung erreicht |
| `state` | Zeichenfolge | Beide | Aktueller Status der Lernobjektregistrierung. Mögliche Werte sind STARTED, ENROLLED, WAITING, PENDING\_APPROVAL, PENDING\_ACCEPTANCE, COMPLETED, EXPIRED, REJECTED, EXPIRING |
| `url` | Zeichenfolge | Beide | URL der Datei, die als Nachweis hochgeladen werden soll. |

| Beziehung | Ziel/Beschreibung |
| --- | --- |
| `learner` | Benutzer: Teilnehmer-ID der Lernobjektregistrierung |
| `learnerBadge` | userBadge: mit der Lernobjektregistrierung verknüpftes Abzeichen |
| `learningObject` | learningObject: Lernobjekt-ID der Lernobjektregistrierung |
| `loInstance` | learningObjectInstance: Lernobjektinstanz für die Lernobjektregistrierung |
| `loResourceGrades` | \[erzwungen] learningObjectResourceGrade: Ressourcen-IDs für Lernobjekte sind für dieses Lernobjekt gültig. Nur für Kurse verfügbar. |

### Benutzerabzeichen (`userBadge`)

| Attribut | Typ | Verfügbar für | Beschreibung |
| --- | --- | --- | --- |
| `assertionUrl` | Zeichenfolge | Beide | URL für Abzeichenzuweisung für den Benutzer |
| `dateAchieved` | Zeichenfolge | Beide | Erreichtes Abzeichendatum für Benutzer. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `expiryDate` | Zeichenfolge | Beide | Ablaufdatum des Abzeichens für den Benutzer. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `modelType` | Zeichenfolge | Beide | Typ des verknüpften Modells |

| Beziehung | Ziel/Beschreibung |
| --- | --- |
| `badge` | Abzeichen: dem Benutzer zugeordnete Kennzeichen-ID |
| `learner` | Benutzer: Teilnehmername, der mit dem Abzeichen verknüpft ist |
| `model` | learningObject\|skillLevel: Lernobjekt oder Kenntnisse, durch die dieses Abzeichen erworben oder erreicht wird |

### Kenntnisinteresse (`userSkillInterest`)

| Attribut | Typ | Verfügbar für | Beschreibung |
| --- | --- | --- | --- |
| `dateCreated` | Zeichenfolge | Beide | Erstellungsdatum des Benutzers für Kenntnisinteresse. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `externalSkillName` | Zeichenfolge | Beide | Externer Kenntnisname, der einem Lernobjekt zugeordnet ist |
| `source` | Zeichenfolge | Beide | Beschreibung der Quelle des Interesses an Benutzerkenntnissen beim Hinzufügen |

| Beziehung | Ziel/Beschreibung |
| --- | --- |
| `skill` | Kenntnisse: id of the skills |
| `user` | Benutzer: der Teilnehmer, der mit diesem Modell verknüpft ist |
| `userSkills` | userSkill: user skill id of user |

### Benutzerkenntnisse (`userSkill`)

| Attribut | Typ | Verfügbar für | Beschreibung |
| --- | --- | --- | --- |
| `dateAchieved` | Zeichenfolge | Beide | Erreichte Kenntnisse Datum des Benutzers. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `dateCreated` | Zeichenfolge | Beide | Erstellungsdatum des Benutzers für Kenntnisinteresse. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `pointsEarned` | Tage | Beide | Kompetenzpunkte des Benutzers |

| Beziehung | Ziel/Beschreibung |
| --- | --- |
| `learnerBadge` | userBadge: mit Benutzerkenntnissen verknüpftes Kennzeichen |
| `learningObject` | learningObject: Benutzerkenntnisse im Kurs |
| `skill` | Kenntnisse: Kompetenzbeschreibung |
| `skillLevel` | skillLevel: Kenntnisstand des Benutzers |
| `user` | Benutzer: der Teilnehmer, der mit diesem Modell verknüpft ist |

### Benutzerbenachrichtigung (`userNotification`)

| Attribut | Typ | Verfügbar für | Beschreibung |
| --- | --- | --- | --- |
| `actionTaken` | boolesch | Beide | Gibt an, ob der Benutzer eine Aktion ausgeführt hat. Der Wert ist true, wenn der Benutzer eine Aktion ausgeführt hat. |
| `channel` | Zeichenfolge | Beide | Kommunikationskanäle zum Benutzer. Derzeit unterstützt es Administratorregistrierungen, Selbstregistrierungen und Ankündigungen |
| `dateCreated` | Zeichenfolge | Beide | Datum, an dem die Benachrichtigung erstellt wurde Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `message` | Zeichenfolge | Beide | Benutzerbenachrichtigungsmeldung. #idX, #typeX, #nameX sind Variablen. X kann eine Zahl sein, die bei 0 beginnt. Für jedes X gibt es eine entsprechende Entität in allen drei Arrays - modelIds, modelTypes und modelNames. |
| `metadata` | Objektfeld | Beide | Benachrichtigungsmetadateneinträge mit `id` und `type`; kein Zeichenfolgen-Array |
| `modelIds` | Feld | Beide | Ein Array von Modell-IDs, auf die in der Nachricht verwiesen wird |
| `modelNames` | Feld | Beide | Ein Array von Modellnamen, auf die in der Meldung verwiesen wird |
| `modelTypes` | Feld | Beide | Ein Array von Modelltypen, auf die in einer Nachricht verwiesen wird |
| `read` | boolesch | Beide | Ob die Benachrichtigung gelesen wurde |
| `role` | Zeichenfolge | Beide | Mit der Benachrichtigung verknüpfte Benutzerrolle |
| `announcement` | Einspruch | Beide | Ankündigungsobjekt: Ankündigungsmetadaten |

### Benutzergruppe (`userGroup`)

| Attribut | Typ | Verfügbar für | Beschreibung |
| --- | --- | --- | --- |
| `dateCreated` | Zeichenfolge | Beide | Erstellungsdatum der Benutzergruppe. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `description` | Zeichenfolge | Beide | Beschreibung der Benutzergruppe |
| `name` | Zeichenfolge | Beide | Name der Benutzergruppe |
| `readOnly` | boolesch | Beide | Gibt an, ob die Benutzergruppe schreibgeschützt ist. `true` bedeutet, dass die Gruppe nicht bearbeitet werden kann. |
| `state` | Zeichenfolge | Beide | Status der Benutzergruppe. Mögliche Werte sind Aktiv und Gelöscht . |
| `userCount` | Ganzzahl | Beide | \[erzwungen] Anzahl der Benutzer in der Benutzergruppe |

### Modulgrad (`userModuleGrade`)

| Attribut | Typ | Verfügbar für | Beschreibung |
| --- | --- | --- | --- |
| `completed` | boolesch | Administration | Abgeschlossen |
| `dateCompleted` | Zeichenfolge | Administration | Datum abgeschlossen |
| `dateStarted` | Zeichenfolge | Administration | Anfangsdatum |
| `dateSuccess` | Zeichenfolge | Administration | Erreicht am |
| `duration` | Ganzzahl | Administration | Dauer |
| `highestScore` | Ganzzahl | Administration | Raw mit der höchsten Punktzahl |
| `maxScore` | Ganzzahl | Administration | Max. Punktzahl |
| `minScore` | Ganzzahl | Administration | Mindestpunktzahl |
| `score` | Ganzzahl | Administration | Ergebnis |
| `started` | boolesch | Administration | Begonnen |
| `success` | boolesch | Administration | Erreicht |

| Beziehung | Ziel/Beschreibung |
| --- | --- |
| `course` | Kurs: Kurs-ID für die Modulstufe |
| `courseInstance` | courseInstance: Kursinstanzkennung für die Modulstufe |
| `learner` | Benutzer: Teilnehmer-ID der Modulstufe |
| `module` | courseModule: Modulkennung für die Modulstufe |

### Externes Gamification-Nutzlastmodell (`externalGamificationPoint`)

| Attribut | Typ | Verfügbar für | Beschreibung |
| --- | --- | --- | --- |
| `eventTime` | Zeichenfolge | Administration | Der Zeitstempel, wann die Punkte gesammelt wurden (Format ISO 8601) |
| `points` | Ganzzahl | Administration | Die Anzahl der Punkte (zwischen 1 und 100000) |
| `source` | Zeichenfolge | Administration | Das Quellsystem, in dem die Punkte gesammelt wurden (max. 128 Zeichen) |
| `userId` | Zeichenfolge | Administration | Die Benutzer-ID des Benutzers, der die Punkte gesammelt hat |

### Von Discovery zurückgegebenes Konto (`account`)

| Attribut | Typ | Verfügbar für | Beschreibung |
| --- | --- | --- | --- |
| `catalogsVisible` | boolesch | Beide | Ob Kataloge für Teilnehmer sichtbar sind |
| `complianceLabelDefaultValueId` | Ganzzahl | Beide | Standardwerte-ID für die Konformitätsbezeichnung festgelegt |
| `currencyCode` | Zeichenfolge | Administration | Währungscode des Kontos. Teilnehmerantworten geben diesen Wert nicht zurück. |
| `customDomain` | Zeichenfolge | Beide | Benutzerdefinierte Domäne für Konto |
| `dateCreated` | Zeichenfolge | Beide | Erstellungsdatum des Kontos in Adobe Learning Manager. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `disabledApps` | Festlegen | Beide | Gruppe von Programmen, die für dieses Konto deaktiviert sind (z. B.: mobil) |
| `elthorLocation` | Zeichenfolge | Beide | Speicherort der Elthor-Desktop-Applikation herunterladen |
| `enableAiCoach` | boolesch | Teilnehmer | Wenn diese Option aktiviert ist, sind virtuelle Coach-Filter für Teilnehmer sichtbar. |
| `enableCardIcons` | boolesch | Beide | Ob Kartensymbole für Teilnehmer aktiviert sind |
| `enableCreditDuration` | boolesch | Beide | Ob die Kreditdauer für das Konto aktiviert ist |
| `enableECommerce` | boolesch | Beide | Ob E-Commerce aktiviert ist |
| `enableEnhancedLp` | boolesch | Beide | Ob verbesserte Lernprogramme in diesem Konto aktiviert sind |
| `enableExternalLearning` | boolesch | Beide | Ob externes Lernen für das Konto aktiviert ist |
| `enableExternalSkills` | boolesch | Beide | Ob externe Kenntnisse aktiviert sind |
| `enableLaunchMode` | boolesch | Beide | \[erzwungen] Ob der Startmodus aktiviert ist |
| `enableModulePreview` | boolesch | Beide | Ob die Modulvorschau aktiviert ist |
| `enableOffline` | boolesch | Beide | Offline-Berichterstellung für dieses Konto aktivieren |
| `enableSidebar` | boolesch | Beide | Ob die Seitenleiste aktiviert ist |
| `enableSocialAsHome` | boolesch | Beide | Ob &quot;Social&quot; die Standardzielseite für das Konto ist |
| `enableSocialLearning` | boolesch | Beide | Ob Soziales Lernen vom Administrator aktiviert wird oder nicht |
| `evcEnabled` | boolesch | Teilnehmer | Wenn diese Option aktiviert ist, ist die Videokanalfunktion für Teilnehmer verfügbar. |
| `expireSubmissionDuration` | Ganzzahl | Teilnehmer | Anzahl der Tage, nach denen die Einreichung abgelaufen ist |
| `exploreSkills` | boolesch | Beide | Ob die Kompetenzerforschung aktiviert ist |
| `flexLPValidationsEnabled` | boolesch | Beide | Überprüft, ob Validierungen für flexible Lernprogramme, wie z. B. das Sitzlimit und die Registrierungsfrist, aktiviert sind |
| `gamificationEnabled` | boolesch | Beide | Ob Gamification für das Konto aktiviert ist |
| `gradebookVisibleLearner` | boolesch | Beide | Ob das Schulungsbuch für die Teilnehmer sichtbar ist |
| `hasExternalLearningSubmissions` | boolesch | Teilnehmer | Gibt an, ob der Teilnehmer zuvor externe Lernobjekte eingereicht hat. |
| `hideRetiredTrainings` | boolesch | Beide | Ob eingestellte Schulungen für Teilnehmer ausgeblendet sind |
| `lastSyncedDateCreatedForMagento` | Zeichenfolge | Beide | Erstellungsdatum für den Magento bei letzter Synchronisierung |
| `learnerLayout` | Zeichenfolge | Beide | Layouttyp des Teilnehmers (klassisch, immersiv) |
| `lmsBaseUrl` | Zeichenfolge | Beide | Basis-URL für LMS |
| `locale` | Zeichenfolge | Beide | Standardgebietsschema für dieses Konto |
| `loginInBrowser` | boolesch | Beide | Erzwingen der Benutzeranmeldung über einen Webbrowser in der mobilen App |
| `loginUrl` | Zeichenfolge | Beide | Anmelde-URL für dieses Konto |
| `logoStyling` | Zeichenfolge | Beide | Logostil des angegebenen Kontos |
| `logoUrl` | Zeichenfolge | Beide | Logo-URL für dieses Konto |
| `moduleResetEnabled` | boolesch | Beide | Zurücksetzen des Modulfortschritts für dieses Konto aktivieren |
| `multiItemCartEnabled` | boolesch | Beide | Wenn diese Option aktiviert ist, kann der Teilnehmer mehrere Elemente zum Warenkorb hinzufügen und sie zusammen kaufen. |
| `multienrollmentEnabled` | boolesch | Beide | Wenn die Mehrfacheinschreibung für das Konto aktiviert ist |
| `name` | Zeichenfolge | Beide | Adobe Learning Manager-Kontoname |
| `pageSetting` | Zeichenfolge | Beide | Seiteneinstellung für den Anzeigetyp |
| `personalizedPathEnabled` | boolesch | Teilnehmer | Wenn diese Option aktiviert ist, können Teilnehmer personalisierte Lernpfade erstellen und verwalten. |
| `recommendationAccountType` | Zeichenfolge | Beide | Empfehlungskontotyp (Allgemein, CPE, LMS) |
| `reportingUserIdPreference` | Zeichenfolge | Beide | Definiert die Berichtsvoreinstellung für Benutzer-Identifizierungen auf Kontoebene - zur Angabe, ob user\_id, user\_uid oder user\_email beim Durchführen eines LMS-Reporting-API-Aufrufs verwendet werden soll |
| `shouldPreReqConsiderPassStatus` | boolesch | Beide | Ob Abschlusskriterien den Status &quot;Bestanden&quot; berücksichtigen sollten |
| `showComplianceLabel` | boolesch | Beide | Ob die Konformitätskennzeichnung angezeigt wird |
| `showEffectiveness` | boolesch | Beide | Zeigt die Effektivität von Lernobjekten an |
| `showLoRatingInPlayer` | boolesch | Beide | Wenn eine niedrige Bewertung im Spieler angezeigt werden muss |
| `showRating` | boolesch | Beide | Ob LO-Bewertungen aktiviert sind |
| `socialPostApprovalType` | Zeichenfolge | Beide | Genehmigung des Typs der Kuration für Social-Post-Inhalte viz AUTO,MANUELL,KEINE |
| `subdomain` | Zeichenfolge | Beide | Unterdomäne für dieses Konto |
| `themeData` | Zeichenfolge | Beide | Von diesem Konto verwendete Themen-URL-Daten |
| `timeZoneCode` | Zeichenfolge | Beide | Standardzeitzonencode für dieses Konto |
| `viewType` | Zeichenfolge | Beide | Ansichtstypen für Teilnehmer |
| `accountTerminologies` | Feld | Beide | Array von accountTerminology-Objekten: in einem Benutzerkonto verwendete Begriffe |
| `contentLocales` | Feld | Beide | Array von localizationMetadata-Objekten: unterstützte Inhaltsgebietsschemas für dieses Konto |
| `extensions` | Feld | Beide | \[erzwungen] Array von nativen Extension-Objekten: konfigurierte native Erweiterungen |
| `filterPanelSetting` | Einspruch | Beide | filterPanelSetting -Objekt: Einstellungen für das Filterfeld |
| `gamificationLevels` | Feld | Beide | Array von gamificationLevel-Objekten: Gamification-Stufen für dieses Konto |
| `learnerHelpLinks` | Feld | Beide | Array von helpLink-Objekten: Hilfelinks für Konten |
| `prlCriteria` | Einspruch | Beide | prlCriteria-Objekt: ob PRL-Kriterien im Konto aktiviert sind |
| `templateResources` | Einspruch | Beide | \[erzwungen] templateResources-Objekt: benutzerdefiniertes Injections-Feld für den Teilnehmer, das vom Administrator für die Vorlage festgelegt wurde |
| `timeZones` | Feld | Beide | Array von timeZone-Objekten: unterstützte Zeitzonen für dieses Konto |
| `uiLocales` | Feld | Beide | Array von localizationMetadata-Objekten: Unterstützte Gebietsschemas der Benutzeroberfläche für dieses Konto |

### Kalendersitzung (`userCalendar`)

| Attribut | Typ | Verfügbar für | Beschreibung |
| --- | --- | --- | --- |
| `course` | Zeichenfolge | Teilnehmer | \[VERALTET] Kursname der Sitzung. `courseName` verwenden |
| `courseInstanceName` | Zeichenfolge | Teilnehmer | Name der Kursinstanz der Sitzung |
| `courseName` | Zeichenfolge | Teilnehmer | Kursname der Sitzung |
| `courseType` | Zeichenfolge | Teilnehmer | Kurstyp: ONLINE, F2F, BLENDED, VC oder ACTIVITY |
| `dateEnd` | Zeichenfolge | Teilnehmer | Geplantes Enddatum der Sitzung. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `dateStart` | Zeichenfolge | Teilnehmer | Geplantes Startdatum der Sitzung. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `enrolled` | boolesch | Teilnehmer | Ob der Teilnehmer für den Kurs registriert ist, der die Sitzung enthält |
| `enrolledToCourseInstance` | boolesch | Teilnehmer | Ob der Teilnehmer bei der Kursinstanz registriert ist, die die Sitzung enthält |
| `instructorNames` | Feld | Teilnehmer | Namen der Kursleiter der Sitzung. Gilt nur für VC-Sitzungen. Kursleiter können sich außerhalb von Adobe Learning Manager befinden |
| `location` | Zeichenfolge | Teilnehmer | Ort der Sitzung. Der Name des Raums, wenn die Raumverwaltung für das Konto verfügbar ist |
| `month` | Ganzzahl | Teilnehmer | Der Kalendermonat, in den die Sitzung fällt |
| `quarter` | Ganzzahl | Teilnehmer | Das Quartal basierend auf dem finanziellen Startdatum, das in den Administratoreinstellungen des Kontos konfiguriert ist |
| `sessionName` | Zeichenfolge | Teilnehmer | Name der Sitzung |

| Beziehung | Ziel/Beschreibung |
| --- | --- |
| `containerLO` | learningObject: ein Lernobjekt, das ein anderes Lernobjekt enthält |
| `course` | learningObject: Sitzungsverlauf |
| `instructors` | Benutzer: die Ausbilder der Sitzung |
| `room` | Raum: den Sitzungsraum. Eingegeben, wenn die Raumverwaltung für das Konto aktiviert ist |

### Benutzereinstellung (`userSetting`)

| Attribut | Typ | Verfügbar für | Beschreibung |
| --- | --- | --- | --- |
| `type` | Zeichenfolge | Teilnehmer | Die Einstellungsgruppe. `dnd` ist die einzige Gruppe, die die Vorgänge zurückgeben. |
| `dndSetting.blockDirectEmail` | boolesch | Teilnehmer | `true` blockiert direkte E-Mails und `false` hebt die Blockierung auf |
| `dndSetting.blockDirectReportsEmail` | boolesch | Teilnehmer | `true` blockiert Direktbericht-E-Mails und `false` hebt die Blockierung auf. |
| `dndSetting.blockEscalationEmailToMgr` | boolesch | Teilnehmer | `true` blockiert Eskalations-E-Mails und `false` hebt die Blockierung auf. |
| `dndSetting.blockSkipLevelReportsEmail` | boolesch | Teilnehmer | `true` blockiert E-Mails zum Überspringen von Berichten und `false` entsperrt sie |

Die Ressource &quot;`id`&quot; ist die Benutzer-ID des Teilnehmers, gefolgt von &quot;`_setting`&quot;. Es hat keine Beziehungen.

### Ressourcengrad (`learningObjectResourceGrade`)

| Attribut | Typ | Verfügbar für | Beschreibung |
| --- | --- | --- | --- |
| `completed` | boolesch | Teilnehmer | Ob die Note für die Lernobjektressource abgeschlossen ist |
| `dateCompleted` | Zeichenfolge | Teilnehmer | Datum, an dem die Ressourcenregistrierung abgeschlossen ist. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `dateStarted` | Zeichenfolge | Teilnehmer | Startdatum der Ressourcenregistrierung. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `dateSuccess` | Zeichenfolge | Teilnehmer | Erfolgsdatum der Ressourcenregistrierung. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `duration` | Tage | Teilnehmer | Zeit in Sekunden, die für die Ressource ausgegeben wurde |
| `hasPassed` | boolesch | Teilnehmer | Ob die Ressourcenregistrierung bestanden wurde |
| `highestScore` | Tage | Teilnehmer | Höchste Punktzahl in der Ressourcenregistrierung |
| `maxScore` | Tage | Teilnehmer | Maximale Punktzahl, die in der Ressourcenregistrierung erreicht werden kann |
| `progressPercent` | Ganzzahl | Teilnehmer | Prozentsatz des Fortschritts bei der Ressourcenregistrierung |
| `score` | Tage | Teilnehmer | Ergebnis in der Ressourcenregistrierung |

| Beziehung | Ziel/Beschreibung |
| --- | --- |
| `loResource` | learningObjectResource: die Lernobjektressource (das Modul) der Stufe |

### Interpretationsnotizen, die unsichere Annahmen außer Kraft setzen

- Ein Teilnehmer, der das Profil einer anderen Person liest, erhält möglicherweise keine persönlichen Felder wie E-Mail, eindeutige ID, Rollen, benutzerdefinierte Felder, Profil oder Manager. Verfügbare Informationen hängen vom Anrufer und der zulässigen Profilansicht ab. Lesen Sie die tatsächlich zurückgegebenen Felder und Beziehungen. das Anfordern damit verbundener Informationen keine öffentliche Bekanntgabe zulässt.
- Der aktive Feldschlüssel im öffentlichen Benutzermodell ist **Felder**. Senden Sie `fields`, nicht `activeFields`, in einer JSON-Payload. `fields` und `metadata` sind getrennte Strukturen und können kontengesteuert sein.
- GET /user hat keine Pfad-ID und löst den Aufrufer auf. Eine Pfad-ID in GET /users/{id} wählt den &quot;aktuellen Benutzer&quot; nur aus, wenn es sich tatsächlich um die ID des Aufrufers handelt.
- Registrierungsstatuswerte werden in Großbuchstaben veröffentlicht, z. B. ENROLLED, STARTED, COMPLETED, WAITING, PENDING\_APPROVAL und EXPIRED. Sie sind nicht das Vokabular des Teilnehmers-Suchfilters in Kleinbuchstaben.
- Die Registrierung **lastAccessDate** bezeichnet das letzte Datum, über das auf Kursinhalte zugegriffen werden kann, nicht den Zeitstempel der letzten Inhaltsansicht. Beschriften Sie es nicht erneut mit &quot;Letzte Anmeldung&quot; oder &quot;Letzte Aktivität&quot;.
- progressPercent, score, hasPassed, state, complete dates, and similar readable enrollment fields werden nicht durch willkürliche Schreibzugriffe über die hier dokumentierte Registrierungs-PATCH unterstützt.
- userBadge.assertionUrl ist eine Assertion-JSON, kein Baking geführt Abzeichenbild oder eine PDF. Lesen Sie modelType und die verknüpfte Modellbeziehung , anstatt die userBadge-ID zu teilen. Ablauf-/Assertionsfelder können fehlen.
- Interessensdatensätze für Kenntnisse können keinen verdienten userSkill enthalten. pointsEarned für userSkill ist nicht die allgemeine Gamification-Bilanz des Benutzers; Es handelt sich um die Credits, die für die Kenntnisse erworben wurden. userSkill.dateAchieved kann fehlen, wenn ein Interesse-/Fortschrittsdatensatz nicht zu einer erreichten Kenntnis geworden ist.
- Benachrichtigungsmeldungen können indizierte Platzhalter (#idX, #typeX, #nameX) enthalten, die mit modelIds/modelTypes/modelNames verknüpft sind. die Korrespondenz beibehalten und gerenderten Text/Links mit Escapezeichen versehen; Nicht vertrauenswürdigen Benachrichtigungstext nicht als ausführbare HTML wiedergeben.
- Eine während der Erkennung zurückgegebene Kontoressource sind Konto-Metadaten, kein Nachweis für eine neue Anmeldung, eine neue Benutzerrolle, eine Zustimmung oder den Zugriff auf jeden Benutzerdatensatz. Behandeln Sie Kontozuordnungen als vertraulich und überprüfen Sie anschließend den tatsächlichen authentifizierten Kontokontext.
- Einige veröffentlichte Beschreibungen sind generisch. Verwenden Sie den Ressourcenkontext, um ein Feld zu interpretieren, anstatt sich auf ein einzelnes Substantiv in seiner Beschreibung zu verlassen.
- Felder, die im Verweis mit \[erzwungen] markiert sind, werden in der Antwort nicht berücksichtigt, es sei denn, Sie fordern die Felder mit dem Abfrageparameter `enforcedFields` an, z. B. `enforcedFields[learningObjectInstanceEnrollment]=progressPercent` (eine durch Kommas getrennte Liste von Feldnamen für einen Ressourcentyp). Einige mit Tags versehene Felder werden weiterhin ohne Anforderung zurückgegeben. Behandeln Sie sie daher als optional. Möglicherweise sind sie auch nicht verfügbar, funktionsabhängig oder beziehen sich nur auf Verknüpfungen, nicht jedoch auf vollständig eingeschlossene Ressourcen. Kein Parser sollte davon ausgehen, dass alle verwandten Ressourcen bei jeder Antwort aufgefüllt werden.
- Die Modelltabelle externalGamificationPoint ändert nicht den **flachen Anforderungstext des Endpunkts**. nicht eingliedern, nur weil die Feldliste ein Ressourcenmodell rendert.

## Endpunkt 1

**GET /user**

Lesen Sie das Benutzerprofil des authentifizierten Anrufers. Dies ist der bevorzugte Bootstrap-Aufruf zum Bestimmen der tatsächlichen Benutzer-ID-/Kontobeziehung, die dem aktuellen Token zugeordnet ist.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Teilnehmer:read | 15 U/min |
| Administration | admin:read | Nicht veröffentlicht |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `include` | Abfrage/Zeichenfolge | Optional | Beide | Zugehörige Ressourcen, die mit dem Benutzer zurückgegeben werden sollen, z. B. `manager` und `account` |

### Verhalten und Abhängigkeiten

Es ist keine Ziel-ID oder Benutzer-ID-Abfrageauswahl vorhanden. Beide Rollen können unterstützte Benutzerbeziehungen anfordern, z. B. Manager und Konto. Derselbe Mitarbeiter kann unterschiedliche Benutzer-IDs oder Kontexte in verschiedenen Konten haben. den Anrufer nicht allein durch eine vom Browser bereitgestellte E-Mail identifizieren.

**Erfolg:** eine Benutzerressource unter &quot;Daten&quot; sowie eingeschlossene Ressourcen, wenn angefordert und verfügbar. Verwenden Sie diese zurückgegebene Identität für nachfolgende Selbstaufrufe des Teilnehmers. Stellen Sie nicht das Halten einer Administratorrolle im zurückgegebenen Rollen-Array mit der aktuellen Anforderung gleich, die über eine administrative OAuth-Berechtigung verfügt.

**Fehler/Einschränkungen:** ungültiges Token/ungültiger Umfang, ungültiger/tiefer Einschluss, falscher Regional-/Account-Kontext, nicht verfügbare zugehörige Datensätze. die Daten des Selbstprofils privat halten; Die im Zwischenspeicher befindlichen Profil-/Rollenänderungen müssen für die Anwendung erneut überprüft werden.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Bitten Sie den Integrationsadministrator, die Anwendungsberechtigungen zu bestätigen, und den Administrator, den angemeldeten Benutzer und das Konto zu bestätigen.
3. Für einen Selbstprofil- oder Tokenfehler ist keine Änderung des Autoreninhalts erforderlich.

### Beispiele

```http
GET https://learningmanager.adobe.com/primeapi/v2/user?include=manager,account
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Endpunkt 2

**GET /userGroups/{userGroupId}/users**

Abrufen von Membern einer gültigen Benutzergruppe Diese Richtung der Beziehung ist Admin-only. Es unterscheidet sich von der Frage, zu welchen Gruppen ein Teilnehmer gehört.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Nicht unterstützt | Nicht zutreffend |
| Administration | admin:read | Nicht veröffentlicht |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `include` | Abfrage/Zeichenfolge | Optional | Administration | Zugehörige Ressourcen, die mit jedem Benutzer zurückgegeben werden sollen, z. B. `manager` |
| `userGroupId` | Pfad/Zeichenfolge | Erforderlich | Administration | Die ID der Benutzergruppe, deren Benutzer abgerufen werden müssen |
| `page[offset]` | Abfrage/Ganzzahl | Optional. `0` | Administration | Startindex der auf der Seite anzuzeigenden Datensätze |
| `page[limit]` | Abfrage/Ganzzahl | Optional. `10` | Administration | Maximale Anzahl der pro Seite anzuzeigenden Datensätze. Die API-Referenz gibt maximal 10 an. Bis zu 100 können akzeptiert werden, wenn `include` nicht verwendet wird. |
| `sort` | Abfrage/Zeichenfolge | Optional. `"id"` | Administration | Typ der Sortierung, die auf die Ergebnisse angewendet werden soll. Zulässig: `id`, `-id` |

### Verhalten und Abhängigkeiten

- userGroupId muss eine gültige Gruppe im autorisierten Konto identifizieren. Die API weist eine ungültige Gruppe mit BAD\_REQUEST und &quot;Invalid userGroupId&quot; zurück.
- Der Seitenumbruch wird veröffentlicht. Die Standardsortierung ist id; id oder -id verwenden. Legacy-Namenssortierungen können abgelehnt werden, wenn die Kontokompatibilität nicht aktiviert ist.
- Include-Anforderungen verwenden die Beziehungen des Benutzermodells, keine fiktive Benutzerbeziehung in dieser Benutzerliste.
- Statische/benutzerdefinierte, von Regeln abgeleitete und externe Profilgruppen können die Mitgliedschaft beeinflussen. Ein erfolgreicher Gruppenlesevorgang ist keine Registrierungszuweisung und ändert die Katalogfreigabe nicht.

**Erfolg:** eine Liste von Benutzerressourcen. **Typische Fehler:** Teilnehmerrolle, fehlende/ungültige Gruppen-ID, ungültige Seitenwerte, Fehler, veraltete/ungültige Sortierung. Für diesen Endpunkt wird kein Cursor veröffentlicht.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Bitten Sie den Administrator, die Gruppe und ihre Mitglieder in der Admin-Benutzeroberfläche zu bestätigen. Verwenden Sie die für dieses Konto zurückgegebene Gruppen-ID.
3. Für Gruppenidentität, Mitgliedschaft oder Paging-Fehler ist keine Änderung des Autors erforderlich.

### Beispiele

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/210/users?page[offset]=0&page[limit]=10&sort=id&include=manager
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Endpunkt 3

**GET /users**

Auflisten von Kontobenutzern im zulässigen Verzeichnis/Gamification-Kontext des effektiven Aufrufers. Eine Teilnehmerantwort ist kein vollständiger Export in ein Administratorverzeichnis.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Teilnehmer:read | 15 U/min |
| Administration | admin:read | 500 rph |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `include` | Abfrage/Zeichenfolge | Optional | Beide | Zugehörige Ressourcen, die mit jedem Benutzer zurückgegeben werden sollen, z. B. `manager` und `account` |
| `page[offset]` | Abfrage/Ganzzahl | Optional. `0` | Beide | Startindex der auf der Seite anzuzeigenden Datensätze. Vorbehaltlich einer Offset-Obergrenze (siehe unten) |
| `page[limit]` | Abfrage/Ganzzahl | Optional. `10` | Beide | Maximale Anzahl der pro Seite anzuzeigenden Datensätze. Die API-Referenz gibt maximal 10 an. Bis zu 100 können akzeptiert werden, wenn `include` nicht verwendet wird. |
| `page[cursor]` | Abfrage/Zeichenfolge | Optional | Beide | Cursor, der von der vorherigen Seite zurückgegeben wird. Wird von Administratoren mit `sort=id` oder `sort=-id` verwendet |
| `sort` | Abfrage/Zeichenfolge | Optional. `"id"` | Beide | Typ der Sortierung, die auf die Ergebnisse angewendet werden soll. Zulässig: `id`, `-id` |
| `filter` | Abfrage/Zeichenfolge | Optional | Beide | Wählen Sie &quot;`gamification`&quot;, um 10 Benutzer um den von &quot;`userId`&quot; angegebenen Benutzer zu laden. Wählen Sie &quot;`gamificationAll`&quot;, um alle Benutzer im Bereich des aktuellen Teilnehmers abzurufen. Zulässig: `gamification`, `gamificationAll` |
| `userId` | Abfrage/Zeichenfolge | Optional | Beide | Die ID des Benutzers, um den die verknüpften Benutzer mit Gamification abgerufen werden sollen, vorbehaltlich der Berechtigungen. Dieses Feld funktioniert nur, wenn `gamification` im `filter`-Parameter ausgewählt ist |
| `ids` | Abfrage/Array | Optional | Beide (Benutzer-IDs) Administrator (`email:` und `uuid:` Formulare) | Kommagetrennte Identifizierungen. Ein Teilnehmer oder Administrator kann Benutzer-IDs senden. Im Administratorkontext kann jeder Wert auch `email:<email address>` (z. B. `email:jordan.lee@example.com`) oder `uuid:<user unique ID>` (z. B. `uuid:emp102029`) sein, und Werte verschiedener Formulare können in einer Anforderung gemischt werden. Ein Teilnehmertoken kann die `email:`- oder `uuid:`-Formulare nicht verwenden. `uuid:` Werte werden nur verwendet, wenn das Konto für UUIDs aktiviert ist. In einem anderen Konto werden die `uuid:`-Werte aus der Suche gelöscht, und die Antwort enthält eine Warnung mit dem Titel &quot;`Failed to load some resources`&quot; in den `meta`-Informationen. sie werden nicht als ungültige IDs gemeldet. `filter` und `userId` können mit diesem Feld nicht verwendet werden. `page[offset]` und `page[limit]` werden nicht berücksichtigt, wenn dieses Feld angegeben wird. Maximal 10 Werte |

### Filterregeln und Sichtbarkeit

| Formular abfragen | Bedeutung/Einschränkung |
| --- | --- |
| Kein Filter | Normale Liste sichtbarer Benutzer im aktuellen Konto/in der aktuellen Rolle |
| filter=gamification | Gamification-Umgebung/-Kontext um einen Benutzer; die zurückgegebene Gruppe/Reihenfolge/Paginierung keine generische Verzeichnisuntergruppe ist |
| filter=gamificationAll | Nur Teilnehmerkontext, obwohl er in der Admin-Feldliste angezeigt wird |
| userId=`<id>` | Nur mit Gamification-Filter zulässig. Es handelt sich nicht um einen gewöhnlichen &quot;Lookup One User&quot;-Selektor. |
| ids=\&lt;bis zu 10 Werte> | Direkte Stapelsuche nach Benutzer-ID Administratoren können auch `email:<email>` oder `uuid:<unique ID>` verwenden (für das Formular `uuid:` ist ein UUID-aktiviertes Konto erforderlich). Kann nicht mit userId oder Filter in der API kombiniert werden |
| filter=gamificationAll plus userId | Abgelehnt |

Für Teilnehmer prüft die API, ob die Verzeichnisermittlung über Gamification-/Sozialfunktionen und die Benutzergruppe des Teilnehmers verfügbar ist. Die Sichtbarkeit für externe Benutzer kann durch das Registrierungsprofil begrenzt werden. Vereinfachen Sie dies nicht in &quot;Teilnehmer kann jeden lesen&quot; oder &quot;Teilnehmer kann sich nur selbst sehen&quot;. Eine leere erfolgreiche Liste kann ein absichtliches Ergebnis sein, kein ungültiges Token. Die Ausnahme für die Sichtbarkeit des Autors/Kursleiters gilt für `GET /users/{id}`, nicht für diese Liste.

Wenn das Profil eines anderen Benutzers für einen Teilnehmer sichtbar ist, können vertrauliche Felder weiterhin entfernt werden. Die Vertraulichkeit von Gamification und die Bereichseinstellungen können die sichtbare Bestückung der Leaderboards weiter verändern. Ziehen Sie keine vertraulichen Benutzer aus Zählungsunterschieden ab, und veröffentlichen Sie keine Liste mit Gültigkeitsbereichen erneut als globale öffentliche Rangliste.

### Seitenumbruch, Sortierung und Antworten

- **Seite von** Teilnehmern nur mit Offset; Ein Cursor wird nicht für Teilnehmer verwendet.
- **Administratoren** können nur dann mit einem Cursor blättern, wenn `sort` `id` oder `-id` ist und `ids` nicht angegeben wurde. Andernfalls verwenden Sie &quot;offset&quot;.
- **Offset-Obergrenze:** der standardmäßige maximale Offset ist 500, und ein Konto kann einen anderen Wert haben. Ein größerer Offset gibt `BAD_REQUEST` mit der Meldung &quot;Unterstützter Seitenoffset-Wert ist N&quot; zurück. Die Überprüfung gilt auch, wenn `ids` angegeben wird.
- **Sortierung:** aktuelle Sortierwerte sind `id` und `-id`. `name` und `-name` werden abgelehnt, es sei denn, die Legacy-Namenssortierung ist für das Konto aktiviert.
- Gamification-Pfade können eine eigene punktbasierte Reihenfolge haben, und nicht unterstützte Offset-/Filterkombinationen werden möglicherweise als Metadatenwarnungen und nicht als reine Ressourcenantwort angezeigt.

**Erfolg:** Benutzerdatenarray, optional eingeschlossene Ressourcen und Links/Meta. Vergleichen Sie die zurückgegebenen IDs mit den angeforderten IDs. direkte IDs verzichten nicht auf Datenschutzprüfungen. **Fehler:** IDs plus userId/filter, gamificationAll unter admin, userId ohne Filter, übermäßige Offset-/Limit-/ID-Anzahl, ungültiges sort/include, unzureichende Rolle oder nicht verfügbare Benutzer.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Bitten Sie den Administrator, die Grundgesamtheit des Benutzers, gegebenenfalls das externe Profil und die Einstellungen für die Gamification-/soziale Sichtbarkeit zu bestätigen.
3. Bestätigen Sie bei einem Kursautorenprofil, dass der zugehörige Kurs für den Teilnehmer verfügbar ist. werden keine ausgeblendeten Peerfelder gelegt.

### Beispiele

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?page[limit]=10&sort=id&include=manager
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?filter=gamificationAll&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?ids=48213,48214
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Suchen Sie einen Benutzer anhand der eindeutigen ID (der `:` ist als `%3A` codiert):

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?page[offset]=0&page[limit]=10&sort=id&ids=uuid%3Aemp102029
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Suchen Sie zwei Benutzer anhand der E-Mail-Adresse (die Werte werden durch ein Komma getrennt, als `%2C` codiert und `@` als `%40` codiert):

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?page[offset]=0&page[limit]=10&sort=id&ids=email%3Ajordan.lee%40example.com%2Cemail%3Acasey.chen%40example.com
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Sucht nach Benutzern mit einer Kombination aus Benutzer-ID, E-Mail-Adresse und eindeutiger ID in einer Anfrage:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?page[offset]=0&page[limit]=10&sort=id&ids=48213%2Cemail%3Acasey.chen%40example.com%2Cuuid%3Aemp102029
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Endpunkt 4

**POST /users**

Erstellen Sie einen internen Benutzer. Dies ist ein administrativer Bereitstellungsschreibvorgang, keine anonyme Selbstregistrierung, ein Massenimport von CSV-Dateien oder eine Registrierung für externe Profile.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Nicht unterstützt | Nicht zutreffend |
| Administration | admin:write | Nicht veröffentlicht |

### Parameter

Keine Pfad- oder Abfrageparameter; senden Sie den JSON-Text weiter unten.

### Erforderliche und optionale Nutzlastfelder

| Standort | Anforderung | Bedeutung |
| --- | --- | --- |
| data | Erforderliches Objekt | JSON:API-style-Wrapper |
| data.type | Erforderlich; Anwender | Wählt das Benutzermodell |
| data.id | Muss fehlen | Die API weist die Benutzer-ID zu. Vorbelegung wird abgelehnt |
| data.attributes.email | Erforderlich | Gültige, eindeutige Benutzer-E-Mail-Adresse Identitätsrichtlinie und vorhandene Benutzer können zu Kollisionen führen. Immer senden: Eine leere E-Mail wird mit der Meldung &quot;Die E-Mail-Adresse des Benutzers ist ungültig&quot; abgelehnt. |
| data.attributes.name | Erforderlich | Anzeigename des Benutzers |
| data.attributes.userType | Erforderlich; **INTERNAL** (Großbuchstaben) | EXTERNAL wird abgelehnt. Ein Wert in einem anderen Buchstabenfall, z. B. `Internal`, wird ebenfalls mit HTTP 400 abgelehnt und die Meldung &quot;UserType sollte nur INTERNAL sein.&quot; Antworten geben `Internal` zurück. |
| data.attributes.state | Für ACTIVE-Standard auslassen oder ACTIVE angeben | Neue Benutzer werden von dieser API auf ACTIVE beschränkt |
| Unterstütztes Profil/unterstützte Felder/Metadaten und Manager-Beziehung | Konto-/Workflow-abhängig | Es gelten weiterhin die zusätzlichen erforderlichen aktiven Felder, die Richtlinien für die Identifizierung, die Gültigkeit des Managers und die Eigentumsrechte des für diese Details zuständigen Systems. |

Die veröffentlichte Basis-API-Referenz ruft drei obligatorische Attribute auf: E-Mail, Name, Benutzertyp. Beschreiben Sie dieses Minimum nicht als Garantie dafür, dass jedes Konto einen Benutzer ohne die erforderlichen aktiven Felder/eindeutigen Identifizierungen oder Verbindungen akzeptiert. Der Onboarding-/Registrierungs-/Begrüßungs-E-Mail-Workflow der Benutzeroberfläche ist nicht mit der grundlegenden Validierung der API identisch. Der Erfolg der Erstellung allein ist nicht der Beweis dafür, dass die Person die Authentifizierung, E-Mail-Verifizierung oder alle Registrierungsschritte abgeschlossen hat.

**Erfolg:** Die API gibt eine Benutzerressource zurück (normalerweise HTTP 200 hier, kein angenommenes universelles 201). Behalten Sie die zurückgegebene ID bei. Gehen Sie nicht davon aus, dass eine Anforderung automatisch willkürliche Administratorrollen zuweist oder den Benutzer für den Inhalt registriert.

**Häufige Probleme:** Fehlende erforderliche Werte, eine ungültige E-Mail, eine vorhandene E-Mail oder eindeutige ID, `EXTERNAL` anstelle von `INTERNAL`, eine vom Anrufer angegebene ID oder nicht unterstützte Profilwerte. Eine doppelte E-Mail, eine doppelte eindeutige ID oder ungültige Zeichen in aktiven Feldern geben alle HTTP 400 `ERROR_GENERIC` mit der gleichen Meldung zurück: &quot;Entweder ist bereits eine E-Mail-ID oder eine UUID vorhanden oder es sind ungültige Zeichen in aktiven Feldern vorhanden.&quot; Überprüfen Sie daher jede dieser Ursachen. Bitten Sie den Administrator, das gewünschte Profil und die erforderlichen Felder zu bestätigen. Identitätskonflikte geben HTTP 400 zurück, nicht HTTP 409.

**Sicherheit wiederholen:** Dies ist keine dokumentierte Anforderung zum Erstellen oder Aktualisieren, die sicher wiederholt werden kann. Rollen werden in einem zweiten Schritt angehängt, nachdem der Benutzer erstellt wurde. Eine Anfrage, die zu spät kommt, kann daher dazu führen, dass ein Benutzer, der bereits vorhanden ist, nicht die gewünschten Rollen erhält. Beheben Sie nach einem Timeout oder einem verspäteten Fehler, ob der Benutzer bereits über einen autorisierten unterstützten Arbeitsablauf für die Suche/den Export vorhanden ist, bevor Sie eine weitere Erstellung veranlassen. Verwenden Sie den Kontoerkennungs-Endpunkt nicht als Ersatz für die Benutzerautorisierung oder die vollständige Logik zur Auflösung von Duplikaten.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Bitten Sie den Administrator, die Optionen Benutzer > Intern, vorhandene E-Mail-Adresse/eindeutige ID, erforderliche aktive Felder und Profileigentümer zu überprüfen.
3. Es ist keine Änderung des Autoreninhalts erforderlich. Überprüfen Sie, ob der Benutzer bereits erstellt wurde, bevor Sie es erneut versuchen.

### Beispiele

#### Erstellen eines internen Testbenutzers

**Vor dem Testen:** Wählen Sie **Admin** aus und autorisieren Sie mit `admin:write`. Ersetzen Sie die Beispiel-E-Mail durch eine eindeutige E-Mail-Adresse, die Sie kontrollieren. Wenn **Administrator > Users** aktive Felder, eine eindeutige Identifizierung oder einen Manager benötigt, verwenden Sie Werte aus dem Konto. Fügen Sie dem Textkörper keine Benutzer-ID hinzu.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Beispielanforderungstext (JSON)**

```json
{
  "data": {
    "type": "user",
    "attributes": {
      "email": "jordan.lee@example.com",
      "name": "Jordan Lee",
      "userType": "INTERNAL"
    }
  }
}
```

**Ergebnis überprüfen:** Überprüfen Sie die Antwort auf die neue Benutzer-ID. Verwenden Sie es für spätere Tests.

## Endpunkt 5

**GET /users/{email}/accounts**

Entdecken Sie ALM-Konten, die mit einer E-Mail-Adresse verknüpft sind. Hierbei handelt es sich um die Erkennung von Metadaten zur Kontoauswahl, nicht um eine Benutzeranmeldung, einen Kontoerstellungsvorgang oder eine Suche durch einen Administrator.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Kein rollenspezifischer Bereich (die API-Referenz besagt, dass keine Authentifizierungsprüfung erforderlich ist) | 15 U/min |
| Administration | Kein rollenspezifischer Bereich (die API-Referenz besagt, dass keine Authentifizierungsprüfung erforderlich ist) | Nicht veröffentlicht |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `email` | Pfad/Zeichenfolge | Erforderlich | Beide | E-Mail-Adresse des Benutzers, für den die Konten angefordert werden |
| `onlyActive` | query / boolean | Optional. `true` | Beide | Nur aktive Konten |
| `socialEnabledAccounts` | query / boolean | Optional. `false` | Beide | Konten mit aktivierter Sozialfunktion |

### Authentifizierungs- und Datenschutzgrenze

In der API-Referenz wird angegeben, dass dieser Vorgang keine Authentifizierungsprüfung erfordert, und es wird kein Umfang deklariert. Wenden Sie dennoch Ihre eigenen Gateway- und Netzwerksteuerelemente an und verwenden Sie die Kontensuche nur als Teil des unterstützten Arbeitsablaufs zur Kontoauswahl für Ihre Anwendung. Das folgende Beispiel wird ohne Autorisierungs-Header gesendet. nur dann hinzufügen, wenn Ihr Gateway dies erfordert. Eine zurückgegebene Kontozuordnung ist keine Anmeldung oder Berechtigung zum Lesen des Profils dieser Person. Protect die Suche aus der E-Mail-Enumeration.

Die E-Mail als ein Pfadsegment codieren: `+` als `%2B` und `@` als `%40` codieren und andere gültige Zeichen beibehalten. `onlyActive` ist standardmäßig true; `socialEnabledAccounts` hat den Standardwert false. Die Filter wählen zurückgegebene Kontozuordnungen/Funktionen aus und nicht, ob die E-Mail-Adresse der Offenlegung von Daten zugestimmt hat.

**Erfolg:** eine Kontoressourcenliste. Eine Person kann mehrere Assoziationen haben; nicht das erste Konto auswählen oder bei allen Konten dieselbe Benutzer-ID voraussetzen. Stellen Sie den authentifizierten Benutzer-/Kontokontext nach der Auswahl über den unterstützten Anmelde-/OAuth-Flow wieder her.

**Fehler/Vorbehalte:** fehlerhafte oder falsch codierte E-Mails, nicht unterstützte Anfragewerte, Gatewayeinschränkungen, nicht verfügbares Backend und leere Zuordnungsergebnisse. Nehmen Sie keine 404-Garantie oder E-Mail-Existenz-Garantie an. Protect gegen Konto-/E-Mail-Enumeration durch, vermeiden Sie die unnötige Protokollierung von E-Mail-tragenden URLs und geben Sie nur die Mindestinformationen zur Kontoauswahl an.

Schließen Sie den unterstützten Anmeldefluss ab, bevor Sie benutzerspezifische Informationen anfordern.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Bitten Sie den Administrator, die beabsichtigte Kontozuordnung und E-Mail-Adresse zu bestätigen und den unterstützten Arbeitsablauf für die Kontoauswahl/Anmeldung zu verwenden.
3. Es ist keine Änderung des Autors erforderlich. Durch eine Kontozuordnung wird kein angemeldeter Benutzer eingerichtet.

### Beispiele

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/jordan.lee%2Btraining%40example.com/accounts?onlyActive=true&socialEnabledAccounts=false
Accept: application/vnd.api+json;charset=UTF-8
```

## Endpunkt 6

**DELETE /users/{id}**

Löschen Sie den identifizierten ALM-Benutzer über den administrativen Lebenszyklusvorgang. Behandeln Sie es als eine destruktive Änderung des Kontobenutzers mit nachgelagerten Auswirkungen auf Registrierung, Berichterstattung und Identität.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Nicht unterstützt | Nicht zutreffend |
| Administration | admin:write | Nicht veröffentlicht |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `id` | Pfad/Zeichenfolge | Erforderlich | Administration | Die ID des zu löschenden Benutzers, vorbehaltlich der Berechtigungen |

### Verhalten und Sicherheitsvorkehrungen

- Ziel der von ALM zurückgegebenen ID im richtigen Konto; keine E-Mail-Adresse einer willkürlich zwischengespeicherten Cross-Account-ID zuordnen.
- Hier wurde kein JSON-Text oder Löschmodus-/Bereinigungsflag veröffentlicht.
- Bei einem erfolgreichen Löschen des Benutzers wird **HTTP 204 Kein Inhalt** zurückgegeben. Akzeptieren Sie den Status &quot;Erfolgreich&quot;, ohne zu versuchen, einen leeren Körper als JSON zu analysieren.
- Das Löschen ist ein Soft-Delete. Ein gelöschter Benutzer kann nicht mehr über die API aktualisiert oder registriert werden.
- Dieser Endpunkt ist **keine dokumentierte irreversible Datenschutzbereinigung**, keine Löschung der Adobe ID der Person und kein Beweis dafür, dass alle historischen Lern-/Berichtsdaten verschwinden. Das Bereinigen ist ein separater Administratorschritt. Verwenden Sie bei Bedarf den unterstützten Arbeitsablauf für Aufbewahrung und Bereinigung.
- Stimmen Sie sich mit dem Upstream-Identitäts-/HR-/Verbindung-Eigentümer ab, damit eine spätere Synchronisation den gelöschten Kontobenutzer nicht neu erstellt oder unerwartet ändert. Bestätigen Sie die Aufbewahrungs- und Audit-Anforderungen vor der Ausführung.

**Häufige Probleme:** Falsche Berechtigungen, eine Kontorichtlinie, die die Aktion verhindert, ein Benutzer, der die Rolle &quot;Manager&quot; besitzt (abgelehnt mit `INCORRECT_FIELD_VALUE` &quot;Manager kann nicht gelöscht werden&quot;) oder ein unbekannter Benutzer (HTTP 400 &quot;Benutzer konnte nicht gefunden werden.&quot;). Die letzten beiden sind nicht temporär. Wiederholen Sie den Vorgang daher nicht unverändert. Wenn das Ergebnis einer Anforderung nicht sicher ist, bitten Sie den Administrator, den aktuellen Status des Benutzers zu überprüfen, bevor Sie es erneut versuchen. Verwenden Sie den unterstützten administrativen Aufbewahrungs-/Bereinigungsprozess für Anforderungen an das permanente Löschen.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Bitten Sie den Administrator, die richtige Person unter Benutzer zu bestätigen und die beabsichtigte Entfernung mit einem verbundenen Identitätssystem zu koordinieren.
3. Es ist keine Änderung des Autoreninhalts erforderlich. Die Löschung durch den Benutzer ist unabhängig von der unumkehrbaren Bereinigung.

### Beispiele

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/48213
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Endpunkt 7

**GET /users/{id}**

Lesen eines bestimmten Benutzers anhand der ID. Obwohl in der generischen Zusammenfassung auf den &quot;aktuellen Benutzer&quot; Bezug genommen wird, gibt der Pfad ein explizites Ziel an. GET /user ist die eindeutige Selbstprofiloperation.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Teilnehmer:read | 15 U/min |
| Administration | admin:read | 500 rph |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `include` | Abfrage/Zeichenfolge | Optional | Beide | Zugehörige Ressourcen, die mit dem Benutzer zurückgegeben werden sollen, z. B. `manager` und `account` |
| `id` | Pfad/Zeichenfolge | Erforderlich | Beide | Die ID des Benutzers, dessen Daten angefordert werden, vorbehaltlich der Berechtigungen |

### Sichtbarkeit von Rollen und Feldern

Die Lesevorgänge durch den Administrator werden im autorisierten Konto ausgeführt. Die Lesezugriff von Teilnehmern auf einen anderen Benutzer wird durch Benutzererkennungs-/Peer-Sichtbarkeitsregeln eingeschränkt, einschließlich des relevanten Autors/Kursleiters, der internen/externen Grundgesamtheit und der Registrierungsprofillogik. Eine bekannte ID gewährt keinen Zugriff.

Wenn eine Nicht-Administratorrolle das Profil eines anderen Benutzers liest, werden diese Felder entfernt: `email`, `userUniqueId`, `timeZoneCode`, `uiLocale`, `contentLocale`, `userType`, `roles`, `fields`, `metadata`, `profile`, `lastLoginDate` und `manager`. Die `account`-Beziehung wurde nicht entfernt. Dasselbe allgemeine Benutzermodell wird in beiden Rollenansichten der API-Referenz angezeigt. Nehmen Sie also nicht an, dass diese Felder nur vorhanden sind, weil die Benutzerressource selbst sichtbar ist.

**Erfolg:** eine Benutzerressource unter &quot;Daten&quot; und zulässige eingeschlossene Ressourcen. **Fehler/Einschränkungen:** falsches Konto/falsche Region, nicht verfügbarer oder unsichtbarer Benutzer, ungültiger Include, nicht unterstützter Umfang und teilweise nicht verfügbare zugehörige Daten. Fehlende/unsichtbare Ressourcen können mit HTTP 400 und nicht mit einem einheitlichen HTTP 404 gemeldet werden. den tatsächlichen Fehlertext und -status verwenden.

Verwenden Sie keine Includes oder ausgewählten Felder, um den Datenschutz durch Peer zu umgehen. Cacheschlüssel müssen den authentifizierten Kontext enthalten, nicht nur die Zielbenutzer-ID.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Bitten Sie den Administrator, das Zielprofil und die beabsichtigte Sichtbarkeit zu bestätigen. Wenn ein Teilnehmer von einem Kollegen liest, können persönliche Felder ausgelassen werden.
3. In der Regel ist keine Änderung des Autoreninhalts erforderlich. die zulässigen Profilinformationen verwenden.

### Beispiele

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager,account
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Endpunkt 8

**PATCH /users/{id}**

Ändern Sie einen vorhandenen Benutzer mit rollenspezifischen Feldberechtigungen. Die Nutzlast ist eine JSON:API-style-Benutzerressource, kein flaches Objekt und kein JSON-Patch-Vorgangsarray.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Teilnehmer:write | 10 U/min |
| Administration | admin:write | Nicht veröffentlicht |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `id` | Pfad/Zeichenfolge | Erforderlich | Beide | Die ID des zu ändernden Benutzers, vorbehaltlich der Berechtigungen |

### Erforderliche Nutzlast- und Identitätsprüfungen

| Feld | Regel |
| --- | --- |
| data.type | Benutzer |
| data.id | Erforderlich; muss genau der Pfad-ID entsprechen |
| data.attributes | Nur die gewünschten unterstützten Änderungen |
| attributes.email, wenn nicht leer | E-Mail-Validierung muss bestanden werden; Die Bearbeitbarkeit von Teilnehmern ist weiterhin eingeschränkt |
| relations.manager, falls autorisiert/unterstützt | Eine Benutzerressourcen-Identifizierung, kein Manager-Anzeigename |

**`state`wird von diesem Vorgang nie angewendet.** Ein `state`-Wert im Haupttext wird für beide Rollen ignoriert. PATCH kann einen Benutzer daher nicht aktivieren, aussetzen oder deaktivieren. Der einzige Schutz besteht darin, dass ein gelöschter Benutzer nicht aktualisiert werden kann (HTTP 400 `OBJECT_DOESNT_EXIST` &quot;Gelöschter Benutzer kann nicht aktualisiert werden.&quot;). Verwenden Sie PATCH nicht für Lebenszyklusänderungen.

### Bearbeitbare Felder für Teilnehmer und Administratoren

Die Admin-PATCH ist **keine Übermenge** der Teilnehmer-PATCH. Jede Rolle kann einen anderen Satz von Feldern ändern.

| Kontext | Verhalten |
| --- | --- |
| Teilnehmerpfad-ID nicht selbst | Mit HTTP 401 `UNAUTHORIZED_ACCESS` abgelehnt: &quot;Der angemeldete Benutzer ist nicht mit dem angeforderten Benutzer identisch!&quot; |
| Grundlegende Voreinstellungen für Teilnehmer | Teilnehmer können Bio, uiLocale, contentLocale, timeZoneCode, enrollOnClick und PreferredResolution in ihren eigenen Profilen aktualisieren |
| Teilnehmerfelder/Metadaten | bedingt durch kontogestütztes Selbstaktualisierungsverhalten; können asynchron verarbeitet werden. Versprechen Sie nicht, dass jedes aktive Feld von den Teilnehmern bearbeitet werden kann |
| Teilnehmername/E-Mail/Rollen/Manager/Status und andere Felder zum Lesen | Das allgemeine Beispiel in der API-Referenz ist keine Liste genehmigter Felder. versprechen nicht, dass diese über die Teilnehmer-PATCH bearbeitet werden können |
| Administration | Kann **Name**, **E-Mail**, **Profil**, **BevorzugteAuflösung**, **RegistrierungOnClick**, **BenutzerUniqueId** (wird unbeaufsichtigt ignoriert, wenn die eindeutige ID-Funktion deaktiviert ist), **Felder** (nur für das Konto aktivierte Felder, andernfalls `INCORRECT_FIELD_VALUE`; Werte werden durch ein Feld zusammengeführt), **Metadaten** (ersetzt die gesamte Map), **Manager** (der Manager muss vorhanden sein, darf nicht gelöscht werden und darf nicht der Benutzer sein; Sie kann nicht für selbstregistrierte, extern registrierte oder Stammbenutzer geändert werden) und **Rollen** (siehe den folgenden Absatz). Die Admin-PATCH ignoriert Bio, uiLocale, contentLocale, timeZoneCode, avatarUrl, userType und state. Ein ignoriertes Attribut verursacht keinen Fehler. |

**Rollen in einer Anforderung.** Verwenden Sie die Rollennamen &quot;`Admin`&quot;, &quot;`Author`&quot; und &quot;`Integration Admin`&quot; (die Groß-/Kleinschreibung spielt keine Rolle). Die in den Antworten angezeigten Beschriftungen &quot;`Administrator`&quot; und &quot;`Integration Administrator`&quot; werden in einer Anforderung nicht akzeptiert: Sie geben HTTP 400 mit dem Titel `Incorrect field value` und der Meldung &quot;Einige der Rollen sind nicht vorhanden und können nicht festgelegt werden.&quot; zurück. Eine nicht leere `roles`-Liste **ersetzt** den Satz dieser drei Rollen, sodass eine Rolle, die der Benutzer innehat und die Sie aus der Liste auslassen, entfernt wird. Das Senden von `Learner` hat keine Auswirkungen. Durch das Hinzufügen von `Manager` wird HTTP 400 mit der Meldung &quot;Managerrolle kann nicht vom Rollenfeld hinzugefügt werden.&quot; zurückgegeben, und `Instructor` kann auch nicht über dieses Feld hinzugefügt werden. Administratoren können nur für interne Benutzer gewährt oder widerrufen werden. Lesen Sie immer zuerst die aktuellen Rollen des Benutzers und senden Sie die vollständige Liste, die Sie behalten möchten.

Wenn Sie ein Feld auslassen oder auf &quot;`null`&quot; festlegen, wird es nicht unbedingt gelöscht. Lesen Sie nach dem Aktualisieren einer Voreinstellung oder eines aktiven Felds das Profil erneut, um den neuen Wert zu bestätigen. Änderungen an aktiven Feldern können einige Zeit in Anspruch nehmen.

**Erfolg:** eine Benutzerressource; die beabsichtigten schreibbaren Werte über eine entsprechend autorisierte Rücklesehilfe überprüfen. **Fehler:** fehlende Body/Data/ID, Body/Path ID Mismatch, ungültige E-Mails/Typen/Beziehungen, falsche Teilnehmeridentität, Kollisionen oder ungültige aktive Felder, unzureichender Umfang, Upstream-Validierung oder fehlgeschlagener Antwortneuaufbau nach Änderung. Wenn das Neuladen nach einem Schreibvorgang fehlschlägt, lesen Sie den Benutzer erneut, anstatt eine Identitätsänderung erneut blind zu übermitteln. Eine doppelte E-Mail-Adresse oder eindeutige ID oder ungültige Zeichen in einem aktiven Feld geben HTTP 400 `ERROR_GENERIC` mit der Meldung zurück: &quot;Entweder ist bereits eine E-Mail-ID oder eine UUID vorhanden oder es sind ungültige Zeichen in aktiven Feldern vorhanden.&quot;

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Bitten Sie den Administrator, die Optionen Profil bearbeiten, Kontostatus und erforderliche Felder zu überprüfen und festzulegen, welches System die Werte verwaltet.
3. Es ist keine Änderung des Autors erforderlich. Bestätigen Sie das Aktualisierungsergebnis, bevor Sie eine Profiländerung erneut abspielen.

### Beispiele

#### Ihr Testteilnehmerprofil aktualisieren

**Vor dem Testen:** Wählen Sie **Teilnehmer** aus und autorisieren Sie mit `learner:write`. Führen Sie &quot;`GET /user`&quot; mit Lesezugriff für Teilnehmer für denselben angemeldeten Teilnehmer aus. Ersetzen Sie `48213` im Pfad und `data.id` durch die ID aus diesem Aufruf.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Beispielanforderungstext (JSON)**

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "bio": "Learning Manager test profile"
    }
  }
}
```

**Überprüfen Sie das Ergebnis:** Lesen Sie das Teilnehmerprofil erneut, um den Lebenslauf zu bestätigen.

#### Aktualisieren eines kontodefinierten Felds auf einem Testbenutzer

**Vor dem Testen:** Wählen Sie **Admin** aus und autorisieren Sie mit `admin:write`. Verwenden Sie einen Testbenutzer. Fragen Sie den Administrator, welche aktiven Felder in **Administrator > Benutzer** aktiviert sind und welche Werte sie akzeptieren. Ersetzen Sie `48213` an beiden Stellen durch die ID des Testbenutzers, und ersetzen Sie `<enabledFieldName>` und `<value>` durch einen aktivierten Feldnamen und einen zulässigen Wert. Ein Feld, das nicht für das Konto aktiviert ist, gibt `INCORRECT_FIELD_VALUE` zurück.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Beispielanforderungstext (JSON)**

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "fields": {
        "<enabledFieldName>": "<value>"
      }
    }
  }
}
```

**Ergebnis überprüfen:** Lesen Sie den Benutzer erneut mit `GET /users/{id}`, um den Feldwert zu bestätigen. Änderungen an aktiven Feldern können einige Zeit in Anspruch nehmen.

## Endpunkt 9

**GET /users/{id}/enrollments**

Listen Sie die Lernobjektinstanzregistrierungen eines angegebenen Benutzers mit einem administrativen Lesevorgang auf. Ein Teilnehmertoken kann diesen Endpunkt nicht verwenden, selbst wenn die Pfad-ID seine eigene ist.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Nicht unterstützt | Nicht zutreffend |
| Administration | admin:read | 500 rph |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `include` | Abfrage/Zeichenfolge | Optional | Administration | Zugehörige Ressourcen, die mit jeder Registrierung zurückgegeben werden sollen, z. B. `learningObject` und `loInstance` |
| `id` | Pfad/Zeichenfolge | Erforderlich | Administration | Die ID des Benutzers, dessen Registrierungen angefordert werden, vorbehaltlich der Berechtigungen |
| `page[cursor]` | Abfrage/Zeichenfolge | Optional | Administration | Von der vorherigen Seite zurückgegebener Cursor |
| `page[limit]` | Abfrage/Ganzzahl | Optional. `10` | Administration | Maximale Anzahl der pro Seite anzuzeigenden Datensätze. Die API-Referenz gibt maximal 10 an. Bis zu 100 können akzeptiert werden, wenn `include` nicht verwendet wird. |
| `filter.loTypes` | Abfrage/Array | Optional. `"course"` | Administration | Filtern Sie basierend auf dem Typ des Lernobjekts. Zulässig: `course`, `learningProgram`, `jobAid`, `certification` |
| `filter.states` | Abfrage/Zeichenfolge | Optional | Administration | Wählen Sie Aktiv , um nur aktive Registrierungen zu erhalten. Zulässig: `active` |
| `sort` | Abfrage/Zeichenfolge | Optional. `"dateEnrolled"` | Administration | Typ der Sortierung, die auf die Ergebnisse angewendet werden soll. Zulässig: `dateEnrolled`, `-dateEnrolled` |

### Filter und Ergebnissemantik

- filter.loTypes verwendet standardmäßig **course**, nicht alle registrierten Lerntypen. Fordern Sie explizit Kurs, Lernprogramm, Zertifizierung, JobAid an, wenn dies der beabsichtigte Berichtsbereich ist.
- Der veröffentlichte Wert &quot;filter.states&quot; ist **active**. Es ist kein allgemeiner Filter, der jeden Registrierungsantwortstatus wie ABGESCHLOSSEN oder GESTARTET akzeptiert. Es schränkt nur Kursregistrierungen ein.
- sort unterstützt dateEnrolled und -dateEnrolled; Der Standardwert ist ascending. Dies ist getrennt von der Abzeichen-/Kenntniserreichungsdatum-Sortierung.
- Bei der Cursorfortsetzung müssen Benutzer, LO-Typen, Filter, Einschließen und Sortieren beibehalten werden. Es handelt sich nicht um einen dauerhaften inkrementellen Registrierungsfeed.
- learningObject und loInstance sind nützliche Includes für Berichtsbezeichnungen/Instanzkontext. Mit der Registrierungsressource können Fortschritt und eine Gradationsverknüpfung gelegt werden. dies erlaubt keine willkürlichen Schreibzugriffe auf diese Felder.

**Was in der Liste standardmäßig ausgelassen wird.** Die Liste zeigt die eigenen direkten Registrierungen eines Benutzers. Kurse, die der Benutzer nur als Teil eines Lernprogramms oder der Zertifizierungsregistrierung absolviert, sind nicht enthalten. Die Kurse sind nicht in Lernprogrammen enthalten, die in einem anderen Lernprogramm verschachtelt sind. Zusätzliche Registrierungen eines Benutzers in anderen Instanzen desselben Kurses (erstellt mit `allowMultiEnrollment=true`) sind nicht Teil dieser Standardliste. Behalten Sie die bei der Erstellung zurückgegebenen Registrierungs-IDs bei, und lesen Sie jede nach ID (siehe Mehrere Registrierungen für einen Kurs unter Endpunkt 10). Zeilen für Arbeitshilfen werden von der API generiert: sie immer zeigen ABGESCHLOSSEN, 100% Fortschritt und bestanden. Die Registrierung &quot;`state`&quot; kann auch &quot;`OTHER`&quot; für einen Zustand sein, für den kein Wert aufgeführt ist.

**Erfolg:** learningObjectInstanceEnrollment-Array, optional enthaltene Ressourcen und Fortsetzungsmetadaten/Links. Reduzieren Sie mehrfache Instanzregistrierungen nicht nur durch die LO-ID in eine einzelne Zeile. **Fehler:** Teilnehmerbereich, nicht verfügbarer Zielbenutzer, ungültige zulässige Werte/Seite/Include, falsches Konto und Lade-/Sichtbarkeitsfehler. Eine leere erfolgreiche Gruppe ist kein Beweis dafür, dass der Benutzer keinen Lernverlauf außerhalb des angeforderten Typ-/Statusbereichs hat.

Verwenden Sie nur die veröffentlichten Parameter in diesem Handbuch, sofern sie nicht separat unterstützt werden.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Bitten Sie den Administrator, den Teilnehmer und die beabsichtigte Kurs- oder Lernprogramminstanz zu bestätigen und den Autor, die Verfügbarkeit von Inhalten/Instanzen zu bestätigen.
3. Überprüfen Sie die angeforderten Lernobjekttypen. ist die Standardeinstellung.

### Beispiele

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course,learningProgram,certification,jobAid&page[limit]=10&sort=-dateEnrolled&include=learningObject,loInstance
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Endpunkt 10

**POST /users/{id}/enrollments**

Registrieren Sie den Zielbenutzer administrativ in einer LO-Instanz. Dieser Vorgang ist nicht der separat dokumentierte Workflow für die Selbsteinschreibung von Teilnehmern.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Nicht unterstützt | Nicht zutreffend |
| Administration | admin:write | Nicht veröffentlicht |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `id` | Pfad/Zeichenfolge | Erforderlich | Administration | Die ID des zu registrierenden Benutzers, vorbehaltlich der Berechtigungen |
| `loId` | Abfrage/Zeichenfolge | Erforderlich | Administration | Die ID des Lernobjekts, vorbehaltlich der Berechtigungen |
| `loInstanceId` | Abfrage/Zeichenfolge | Erforderlich | Administration | Die ID der Lernobjektinstanz |
| `allowMultiEnrollment` | query / boolean | Erforderlich | Administration | Gibt an, ob eine zusätzliche Registrierung zulässig ist, wenn mehrere Registrierungen gelten. Standardwert ist false. Explizit senden |

### Erforderliche Anforderungsform

| Eingabe | Regel |
| --- | --- |
| Pfad-ID | Ziel-ALM-Benutzer-ID |
| loId abfragen | Erforderliche öffentliche LO-ID |
| loInstanceId abfragen | Erforderliche Instanz, die zu diesem LO gehört |
| allowMultiEnrollment abfragen | Nach Bedarf veröffentlicht mit dem Standardwert false; senden Sie es explizit. Sie gilt für Kurse und umgeht nicht die Kontorichtlinie. |
| Anforderungstext | Es wird kein JSON-Text veröffentlicht. |

Die API validiert, dass das LO und die Instanz korrespondieren, bevor sie nach Kurs/Lernprogramm/Zertifizierung/Typ jobAid gesendet werden. Verwenden Sie IDs, die von Inhalts-/Instanzlesevorgängen zurückgegeben werden, nicht eine reine Modul-ID oder eine erratene Standardinstanz. Die Handhabung von Mehrfachregistrierungen ist kursspezifisch in der API. gehen nicht davon aus, dass die Einstellung allowMultiEnrollment die Richtlinie umgeht oder für jeden LO-Typ identisch gilt.

### Abhängigkeiten und Ergebnisse

Bevor Sie das Lernen zuweisen, bestätigen Sie den Teilnehmer, den Inhalt und die ausgewählte Instanz. Kontoregeln, Lizenzen, Daten, Genehmigungen, Voraussetzungen und kostenpflichtiger Zugriff können sich auf das Ergebnis auswirken. Lesen Sie den zurückgegebenen Registrierungsstatus und folgen Sie dem unterstützten Administrator-Arbeitsablauf für die beabsichtigte Aufgabe. Ein gelöschter Benutzer kann nicht registriert werden.

**Erfolg:** eine Registrierungsressource für den Zielbenutzer/die Zielinstanz. Die öffentlichen API-Referenzlisten 200; gehen nicht davon aus, dass alle Erstellungsvorgänge 201 zurückgeben. Für einen Kurs mit einer bereits gültigen Registrierung kann die API diese vorhandene Registrierung zurückgeben, selbst wenn der Registrierungsschritt einen Fehler meldet. 200 ist also nicht der Beweis, dass während dieser Anforderung eine brandneue Registrierung erstellt wurde.

**Fehler:** ungültige LO/Instanzpaarung, fehlende Abfragefelder, Benutzer/Instanz/LO nicht verfügbar, nicht unterstützte Rolle und Registrierungsrichtlinienfehler. Der Service kann Anmeldungs-, Fristsetzungs- und Sitzbedingungen Anwendungsfehlern zuordnen. Überprüfen Sie die tatsächliche Diagnose, anstatt für jeden Fehler einen universellen Status zu erfinden.

**Sicherheit wiederholen:** Überprüfen Sie nach einem Timeout die genaue Registrierung für Benutzer/LO/Instanz. Aktivieren Sie nicht versehentlich die Mehrfacheinschreibung oder erstellen Sie wiederholte Zuweisungen über eine unbegrenzte Wiederholungsschleife.

### Mehrere Registrierungen für einen Kurs

Ein Kurs kann es einem Teilnehmer ermöglichen, mehr als eine Registrierung vorzunehmen: **primäre Registrierung** und **zusätzliche Registrierung** in anderen Instanzen desselben Kurses. Dies gilt nur für Kurse. Die Mehrfachregistrierung muss für das Konto und für den Kurs aktiviert sein. Im Entwicklerhandbuch für Lernobjekte werden die Regeln detaillierter beschrieben.

Eine zusätzliche Registrierung wird nur erstellt, wenn alle diese Werte zutreffen:

1. Der Teilnehmer hat bereits eine aktive Primärregistrierung in einer anderen Instanz des Kurses.
2. Der Kurs ermöglicht eine Mehrfacheinschreibung.
3. Die Anforderung sendet `allowMultiEnrollment=true`. Mit dem Standardwert &quot;`false`&quot; wird die Anforderung abgelehnt.
4. Der Teilnehmer hat noch keine Registrierung für die angeforderte Instanz.
5. Die neue Registrierung ist sofort aktiv. Eine Anforderung, die den Teilnehmer auf eine Warteliste setzt oder den Genehmigungsstatus besitzt, wird abgelehnt.

| Die Registrierungen des Teilnehmers für den Kurs | `allowMultiEnrollment` | Ergebnis |
| --- | --- | --- |
| Ohne | Beliebig | Die Registrierung wird als primäre Registrierung erstellt. |
| Eine Registrierung in der angeforderten Instanz in einem beliebigen Status | Beliebig | Eine Erfolgsantwort mit dieser vorhandenen Registrierung. Es wird nichts erstellt. |
| Aktive Primärregistrierung in einer anderen Instanz und der Kurs ermöglicht eine Mehrfachregistrierung | `true` | Eine zusätzliche Registrierung wird erstellt. |
| Primäre Registrierung in einer anderen Instanz, und der Kurs ermöglicht mehrere Registrierungen | `false` | HTTP 400, `errorId` `ERROR_LEARNER_ALREADY_ENROLLED` |
| Primäre Registrierung in einer anderen Instanz, und der Kurs erlaubt keine mehrfache Registrierung | Beliebig | HTTP 400, `errorId` `ERROR_CRS_DOESNT_SUPPORT_ME` |
| Primäre Registrierung in einer anderen Instanz, die nicht aktiv ist, und der Kurs ermöglicht eine mehrfache Registrierung | `true` | HTTP 400, `errorId` `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE` |

Diese Fehler verwenden den Titel &quot;`Creation failed. Check inputs.`&quot;, die angezeigte `errorId` und eine Meldung in &quot;`source.info`&quot;: `Course doesn't support Multi enrollments` für `ERROR_CRS_DOESNT_SUPPORT_ME`, `Learner is already enrolled into this instance` für `ERROR_LEARNER_ALREADY_ENROLLED` und `Learner is already enrolled into another instance` für `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE` Eine Anforderung, die keine zusätzliche Registrierung erstellen kann, da sie nicht aktiv wäre, gibt sofort denselben Titel mit der Meldung `Given (Course, Learning Path OR Certification) is not available for enrollment.` und nicht `errorId` zurück.

**Weitere Registrierungen lesen und entfernen.** Die Standardliste (Endpunkt 9) gibt nur primäre Registrierungen zurück. Behalten Sie daher die Registrierungs-ID bei, die die Erstellungsanforderung zurückgibt, und lesen Sie sie mit Endpunkt 12. `DELETE` (Endpunkt 11) verwendet die Instanz in der Registrierungs-ID. Wenn Sie eine zusätzliche Registrierung entfernen, bleibt die primäre Registrierung bestehen. Wenn Sie die primäre Registrierung entfernen, während zusätzliche Registrierungen vorhanden sind, wird eine von ihnen in die primäre umgewandelt. Listen Sie daher die Registrierungen des Teilnehmers erneut auf und ersetzen Sie die von Ihnen gespeicherten IDs.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Bitten Sie den Administrator, die Registrierung des Teilnehmers, die Instanzplätze, die Fristen und jeden Genehmigungs-Workflow zu überprüfen.
3. Bitten Sie den Autor, die Veröffentlichung, den Registrierungstyp, die Voraussetzungen und die beabsichtigte Instanz zu überprüfen.

### Beispiele

#### Registrieren Sie einen Testteilnehmer in einer Kursinstanz

**Vor dem Testen:** Wählen Sie **Admin** aus und autorisieren Sie mit `admin:write`. Rufen Sie die Test-Teilnehmer-ID und die Kurs-ID von demselben Konto ab. Lesen Sie den Kurs mit `include=instances` und verwenden Sie eine für diesen Kurs zurückgegebene Instanz-ID. Bitten Sie den Administrator oder Autor zu bestätigen, dass die Instanz die Registrierung akzeptiert und dass dem Teilnehmer eine Berechtigung zugewiesen werden kann. Behalten Sie `allowMultiEnrollment=false` für eine Erstregistrierung bei.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?loId=course:77341&loInstanceId=course:77341_81401&allowMultiEnrollment=false
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Anforderungstext:** Keine. Geben Sie den Pfad und die Abfragewerte in die entsprechenden Felder der API-Referenz ein.

**Ergebnis überprüfen:** Überprüfen Sie die zurückgegebene Registrierung und Instanz. Verwenden Sie die Registrierungs-ID aus der Antwort, nicht eine ID, die aus dem Beispiel zusammengestellt wurde.

## Endpunkt 11

**DELETE /users/{id}/enrollments/{enrollmentId}**

Heben Sie die Registrierung des Zielbenutzers für die angegebene Registrierung auf. Der Benutzer oder das Lernobjekt wird nicht gelöscht.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Nicht unterstützt | Nicht zutreffend |
| Administration | admin:write | Nicht veröffentlicht |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `id` | Pfad/Zeichenfolge | Erforderlich | Administration | Die ID des Benutzers, dessen Registrierung entfernt wird, vorbehaltlich der Berechtigungen |
| `enrollmentId` | Pfad/Zeichenfolge | Erforderlich | Administration | Die zu entfernende Registrierungs-ID |

### Regeln für Eigentümer und LO-Typ

Der Pfad für die Benutzer-ID muss mit dem Benutzer übereinstimmen, der der Identifizierung für die Registrierung zugeordnet ist. Eine gültige Registrierung eines anderen Benutzers wird nicht akzeptiert, nur weil der Anrufer ein Administrator ist. die API gibt USER\_MISMATCH zurück. Behalten Sie die von ALM zurückgegebene Registrierungs-ID bei und validieren Sie das Anwendungsziel vor dem Löschen.

Die API unterstützt die Registrierung für Kurse, das Lernprogramm und die Zertifizierung. **Die Aufhebung der Registrierung für Arbeitshilfe wird explizit als BAD\_REQUEST** abgelehnt, obwohl jobAid in einigen Registrierungs-Lese-/Erstellungspfaden ein unterstützter Typ ist. Beschreiben Sie nicht jeden Registrierungstyp als symmetrisch löschbar.

**Erfolg:** Die API gibt einen leeren Antworttext zurück (öffentliche Referenzlisten 200). Verwenden Sie kein JSON-Datenobjekt, oder gehen Sie davon aus, dass dieser Vorgang den expliziten 204-Status von DELETE /users/{id} verwendet.

Bestätigen Sie das Konto, den Teilnehmer und die genaue Registrierung, bevor Sie die Registrierung aufheben. Verwenden Sie einen unterstützten Kurs, ein Lernprogramm oder ein Zertifizierungsziel. Die Aufhebung der Registrierung für job-aid wird hier nicht unterstützt. Die Aufhebung der Registrierung garantiert nicht, dass alle Lernverläufe entfernt werden. Überprüfen Sie nach einem mehrdeutigen Timeout den aktuellen Registrierungsstatus durch einen autorisierten Administrator, bevor Sie die Wiedergabe fortsetzen. Wenn der Datensatz bereits abwesend/nicht verfügbar ist, klassifizieren Sie dieses Ergebnis absichtlich, anstatt es kontinuierlich erneut zu versuchen.

**Mehr als eine Registrierung für den Kurs.** Die Instanz in der Registrierungs-ID wählt aus, was entfernt wird. Beim Entfernen einer zusätzlichen Registrierung bleiben die primäre Registrierung und die anderen zusätzlichen Registrierungen bestehen. Durch Entfernen der primären Registrierung, während zusätzliche Registrierungen vorhanden sind, wird eine dieser Registrierungen zur primären Registrierung herauf gestuft. listen Sie die Registrierungen des Teilnehmers erneut auf und ersetzen Sie die von Ihnen gespeicherten IDs. Siehe Endpunkt 10.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Bitten Sie den Administrator, die genaue Registrierung des Teilnehmers und die zulässige Aktion zum Aufheben der Registrierung zu bestätigen.
3. Ändern Sie den Inhalt nicht, um eine falsche Registrierungs-ID oder ein nicht unterstütztes Löschen von Arbeitshilfen zu umgehen.

### Beispiele

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_81401_48213
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Endpunkt 12

**GET /users/{id}/enrollments/{enrollmentId}**

Lesen Sie die Registrierung eines bestimmten Zielbenutzers im Administratorkontext. Dies ist kein Lesevorgang für das Benutzerprofil oder eine Anforderung für alle Instanzen eines Kurses.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Nicht unterstützt | Nicht zutreffend |
| Administration | admin:read | 500 rph |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `include` | Abfrage/Zeichenfolge | Optional | Administration | Zugehörige Ressourcen, die mit der Registrierung zurückgegeben werden sollen, z. B. `learningObject` und `loInstance` |
| `id` | Pfad/Zeichenfolge | Erforderlich | Administration | Die ID des Benutzers, dessen Registrierung angefordert wird, vorbehaltlich der Berechtigungen |
| `enrollmentId` | Pfad/Zeichenfolge | Erforderlich | Administration | Die Registrierungs-ID, für die die Informationen angefordert werden |

### Dolmetschleistungen und Prüfungen

Verwenden Sie eine Registrierungs-ID, die für den Zielbenutzer zurückgegeben wird. Es gelten Prüfungen der Eigentumsrechte/des Kontos. Wenn ein Benutzer/eine Registrierungsabweichung vorliegt, handelt es sich um einen Fehler und nicht um eine Suche der Registrierung unter einem anderen Benutzer. Schließen Sie learningObject und loInstance ein, wenn der Verbraucher den Kurstitel und die Instanzidentität benötigt.

**Erfolg:** eine learningObjectInstanceEnrollment-Ressource unter Daten sowie ausgewählte zugehörige Daten. state, score, progressPercent, dates und übergebene/grade Felder können type- oder workflow-abhängig sein. lastAccessDate ist das Enddatum des Inhaltszugriffs für Kurse, nicht &quot;zuletzt angezeigt&quot;.

**Fehler:** unzureichender Teilnehmer-/Administratorkontext, nicht verfügbare Registrierung/kein Benutzer, nicht übereinstimmende Eigentumsverhältnisse, fehlerhafte/ungültige Identifizierungen und ungültige/tiefe Eingaben. Gehen Sie nicht davon aus, dass ein fehlender Datensatz immer 404 ergibt oder dass alle markierten erzwungenen Felder nicht NULL sind.

Bei mehreren Registrierungen sollten Sie die spezifische zurückgegebene Registrierungs-ID lesen, anstatt eine zwischengespeicherte primäre Registrierung zu ersetzen oder eine ID aus LO und Benutzernummern abzuleiten.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Bitten Sie den Administrator, zu bestätigen, dass die Registrierung zum Zielteilnehmer und zur ausgewählten Instanz gehört.
3. Bitten Sie den Autor, die Verfügbarkeit von Inhalten/Instanzen nur zu überprüfen, wenn der Fehler diesen Inhalt identifiziert.

### Beispiele

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_81401_48213?include=learningObject,loInstance
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Endpunkt 13

**PATCH /users/{id}/enrollments/{enrollmentId}**

Aktualisieren Sie das Enddatum der Inhaltszugriffsberechtigung der **Kursregistrierung**. Dies ist kein allgemeiner Registrierungsstatus, keine Punktzahl, kein Fortschritt, kein Abschluss oder keine Fristbearbeitungs-API.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Nicht unterstützt | Nicht zutreffend |
| Administration | admin:write | Nicht veröffentlicht |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `id` | Pfad/Zeichenfolge | Erforderlich | Administration | Die ID des Benutzers, dessen Registrierung aktualisiert wird, vorbehaltlich der Berechtigungen |
| `enrollmentId` | Pfad/Zeichenfolge | Erforderlich | Administration | Die zu aktualisierende Registrierungs-ID |

### Nutzlast und unterstützte Änderung

| Standort | Anforderung |
| --- | --- |
| data | Erforderliches JSON:API-style-Objekt |
| data.type | learningObjectInstanceEnrollment |
| data.id | Erforderlich; die gleiche Registrierungs-ID wie die URL verwenden |
| data.attributes.lastAccessDate | Erforderlicher nicht leerer ISO 8601-Zeitstempel |
| Obergrenze | **2038-01-19T03:14:07.000Z**, inklusive |

Die API validiert den Zeitstempel und die obere Grenze, überprüft den durch die Ziel-URL-Registrierung codierten Benutzer und aktualisiert das Zugriffsdatum für den Kursinhalt. **learningProgram-, Zertifizierungs- und jobAid**-Updates werden abgelehnt. Es wird keine allgemeine API zum Ändern von progressPercent, state, score, dateCompleted, completeDeadline oder anderen lesbaren Feldern eingerichtet.

Verwenden Sie die tatsächliche Registrierungs-ID, die von ALM zurückgegeben wird, und geben Sie dieselbe ID in die URL und den Text ein. Überprüfen Sie dieses Paar in Ihrer Anwendung, bevor Sie das Zugriffsdatum ändern, damit die Anforderung auf die beabsichtigte Teilnehmerregistrierung ausgerichtet ist.

Die API erfordert kein zukünftiges Datum. Es wird lediglich überprüft, ob es sich bei dem Wert um einen nicht leeren ISO 8601-Zeitstempel handelt, der die obere Grenze nicht überschreitet. Wenden Sie daher Ihre eigene Geschäftsrichtlinie an, bevor Sie den Zugriff kürzen oder erweitern.

**Erfolg:** hat die Registrierungsressource neu geladen. **Typische Fehler:** fehlende Daten/ID/Datum, ungültiger Zeitstempel, Datum über dem Maximum von 2038, Pfadbenutzer-Nichtübereinstimmung, Nicht-Kursziel, nicht verfügbare Registrierung, falsche Rolle oder fehlgeschlagenes Update/Neuladen. Ein mehrdeutiges Timeout erfordert Ergebnisüberprüfungen, bevor ein anderes Zugriffsfenster geschrieben wird.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Bitten Sie den Administrator, die Kursregistrierung und das Enddatum des genehmigten Inhaltszugriffs zu bestätigen.
3. Für einen ungültigen Zeitstempel, eine nicht übereinstimmende ID oder einen nicht unterstützten Zieltyp ist keine Änderung des Autoreninhalts erforderlich.

### Beispiele

#### Aktualisieren des Zugriffsenddatums einer Kursregistrierung

**Vor dem Testen:** Wählen Sie **Admin** aus und autorisieren Sie mit `admin:write`. `GET /users/{id}/enrollments?filter.loTypes=course` mit Lesezugriff durch den Administrator verwenden. Ersetzen Sie `48213` durch diese Testbenutzer-ID, und verwenden Sie die zurückgegebene Registrierungs-ID in der URL und in `data.id`. Ersetzen Sie das Datum durch das Enddatum des genehmigten Zugriffs in UTC, spätestens `2038-01-19T03:14:07.000Z`.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_81401_48213
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Beispielanforderungstext (JSON)**

```json
{
  "data": {
    "id": "course:77341_81401_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "lastAccessDate": "2027-12-31T23:59:59.000Z"
    }
  }
}
```

**Ergebnis überprüfen:** Lesen Sie die gleiche Registrierung erneut und überprüfen Sie `lastAccessDate`. Dies ändert nicht den Abschluss oder Fortschritt.

## Endpunkt 14

**POST /users/{id}/userRedeemGamificationPoints**

Datensatzpunkte, die für den Zielbenutzer durch einen administrativen Schreibvorgang eingelöst werden müssen. Es ist kein Endpunkt für die Vergabe von gesammelten Punkten, den Kauf einer Belohnung oder die direkte Festlegung jeder Gesamtpunktzahl.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Nicht unterstützt | Nicht zutreffend |
| Administration | admin:write | Nicht veröffentlicht |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `id` | Pfad/Zeichenfolge | Erforderlich | Administration | Die ID des Benutzers, dessen Punkte eingelöst werden, vorbehaltlich der Berechtigungen |

### Flache JSON-Nutzlast

| Eigenschaft | Anforderung | Interpretation |
| --- | --- | --- |
| pointsToBeReished | Erforderlich, numerischer Wert ungleich null | Zur Einlösung angeforderte Punkte |

Geben Sie einen positiven `pointsToBeRedeemed`-Wert an, der von Ihrem Belohnungsworkflow genehmigt wurde. Überprüfen Sie die Teilnehmer- und Belohnungsdatensätze vor der Einlösung, behandeln Sie von ALM zurückgegebene Balance- oder Richtlinienfehler und verwenden Sie diese Anforderung nicht, um die Gesamtpunktzahl des Benutzers festzulegen oder zurückzusetzen.

Belohnungsautorisierungs-, Erfüllungs- und Einlösungs-Journal in einem vertrauenswürdigen Dienst aufbewahren. Eine von den Teilnehmern ausgelöste UI-Aktion darf kein nicht authentifizierter Admin-Token-Proxy werden. Geben Sie eine Einlösung nach einer Zeitüberschreitung niemals blind wieder: festzustellen, ob sie vor der Erteilung eines weiteren Ersuchens angewandt wurde.

**Erwarteter Erfolg:** Es wird kein Ressourcentext zurückgegeben. Referenzlisten 200. Akzeptieren Sie eine erfolgreiche leere Antwort und bestätigen Sie die Einlösung mit einer Rückleseseite. **Fehler:** Teilnehmerrolle, fehlender/ungültiger Text/Wert, nicht verfügbarer Zielbenutzer und Punkte-/Kontovalidierung. Durch Aktualisieren eines Teilnehmertokens wird es nicht in &quot;admin:write&quot; konvertiert.

**Wenn ein verifizierter Teilnehmer &quot;UserID not found&quot; erhält:** HTTP 400 mit `OBJECT_DOESNT_EXIST` und `source.info` von &quot;UserID not found&quot;. kann auch dann auftreten, wenn `GET /users/{id}` einen ACTIVE-Benutzer mit `gamificationEnabled=true` und ausreichenden verfügbaren Punkten bestätigt. Erfassen Sie den genauen Fehler und eskalieren Sie ihn als Dienstproblem. Behandeln Sie die Nachricht nicht als Nachweis dafür, dass der Benutzer nicht vorhanden ist, ändern Sie eine bereits verifizierte ID als erste Problembehebung oder präsentieren Sie das Beispiel unten als garantierte erfolgreiche Einlösung. Der genaue Grund erfordert eine Untersuchung durch den Adobe-Support.

### Anforderungsfehler lösen

1. **Der überprüfte Benutzer wurde mit &quot;Benutzer-ID nicht gefunden&quot; abgelehnt** (Eigentümer: Entwickler): Erfassen Sie den HTTP-Status, den genauen Antworttext/-code, die Anfragemethode und den Anfragepfad, die Kontoregion, die Anfragezeit und die Identifizierung der Anforderung, falls zurückgegeben. Schwärzen von Trägertoken und persönlichen Daten. Eskalieren Sie diesen Beweis, bevor Sie eine bereits verifizierte Benutzer-ID ändern.
2. **Kontoprüfungen und Eskalation** (Eigentümer: Administrator): Bestätigen Sie den gleichen Benutzer in &quot;Benutzer&quot; und überprüfen Sie die Aktivierung von Gamification, den entsprechenden Umfang, die Berechtigung und die verfügbaren Punkte. Wenn diese bereits überprüft wurden oder die Ablehnung weiterhin besteht, wenden Sie sich an den Adobe-Support als Serviceproblem. ersetzen Sie keinen anderen Teilnehmer, nur um den Fehler zu vermeiden.
3. **Andere Anforderungsfehler** (Eigentümer: Entwickler Integrationsadministrator für Berechtigungen): Führen Sie die [Fehlerbehebung für &#x200B;](#troubleshoot-errors) durch, und überprüfen Sie die Berechtigungen für Text, Endpunkt, Region und `admin:write`, bevor Sie es erneut versuchen. Ein Autor kann Tokenberechtigungen oder diese Ablehnung der Benutzersuche nicht korrigieren.
4. **Rücklesen vor der Wiedergabe** (Eigentümer: Entwickler und Administrator): Lesen Sie den gleichen Benutzer und prüfen Sie das Belohnungs-/Einlösungsjournal. Vergleichen Sie die Punktsummen mit den Werten, die vor der Anforderung aufgezeichnet wurden. Überprüfen Sie, ob eine Einlösung erfolgt ist, bevor Sie sie erneut senden.

### Beispiele

#### Einlösen von Testpunkten aufzeichnen

**Vor dem Testen:** Wählen Sie **Admin** aus und autorisieren Sie mit `admin:write`. Ersetzen Sie `48213` durch einen berechtigten Testteilnehmer aus demselben Konto. Lesen Sie `GET /users/{id}` mit Lesezugriff durch den Administrator und zeichnen Sie den Benutzerstatus, die Gamification-Berechtigung und die Punktzahlen auf. Bitten Sie den Administrator, die Bonuseinrichtung, den entsprechenden Gamification-Umfang und genügend verfügbare Punkte zu bestätigen. Verwenden Sie eine positive ganze Zahl, die der Teilnehmer einlösen kann. Bei einer gültigen Anforderung kann weiterhin die oben beschriebene Ablehnung durch einen verifizierten Benutzer auftreten.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/userRedeemGamificationPoints
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Beispielanforderungstext (JSON)**

```json
{
  "pointsToBeRedeemed": 10
}
```

**Überprüfen Sie das Ergebnis:** Eine erfolgreiche Antwort kann leer sein. Lesen Sie `GET /users/{id}` erneut mit Lesezugriff durch den Administrator und vergleichen Sie `pointsEarned` und `pointsRedeemed` mit den aufgezeichneten Werten. Bestätigen Sie die Belohnungs-/Einlösungserfassung beim Administrator. Wenn die Ablehnung durch den verifizierten Benutzer erfolgt, erfassen und eskalieren Sie sie. keine abgeschlossene Einlösung melden oder die Anforderung wiederholen, ohne das Ergebnis zu überprüfen.

## Endpunkt 15

**GET /users/{userId}/learningObjects/{loId}/userBadges**

Lesen Sie die Abzeichen, die ein bestimmter Benutzer über ein Lernobjekt erworben hat. Dies ist ein administrativer Lesevorgang, keine Vorschau mit konfiguriertem Abzeichen oder ein Teilnehmer-Self-Service-Tastaturbefehl.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Nicht unterstützt | Nicht zutreffend |
| Administration | admin:read | Nicht veröffentlicht |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `include` | Abfrage/Zeichenfolge | Optional | Administration | Zugehörige Ressourcen, die mit jedem Abzeichen zurückgegeben werden sollen, z. B. `badge`, `learner` und `model` |
| `page[limit]` | Abfrage/Ganzzahl | Optional. `10` | Administration | Maximale Anzahl der pro Seite anzuzeigenden Datensätze. Die API-Referenz gibt maximal 10 an. Bis zu 100 können akzeptiert werden, wenn `include` nicht verwendet wird. |
| `page[cursor]` | Abfrage/Zeichenfolge | Optional | Administration | Von der vorherigen Seite zurückgegebener Cursor |
| `sort` | Abfrage/Zeichenfolge | Optional. `"dateAchieved"` | Administration | Typ der Sortierung, die auf die Ergebnisse angewendet werden soll. Zulässig: `dateAchieved`, `-dateAchieved` |
| `userId` | Pfad/Zeichenfolge | Erforderlich | Administration | Die ID des Benutzers, dessen Abzeichen angefordert werden |
| `loId` | Pfad/Zeichenfolge | Erforderlich | Administration | Die ID des Lernobjekts &quot;**&quot; mit dem Typpräfix &quot;**&quot;, z. B. &quot;`course:77341`&quot; (auch &quot;`learningProgram:<id>`&quot; und &quot;`certification:<id>`&quot;). Eine ID ohne Präfix oder eine `jobAid:`-ID gibt HTTP 400 zurück. |

### Abhängigkeiten und Antwort

Verwenden Sie die richtige Kontenbenutzer-ID und die von der Inhalts-API zurückgegebene LO-Identifizierung, einschließlich des Typpräfixes. Der Zielbenutzer wird validiert: Ein ungültiger Benutzer gibt HTTP 400 &quot;invalid userId&quot; zurück, nicht einen leeren Erfolg.

**Erfolg:** userBadge-Datenarray, optional mit Badge-, Teilnehmer- und verknüpften Modellressourcen. **Wenn der Benutzer keine Prämie für das Lernobjekt hat, gibt die API HTTP 400 mit der Meldung &quot;Für die angegebene Kombination aus Benutzer und Lernobjekt ist kein Benutzerabzeichen vorhanden&quot; zurück, keine leere Liste.** Dieselbe Meldung wird für eine Bare-ID oder `jobAid:`-ID zurückgegeben. Überprüfen Sie daher zuerst das ID-Format. Blenden Sie &quot;keine Auszeichnung&quot; nicht in &quot;der Kurs wurde nicht abgeschlossen&quot; ein, da Abschluss und Abzeichenkonfiguration/-ausgabe separate Fakten sind.

Die Administratorrolle veröffentlicht Cursor-Seitenumbrüche, nicht Seite\[Versatz]. Hier ist kein ID-Filter vorhanden. Fordern Sie ggf. sort=-dateAchieved für die Ausgabe &quot;newest-first&quot; an. Absichtliches Batchen einer Benutzergruppe und Tempoanfragen; Dieser Vorgang umfasst keinen organisationsweiten Badge-Aufruf für mehrere Benutzer.

**Fehler/Einschränkungen:** Teilnehmertoken (auch selbst), ungültiger Benutzer, falsche Konto-/LO-Identifizierung, ungültige Werte für &quot;include/sort/page&quot;, Fehler beim Laden von Ressourcen und ein Benutzer ohne Prämie für das Lernobjekt. Keine Abzeichen bieten keine neue API-Funktion zum Ausstellen eines Abzeichens. Assertion JSON ist kein Baking geführt Image-/PDF-Export.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Bitten Sie den Administrator, den Teilnehmer und das Abzeichen in Abzeichen zu bestätigen und den Autor, die richtige Kursinstanz und die Einrichtung der Leistung zu bestätigen.
3. Bestätigen des tatsächlichen Abschlusses; eine zurückgegebene Auszeichnung nicht mit einem konfigurierten Abzeichen übereinstimmt.

### Beispiele

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/learningObjects/course:77341/userBadges?include=badge,model&page[limit]=10&sort=-dateAchieved
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Endpunkt 16

**POST /users/{userId}/moduleResetPost**

Setzen Sie den Versuch eines Kursmoduls eines Teilnehmers zurück/schließen Sie ihn oder führen Sie je nach Rolle ein Zurücksetzen des Verwaltungsmoduls durch. Dies ist eine Fortschrittsänderung, obwohl die veröffentlichte Bereichsdeklaration Lesebereiche enthält.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Teilnehmer:write, Teilnehmer:read | 20 U/min |
| Administration | admin:read, admin:write | Nicht veröffentlicht |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `loId` | Abfrage/Zeichenfolge | Erforderlich | Beide | LO-ID, für die eine Modulzurücksetzung erforderlich ist |
| `loResourceId` | Abfrage/Zeichenfolge | Erforderlich | Beide | loResource-ID, für die eine Modulzurücksetzung erforderlich ist |
| `userId` | Pfad/Zeichenfolge | Erforderlich | Beide | Benutzer-ID, für die die Modulzurücksetzung im LO erforderlich ist |
| `i_qp_reset` | query / boolean | Erforderlich für Teilnehmeranfragen (siehe unten) | Teilnehmer | Wenn dieser Wert auf &quot;true&quot; gesetzt ist, wird der aktuelle Versuch geschlossen und ein neuer Versuch erstellt. i\_qp\_started\_time wird als Endzeit des aktuellen Versuchs und als Startzeit des neuen Versuchs verwendet. |
| `i_qp_started_time` | Abfrage/Ganzzahl | Erforderlich für Teilnehmeranfragen (siehe unten) | Teilnehmer | Zeitwert der Epoche in Sekunden |
| `close` | query / boolean | Erforderlich für Teilnehmeranfragen (siehe unten) | Teilnehmer | Wenn dieser Wert auf &quot;true&quot; gesetzt ist, wird der aktuelle Versuch geschlossen und i\_qp\_started\_time als Zeitpunkt für das Schließen des aktuellen Versuchs festgelegt. Es wird kein neuer Versuch erstellt. Beachten Sie, dass, wenn sowohl i\_qp\_reset als auch close auf true gesetzt sind, close den Vorrang hat, was bedeutet, dass der aktuelle Versuch mit der i\_qp\_started\_time als Endzeit geschlossen wird, aber kein neuer Versuch erstellt wird. |

### Gemeinsam genutzte Voraussetzungen

loId und loResourceId sind erforderlich. Die API überprüft, ob die LO/Ressourcen-Identifizierungen übereinstimmen, und akzeptiert nur **course**. learningProgram-, certification- und jobAid-Ziele werden abgelehnt. Verwenden Sie die ID von `learningObjectResource`, die für die beabsichtigte Kursinstanz zurückgegeben wird, z. B. `course:77341_81401_3532430_1`. Das zugehörige `resource`-Objekt kann eine ID haben, die auf `_resource` endet. dass das verknüpfte Objekt nicht das `loResourceId` für diese Anforderung ist. Stimmen Sie die Instanz- und Ressourcenbeziehung in der Kurs-Detail-Antwort ab, anstatt eine ID aus Modulnummern zu erstellen.

### Optionen für den Versuch von Teilnehmern

| Abfragefeld | Veröffentlichte Beschreibung | Teilnehmeranforderung |
| --- | --- | --- |
| i\_qp\_reset | Aktuellen Versuch schließen und einen neuen Versuch starten, wenn &quot;true&quot; | In der Praxis erforderlich (darf nicht leer sein), obwohl die API-Referenz dies als optional markiert. Ein fehlender Wert gibt BAD\_REQUEST &quot;Ungültiger i_qp_reset-Wert&quot; zurück. |
| i\_qp\_started\_time | Epochen-Zeitstempel **in Sekunden** | In der Praxis erforderlich, obwohl in der API-Referenz als optional gekennzeichnet. Ein fehlender Wert gibt BAD_REQUEST &quot;Ungültiger i_qp_started_time-Wert&quot; zurück. |
| schließen | Aktuellen Versuch schließen, ohne einen weiteren zu erstellen | In der Praxis erforderlich, obwohl in der API-Referenz als optional gekennzeichnet. Ein fehlender Wert gibt BAD_REQUEST &quot;Ungültiger i_qp_close-Wert&quot; zurück. Vorrang, wenn sowohl close als auch i_qp_reset true sind |

Senden Sie alle drei Teilnehmersteuerelemente unter Verwendung der öffentlichen Abfragenamen `i_qp_reset`, `i_qp_started_time` und `close`. Ein Fehler kann auf `i_qp_close` verweisen, aber der veröffentlichte Abfrageparameter ist `close`, nicht `i_qp_close`. Diese Steuerelemente werden für Administratoranforderungen nicht veröffentlicht.

Der Teilnehmerpfad &quot;`userId`&quot; muss der angemeldete Teilnehmer sein. Andernfalls gibt die API BAD\_REQUEST &quot;Ungültige Benutzer-ID&quot; zurück. Die API erfordert auch eine gültige Kursregistrierung für die Ressource und gibt &quot;Keine Registrierung für die angegebene loResource gefunden&quot; zurück, wenn keine vorhanden ist. Erfinden Sie keinen Zeitstempel, verwenden Sie zufällig Millisekunden oder rufen Sie &quot;Zurücksetzen&quot; auf, um Versuch-, Sperren- oder Inhaltsregeln zu umgehen.

### Administrative Zurücksetzung

Admin-Anforderungen veröffentlichen nur loId, loResourceId und userId. Die API-Referenz besagt, dass eine Zurücksetzung durch den Administrator nur dann gilt, wenn mehrere Versuche für den Kurs deaktiviert sind oder alle Versuche aufgebraucht sind und der Teilnehmer einen zusätzlichen Versuch erhält. Bitten Sie den Administrator oder Autor, die Einstellungen für Versuche des Kurses zu bestätigen, bevor Sie sich darauf verlassen.

Die API überprüft diese Bedingungen in der Reihenfolge und gibt Folgendes zurück:

| Bedingung | Fehler |
| --- | --- |
| Der Benutzer hat keine Registrierung für den Kurs. | `FIELD_TYPE_INCORRECT` (`UNENROLLED_COURSE`) |
| Die Modul-ID und die Version befinden sich nicht in der aktuellen Modulliste des Kurses. | `FIELD_TYPE_INCORRECT` (`COURSE_MODULE_MISMATCH`) |
| Die Kursregistrierung gehört zu einem Lernprogramm oder einer Zertifizierung | `BAD_REQUEST` (`MODULE_RESET_NON_EXCLUSIVE_COURSE`) |

Ein Kurs, der in der Benutzeroberfläche verwendet werden kann, kann nicht notwendigerweise über diesen Pfad zurückgesetzt werden. Das Zurücksetzen der Verfügbarkeit hängt von den Kurs-, Registrierungs-, Modul- und Kontoeinstellungen ab. Bitten Sie den Administrator oder Autor, die Optionen zum Zurücksetzen und Wiederholen für den gewünschten Teilnehmer zu bestätigen. Verwenden Sie den zulässigen Arbeitsablauf und beheben Sie alle Richtlinienmeldungen, bevor Sie es erneut versuchen.

**Antwort:** Der Endpunkt gibt den Rohtext des Lerndiensts mit HTTP 200 zurück, keine JSON:API-Datenressource. Die deklarierten Medientypen sind `application/json;charset=UTF-8` und `application/vnd.api+json;charset=UTF-8`. Der RAW-Text kann JSON, eine Fehlermeldung oder leer sein. `data` ist nicht erforderlich. Sie können es nur deshalb nicht als `text/plain` klassifizieren, weil der Text als Text zurückgegeben wird. Lesen Sie den Antworttext sowie den Status: eine Zurücksetzung, die der Lerndienst ablehnt, kann mit seiner Nachricht im Textkörper zurückkommen. **Fehler:** falscher Benutzer, fehlende Teilnehmersteuerelemente, fehlende Registrierung, ungültige Kurs-/Ressourcenpaarung, falsches Modul/falsche Version, nicht registrierter Kurs, nicht registriertes Kursziel, Lernprogramm- oder Zertifizierungskursbeschränkung, Umfang und zurückgesetzte Fehler, die vom Lerndienst gemeldet wurden. Ein durch Ihre Eingabe verursachter Fehler, z. B. eine nicht übereinstimmende Benutzerangabe, ist ein nicht wiederholbarer HTTP 400-Fehler.

**Das Ergebnis bestätigen:** HTTP 200 allein weist nicht nach, dass ein Versuch zurückgesetzt oder der Abschluss entfernt wurde. Eine Teilnehmerantwort kann ein Funktionsmetadat anstatt ein Datensatz mit geändertem Fortschritt sein. Der folgende Hauptteil meldet beispielsweise `canReset=false`; Es ist kein Beweis dafür, dass ein Rücksetzen stattgefunden hat. Für &quot;`attemptsRemaining=-1`&quot; darf keine nicht dokumentierte Bedeutung abgeleitet werden.

```json
{
  "canReset": false,
  "canLaunch": true,
  "attemptsRemaining": -1,
  "statusCode": 0
}
```

Eine Administratoranforderung kann auch HTTP 200 mit einem leeren Textkörper zurückgeben, während der Modul- und Registrierungsfortschritt unverändert bleiben. Notieren Sie die Registrierung und den Modulstatus vor der Anforderung, lesen Sie dann die gleiche Registrierung und überprüfen Sie das Modul/den Versuch anschließend erneut. Vergleichen Sie `state`, `progressPercent` und `dateCompleted`, wo zurückgegeben, zusammen mit dem Modul- oder Versuchsstatus. Wenn der Status unverändert bleibt, wird der Rücksetzvorgang nicht bestätigt. keine Fertigstellung nur auf Basis des Status melden oder den Rücksetzvorgang automatisch wiederholen.

**Wiederholen Sie die Sicherheit:** bestätigen Sie den aktuellen Versuch und den Fortschritt nach jeder Anforderung zum Zurücksetzen/Schließen, einschließlich einer erfolgreichen oder leeren Antwort. Durch das Wiedergeben einer Reset/Close-Anforderung kann die Versuchsreihenfolge geändert werden. Verwenden Sie Ihre eigenen Werte für Teilnehmer, Kurs und Versuche.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Bitten Sie den Administrator, die Registrierung, die verfügbare Aktion zum Zurücksetzen und die Teilnahme am Lernprogramm/an der Zertifizierung zu überprüfen.
3. Bitten Sie den Autor, die Modulversion zu überprüfen und die Einstellungen zurückzusetzen oder mehrere Versuche durchzuführen.

### Beispiele

#### Testteilnehmerversuch zurücksetzen

**Vor dem Testen:** Wählen Sie **Teilnehmer** aus und autorisieren Sie diesen für den genehmigten Arbeitsablauf zum Zurücksetzen. Verwenden Sie die angemeldete Teilnehmer-ID des Testprogramms, die Kurs-ID und die aktuelle `learningObjectResource`-ID aus der beabsichtigten Kursinstanz. Bitten Sie den Autor zu bestätigen, dass ein Testversuch vorhanden ist und das Zurücksetzen zulässig ist. Ersetzen Sie `{attemptTimeInSeconds}` durch die tatsächliche Rücksetzzeit in Sekunden seit dem 1. Januar 1970, nicht in Millisekunden. Geben Sie für dieses Beispiel `true` für `i_qp_reset` und `false` für `close` ein.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/moduleResetPost?loId=course:77341&loResourceId=course:77341_81401_3532430_1&i_qp_reset=true&i_qp_started_time={attemptTimeInSeconds}&close=false
Authorization: Bearer <authorized-learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Anforderungstext:** Keine. Geben Sie den Pfad und die Abfragewerte in die entsprechenden Felder der API-Referenz ein.

**Überprüfen Sie das Ergebnis:** Lesen Sie `GET /enrollments/{id}` für die gleiche angemeldete Teilnehmerregistrierung und überprüfen Sie das Modul/den Versuch im Teilnehmer-Player. Vergleichen Sie das Ergebnis mit dem aufgezeichneten Status vor der Anforderung. HTTP 200 oder `canLaunch=true` stellt keine Zurücksetzung her. Eine Antwort mit `canReset=false` darf nicht als Rücksetzabschluss dargestellt werden.

#### Module als Administrator zurücksetzen

**Vor dem Testen:** Wählen Sie **Admin** aus, und autorisieren Sie den Arbeitsablauf für das genehmigte Zurücksetzen. Verwenden Sie die registrierte Teilnehmer-ID des Tests und die aktuelle Ressourcen-ID für den Kurs und die Instanz. Bitten Sie den Administrator und den Autor zu bestätigen, dass die Kursregistrierung nicht Teil eines Lernprogramms oder einer Zertifizierung ist und dass das Modul dasjenige ist, das Sie zurücksetzen möchten. Senden Sie die Felder mit den Teilnehmerversuchen für dieses Beispiel nicht.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/moduleResetPost?loId=course:77341&loResourceId=course:77341_81401_3532430_1
Authorization: Bearer <authorized-admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Anforderungstext:** Keine. Geben Sie den Pfad und die Abfragewerte in die entsprechenden Felder der API-Referenz ein.

**Überprüfen Sie das Ergebnis:** Lesen Sie `GET /users/{id}/enrollments/{enrollmentId}` mit Administratorlesezugriff für den genauen Teilnehmer und die Registrierung. Überprüfen Sie den Modul-/Versuchsstatus sowie die `state`, `progressPercent` und `dateCompleted` der Registrierung, die zurückgegeben wurden. Ein leerer HTTP 200-Text kann den unveränderten Fortschritt begleiten. Wenn keine Änderung bestätigt wird, bitten Sie den Administrator und den Autor, die Berechtigung zum Zurücksetzen zu überprüfen, bevor Sie die Anforderung wiederholen.

## Endpunkt 17

**GET /users/{userId}/skillInterests**

Lesen Sie die Qualifikationsinteressen des Zielbenutzers, um eine explizit ausgewählte Interessenttaxonomie zu erhalten. Ein Interesse bedeutet, dass der Teilnehmer an einer Fähigkeit interessiert ist, nicht daran, dass er sie erreicht hat.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Teilnehmer:read | 15 U/min |
| Administration | admin:read | Nicht veröffentlicht |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `include` | Abfrage/Zeichenfolge | Optional | Beide | Zugehörige Ressourcen, die mit jedem Interesse zurückgegeben werden sollen, wie `skill` und `userSkills` |
| `page[offset]` | Abfrage/Ganzzahl | Optional. `0` | Beide | Startindex der auf der Seite anzuzeigenden Datensätze |
| `page[limit]` | Abfrage/Ganzzahl | Optional. `10` | Beide | Maximale Anzahl der pro Seite anzuzeigenden Datensätze. Die API-Referenz gibt maximal 10 an. Bis zu 100 können akzeptiert werden, wenn `include` nicht verwendet wird. |
| `sort` | Abfrage/Zeichenfolge | Optional. `"dateCreated"` | Beide | Typ der Sortierung, die auf die Ergebnisse angewendet werden soll. Zulässig: `dateCreated`, `-dateCreated` |
| `userId` | Pfad/Zeichenfolge | Erforderlich | Beide | Die ID des Benutzers, dessen Qualifikationsinteressen angefordert werden. |
| `filter.skillInterestTypes` | Abfrage/Zeichenfolge | Erforderlich | Beide | Wählen Sie einen Kenntnisinteressentyp. AdminDefined und IndustryAligned werden unterstützt. Zulässig: `ADMIN_DEFINED`, `INDUSTRY_ALIGNED` |

### Obligatorische Typ- und Rollenregeln

filter.skillInterestTypes ist **erforderlich**, selbst für eine Anforderung ohne andere Filter. Verwenden Sie exakt zulässige Werte **ADMIN\_DEFINED** oder **INDUSTRY\_ALIGNED**, nicht die Prosa-Bezeichnungen AdminDefined/IndustryAligned.

Teilnehmer können ihre eigenen Interessen lesen; Administratoren können zulässige Benutzer im Konto lesen. Branchenspezifische Interessen erfordern, dass diese Funktion aktiviert ist. Ist dies nicht der Fall, gibt die Anforderung `BAD_REQUEST` mit `EXTERNAL_SKILLS_UNSUPPORTED` zurück (ein Fehler, keine leere Liste). Diese Prüfung findet vor der Selbstprüfung des Teilnehmers statt. Eine leere Liste bedeutet, dass keine Interessen des ausgewählten Typs zurückgegeben wurden, nicht, dass der Teilnehmer keine erworbenen Kenntnisse hat.

### Includes und Seitenumbruch

Offset-Paging und sort=dateCreated / -dateCreated werden veröffentlicht. Skill, User und userSkills sind Beziehungen. Für ein vom Administrator definiertes Interesse kann userSkills mit den Datensätzen zum aktuellen Kenntnisfortschritt/-erfolg verknüpft werden; nicht davon ausgehen, dass nicht jedes Interesse bereits ein Interesse hat oder dass branchenorientierte Interessen durch genau die gleiche Kompetenzstruktur gelöst werden.

**Success:** userSkillInterest-Array. **Fehler:** erforderliche Interessentypen fehlen/ungültig, nicht unterstützte Funktion, Teilnehmer, der einen anderen Benutzer anfordert, nicht verfügbarer Benutzer, ungültige Include-/Seiten-/Sortierungsfehler und Downstream-Fehler. Mit diesem GET wird kein Interesse hinzugefügt/entfernt. Separate Skill-APIs befinden sich außerhalb dieses Handbuchs.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Bitten Sie den Administrator, den ausgewählten Kenntnistyp und die verfügbaren Kontofunktionen zu bestätigen.
3. Wenn Sie den Fortschritt der verdienten Kenntnisse benötigen, bitten Sie den Autor, Kenntnisse-/Kreditzuweisungen zu bestätigen und userSkills zu lesen.

### Beispiele

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[offset]=0&page[limit]=10&sort=-dateCreated&include=skill,userSkills
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/skillInterests?filter.skillInterestTypes=INDUSTRY_ALIGNED&page[limit]=10
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Endpunkt 18

**GET /users/{userId}/userBadges**

Auflisten von Abzeichen-Datensätzen, die für einen Benutzer gesammelt wurden. Dadurch werden weder der Kontokennsatzkatalog noch die gesperrten/nicht verdienten Kennsatzkacheln zurückgegeben.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Teilnehmer:read | 21 U/min |
| Administration | admin:read | Nicht veröffentlicht |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `include` | Abfrage/Zeichenfolge | Optional | Beide | Zugehörige Ressourcen, die mit jedem Abzeichen zurückgegeben werden sollen, z. B. `badge`, `learner` und `model` |
| `page[offset]` | Abfrage/Ganzzahl | Optional. `0` | Teilnehmer | Startindex der auf der Seite anzuzeigenden Datensätze |
| `page[limit]` | Abfrage/Ganzzahl | Optional. `10` | Beide | Maximale Anzahl der pro Seite anzuzeigenden Datensätze. Die API-Referenz gibt maximal 10 an. Bis zu 100 können akzeptiert werden, wenn `include` nicht verwendet wird. |
| `sort` | Abfrage/Zeichenfolge | Optional. `"dateAchieved"` | Beide | Typ der Sortierung, die auf die Ergebnisse angewendet werden soll. Zulässig: `dateAchieved`, `-dateAchieved` |
| `userId` | Pfad/Zeichenfolge | Erforderlich | Beide | Die ID des Benutzers, dessen Abzeichen angefordert werden |
| `ids` | Abfrage/Array | Optional | Beide | IDs von userBadges, für die Daten angefordert werden. Maximal 10 IDs |
| `page[cursor]` | Abfrage/Zeichenfolge | Optional | Administration | Von der vorherigen Seite zurückgegebener Cursor |

### Rollenspezifisches Paging und Eigentum

| Kontext | Target | Veröffentlichte Fortsetzung |
| --- | --- | --- |
| Teilnehmer | Nur eigene Benutzer-ID | page\[offset]; Keine Seite\[Cursor] in der API-Referenz dieser Rolle |
| Administration | Autorisiertes Kontoziel | page\[cursor]; keine Seite\[offset] in der API-Referenz dieser Rolle |

Standardsortierung ist dateAchieved (älteste zuerst); use -dateAchieved für neueste zuerst. IDs akzeptieren höchstens 10 **BenutzerBadge-Datensatz-IDs**, nicht Badge-Definitions-IDs. Die API prüft, ob die angeforderten Zuschlag-IDs zum Pfadbenutzer gehören: Ein Teilnehmer, der die Zuschlag-IDs eines anderen Benutzers übergibt, erhält `INCORRECT_FIELD_VALUE`, während die Administratorrolle diese Besitzprüfung nicht anwendet. Paging-Parameter werden nicht angewendet, wenn IDs angegeben werden.

include=badge gibt die für die Grafik/den Namen erforderliche Definition zurück; include=model gibt die LO- oder Kenntnisstufe für das Lernen zurück; include=Teilnehmer fordert Benutzerdaten gemäß den entsprechenden Datenschutzregeln an. Lesen Sie modelType und die Beziehungsverknüpfung, anstatt userBadge-IDs aufzuteilen. Sie sind zusammengesetzte Zeichenfolgen, keine fortlaufenden Zahlen oder eine öffentliche Feldliste zum Extrahieren von Kurs-/Kenntnisse-IDs.

**Erfolg:** userBadge list; Keine Prämien können ein normales leeres Ergebnis für einen gültigen Benutzer sein. Ein leeres Zuschlagsergebnis stellt nicht fest, dass der Benutzer vorhanden ist. bestätigt das Ziel durch `GET /users/{id}`, bevor es interpretiert wird. **Fehler:** USER\_MISMATCH/INCORRECT\_FIELD\_VALUE-Bedingungen, nicht verfügbarer Benutzer/Prämie, ungültiger Include/Page/sort und übergroße ID-Stapel.

**Synchronisierungsvorbehalt:** Starten einer neuen Anforderungssequenz für geplante Ausführungen, Verwenden des Fortsetzungsschemas für die eigentliche Rolle, Hinzufügen oder Aktualisieren von Datensätzen und Entfernen von Duplikaten nach Zuschlag-ID. Es gibt keinen dauerhaften Cursor-Checkpoint oder garantiert kein Überspringen/kein Duplizieren in einem sich ändernden Datensatz. Die assertionUrl ist eine Assertion-JSON, kein Massen-Image-/PDF-Download.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Bitten Sie den Administrator, den Teilnehmer und das Abzeichen zu bestätigen und den Autor, die beabsichtigte Instanz oder die Einrichtung des Ziels auf Qualifikationsniveau zu überprüfen.
3. Verwenden Sie das Offset-Paging für Teilnehmer oder das Cursor-Paging für Administratoren, wie für diesen Endpunkt aufgeführt.

### Beispiele

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges?include=badge,model&page[offset]=0&page[limit]=10&sort=-dateAchieved
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges?include=badge,model&page[limit]=10&sort=-dateAchieved
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Endpunkt 19

**GET /users/{userId}/userBadges/{id}**

Lesen Sie einen verdienten userBadge-Datensatz. Die Pfad-ID identifiziert den Zuschlagsdatensatz des Benutzers, nicht die zugrunde liegende Abzeichendefinition.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Teilnehmer:read | 15 U/min |
| Administration | admin:read | Nicht veröffentlicht |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `include` | Abfrage/Zeichenfolge | Optional | Beide | Zugehörige Ressourcen, die mit dem Abzeichen zurückgegeben werden sollen, z. B. `badge`, `learner` und `model` |
| `userId` | Pfad/Zeichenfolge | Erforderlich | Beide | Die ID des Benutzers, dessen Abzeichen angefordert wird |
| `id` | Pfad/Zeichenfolge | Erforderlich | Beide | Die ID des userBadge, für das die Details angefordert werden |

### Autorisierung und Antwort

Teilnehmeranrufe sind &quot;Self-Only&quot;. Admin-Aufrufer müssen weiterhin einen Datensatz angeben, der zum Zielkonto/Benutzer gehört. Besitzkonflikte können je nach Prüfung als USER\_MISMATCH oder INCORRECT\_FIELD\_VALUE gemeldet werden. Der Parameter &quot;Einschließen&quot; unterstützt Abzeichen-, Teilnehmer- und verknüpfte Modellbeziehungspfade, sofern diese gültig sind.

**Erfolg:** eine userBadge-Ressource mit ausgewählten eingeschlossenen Daten. modelType unterscheidet learningObject von skillLevel; bei einem LO unterscheidet der loType des enthaltenen Modells zwischen Kurs, Lernprogramm und Zertifizierung. dateAchieved, expiryDate und assertionUrl sind kein Ersatz für einen separaten Validitäts-/Widerrufsüberprüfungsprozess, der von einem Aussteller/Anbieter unterstützt wird.

**Datenschutz:** include=badge allein ruft den Namen des Teilnehmers nicht ab. Wenn ein autorisierter, genehmigter Workflow für die Freigabe von Anmeldedaten einen Namen benötigt, fordern Sie den Teilnehmer auf einem vertrauenswürdigen Backend an und legt nur eine genehmigte Nutzlast. Veröffentlichen Sie niemals das vollständige enthaltene Teilnehmerobjekt oder lassen Sie beliebige öffentliche Benutzer-/Zuschlag-IDs über ein Admin-Token-Proxy zu. Die ALM-API selbst wird nicht durch eine öffentliche Anmeldeseite anonymisiert.

**Fehler:** falsche Teilnehmeridentität, Datensatz/Benutzerinkongruenz, nicht verfügbare Prämie, Include-Pfad-Fehler, falsches Konto/falsche Region und unzureichender Umfang. Bei fehlenden Datensätzen wird in der Regel 400 anstelle eines garantierten 404 verwendet. Durch das Abrufen von assertionUrl wird die Assertion JSON abgerufen. konfiguriertes Bildmaterial ist nicht unbedingt ein lernerspezifisches Baking geführt Abzeichenbild.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Bitten Sie den Administrator, zu bestätigen, dass der Preis dem Zielteilnehmer und dem Konto gehört.
3. Fragen Sie den Autor nur dann nach der Fertigstellung des Inhalts, wenn die erwartete Auszeichnung nicht verdient wurde.

### Beispiele

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1067320_COURSE_3750881_4186917?include=badge,learner,model
Authorization: Bearer <authorized-token-for-this-user-context>
Accept: application/vnd.api+json;charset=UTF-8
```

## Endpunkt 20

**GET /users/{userId}/userGroups**

Listen Sie Gruppen auf, die einem bestimmten Benutzer zugeordnet sind. Dies ist die umgekehrte Richtung der Liste der Gruppenmitglieder, die nur Administratoren sind, und keine API zum Hinzufügen des Benutzers zu einer Gruppe.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Teilnehmer:read | 15 U/min |
| Administration | admin:read | Nicht veröffentlicht |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `page[offset]` | Abfrage/Ganzzahl | Optional. `0` | Beide | Startindex der auf der Seite anzuzeigenden Datensätze |
| `page[limit]` | Abfrage/Ganzzahl | Optional. `10` | Beide | Maximale Anzahl der pro Seite anzuzeigenden Datensätze. Die API-Referenz gibt maximal 10 an. bis zu 100 werden akzeptiert |
| `sort` | Abfrage/Zeichenfolge | Optional. `"name"` | Beide | Typ der Sortierung, die auf die Ergebnisse angewendet werden soll. Zulässig: `name`, `-name` |
| `filter.announcedGroupsOnly` | query / boolean | Optional. `false` | Teilnehmer | Filtern Sie nur Benutzergruppen, die vom Administrator angekündigt wurden, der Standardwert ist false. |
| `userId` | Pfad/Zeichenfolge | Erforderlich | Beide | Die ID des Benutzers, dessen Gruppen angefordert werden |

### Rollen- und Filterregeln

Teilnehmeranforderungen sind auf ihre eigene Benutzer-ID im aktuellen Pfad beschränkt. Admin-Anforderungen werden innerhalb des autorisierten Kontos ausgeführt. filter.announcementGroupsOnly wird nur für Teilnehmerkontext **veröffentlicht**, Standardwert false; Es handelt sich nicht um einen allgemeinen Gruppenauswahlparameter für Administratoren, obwohl eine Administratoranforderung, die diesen Parameter sendet, nicht abgelehnt wird.

Offset-Seitenumbrüche und Name/Name-Sortierung werden hier veröffentlicht, im Gegensatz zur ID-sortierten Gruppenmitgliedsliste. Für diesen Vorgang wird kein Include-Parameter veröffentlicht und ein Include-Wert wird ignoriert. Kopieren Sie die Benutzerlisten-/Einfüge-/Cursor-Optionen nicht nur deshalb auf diese, weil sie von anderen gruppenbezogenen APIs unterstützt werden.

**Erfolg:** userGroup-Datenarray mit Gruppenmetadaten wie name, state, readOnly, userCount zurückgegeben. Eine Gruppe, für die &quot;readOnly&quot; auf &quot;true&quot; festgelegt ist, kann nicht bearbeitet werden. Wenn Sie eine Gruppe anzeigen, werden keine Änderungen an der direkten Mitgliedschaft autorisiert. Die Filterungen zu angekündigten Gruppen sind nicht mit allen Kontogruppen oder allen Katalogzielgruppen identisch.

**Abhängigkeiten/Fehler:** konfigurierte Gruppen/Ankündigungsziele, aktuelle Mitgliedschaft/Regelverarbeitung, gültiger Benutzer, richtige Rolle/Konto, ungültige Seite/Sortierung oder nicht übereinstimmende Teilnehmer/Benutzer. Eine Änderung der Gruppenmitgliedschaft kann eine separate Katalog-/Zuweisungsverarbeitung erfordern. dieser Lesevorgang belegt keine bestimmte Registrierungs- oder Sichtbarkeitsberechtigung.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Bitten Sie den Administrator, die aktuelle Gruppenmitgliedschaft des Benutzers und alle feldbasierten Mitgliedschaftsregeln in der Admin-Benutzeroberfläche zu überprüfen.
3. Für Benutzergruppen-Mitgliedschaft oder Sortier-/Paging-Fehler ist keine Änderung des Autoreninhalts erforderlich.

### Beispiele

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?page[offset]=0&page[limit]=10&sort=name&filter.announcedGroupsOnly=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?page[offset]=0&page[limit]=10&sort=name
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Endpunkt 21

**POST /users/{userId}/userModuleGrade**

Senden Sie die Modulstufe eines Teilnehmers durch einen administrativen Schreibvorgang. Die Zusammenfassung der &quot;Teilnehmerstufe&quot; beschreibt, wessen Note geschrieben wurde, nicht die Berechtigung für ein Teilnehmertoken, sie einzureichen.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Nicht unterstützt | Nicht zutreffend |
| Administration | admin:write | Nicht veröffentlicht |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `userId` | Pfad/Zeichenfolge | Erforderlich | Administration | Die ID des Benutzers, für den die Modulstufe übermittelt wird, vorbehaltlich der Berechtigungen |
| `sourceUserId` | Abfrage/Zeichenfolge | Optional | Administration | Optionale Quell-Benutzer-ID, die angibt, wer die Benutzermodulstufe aktualisiert |
| `sourceUserRole` | Abfrage/Zeichenfolge | Optional | Administration | Optionale Quellbenutzerrolle, die angibt, wer die Benutzermodulstufe aktualisiert. Gültige Werte von sourceUserRole können ADMIN, MANAGER, INSTRUCTOR, MIGRATION, CONFIG\_ROLE, SELF sein. |

### Erforderliche JSON:API-style-Nutzlast

| Standort | Anforderung/Bedeutung |
| --- | --- |
| data.type | **userModuleGrade**; erforderlich, um das Gradationsmodell auszuwählen. Benutzer oder einen anderen Ressourcentyp nicht verwenden |
| relations.learner | Erforderliche Benutzerbeziehung; Das Ziel muss mit der Benutzer-ID des Pfads übereinstimmen. |
| relations.module | Erforderliche courseModule-Beziehung; die eigentliche Identifizierung aus dieser Ressourcenfamilie verwenden |
| relations.course | Erforderliche Kursbeziehung; not learningObject |
| relations.courseInstance | Senden Sie es für Anwendungsfälle mit mehreren Instanzen der Registrierung. Die API erfordert es nicht und ignoriert es, wenn es leer ist. Wenn es also weggelassen wird, wird kein sicherer Standard für jedes Konto eingerichtet |
| Attribute | Bewertungsmarkierungen, Punktzahlen, Dauer und entsprechende Zeitstempel für das beabsichtigte Update. Numerische Werte müssen ganze JSON-Nummern sein. |
| sourceUserId / sourceUserRole-Abfragepaar | Fakultativ zusammen; die Lieferung nur einer Ware wird abgelehnt. Nur unterstützte, autorisierte Quellattribution verwenden dies ist kein Umgehungsweg zur Identitätswechsel |

Im Beispiel wird ein Datensatz im `data`-Array jeder Beziehung gesendet. Auch für diese Einzeldatensatz-Verknüpfungen wird ein einzelnes Beziehungsobjekt akzeptiert. Wenn eine Liste gesendet wird, wird nur ihr erstes Element verwendet, und eine leere Liste gibt `MISSING_PARAM` zurück. Senden Sie einen Teilnehmer, einen Kurs und ein Modul pro Anforderung. Beim Hinzufügen mehrerer Einträge wird keine Massengradaktualisierung erstellt.

Verwenden Sie `data.type=userModuleGrade` und schließen Sie die erforderlichen Teilnehmer-, Kurs- und Modulbeziehungen ein. Fügen Sie die Kursinstanz für eine Registrierung mit mehreren Instanzen hinzu. Dies ist eine Anforderung für die Modulstufe und keine Aktualisierung des Benutzerprofils.

### Keine teilweise Aktualisierung

Geben Sie alle Notenwerte an, die Sie sparen möchten. Ausgelassene `started`-, `completed`- und `success`-Flags werden zu `false` und ausgelassene Punktzahlen, einschließlich `highestScore`, werden zu Null. `duration` und die Datumsfelder bleiben leer, wenn sie nicht angegeben werden. Bereiten Sie das vollständige beabsichtigte Ergebnis vor und überprüfen Sie anschließend die verarbeitete Registrierung oder die Note.

Halten Sie die Punktzahlen, die Kennzeichen &quot;Begonnen/abgeschlossen/Erfolg&quot; und `dateStarted`, `dateCompleted` und `dateSuccess` mit dem beabsichtigten Ergebnis des Teilnehmers konsistent. Bestätigen Sie die Zeiteinheit, die von Ihrem Arbeitsablauf für die Entgeltgruppe benötigt wird, bevor Sie Werte konvertieren. Zeichenfolgen nach ISO 8601 für die Datumsfelder verwenden Das Zurücksetzen der Teilnehmer verwendet stattdessen Epochsekunden.

**Warnung für die Lese-/Schreibdauer:** Eine von einer Registrierung oder einem Grad-Lesevorgang zurückgegebene Dauer kann gebrochen sein, z. B. `621.09`. Die `userModuleGrade`-POST erwartet eine Ganzzahl. Fügen Sie einen Wert für die gebrochene GET nicht direkt in diesen Textkörper ein. Konvertieren Sie es in eine ganze JSON-Nummer unter Verwendung der vereinbarten Einheit für die Dauer und der Rundungsrichtlinie Ihrer Integration, bevor Sie die Anforderung senden. Eine numerische Ganzzahl wie `621` erfüllt die Typanforderungen des Felds. `621.09` und die in Anführungszeichen gesetzte Zeichenfolge `"621"` nicht. Ein gebrochener Wert kann HTTP 400 &quot;Field Type correct&quot; (Feldtyp falsch) mit `source.info` von `duration` zurückgeben. Mit der Korrektheit des Modultyps wird die Berechtigung für ein Modul, eine Instanz oder eine Stufe nicht festgelegt.

### Validierung, Nebenwirkungen und Reaktion

Die Teilnehmerbeziehung ist obligatorisch, muss dem Pfad entsprechen und einen gültigen Kontobenutzer identifizieren. Ein Teilnehmer im Textkörper, der sich vom Pfadbenutzer unterscheidet, gibt HTTP 400 zurück (`ERROR_INTERNAL`, &quot;Die Teilnehmer-ID stimmt nicht mit der ID in der URL überein.&quot;) bevor etwas geschrieben wird; Es kann nicht erneut versucht werden. Korrigieren Sie daher die Anfrage. Die Gültigkeit von Inhalten/Modulen/Instanzen, der Registrierungsstatus, Abschlussregeln, das Quiz-/Schulungsbuchverhalten und die nachgelagerte Leistungsverarbeitung können sich auf das tatsächliche Ergebnis auswirken. Eine erfolgreiche Einreichung der Note ist nicht der Beweis, dass jeder Kurs-/Abzeichen-/Kenntnisse-/Benachrichtigungseffekt bereits bei jeder Lektüre zu beobachten ist.

**Erfolg:** Die Antwort spiegelt die übermittelten Daten wider, einschließlich aller Attribute, die die API nicht erkennt, wobei eine Identifizierung von den Teilnehmer-, Kurs-, Kursinstanz- und Modul-IDs erstellt wird. Diese Identifizierung ist keine gespeicherte Noten-ID, speichern Sie sie also nicht als eine. Lesen Sie die resultierende Registrierung oder Note nach der Verarbeitung, um das endgültige Lernergebnis und alle entsprechenden Leistungen zu bestätigen.

**Fehler:** fehlende Beziehungen, Pfad-/Teilnehmerinkongruenz, ungültiger Teilnehmer, nicht gepaarte Quellattribution, ungültige Typen/Inhalte/Instanzen, falscher Umfang und Fehler bei der Gradationskorrektur. Es wird keine einmalige Präventionsgarantie/doppelte Präventionsgarantie festgelegt. Nach einem mehrdeutigen Timeout lesen Sie die verarbeitete Registrierung oder den Noteneintrag des Teilnehmers, bevor Sie einen fortschrittsändernden Schreibvorgang erneut senden.

### Anforderungsfehler lösen

1. **&quot;Feldtyp falsch&quot; für Dauer** (Eigentümer: Entwickler): `data.attributes.duration` überprüfen. Wenn er aus einer Leseantwort kopiert wurde, konvertieren Sie einen Bruchwert in eine Ganzzahl, indem Sie die vereinbarte Einheit und die Rundungsrichtlinie verwenden. Senden Sie eine ganze JSON-Nummer, keine Zeichenfolge in Anführungszeichen, und überprüfen Sie den Text, bevor Sie es erneut versuchen. Eine Änderung der Einstellung eines Administrators oder Autors behebt keinen ungültigen JSON-Feldtyp.
2. **Andere Anforderungsfehler** (Eigentümer: Entwickler Integrationsadministrator für Berechtigungen): Folge [Fehlerbehebung](#troubleshoot-errors), und bestätige dann die Endpunktberechtigungen, die Beziehungs-IDs und die beabsichtigten Werte für die Stufe.
3. **Registrierungsprüfungen** (Eigentümer: Administrator): bestätigen Sie die ausgewählte Kursinstanz des Teilnehmers.
4. **Inhaltsprüfungen** (Eigentümer: Autor): Überprüfen Sie die Modulversion, die Abschlussanforderungen und die anwendbaren Pass-/Notizbucheinstellungen.

### Beispiele

#### Eine Stufe für ein Testmodul einreichen

**Vor dem Testen:** Wählen Sie **Admin** aus und autorisieren Sie mit `admin:write`. Verwenden Sie dieselbe Teilnehmer-ID im Pfad und `relationships.learner`. Verwenden Sie die IDs des Kurses, des Moduls und der Kursinstanz für dasselbe registrierte Modul genau so, wie Ihr Konto sie zurückgibt. (Die API übergibt IDs wie angegeben, sodass die Beispiel-IDs nur Platzhalter sind.) Bitten Sie den Autor, das Modul zu bestätigen und den Administrator, die Registrierung zu bestätigen. Fügen Sie `learningObject` oder `loResourceId` nicht in diese Beziehungen ein. Ersetzen Sie die Beispiel-Flags, die Punktzahl, die Dauer und die UTC-Zeitstempel durch die Werte für den Testversuch. Verwenden einer Ganzzahl für `duration`; eine Bruchdauer nicht direkt aus einer GET-Antwort kopieren. Im Beispiel wird ein Überholversuch aufgezeichnet.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/userModuleGrade
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Beispielanforderungstext (JSON)**

```json
{
  "data": {
    "type": "userModuleGrade",
    "attributes": {
      "score": 100,
      "minScore": 10,
      "maxScore": 100,
      "started": true,
      "completed": true,
      "success": true,
      "duration": 10,
      "dateCompleted": "2025-06-10T11:02:07.000Z",
      "dateSuccess": "2025-06-10T11:02:07.000Z",
      "dateStarted": "2025-06-10T11:02:07.000Z",
      "highestScore": 100
    },
    "relationships": {
      "learner": {
        "data": [
          {
            "id": "48213",
            "type": "user"
          }
        ]
      },
      "module": {
        "data": [
          {
            "id": "3334461_3532430",
            "type": "courseModule"
          }
        ]
      },
      "course": {
        "data": [
          {
            "id": "3334461",
            "type": "course"
          }
        ]
      },
      "courseInstance": {
        "data": [
          {
            "id": "3516053",
            "type": "courseInstance"
          }
        ]
      }
    }
  }
}
```

**Überprüfen Sie das Ergebnis:** Überprüfen Sie die Registrierung des Teilnehmers oder den Schulungsbericht, um das Ergebnis zu bestätigen. Die Antwort allein bestätigt nicht, dass alle Details zu Fortschritt und Abschluss aktualisiert wurden.

## Endpunkt 22

**GET /users/{userId}/userNotifications**

Lesen Sie die Benachrichtigungen für den angemeldeten Benutzer. Sowohl Teilnehmer- als auch Administratoranforderungen müssen die Benutzer-ID des Anrufers verwenden.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Teilnehmer:read | 27 U/min |
| Administration | admin:read | Nicht veröffentlicht |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `page[cursor]` | Abfrage/Zeichenfolge | Optional | Beide | Von der vorherigen Seite zurückgegebener Cursor |
| `page[limit]` | Abfrage/Ganzzahl | Optional. `10` | Beide | Maximale Anzahl der pro Seite anzuzeigenden Datensätze. höchstens 10; 10 für diesen Endpunkt verwenden |
| `read` | query / boolean | Optional | Beide | Wählen Sie &quot;true&quot; für alle Lesebenachrichtigungen und &quot;false&quot; für alle ungelesenen Benachrichtigungen. |
| `announcementsOnly` | query / boolean | Optional. `false` | Beide | Wählen Sie &quot;true&quot;, um nur Ankündigungen zu erhalten. |
| `userId` | Pfad/Zeichenfolge | Erforderlich | Beide | die ID des Benutzers, dessen Benachrichtigungen angefordert werden; muss der angemeldete Benutzer sein. |
| `language` | Abfrage/Zeichenfolge | Optional. `"en_US"` | Beide | Benachrichtigungen in der angegebenen Sprache abrufen Die Abkürzungen en\_US, de\_DE, fr\_FR, es\_ES, zh\_CN, it\_IT, pt\_BR und ja\_JP stehen für US-Englisch, Deutsch, Französisch, Spanisch, Chinesisch (vereinfacht), Italienisch, Portugiesisch und Japanisch. |
| `userSelectedChannels` | Abfrage/Array | Optional | Beide | Wählen Sie einen oder mehrere Benachrichtigungskanäle aus der Liste aus. Zulässig: 0, `certification::adminEnrollment`, `certification::autoEnrollment`, `certification::completed`, `certification::badgeIssued`, `certification::completionReminder`, `certification::expired`, `certification::recurrenceEnrollment`, `certification::republished`, `certification::learnerCertificationApprovalRequestApproved`, `certification::learnerCertificationApprovalRequestDenied`, `certification::deadlineMissed`, `course::adminEnrollment`, `course::autoEnrollment`, `course::badgeIssued`, `course::l1FeedbackPrompt`, `course::deadlineMissed`, `course::completed`, `course::completionReminder`, `course::sessionReminder`, `course::republished`, `course::courseOpenForEnrollment`, `course::learnerEnrollmentRequestApproved`, `course::learnerEnrollmentRequestDenied`, `course::waitListCleared` `course::learnerNominationRequest`, `learningProgram::adminEnrollment`, `learningProgram::autoEnrollment`, `learningProgram::badgeIssued`, `learningProgram::republished`, `learningProgram::deadlineMissed`, `learningProgram::completionReminder`, `learningProgram::completed`, `learningProgram::l1Feedback`, `competency::assigned`, `competency::badgeIssued`, `competency::achieved`, `manager::added`, `admin::added`, `author::added`, `integrationAdmin::added`, `social::commentedOnPost`, `social::curationRequest`, `social::commentedOnComment`, `social::postLive`, `social::postRejected`, `social::reportAbuse`, `jobAid::adminEnrollment` `social::addedAsModerator`, `social::postUploadFailed`, `social::userTaggedOnPostCommentReply`, `announcement::received` |

### Selbstständiger Zugriff und Filterverhalten

- Ein Admin-Token autorisiert nicht, die Benachrichtigungen eines anderen Benutzers über diesen Pfad zu lesen. Die Überprüfung der Gleichheit der Benutzer-ID gibt USER\_MISMATCH (HTTP 400) zurück, einschließlich für Admin-Token.
- read=true filter read notifications; read=false filtert ungelesene Benachrichtigungen. Das Auslassen von Lesevorgängen unterscheidet sich von der expliziten Auswahl einer Teilmenge.
- AnkündigungenNur der Standardwert false. Wenn der Wert &quot;true&quot; lautet, werden nur Ankündigungsbenachrichtigungen (der Kanal &quot;Ankündigung::received&quot;) zurückgegeben, und ein von Ihnen ebenfalls gesendeter Wert &quot;userSelectedChannels&quot; schränkt das Ergebnis nicht ein, obwohl er weiterhin gültig sein muss.
- userSelectedChannels akzeptiert die vollständig zulässigen Werte, die in der Parametertabelle wiedergegeben werden. Eine leere oder ausgelassene Liste wählt einen integrierten Standardsatz von Kanälen aus. es handelt sich nicht um eine Zusage für jede frühere Benachrichtigungskategorie.
- Sprache standardmäßig **en\_US**. Verwenden Sie dokumentierte Gebietsschemawerte wie en\_US, de\_DE, fr\_FR, es\_ES, zh\_CN, it\_IT, pt\_BR, ja\_JP; Ein nicht unterstützter Wert wird auf Englisch zurückgesetzt. Dies wirkt sich auf den Inhalt der gerenderten Benachrichtigung aus, nicht auf die Autorisierungsgrenze.

### Vorbehalte gegen Seitenumbruch und Reaktion

Cursor-Paging wird veröffentlicht. Der Cursor ist eine Ganzzahlposition. Ein Cursor, der keine Zahl ist, wird auf null zurückgesetzt. Ein fehlerhaft formatierter Cursor wiederholt also die erste Seite, anstatt den Fehler sauber zu korrigieren. Eine negative Zahl wird mit HTTP 400 zurückgewiesen. Ein nächster Cursor wird nur ausgegeben, wenn die zurückgegebene Seite voll ist, sodass auf eine vollständige letzte Seite eine leere Seite folgen kann. Es gibt keinen Sortierparameter. Nehmen Sie daher nicht die Reihenfolge der neuesten zuerst an. Folgen Sie der zurückgegebenen Fortsetzung, validieren Sie lokal, erkennen Sie Wiederholungen und verwenden Sie sie nicht erneut als Token für Zeitstempel/Änderungsstream.

**Erfolg:** Benutzerbenachrichtigungsliste. Dieses GET sendet keine Benachrichtigungen, markiert sie als gelesen, bestätigt eine Aktion oder exportiert den Posteingang aller Benutzer nicht. Hier wird kein Include-Parameter veröffentlicht.

-Nachricht kann indizierte Platzhalter enthalten, die auf modelIds/modelTypes/modelNames verweisen. Bewahren Sie die Korrespondenz auf und entziehen Sie allen gerenderten Inhalten. Die Kanalbeschreibung in der Attributtabelle ist kürzer als die oben aufgeführte zulässige Liste. die zulässige Liste verwenden.

**Häufige Probleme:** Der Pfadbenutzer ist nicht der angemeldete Benutzer, ein Kanal- oder Seitenwert ist ungültig, oder der Benachrichtigungsdienst kann die angeforderten Daten nicht zurückgeben. Überprüfen Sie den Benutzer und filtern Sie zuerst. Benachrichtigungen spiegeln die Ereignisse und Kanäle wider, die aktiviert wurden. Verwenden Sie Anmelde- oder Erfolgsdatensätze für die Berichterstellung zum Lernverlauf.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Bitten Sie den Administrator, die Ereigniszielgruppe zu überprüfen. nur die Benachrichtigungen des angemeldeten Benutzers verwenden.
3. Für Kurserinnerungen bitten Sie den Administrator oder Autor, die Benachrichtigungswarnungen der Instanz zu überprüfen.

### Beispiele

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userNotifications?read=false&announcementsOnly=false&language=en_US&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userNotifications?announcementsOnly=true&language=fr_FR&page[limit]=10
Authorization: Bearer <token-whose-current-user-is-48213>
Accept: application/vnd.api+json;charset=UTF-8
```

## Endpunkt 23

**GET /users/{userId}/userSkills**

Listen Sie die Qualifikationsfortschritts-/Erfolgsdatensätze des Zielbenutzers auf. Dies ist nicht eine Liste aller Definitionen von Kontokenntnissen und ist nicht mit Kompetenzinteressen identisch.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Teilnehmer:read | 20 U/min |
| Administration | admin:read | Nicht veröffentlicht |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `include` | Abfrage/Zeichenfolge | Optional | Beide | Zugehörige Ressourcen, die mit jedem Datensatz zurückgegeben werden sollen, z. B. `skill`, `skillLevel` und `learnerBadge` |
| `page[offset]` | Abfrage/Ganzzahl | Optional. `0` | Beide | Startindex der auf der Seite anzuzeigenden Datensätze |
| `page[limit]` | Abfrage/Ganzzahl | Optional. `10` | Beide | Maximale Anzahl der pro Seite anzuzeigenden Datensätze. Die API-Referenz gibt maximal 10 an. Bis zu 100 können akzeptiert werden, wenn `include` nicht verwendet wird. |
| `restrictPageLimitIncludes` | query / boolean | Optional. `false` | Beide | Reserviert. Sie hat keine Wirkung; unruhig lassen |
| `sort` | Abfrage/Zeichenfolge | Optional. `"dateAchieved"` | Beide | Typ der Sortierung, die auf die Ergebnisse angewendet werden soll. Zulässig: `dateAchieved`, `-dateAchieved` |
| `userId` | Pfad/Zeichenfolge | Erforderlich | Beide | Die ID des Benutzers, dessen Kenntnisse angefordert werden |
| `ids` | Abfrage/Array | Optional | Beide | UserSkill-IDs, für die Daten angefordert werden. Maximal 10 IDs |

### Autorisierung und IDs

Teilnehmer können nur ihre eigene Benutzer-ID anfordern. Die Lesevorgänge durch den Administrator funktionieren weiterhin innerhalb des Kontos. IDs enthalten höchstens 10 **BenutzerKenntnisse-Datensatz-IDs**, keine einfachen Kenntnisse-Definitions-IDs; IDs, die nicht zum Zielbenutzer gehören, werden mit `INCORRECT_FIELD_VALUE` abgelehnt (&quot;Einige der IDs gehören nicht zum Benutzer.&quot;).

Der Seitenumbruch wird veröffentlicht. Die Standardsortierung ist dateAchieved; use -dateAchieved für die neuesten erreichten Datensätze zuerst. Es können keine oder keine Erfolgsdaten vorliegen. Verwenden Sie 10 tragbar und behandeln Sie PAGE\_LIMIT\_OVER\_MAX mit einem Fallback auf 10. Antworten können zwischengespeichert werden, sodass eine Änderung, die vor wenigen Augenblicken vorgenommen wurde, möglicherweise nicht sofort angezeigt wird.

### Fortschritt beim Lesen von Kenntnissen

skill, skillLevel, user, learnerBadge und learningObject sind veröffentlichte Beziehungen. Ein userSkill kann über learnerBadge eine Verbindung zu einem erworbenen Abzeichen herstellen. Die Details der Abzeichen-Definition können dann über diese Zuschlagsbeziehung abgerufen werden, sofern sie unterstützt werden. `pointsEarned` ist der Credits, der für die Qualifikation erworben wurde. Es handelt sich nicht um einen allgemeinen Gamification-Punktestand, und das Fehlen eines Erreichungsdatums ist nicht automatisch eine fehlgeschlagene Anforderung.

**Erfolg:** userSkill-Array mit ausgewählten eingeschlossenen Ressourcen. **Fehler:** Nicht übereinstimmende Teilnehmer/Benutzer, nicht übereinstimmende Besitzverhältnisse für die Zuschlagserteilung/Benutzerkenntnisse, übergroße IDs, ungültige Include/sort/page, nicht verfügbarer Kontobenutzer- oder Kenntnisdatensatz und Fehler beim Laden.

Beim Lesen dieser Aufzeichnungen werden keine Credits vergeben oder eine Kenntnisstufe festgelegt. Verwenden Sie die unterstützten Lern-/Kompetenz-Workflows außerhalb dieses GET, um Leistungen zu ändern; erfinden keine POST/PATCH-Nutzdaten aus der Liste der gelesenen Felder.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Bitten Sie den Administrator, die Qualifikations- und Teilnehmerdatensätze zu bestätigen.
3. Bitten Sie den Autor, die Zuweisungen von Kenntnissen/Krediten zu überprüfen und sicherzustellen, dass die entsprechende Schulung abgeschlossen wurde.

### Beispiele

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills?include=skill,skillLevel,learnerBadge&page[offset]=0&page[limit]=10&sort=-dateAchieved
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills?page[offset]=0&page[limit]=10&sort=dateAchieved
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Endpunkt 24

**GET /users/{userId}/userSkills/{id}**

Lesen Sie einen userSkill-Datensatz für den Zielbenutzer. Die ID ist eine lernerspezifische Qualifikationsdatensatz-Identifizierung, die von der userSkills-Liste zurückgegeben wird, nicht die ID der Qualifikationsdefinition.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Teilnehmer:read | 15 U/min |
| Administration | admin:read | Nicht veröffentlicht |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `include` | Abfrage/Zeichenfolge | Optional | Beide | Zugehörige Ressourcen, die mit dem Datensatz zurückgegeben werden sollen, z. B. `skill`, `skillLevel` und `learnerBadge` |
| `userId` | Pfad/Zeichenfolge | Erforderlich | Beide | Die ID des Benutzers, dessen Kenntnisdatensatz angefordert wird |
| `id` | Pfad/Zeichenfolge | Erforderlich | Beide | Die ID der userSkill, für die die Details angefordert werden |

### Identität und Antwort

Die API überprüft, ob die userSkill-ID zum Pfadbenutzer gehört und, für Teilnehmerkontext, ob der Pfadbenutzer der Aufrufer ist. Ein Admin-Token verzichtet nicht auf Datensatz-/Benutzerkonsistenz. ID als undurchsichtige Zeichenfolge behandeln erstellen Sie sie nicht, indem Sie Benutzer- und Kenntnisse-IDs zusammenführen.

**Erfolg:** userSkill-Ressource plus angeforderte skill/skillLevel/learnerBadge-Daten, sofern verfügbar. dateAchieved, pointsEarned und Beziehungen beschreiben den Datensatz, nicht einen universellen &quot;Expertenschwellenwert&quot; oder einen Gamification-Geldbeutel.

**Fehler:** Benutzer-/Pfad-/Datensatzkonflikt, ungültiger oder nicht verfügbarer Datensatz, ungültiger Include, falsches Konto/falsche Rolle und Fehler beim Laden. Symbolische USER\_MISMATCH und INCORRECT\_FIELD\_VALUE können zusammen mit verschiedenen Prüfungen angezeigt werden. Analysieren der tatsächlichen Fehlerfelder, anstatt eine flache Fehlerantwortstruktur anzunehmen.

Verwenden Sie anstelle des Platzhalters unten eine Datensatz-ID, die von Endpunkt 23 zurückgegeben wird.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Bitten Sie den Administrator, zu bestätigen, dass die Benutzer-ID &quot;Skill&quot; zum Zielteilnehmer gehört.
3. Bitten Sie den Autor, die entsprechende Kenntnis-/Kreditkonfiguration zu überprüfen, wenn die erwartete Leistung fehlt.

### Beispiele

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills/<user-skill-id>?include=skill,skillLevel,learnerBadge
Authorization: Bearer <authorized-token-for-this-user-context>
Accept: application/vnd.api+json;charset=UTF-8
```

## Endpunkt 25

**POST /users/externalGamificationPoint**

Fügen Sie dem ALM-Konto des identifizierten Teilnehmers Gamification-Punkte hinzu, die in einem externen System gesammelt wurden, und zwar durch einen administrativen Schreibvorgang. Hierbei handelt es sich um einen additiven Ereignisarbeitsablauf und nicht um einen allgemeinen Setter für Punktsummen.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Nicht unterstützt | Nicht zutreffend |
| Administration | admin:write | Nicht veröffentlicht |

### Parameter

Keine Pfad- oder Abfrageparameter; senden Sie den JSON-Text weiter unten.

### Flache JSON-Nutzlast und -Grenzwerte

| Eigenschaft | Anforderung/Validierung |
| --- | --- |
| userId | Geben Sie die Teilnehmer-ID des Zielkontos als Zeichenfolge an. Die API überprüft nicht, ob der Benutzer vorhanden ist. Bestätigen Sie daher zuerst die ID mit einer Benutzer-API. |
| eventTime | Erforderlich: Zeitstempel nach ISO 8601 für das tatsächliche externe Ertragsereignis. Ein nicht analysierbarer Wert wird nicht zurückgewiesen. die Punkte werden unter 1970-01-01 aufgezeichnet. Gültige Werte werden auf ganze Sekunden abgeschnitten |
| Punkte | Ganze Zahl von 1 bis 100000 |
| Quelle | Erforderliche Zeichenfolge, maximal **128 Zeichen**. Ein fehlender Wert gibt &quot;Maximal 128 Zeichen sind in der Quelle zulässig&quot; zurück. eine leere Zeichenfolge wird akzeptiert |

Die Referenzprosa sagt &quot;drei obligatorische Attribute&quot;, listet aber vier auf. Geben Sie **alle vier** an. Es gibt keinen JSON:API-Datenwrapper und keine veröffentlichte externe ID/doppelte Präventionsschlüsseleigenschaft pro Ereignis in dieser Payload.

Senden Sie eine gültige ISO 8601 `eventTime`, eine JSON-Ganzzahl für `points`, Zeichenfolgenwerte für `userId` und `source` und eine `source` innerhalb von 128 Zeichen. Überprüfen Sie diese vor der Veröffentlichung in Ihrer Anwendung. Die API lehnt einen falsch geschriebenen Wert &quot;`eventTime`&quot; nicht ab, sodass die Punkte unbeaufsichtigt unter 1970-01-01 aufgezeichnet werden und eine Nicht-Zeichenfolge &quot;`userId`&quot; oder &quot;`source`&quot; oder ein fehlender Wert &quot;`points`&quot; einen generischen Serverfehler und keine Löschmeldung verursacht.

### Konfiguration, Duplikate und Ergebnisüberprüfungen

Die Aktivierung von Gamification, die internen/externen Teilnehmereinstellungen, der Umfang/die Vertraulichkeit und die beabsichtigte Integration der Prämien bestimmen die Präsentation/die Berechtigung im Konto. Durch das Verteilen von Punkten wird kein Abzeichen ausgestellt, ein Kurs wird abgeschlossen, es werden keine Kenntnisse hinzugefügt oder der Teilnehmer wird registriert. Verwenden Sie den Endpunkt nicht, um alle nativen Gamification-Aufgabenregeln zu emulieren.

Verwaltet eure eigene stabile Identifizierung für externe Ereignisse und ein langlebiges Verarbeitungsprotokoll, ohne vorzugeben, dass euer Ereignisschlüssel nativ von ALM dedupliziert wird. Das Wiedergeben einer Anforderung kann Punkte duplizieren. Zeitstempel plus Quelle ist kein dokumentierter Schlüssel zur Vermeidung von Duplikaten. Ein Timeout nach der Buchung ist ein unbekanntes Transaktionsergebnis, kein Nachweis, dass keine Punkte angewendet wurden.

**Success:** API gibt einen leeren Textkörper zurück; Referenzlisten 200. Fordern Sie keine Benutzer-/Punkteressource oder eine zurückgegebene Transaktions-ID an. Lesen Sie die relevanten autorisierten Summen/Berichte, um das Ergebnis gemäß dem unterstützten Belohnungs-Workflow zu bestätigen. **Fehler:** falsche Rolle, zeigt außerhalb von 1 bis 100000, eine fehlende oder überlange Quelle, eine nicht-Zeichenfolge `userId` oder `source`, ein fehlender `points` Wert und Kontorichtlinienfehler. Eine ungültige Eingabe sollte lokal verhindert werden, selbst wenn die Serverdiagnose allgemein ist.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Bitten Sie den Administrator, &quot;Gamification&quot; > &quot;Einstellungen&quot; und die externen Ereignis-/Belohnungsdatensätze für den Teilnehmer zu überprüfen.
3. Es ist keine Änderung des Autoreninhalts erforderlich. Korrigieren Sie den Text des Ereignisses, und prüfen Sie vor dem erneuten Senden auf eine frühere erfolgreiche Prämie.

### Beispiele

#### Hinzufügen von Punkten aus einem Testlernereignis

**Vor dem Testen:** Wählen Sie **Admin** aus und autorisieren Sie mit `admin:write`. Ersetzen Sie die Teilnehmer-ID und `eventTime` durch den Testteilnehmer und die tatsächliche Ereigniszeit in UTC. Senden Sie `points` als ganze Nummer von 1 bis 100000 und verwenden Sie `source` mit höchstens 128 Zeichen. Bitten Sie den Administrator, das beabsichtigte Gamification-Setup zu bestätigen.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/externalGamificationPoint
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Beispielanforderungstext (JSON)**

```json
{
  "userId": "48213",
  "eventTime": "2026-11-20T08:00:00.000Z",
  "points": 10,
  "source": "External Training Portal"
}
```

**Überprüfen Sie das Ergebnis:** Eine erfolgreiche Antwort kann leer sein. Überprüfen Sie, ob die Punkte angewendet wurden, bevor Sie ein Ereignis erneut senden.

## Endpunkt 26

**POST /avatar**

Ersetzen Sie den Avatar des angemeldeten Teilnehmers durch ein Bild, das Sie über eine URL angeben. Der Vorgang wirkt sich auf den Teilnehmer aus, der Eigentümer des Tokens ist. Der Pfad enthält keine Benutzer-ID.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Teilnehmer:write | 20 U/min |
| Administration | Nicht unterstützt | Nicht zutreffend |

### Parameter

Keine Pfad- oder Abfrageparameter; senden Sie den JSON-Text weiter unten.

### Anforderungstext

| Eigenschaft | Typ | Anforderung |
| --- | --- | --- |
| `imageUrl` | Zeichenfolge | Erforderlich. Die URL des neuen Avatarbilds. Die API-Referenz beschreibt sie als S3-URL. |

Senden Sie ein flaches JSON-Objekt mit dem einzelnen Attribut &quot;`imageUrl`&quot;. Es ist kein JSON:API `data`-Wrapper vorhanden. Ein Text ohne nicht leere `imageUrl` wird mit HTTP 400, dem Titel `Bad request. Check url, params and headers` und der Nachricht `Missing attribute imageUrl in the request body` abgelehnt.

### Ergebnis

**Erfolg:** HTTP 200 mit `user` Ressource des Teilnehmers (`data.type` ist `user`). Lesen Sie `data.attributes.avatarUrl` in der Antwort, und lesen Sie dann das Profil erneut mit `GET /user`, um den gespeicherten Avatar zu bestätigen. Dieser Vorgang hat keinen `include`-Parameter.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Überprüfen Sie, ob der Textkörper ein JSON-Objekt mit einem nicht leeren `imageUrl` ist und ob die Bild-URL eine ist, die der Dienst lesen kann.
3. Keine Administrator- oder Autoreneinstellung repariert fehlende `imageUrl`. die Anforderung zu korrigieren. Bitten Sie den Integrationsadministrator, die Berechtigung &quot;`learner:write`&quot; zu überprüfen, wenn die Antwort HTTP 401 ist.

### Beispiele

**Vor dem Testen:** Wählen Sie **Teilnehmer** aus und autorisieren Sie mit `learner:write`. Verwenden Sie eine Bild-URL aus dem Speicher, den Sie steuern, und ersetzen Sie die Beispiel-URL.

```http
POST https://learningmanager.adobe.com/primeapi/v2/avatar
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Beispielanforderungstext (JSON)**

```json
{
  "imageUrl": "https://example-bucket.s3.amazonaws.com/avatars/jordan-lee.png"
}
```

**Abgekürzte Antwort**

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee",
      "avatarUrl": "https://example.com/avatars/48213.png"
    }
  }
}
```

**Überprüfen Sie das Ergebnis:** Bestätigen Sie `data.attributes.avatarUrl`, und rufen Sie dann `GET /user` an. Der `avatarUrl`-Wert in der Antwort ist die URL, die Learning Manager zurückgibt. Es muss nicht mit `imageUrl` übereinstimmen, das Sie gesendet haben.

## Endpunkt 27

**DELETE /avatar**

Entfernen Sie den Avatar des angemeldeten Teilnehmers. Der Vorgang wirkt sich auf den Teilnehmer aus, der Eigentümer des Tokens ist. Der Pfad enthält keine Benutzer-ID.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Teilnehmer:write | 15 U/min |
| Administration | Nicht unterstützt | Nicht zutreffend |

### Parameter

Keine Parameter für Pfade, Abfragen oder Textkörper.

### Ergebnis

**Erfolg:** HTTP 200 mit `user` Ressource des Teilnehmers (`data.type` ist `user`). Der Dienst löscht die Avatar-URL. Lesen Sie danach `GET /user`, und bestätigen Sie, dass `avatarUrl` leer ist, bevor Sie die Schnittstelle aktualisieren. Wenn der Benutzer nicht gefunden werden kann, gibt die Anforderung HTTP 400 mit der Meldung `User doesn't exist` zurück.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Schicken Sie keine Leiche. Überprüfen Sie, ob das Token dem Teilnehmer gehört, dessen Avatar Sie entfernen möchten, und ob es `learner:write` enthält.
3. Keine Administrator- oder Autoreneinstellung ändert diesen Vorgang. Ein Administrator-Token kann den Avatar eines anderen Teilnehmers nicht über diesen Pfad entfernen.

### Beispiele

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/avatar
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Überprüfen Sie das Ergebnis:** Rufen Sie `GET /user` an, und bestätigen Sie, dass `data.attributes.avatarUrl` leer ist.

## Endpunkt 28

**GET /users/{id}/calendar**

Listen Sie die geplanten Sitzungen im Kalender eines Teilnehmers auf. Wählen Sie einen Monat, ein Quartal, ein Jahr mit einem Monat oder den aktuellen Monat aus. Standardmäßig enthält die Antwort nur die früheste Sitzung jedes Kurses. &quot;`filter.allSessions=true`&quot; so festgelegt, dass jede Sitzung empfangen wird.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Teilnehmer:read | 12 U/min |
| Administration | Nicht unterstützt | Nicht zutreffend |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `id` | Pfad/Zeichenfolge | Erforderlich | Teilnehmer | Die Benutzer-ID des Teilnehmers. Die ID des angemeldeten Teilnehmers aus `GET /user` verwenden |
| `include` | Abfrage/Zeichenfolge | Optional | Teilnehmer | Zusätzliche Ressourcen, die während jeder Sitzung verfügbar sind. Beziehungen: `course`, `containerLO`, `instructors`, `room` |
| `month` | Abfrage/Ganzzahl | Optional | Teilnehmer | Der anzuzeigende Monat, von 1 bis 12 |
| `year` | Abfrage/Ganzzahl | Optional | Teilnehmer | Das Jahr, das aufgeführt werden soll. `month` erforderlich. Das Fenster kann maximal 2 Jahre nach dem aktuellen Monat beginnen. |
| `quarter` | Abfrage/Ganzzahl | Optional | Teilnehmer | Das anzuzeigende Quartal, von 1 bis 4. Quartale folgen dem finanziellen Startdatum, das der Administrator für das Konto konfiguriert. Nicht mit `month` kombinieren |
| `currentMonthOnly` | query / boolean | Optional. `false` | Teilnehmer | `true` listet nur den aktuellen Monat auf. Nicht mit `month`, `year` oder `quarter` kombinieren |
| `filter.allSessions` | query / boolean | Optional. `false` | Teilnehmer | `true` gibt jede Sitzung zurück. `false` gibt nur die früheste Sitzung jedes Kurses zurück. |
| `filter.catalogIds` | Abfrage/Array | Optional | Teilnehmer | Durch Kommas getrennte Katalog-IDs. Beschränkt die Liste auf Kurse in den Katalogen, die der Teilnehmer sehen kann. Der Filter wird ignoriert, wenn die Liste den Standardkatalog des Kontos enthält |

### Fensterregeln und Validierung

- `month` ohne `year` verwendet das aktuelle Jahr, wenn der Monat der aktuelle Monat oder später (UTC) ist, und das nächste Jahr, wenn der Monat vor dem aktuellen Monat liegt.
- `year` ohne `month` gibt HTTP 400 mit der Meldung `Month must be provided when year is specified.` zurück.
- Ein Fenster, das mehr als 2 Jahre nach dem aktuellen Monat liegt, gibt HTTP 400 mit der Meldung `Requested date exceeds maximum allowed queryable duration. Maximum allowed is 2 years from current month.` zurück.
- `currentMonthOnly=true` mit `month`, `year` oder `quarter` gibt HTTP 400 mit der Meldung `currMonthOnly parameter cannot be used with month, year, or quarter parameters.` zurück.
- `month` gibt zusammen mit `quarter` HTTP 400 mit der Meldung `Both quarter and month field can not be set.` zurück.

Diese Validierungsfehler verwenden den Titel &quot;`Bad request. Check url, params and headers`&quot; mit der Meldung in &quot;`source.info`&quot;.

### Ergebnis

**Erfolg:** eine Liste von `userCalendar` Ressourcen, sortiert nach `dateStart`, wobei die früheste Sitzung zuerst stattfindet. Weitere Informationen zu den Feldern finden Sie unter [Kalendersitzung (`userCalendar`)](#calendar-session-usercalendar). Der Eintrag &quot;`id`&quot; ist ein undurchsichtiger Wert. sie nicht als Sitzungs-, Kurs- oder Registrierungs-ID verwenden. Lesen Sie &quot;`courseType`&quot;, &quot;`sessionName`&quot;, &quot;`dateStart`&quot; und &quot;`dateEnd`&quot; zur Anzeige. Verwenden Sie `enrolled` und `enrolledToCourseInstance`, um eine Sitzung in der eigenen Instanz des Teilnehmers von einer Sitzung einer anderen Instanz desselben Kurses zu unterscheiden.

- Sitzungen eines Kurses, der von einem Manager nominierte Registrierungen verwendet, werden nur für die Instanzen angezeigt, für die sich der Teilnehmer registriert hat.
- Ein leeres `data`-Array ist kein Beweis dafür, dass der Teilnehmer keine Sitzungen hat. Ein Fehler beim Lesen des Kalenders kann eine leere Liste zurückgeben, und das Fenster &quot;`filter.catalogIds`&quot; und die Registrierungen des Teilnehmers schränken auch das Ergebnis ein.
- Die Liste hat keine Paging-Parameter. Schränken Sie das Fenster ein, anstatt weitere Datensätze anzufordern.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Vergleichen Sie die Fensterparameter mit den obigen Regeln und senden Sie jeweils ein Fenster. Bitten Sie den Administrator, die Registrierungen und den Katalogzugriff des Teilnehmers sowie das finanzielle Startdatum des Kontos für die Quartale zu bestätigen.
3. Es ist keine Änderung des Autoreninhalts erforderlich, um ein Fenster zu korrigieren. Überprüfen Sie die Kurssitzungen beim Autor nur, wenn eine Sitzung, von der Sie erwarten, dass sie in der Registrierung des Teilnehmers fehlt.

### Beispiele

**Vor dem Testen:** Wählen Sie **Teilnehmer** aus und autorisieren Sie mit `learner:read`. Ersetzen Sie die Benutzer-ID durch die ID des angemeldeten Teilnehmers.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/calendar?month=11&year=2026&filter.allSessions=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/calendar?quarter=4&include=course
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/calendar?currentMonthOnly=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Abgekürzte Antwort**

```json
{
  "data": [
    {
      "id": "userCalendar_48213_90011",
      "type": "userCalendar",
      "attributes": {
        "courseName": "Workplace Safety Essentials",
        "courseInstanceName": "November Cohort",
        "courseType": "F2F",
        "sessionName": "Day 1: Equipment Safety",
        "dateStart": "2026-11-18T09:00:00.000Z",
        "dateEnd": "2026-11-18T12:00:00.000Z",
        "enrolled": true,
        "enrolledToCourseInstance": true,
        "location": "Room 4B",
        "month": 11,
        "quarter": 4
      },
      "relationships": {
        "course": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        }
      }
    }
  ]
}
```

**Überprüfen Sie das Ergebnis:** Lesen Sie `data[].attributes` für jede Sitzung. Lösen Sie die `course`-Verknüpfung nur auf, wenn Sie `include=course` angefordert haben. Entsprechen Sie `type` und `id` in `included`.

## Endpunkt 29

**GET /users/userNotifications/{id}**

Lesen Sie eine Benachrichtigung anhand ihrer ID. Verwenden Sie diese Option, um eine Benachrichtigung zu öffnen, die Sie in der Benachrichtigungsliste gefunden haben (Endpunkt 22).

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Teilnehmer:read | 15 U/min |
| Administration | Nicht unterstützt | Nicht zutreffend |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `id` | Pfad/Zeichenfolge | Erforderlich | Teilnehmer | Die von `GET /users/{userId}/userNotifications` zurückgegebene Benachrichtigungs-ID |
| `language` | Abfrage/Zeichenfolge | Optional. `"en_US"` | Teilnehmer | Sprache der Benachrichtigung. Zulässig: `en_US`, `de_DE`, `fr_FR`, `es_ES`, `zh_CN`, `it_IT`, `pt_BR`, `ja_JP` |

### Verhalten und Ergebnis

Der Pfad hat keine Benutzer-ID: Es ist `/users/userNotifications/{id}`. Verwenden Sie eine ID aus der Benachrichtigungsliste des angemeldeten Teilnehmers.

**Erfolg:** HTTP 200 mit einer `userNotification`-Ressource. Weitere Informationen zu den Feldern finden Sie unter [Benutzerbenachrichtigung (`userNotification`)](#user-notification-usernotification). Die Nachricht verwendet die gleichen `#idX`-, `#typeX`- und `#nameX`-Variablen wie die Liste, und `modelIds`, `modelTypes` und `modelNames` sind Attribute, keine Beziehungen. Diese GET markiert die Benachrichtigung nicht als gelesen und hat keinen `include`-Parameter. Eine unbekannte ID gibt HTTP 400 mit dem Code `OBJECT_DOESNT_EXIST` und der ID in `source.info` zurück.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Kopieren Sie die Benachrichtigungs-ID aus der Listenantwort und fügen Sie dem Pfad keine Benutzer-ID hinzu.
3. Bitten Sie den Administrator, die Ereigniszielgruppe zu überprüfen, wenn eine erwartete Benachrichtigung nicht vorhanden ist. Es ist keine Änderung des Autoreninhalts erforderlich.

### Beispiele

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/userNotifications/5403117?language=en_US
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Abgekürzte Antwort**

```json
{
  "data": {
    "id": "5403117",
    "type": "userNotification",
    "attributes": {
      "actionTaken": false,
      "channel": "course::adminEnrollment",
      "dateCreated": "2026-11-18T08:00:00.000Z",
      "message": "You have been enrolled in #name0.",
      "modelIds": ["course:77341"],
      "modelNames": ["Workplace Safety Essentials"],
      "modelTypes": ["learningObject"],
      "read": false
    }
  }
}
```

## Endpunkt 30

**PATCH /users/{userId}/userNotifications/{id}**

Legen Sie den Lesestatus einer Benachrichtigung fest und zeichnen Sie auf, ob der Teilnehmer die von der Benachrichtigung angeforderte Aktion ausgeführt hat.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Teilnehmer:write | 60 U/min |
| Administration | Nicht unterstützt | Nicht zutreffend |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `userId` | Pfad/Zeichenfolge | Erforderlich | Teilnehmer | Die Benutzer-ID des angemeldeten Teilnehmers |
| `id` | Pfad/Zeichenfolge | Erforderlich | Teilnehmer | Die von der Benachrichtigungsliste zurückgegebene Benachrichtigungs-ID |
| body | body / JSON:API-style-Objekt | Erforderlich | Teilnehmer | Der unten beschriebene `userNotification`-Text |

### Anforderungstext

| Eigenschaft | Anforderung/Validierung |
| --- | --- |
| `data.id` | Die Benachrichtigungs-ID |
| `data.type` | `userNotification` |
| `data.attributes.read` | Erforderlicher boolescher Wert. Ein Text ohne `read` wird mit HTTP 400 abgelehnt. |
| `data.attributes.actionTaken` | Optional: Boolescher Wert. `true` Datensätze, die der Teilnehmer die Aktion ausgeführt hat |
| `data.attributes.announcement` | Ignoriert. Verlassen Sie sich nicht auf diesen Vorgang, um Ankündigungsdaten zu ändern |

Senden Sie nur `read` und bei Bedarf `actionTaken`. Die anderen Benachrichtigungsattribute, die ein Lesevorgang zurückgibt, werden nicht bearbeitet.

### Ergebnis und Fehler

**Erfolg:** HTTP 204 mit einem leeren Textkörper (die API-Referenzliste enthält 200). Analysieren Sie keinen JSON-Text und lesen Sie die Benachrichtigung erneut (Endpunkt 29), um den neuen Status zu bestätigen.

**Fehler:** a `userId`, der nicht der angemeldete Teilnehmer ist, gibt HTTP 401 mit dem Titel `Unauthorized Access` und der Nachricht `Logged in user is not same as requested user!` zurück. Eine unbekannte Benachrichtigungs-ID gibt HTTP 400 mit dem Code `OBJECT_DOESNT_EXIST` zurück.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Verwenden Sie `GET /user`, um die ID des angemeldeten Teilnehmers zu bestätigen, und verwenden Sie sie im Pfad. Ein Administrator-Token ändert die Benachrichtigung eines anderen Teilnehmers nicht.
3. Senden Sie `Content-Type: application/vnd.api+json;charset=UTF-8` mit einem Textkörper, der `data.attributes.read` enthält. Keine Administrator- oder Autoreneinstellung ändert diesen Vorgang.

### Beispiele

**Vor dem Testen:** Wählen Sie **Teilnehmer** aus und autorisieren Sie mit `learner:write`. Verwenden Sie eine Benachrichtigungs-ID aus Ihrer eigenen Benachrichtigungsliste.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213/userNotifications/5403117
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Beispielanforderungstext (JSON)**

```json
{
  "data": {
    "id": "5403117",
    "type": "userNotification",
    "attributes": {
      "read": true,
      "actionTaken": false
    }
  }
}
```

**Ergebnis überprüfen:** Eine erfolgreiche Antwort ist leer. Lesen Sie `GET /users/userNotifications/5403117`, und überprüfen Sie `read` und `actionTaken`.

## Endpunkt 31

**PUT /users/{userId}/userNotificationsMarkRead**

Mehrere Benachrichtigungen in einer Anforderung als gelesen markieren.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Teilnehmer:write | 5 U/min |
| Administration | Nicht unterstützt | Nicht zutreffend |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `userId` | Pfad/Zeichenfolge | Erforderlich | Teilnehmer | Die Benutzer-ID des angemeldeten Teilnehmers. Die ID eines anderen Benutzers gibt `USER_MISMATCH` zurück (HTTP 400). |
| body | body / JSON-Array | Erforderlich | Teilnehmer | Die Benachrichtigungs-IDs, die als gelesen markiert werden sollen |

### Anforderungstext

Senden Sie ein JSON-Array von Benachrichtigungs-ID-Zeichenfolgen. Dieser Vorgang verwendet kein `data`-Objekt und verwendet einen anderen Inhaltstyp als die anderen Schreibvorgänge in diesem Handbuch:

```http
Content-Type: application/json;charset=UTF-8
```

Die Referenzliste enthält 5 U/min, die niedrigste Rate unter den Benachrichtigungsvorgängen. Markieren Sie daher einen Stapel von IDs in einer Anforderung, anstatt eine Anforderung für jede ID zu senden. Senden Sie IDs, die Ihre Anwendung von der Benachrichtigungsliste des Teilnehmers gelesen hat.

### Ergebnis und Fehler

**Erfolg:** HTTP 204 mit einem leeren Textkörper (die API-Referenzliste enthält 200). Analysieren Sie keinen JSON-Körper. Lesen Sie die Benachrichtigungsliste mit `read=false`, um zu bestätigen, welche Benachrichtigungen noch ungelesen sind.

**Fehler:** a `userId`, der nicht der angemeldete Teilnehmer ist, gibt HTTP 400 mit dem Titel `User mismatch` zurück.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Überprüfen Sie, ob es sich bei dem Body um ein einfaches JSON-Array handelt und ob `Content-Type` `application/json;charset=UTF-8` und nicht der JSON:API-Medientyp ist.
3. Keine Administrator- oder Autoreneinstellung ändert diesen Vorgang. Verwenden Sie `GET /user`, um die ID des angemeldeten Teilnehmers zu bestätigen.

### Beispiele

**Vor dem Testen:** Wählen Sie **Teilnehmer** aus und autorisieren Sie mit `learner:write`. Ersetzen Sie die IDs durch Benachrichtigungs-IDs aus Ihrer eigenen Liste.

```http
PUT https://learningmanager.adobe.com/primeapi/v2/users/48213/userNotificationsMarkRead
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/json;charset=UTF-8
```

**Beispielanforderungstext (JSON)**

```json
["5403117", "5403118"]
```

**Ergebnis überprüfen:** Eine erfolgreiche Antwort ist leer. Listen Sie die Benachrichtigungen mit `read=false` auf, und bestätigen Sie, dass die IDs nicht mehr zurückgegeben werden.

## Endpunkt 32

**GET /userSettings**

Lesen Sie die Einstellungen des angemeldeten Teilnehmers. Dieser Vorgang gibt eine Einstellungsgruppe zurück: die Einstellungen für die Do-Not-Stör-E-Mail (DND).

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Teilnehmer:read | 15 U/min |
| Administration | Nicht unterstützt | Nicht zutreffend |

### Parameter

Keine Parameter für Pfade, Abfragen oder Textkörper. Durch den Vorgang wird der angemeldete Teilnehmer behoben.

### Ergebnis

**Erfolg:** HTTP 200 mit einer `userSetting`-Ressource. Weitere Informationen zu den Feldern finden Sie unter [Benutzereinstellung (`userSetting`)](#user-setting-usersetting). Lesen Sie `data.id` (die Benutzer-ID des Teilnehmers gefolgt von `_setting`) und `data.attributes.dndSetting`. Jeder DND-Wert ist ein boolescher Wert. `true` blockiert diese Art von E-Mail.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Überprüfen Sie, ob das Token ein Teilnehmertoken mit `learner:read` ist. Ein Administrator-Token kann die Einstellungen eines Teilnehmers nicht über diesen Pfad lesen.
3. Keine Administrator- oder Autoreneinstellung ändert diesen Vorgang.

### Beispiele

```http
GET https://learningmanager.adobe.com/primeapi/v2/userSettings
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Abgekürzte Antwort**

```json
{
  "data": {
    "id": "48213_setting",
    "type": "userSetting",
    "attributes": {
      "type": "dnd",
      "dndSetting": {
        "blockDirectEmail": false,
        "blockDirectReportsEmail": false,
        "blockEscalationEmailToMgr": false,
        "blockSkipLevelReportsEmail": false
      }
    }
  }
}
```

## Endpunkt 33

**PATCH /userSettings**

Ändern Sie die Einstellungen der DND-E-Mail-Adresse (do-not-interferb) des angemeldeten Teilnehmers. Die Aktualisierung ist teilweise: Nur die von Ihnen gesendeten Einstellungen ändern sich.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Teilnehmer:write | 15 U/min |
| Administration | Nicht unterstützt | Nicht zutreffend |

### Parameter

Keine Pfad- oder Abfrageparameter; senden Sie den JSON:API-style-Textkörper unten.

### Anforderungstext

| Eigenschaft | Anforderung/Validierung |
| --- | --- |
| `data.id` | Erforderlich. Die `id`, die `GET /userSettings` zurückgibt: die Benutzer-ID des angemeldeten Teilnehmers gefolgt von `_setting`. Ein fehlender `id`-Wert gibt HTTP 400 mit dem Titel `Data object missing` und der Meldung `userSetting id not found` zurück. `id` für einen anderen Benutzer gibt `USER_MISMATCH` zurück. |
| `data.type` | `userSetting` |
| `data.attributes.type` | `dnd` |
| `data.attributes.dndSetting` | Erforderliches Objekt. Senden Sie mindestens eines von `blockDirectEmail`, `blockDirectReportsEmail`, `blockEscalationEmailToMgr` und `blockSkipLevelReportsEmail` als booleschen Wert. Nur die gesendeten Werte ändern sich |

Ein Text ohne unterstützten DND-Wert wird mit HTTP 400, dem Titel `Bad request. Check url, params and headers` und der Nachricht `Either some of the DND settings are not allowed or request payload not provided` abgelehnt.

### Ergebnis

**Erfolg:** HTTP 200 mit der aktualisierten `userSetting`-Ressource. Lesen Sie `data.attributes.dndSetting`, um die Werte zu bestätigen.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Lesen Sie `GET /userSettings`, und kopieren Sie `data.id` in den Text. Senden Sie boolesche Elemente als `true` oder `false`, nicht als Zeichenfolgen.
3. Keine Administrator- oder Autoreneinstellung ändert diesen Vorgang. Ein Administratortoken kann die Einstellungen eines Teilnehmers nicht über diesen Pfad ändern.

### Beispiele

**Vor dem Testen:** Wählen Sie **Teilnehmer** aus und autorisieren Sie mit `learner:write`. Verwenden Sie die `id` aus Ihrer eigenen `GET /userSettings`-Antwort.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/userSettings
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Beispielanforderungstext (JSON)**

```json
{
  "data": {
    "id": "48213_setting",
    "type": "userSetting",
    "attributes": {
      "type": "dnd",
      "dndSetting": {
        "blockDirectEmail": true
      }
    }
  }
}
```

**Überprüfen Sie das Ergebnis:** Lesen Sie die Antwort, oder rufen Sie `GET /userSettings` an, und bestätigen Sie, dass `blockDirectEmail` `true` ist und die anderen Werte unverändert bleiben.

## Endpunkt 34

**GET /loResourceGrades/{id}**

Lesen Sie ein Ergebnis auf Modulebene für den angemeldeten Teilnehmer: die Zeit, die für eine Lernobjektressource (ein Modul) in einer Registrierung aufgewendet wurde, den Status des Bestehens, den Fortschritt und die Punktzahl.

| Kontext | Berechtigungen | Angebotssatz |
| --- | --- | --- |
| Teilnehmer | Teilnehmer:read | 15 U/min |
| Administration | Nicht unterstützt | Nicht zutreffend |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `id` | Pfad/Zeichenfolge | Erforderlich | Teilnehmer | Eine `learningObjectResourceGrade`-ID. Lesen Sie es aus `data.relationships.loResourceGrades.data[]` von `GET /enrollments/{id}?include=loResourceGrades` (der Teilnehmerregistrierungsvorgang im Lernobjekthandbuch). Verwenden Sie die ID genau wie zurückgegeben |

### Verhalten und Ergebnis

**Erfolg:** HTTP 200 mit einer `learningObjectResourceGrade`-Ressource. Die Felder finden Sie unter [Ressourcengrade (`learningObjectResourceGrade`)](#resource-grade-learningobjectresourcegrade). Folgen Sie `relationships.loResource`, um das Modul zu identifizieren. Erstellen Sie keine Entgeltgruppen-ID aus anderen IDs und teilen Sie sie nicht auf, um das zugehörige Modul zu finden. Eine Stufe, die zu einem anderen Benutzer gehört, gibt HTTP 400 mit dem Titel `User mismatch` und der Meldung `Requested grade for another user!` zurück. Dieser Vorgang hat keinen `include`-Parameter und ist wie folgt lesbar: Der Schreibvorgang in Endpunkt 21 mit Administratorgrad ist ein anderer Vorgang.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Lesen Sie die Registrierung des Teilnehmers für `include=loResourceGrades` erneut und kopieren Sie die Kursstufen-ID aus demselben Teilnehmertoken.
3. Bitten Sie den Administrator, die Registrierung des Teilnehmers für die beabsichtigte Instanz zu bestätigen. Bitten Sie den Autor, das Modul nur zu überprüfen, wenn die Registrierung für ein Modul, das Sie erwarten, keine Note hat.

### Beispiele

**Vor dem Testen:** Wählen Sie **Teilnehmer** aus und autorisieren Sie mit `learner:read`. Ersetzen Sie den Platzhalter durch eine Noten-ID, die die Registrierung des Teilnehmers zurückgegeben hat.

```http
GET https://learningmanager.adobe.com/primeapi/v2/loResourceGrades/<grade-id-from-enrollment>
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Abgekürzte Antwort**

```json
{
  "data": {
    "id": "<grade-id-from-enrollment>",
    "type": "learningObjectResourceGrade",
    "attributes": {
      "completed": true,
      "dateCompleted": "2026-11-20T10:15:00.000Z",
      "dateStarted": "2026-11-18T09:05:00.000Z",
      "duration": 2700,
      "hasPassed": true,
      "highestScore": 90,
      "maxScore": 100,
      "progressPercent": 100,
      "score": 90
    }
  }
}
```

## Fehlerbehebung

Überprüfen Sie den Antwortstatus und die Fehlerinformationen, die mit der Anforderung zurückgegeben wurden. Fehlerdetails werden möglicherweise in `code`, `title`, `source.info` oder `meta` angezeigt. Nicht jede Antwort enthält dieselben Felder. Ordnen Sie die Nachricht den folgenden Schritten zu.

Bei Anfragevalidierungsfehlern wird in der Regel HTTP 400 und bei API-Rollenprüfungen HTTP 401 verwendet. Dienstfehler können andere Status zurückgeben, einschließlich HTTP 503. nicht alle 5xx als eine Nur-Gateway-Antwort klassifizieren. Inspect zeigt den aktuellen HTTP-Status und die verfügbaren Fehlerfelder an.

**Wichtig:** Korrigieren Sie identifizierbare Validierungsfehler, bevor Sie es erneut versuchen. Eine generische HTTP 400 identifiziert die Ursache nicht für sich selbst. Überprüfen Sie die Nachricht und die Zielkonfiguration, anstatt davon auszugehen, dass jeder dieser Fehler dauerhaft ist. Wiederholen Sie keine Punkte-, Abstufungs-, Zurücksetzungs- oder Registrierungsänderungen, ohne das vorherige Ergebnis zu überprüfen.

### Zugriffstoken- oder Anmeldeproblem (`UNAUTHORIZED_ACCESS`, HTTP 401)

1. Überprüfen Sie, ob die Anforderung `Authorization: Bearer <access-token>` enthält und ob das Token zum richtigen regionalen Konto gehört. Aktualisieren Sie ein abgelaufenes Token über den unterstützten OAuth-Flow.
2. Ein Token, dessen gewährte Berechtigungen nicht mit der vom Endpunkt benötigten Rolle übereinstimmen, wird ebenfalls mit HTTP 401 abgelehnt. Bitten Sie den **Integrationsadministrator**, **Anwendungen** zu öffnen, wählen Sie die Anwendung aus und überprüfen Sie die Teilnehmer- oder Administratorberechtigungen. Bitten Sie den **Administrator** zu bestätigen, dass die Person, die die Anwendung autorisiert, über die erforderliche Rolle und ein aktives Konto verfügt.
3. Rufen Sie `GET /user` mit dem Token an, um den angemeldeten Benutzer zu bestätigen, bevor Sie die ursprüngliche Anforderung wiederholen. Ein Autor muss Kursinhalte nicht ändern, um ein Token-Problem zu beheben.

### Die Anwendung darf diesen Vorgang nicht verwenden (HTTP 401 oder HTTP 403).

1. Überprüfen Sie die Berechtigungstabelle für den Endpunkt. Ein Teilnehmertoken wird nicht zu einem Administratortoken, wenn Sie eine Benutzer-ID in der URL ändern.
2. Bitten Sie den **Integrationsadministrator**, die Anwendungsberechtigungen in **Anwendungen** zu überprüfen. Bitten Sie den **Administrator**, die beabsichtigte Benutzerrolle in **Benutzer** und den für diese Integration genehmigten Zugriff zu bestätigen.
3. Verwenden Sie einen unterstützten Vorgang für diese Rolle. Erteilen Sie nicht breiteren Teilnehmern Zugriff, um eine Endpunktbeschränkung einfach zu umgehen.

### Der Datensatz ist nicht verfügbar (`OBJECT_DOESNT_EXIST`, HTTP 400).

1. Überprüfen Sie den Host und das Konto der Region und kopieren Sie die ID aus einer Antwort auf eine autorisierte Liste. Verwenden Sie die vollständige ID und den richtigen Ressourcentyp. Ein fehlender oder ausgeblendeter Datensatz gibt HTTP 400 zurück, nicht HTTP 404.
2. Bitten Sie den **Administrator** zu bestätigen, dass der Benutzer oder das Element im Konto vorhanden ist und der Teilnehmer den gewünschten Zugriff hat.
3. Bitten Sie den **Autor** zu bestätigen, dass der Inhalt veröffentlicht wurde und die gewünschte Instanz verfügbar ist. Wenn der Datensatz absichtlich gelöscht, eingestellt oder nicht für diesen Teilnehmer freigegeben wird, verwenden Sie den entsprechenden verfügbaren Datensatz, anstatt dieselbe ID erneut zu versuchen.

### Der Benutzer und der Datensatz stimmen nicht überein (`USER_MISMATCH`, `INCORRECT_FIELD_VALUE` oder eine Besitzmeldung).

1. Verwenden Sie `GET /user`, um den aktuellen Anrufer zu identifizieren. Für den Selbstzugriff nur für Teilnehmer verwenden Sie diese Benutzer-ID. Bestätigen Sie bei einer Administratoranfrage, dass die Registrierung, das Abzeichen oder der Kenntnisdatensatz dem Benutzer in der URL gehört.
2. Bitten Sie den **Administrator**, den gewünschten Teilnehmer für **Benutzer** und gegebenenfalls die Registrierung oder Leistung dieses Teilnehmers zu bestätigen. Kopieren Sie Datensatz-IDs von der entsprechenden benutzerspezifischen Lese-API, anstatt sie zu erstellen.
3. Korrigieren Sie das Benutzer-/Datensatzpaar und versuchen Sie es erneut. Verwenden Sie für den Benachrichtigungsendpunkt die ID des aktuellen Aufrufers auch mit einem Administratortoken. Eine Autoren- oder Benutzeroberflächenrollenänderung kann diese Endpunkteinschränkung nicht entfernen.

### Erforderliche Informationen fehlen (`DATA_OBJECT_MISSING`, `FILED_MISSING`, `MISSING_PARAM` oder fehlender Parameter)

1. Vergleichen Sie die Anforderung mit dem Endpunktbeispiel. Geben Sie die erforderlichen Pfad-/Abfragewerte und die richtige Textkörperstruktur an. Einige Schreibvorgänge verwenden ein `data`-Objekt. Punkttransaktionen verwenden ein flaches JSON-Objekt.
2. Wenn ein Benutzerfeld fehlt, bitten Sie den **Administrator**, die erforderlichen Profil- und Aktivfeldinformationen für dieses Konto zu überprüfen. Wenn Informationen zu Kursen oder Instanzen fehlen, bitten Sie den **Autor** oder **Administrator**, den gewünschten Inhalt und die Instanz zu bestätigen.
3. Korrigierte Anforderung senden. Das Ändern einer UI-Einstellung ist nicht erforderlich, wenn das Problem einfach ein nicht angegebener Parameter oder ein nicht angegebenes Textfeld ist.

### Wert oder Datentyp nicht akzeptiert (`FIELD_TYPE_INCORRECT`, `INCORRECT_FIELD_VALUE` oder HTTP 400)

1. Überprüfen Sie den Feldnamen, die Groß-/Kleinschreibung, die zulässigen Werte und den JSON-Typ in der Endpunkttabelle. Senden Sie eine Zahl als Zahl, einen booleschen Wert wie `true` oder `false` und IDs als Zeichenfolgen.
2. Wenn der Wert aus der Kontokonfiguration stammt, bitten Sie den **Administrator**, den Feldnamen und die zulässigen Auswahlmöglichkeiten zu bestätigen. Wenn er sich auf einen Kurs, ein Modul, eine Qualifikation oder eine Instanz bezieht, bitten Sie den **Autor** zu überprüfen, ob das Element wie vorgesehen konfiguriert ist.
3. Rufen Sie neue IDs über die entsprechende Lese-API ab und versuchen Sie es erneut, sobald die Anforderung korrigiert wurde. Ändern Sie keine Einstellungen für nicht zugehörige Konten, damit ein ungültiger Wert übergeben wird.

### Ein Pfad für verwandte Informationen ist nicht verfügbar (`MODEL_PATH_DOESNT_EXIST`).

1. Entfernen Sie `include`, und bestätigen Sie, dass der einfache Aufruf erfolgreich ist. Überprüfen Sie, ob der Endpunkt und die Rolle `include` unterstützen.
2. Verwenden Sie die Antwortbeziehungen und das Modell in der Swagger-API-Referenz, um jeweils eine Beziehung hinzuzufügen. Verwenden Sie nur Beziehungsnamen, nicht `data`, `included`, Attributnamen oder IDs.
3. Wenn der Pfad gültig ist, aber ein zugehöriger Wert leer ist, bitten Sie den **Autor**, die entsprechende Kenntnis, das Abzeichen, die Instanz oder die Inhaltszuordnung zu überprüfen. Bitten Sie den **Administrator**, den Zugriff zu überprüfen. Durch eine Konfigurationsänderung kann ein nicht unterstützter Beziehungsname nicht gültig gemacht werden.

### Ein Include-Pfad ist zu lang (`TOO_LONG_MODEL_PATH`).

1. Zählen Sie die durch Punkte getrennten Beziehungsnamen in jedem durch Kommas getrennten Include-Pfad. Positionieren Sie jeden Pfad innerhalb von sieben Segmenten.
2. Teilen Sie eine lange Anforderung in ein kleineres Include und einen separat unterstützten Detailaufruf auf. Behalten Sie das Konto und die Benutzerberechtigungen bei.
3. Für die Pfadlänge ist keine Änderung der Benutzeroberfläche für Administratoren oder Autoren erforderlich. Bestätigen Sie den Zugriff separat, wenn die kürzere Anforderung das zugehörige Element immer noch nicht abrufen kann.

### Es wurden zu viele IDs angegeben (`BAD_REQUEST`; message: Die maximale Anzahl der IDs, die gleichzeitig übergeben werden können, beträgt 10).

1. Zählen Sie die übermittelten IDs, einschließlich Duplikate. Belassen Sie jede Anforderung auf maximal 10 IDs und verwenden Sie das exakte Listenformat, das vom Endpunkt erforderlich ist.
2. Entfernen Sie leere Einträge, Klammern oder Anführungszeichen aus kommagetrennten Abfragelisten. Behalten Sie die tatsächlichen JSON-Arrays nur dort bei, wo der Anforderungstext sie erwartet.
3. Größere Lookups in Stapeln aufteilen. Keine Administrator- oder Autoreneinstellung erhöht dieses Anforderungslimit.

### Die angeforderte Seitengröße ist zu groß (`PAGE_LIMIT_OVER_MAX`).

1. Legen Sie `page[limit]=10` fest und wiederholen Sie den Vorgang. Jede Anforderung mit `include` ist auf 10 Datensätze pro Seite beschränkt.
2. Behalten Sie beim Lesen nachfolgender Seiten die Rolle, die Filter und die unterstützten Fortsetzungswerte bei. Überprüfen Sie die Swagger-API-Referenz, bevor Sie eine größere Seite ohne `include` verwenden.
3. Es müssen keine Inhaltseinstellungen von einem Administrator oder Autor geändert werden.

### Ein ausgewähltes Feld wird nicht erkannt (`INCORRECT_FIELD_KEY` oder `INCORRECT_FIELD_VALUE`).

1. Überprüfen Sie `fields[resourceType]` und die ausgewählten Feldnamen in der Swagger-API-Referenz. Ein Attribut wird aus &quot;`attributes`&quot; gelesen. Es handelt sich nicht automatisch um eine `include`-Beziehung.
2. Wenn Sie mit benutzerdefinierten Benutzerfeldern arbeiten, bitten Sie den **Administrator**, die genauen Namen und zulässigen Werte zu bestätigen. Wenn Kamera bewogen Inhalte fehlen, bitten Sie den **Autor**, den Spracheintrag für den Kurs oder das Lernprogramm zu überprüfen.
3. Korrigieren Sie die Auswahl oder entfernen Sie sie, um die Standardantwort zu überprüfen. Ein Rechtschreib- oder Ressourcentypfehler muss in der Anforderung behoben werden, nicht indem die Berechtigungen eines Teilnehmers geändert werden.

### Die ausgewählte Sortierreihenfolge wird nicht unterstützt (`INCORRECT_SORT_FIELD` oder `SORT_FIELD_NOT_SUPPORTED`)

1. Verwenden Sie einen der Sortierwerte, die für den Endpunkt und die Rolle aufgeführt sind. Gehen Sie nicht davon aus, dass jede Sortierung ein führendes Minuszeichen unterstützt.
2. Bitten Sie den **Administrator**, die Registrierung des Teilnehmers und den **Autor** zu überprüfen, ob die relevanten Instanzdaten nur dann vorliegen, wenn die erwarteten Daten fehlen. Eine Sortierung, die nicht für den Endpunkt aufgelistet ist, kann nicht durch eine Änderung der Benutzeroberfläche aktiviert werden.
3. Wählen Sie eine andere unterstützte Sortierung aus. Wenn Sie einen Kurstermin ändern, wird keine Sortierung aktiviert, die für diesen Endpunkt oder diese Rolle nicht verfügbar ist. In &quot;`/users`&quot; und der Gruppenmitgliedsliste wird die Sortierung &quot;`name`&quot; abgelehnt, es sei denn, die Legacy-Namenssortierung ist für das Konto aktiviert.

### Filter können nicht kombiniert werden (`INCORRECT_FILTER`, `FILED_UNEXPECTED` oder `BAD_REQUEST`).

1. Beginnen Sie mit dem einfachen Aufruf und fügen Sie Filter nacheinander hinzu. Befolgen Sie die Endpunktregeln für IDs, Gamification und Typen von Kenntnisinteressen.
2. Bitten Sie den **Administrator**, die vom Filter verwendeten Kontowerte zu überprüfen, z. B. Benutzergruppen oder Gamification-Einstellungen.
3. Verwenden Sie separate Anforderungen für inkompatible Auswahlen. Mit einer UI-Einstellung kann keine nicht unterstützte Filterkombination gültig gemacht werden.

### Der Anforderungstext, die Methode oder die Header sind falsch (HTTP 400; Andere HTTP-Status können ebenfalls auftreten)

HTTP 400 kann `Method Not Supported`, `Unsupported Media Types`, `Missing Parameter` oder `Invalid format supplied for attributes/body, please check your input payload` verwenden. Korrigieren Sie die Anforderung entsprechend dem zurückgegebenen Titel und den Informationen.

1. Überprüfen Sie die HTTP-Methode, die URL, den `Accept`-Header und das Anforderungsbeispiel des Endpunkts. Verwenden Sie für einen JSON-Textkörper den erforderlichen Inhaltstyp und die gültige JSON.
2. Verschieben Sie keine Abfrageparameter in einen JSON-Haupttext, und fügen Sie einem Vorgang mit flachem Haupttext keinen `data`-Wrapper hinzu. Überprüfen Sie die erforderlichen Beziehungstypen und die Pfad-/Körper-IDs.
3. Es sind keine Änderungen am Inhalt des Autors oder Administrators erforderlich. Bitten Sie den **Integrationsadministrator**, einen Proxy oder eine Middleware nur dann zu überprüfen, wenn die Methode, die Header oder der Body neu geschrieben werden.

### Anforderungen sind eingeschränkt (HTTP 429)

1. Halten Sie Anforderungen an, und folgen Sie `Retry-After`, wenn sie zurückgegeben werden. Überprüfen Sie, ob das Endpunktlimit pro Minute oder Stunde beträgt.
2. Bitten Sie den **Integrationsadministrator**, parallele Aufträge, wiederholte Abfragen und andere Anwendungen, die dasselbe Konto verwenden, zu überprüfen. Reduzieren Sie parallele Anforderungen und verwenden Sie Paging oder Stapel innerhalb der unterstützten Grenzen.
3. Wiederholen Sie den Vorgang mit einer begrenzten Verzögerung. Ein Autor muss die Lerninhalte nicht ändern. Bei einem Schreibvorgang mit einem unsicheren Ergebnis überprüfen Sie das Ergebnis, bevor Sie es erneut senden.

### Die Anforderung konnte nicht abgeschlossen werden (`ERROR_OTHER`, `ERROR_INTERNAL`, `CREATION_FAILED` oder HTTP 5xx).

1. Notieren Sie den Antwortstatus, die Fehlermeldung und jede beliebige Anforderungs-ID. Entfernen Sie Token, Geheimnisse, signierte URLs und persönliche Daten, bevor Sie die Diagnose freigeben.
2. Bei einer HTTP 5xx-Antwort oder einem unbekannten Ergebnis nach einem Timeout überprüfen Sie, ob die Änderung des Benutzers, der Registrierung, des Grades, des Resets oder der Punkte bereits wirksam wurde, bevor Sie sie wiederholen. Ein HTTP 400 mit einem generischen Fehlernamen allein identifiziert die Ursache nicht. Korrigieren Sie bekannte Validierungsfehler vor einem erneuten Versuch. Beispiele sind das Löschen eines unbekannten Benutzers (&quot;Benutzer konnte nicht gefunden werden.&quot;). und eine Anforderung für die Modulstufe, deren Teilnehmer sich vom Pfadbenutzer unterscheidet. Korrigieren Sie die Anforderung, anstatt sie unverändert zu wiederholen.
3. Bitten Sie den **Administrator**, den Zieldatensatz zu überprüfen, und den **Autor**, den zugehörigen Inhalt zu überprüfen, wenn die Meldung ein Inhaltsproblem identifiziert. Wenn das Problem weiterhin besteht, wenden Sie sich mit der geschwärzten Anfrage und Antwort an den Adobe Learning Manager-Support.

### Ein Benutzer ist bereits vorhanden oder erforderliche Profilwerte sind ungültig (`ERROR_GENERIC`).

1. Überprüfen Sie die E-Mail, `userUniqueId` und die erforderlichen benutzerdefinierten Felder. Die Meldung &quot;Es ist bereits eine E-Mail-ID oder UUID vorhanden oder es sind ungültige Zeichen in aktiven Feldern vorhanden.&quot; bezieht sich auf eine doppelte E-Mail, eine doppelte eindeutige ID und ungültige Zeichen in aktiven Feldern. Versuchen Sie die Erstellung nicht mit einer anderen Rechtschreibung, um eine vorhandene Identität zu umgehen.
2. Bitten Sie den **Administrator**, **Benutzer > Intern** und **Benutzer > Extern** zu suchen, das entsprechende Profil zu überprüfen und die korrekten Werte für aktive Felder zu bestätigen. Stimmen Sie sich mit dem Eigentümer der Personalabteilung, des Verzeichnisses, der CSV-Datei oder der Verbindung ab, wenn das System das Profil verwaltet.
3. Verwenden Sie bei Bedarf den vorhandenen Benutzer und ein unterstütztes Update. Ein Autor muss die Kursinhalte nicht ändern. Überprüfen Sie nach einem Timeout, ob der Benutzer erstellt wurde, bevor Sie eine weitere Erstellungsanforderung senden.

### Eine Profilaktualisierung wird abgelehnt oder eine Änderung ist nicht sichtbar.

1. Entspricht `data.id` der URL-Benutzer-ID und sendet nur Felder, die für den Anrufer unterstützt werden. Ein Teilnehmer kann seine unterstützten Einstellungen aktualisieren, nicht jedes Feld, das in einem Profil zurückgegeben wird, und die Admin-PATCH ändert einen anderen Feldsatz (siehe Endpunkt 8).
2. Bitten Sie den **Administrator**, die Ansicht **Profil bearbeiten** des Benutzers zu öffnen und die gewünschten Werte, den aktuellen Kontostatus, die erforderlichen aktiven Felder und das System zu überprüfen, das Eigentümer dieser Details ist. PATCH ändert nie den Benutzerstatus. Ein `state`-Wert im Haupttext wird ignoriert.
3. Lesen Sie das Profil nach der Verarbeitung erneut. Wenn durch eine Upstream-Integration ein früherer Wert wiederhergestellt wird, beheben Sie den Dateneigentumskonflikt. Für ein Benutzerprofilfeld oder einen Berechtigungsfehler ist keine Änderung des Autors erforderlich.

### Eine Registrierungsanforderung wird blockiert

1. Bestätigen Sie den Zielbenutzer, schließen Sie &quot;`loId`&quot; ab und stimmen Sie &quot;`loInstanceId`&quot; zu. Für diese Benutzerregistrierungsvorgänge ist Administratorzugriff erforderlich. Die Erstellung verwendet Abfrageparameter, keinen JSON-Text.
2. Bitten Sie den **Administrator**, die Registrierung des Teilnehmers für den beabsichtigten Kurs oder die Lernprogramminstanz zu überprüfen und alle in der Antwort angegebenen Lizenz-, Fristablauf-, Genehmigungs- oder Kontoeinschränkungen zu überprüfen.
3. Bitten Sie den **Autor**, die Veröffentlichung, die Instanzkonfiguration, den Registrierungstyp und die Voraussetzungen zu überprüfen. Wiederholen Sie den unterstützten Arbeitsablauf, nachdem die beabsichtigte Konfiguration bestätigt wurde. Die PATCH für die Registrierung als Arbeitshilfe und die Registrierung als Nicht-Kurse werden durch Ändern der Benutzeroberflächeneinstellungen nicht aktiviert.

### Die Aktualisierung des Kurszugriffsdatums schlägt fehl

1. Verwenden Sie die gleiche Registrierungs-ID in der URL und im Textkörper. Geben Sie `attributes.lastAccessDate` als gültigen ISO 8601-Zeitstempel spätestens `2038-01-19T03:14:07.000Z` an.
2. Bitten Sie den **Administrator**, die Kursregistrierung des Teilnehmers und das Enddatum des beabsichtigten Inhaltszugriffs zu bestätigen. Dies ist kein Zeitstempel der letzten Anzeige oder eine allgemeine Abschlussaktualisierung.
3. Korrigieren Sie das Datum oder das Ziel in der Anforderung und lesen Sie die Registrierung zurück. Ein Autor muss Kursinhalte nicht ändern, um ein fehlerhaft formatiertes Datum oder einen nicht unterstützten Lernobjekttyp zu korrigieren.

### Ein Zurücksetzen des Moduls wird abgelehnt

1. Verwenden Sie einen Kurs und dessen aktuellen `loResourceId`. Verwenden Sie in einer Teilnehmeranforderung die eigene ID des Anrufers (andernfalls `BAD_REQUEST` &quot;Ungültige Benutzer-ID&quot;) und geben Sie `i_qp_reset`, `i_qp_started_time` in Epochsekunden und `close` an. Bei einer Administratoranforderung verweisen die Fehlernamen `UNENROLLED_COURSE`, `COURSE_MODULE_MISMATCH` und `MODULE_RESET_NON_EXCLUSIVE_COURSE` auf die fehlende Registrierung, ein Modul, das nicht in der aktuellen Modulliste des Kurses enthalten ist, und einen Kurs, der zu einem Lernprogramm oder einer Zertifizierung gehört.
2. Bitten Sie den **Administrator** zu bestätigen, dass der Teilnehmer registriert ist, dass das ausgewählte Modul zu dieser Kursinstanz gehört und dass die Zurücksetzaktion für diese Registrierung verfügbar ist. Überprüfen Sie, ob der Kurs Teil eines Lernprogramms oder einer Zertifizierung ist und ob mehrere Versuche deaktiviert oder erschöpft sind.
3. Bitten Sie den **Autor**, die Modulversion und die relevanten Einstellungen zum Zurücksetzen/Mehrfachversuch zu bestätigen. Ändern Sie nicht einfach den Abschluss oder die Mitgliedschaft, um eine Zurücksetzeinschränkung zu umgehen. Überprüfen Sie den aktuellen Versuch, bevor Sie eine unsichere Rücksetzanforderung wiederholen, und lesen Sie den Antworttext und nicht nur den Status.

### Eine Modulstufe wird abgelehnt oder der Fortschritt ist nicht wie erwartet.

1. Ordnen Sie den Teilnehmer des Pfads der `learner`-Beziehung zu und verwenden Sie die richtigen `course`, `module` und bei der Registrierung für mehrere Instanzen `courseInstance` IDs. Geben Sie die vollständigen vorgesehenen Notenmarkierungen und Punktzahlen an. Ein Teilnehmer im Textkörper, der sich vom Pfadbenutzer unterscheidet, gibt HTTP 400 (`ERROR_INTERNAL`) zurück, bevor etwas geschrieben wird. zu korrigieren, anstatt es erneut zu versuchen.
2. Bitten Sie den **Administrator**, die Registrierung des Teilnehmers für die ausgewählte Instanz zu bestätigen. Bitten Sie den **Autor**, ggf. die Modulversion, die Abschlussanforderungen, die Kriterien für das Bestehen und die Einstellungen für das Schulungsbuch zu überprüfen.
3. Lesen Sie die verarbeitete Stufe oder Registrierung, bevor Sie es erneut versuchen. Die Identifizierung in der Antwort ist keine gespeicherte Noten-ID und bedeutet nicht, dass alle Kurse, Kenntnisse, Abzeichen und Benachrichtigungen bereits aktualisiert wurden. Wenn die Quellattribution verwendet wird, geben Sie beide unterstützten Quellparameter zusammen an.

### Gamification-Punkte werden abgelehnt, fehlen oder dupliziert.

1. Senden Sie für externe Punkte eine flache JSON mit `userId`, einen gültigen ISO-Zeitstempel in `eventTime`, die Ganzzahl `points` von 1 bis 100000 und `source` mit höchstens 128 Zeichen. Überprüfen Sie `eventTime` selbst, da die API einen nicht analysierbaren Wert unter 1970-01-01 aufzeichnet, anstatt ihn abzulehnen. Senden Sie zum Einlösen den genehmigten `pointsToBeRedeemed`-Wert im erforderlichen flachen Text.
2. Bitten Sie den **Administrator**, **Gamification > Einstellungen** zu überprüfen, einschließlich **Gamification-Funktion**, Umfang und Vertraulichkeitseinstellungen für den beabsichtigten internen oder externen Teilnehmer. Vergleichen Sie die ALM-Punkte des Teilnehmers mit den externen Belohnungsdatensätzen.
3. Überprüfen Sie, ob der vorherige Zuschlag oder die vorherige Einlösung bereits angewendet wurde, bevor Sie ihn erneut versenden. Halten Sie Ihre eigene Referenz zur Veranstaltung/Einlösung bereit, um Duplikate zu vermeiden. Ein Autor muss keine Lerninhalte ändern, um das Format der Punkteanforderung zu korrigieren oder die Autorisierung zu belohnen.

### Es fehlen Fachkenntnisse oder erworbene Kenntnisse.

1. Verwenden Sie `filter.skillInterestTypes=ADMIN_DEFINED` oder `INDUSTRY_ALIGNED` für Interessen und die eigene ID des Anrufers für Teilnehmeranfragen. Lesen Sie `userSkills` separat, wenn Sie eine Leistung oder einen Fortschritt benötigen.
2. Bitten Sie den **Administrator**, die Kompetenzdefinitionen des Kontos zu überprüfen und zu prüfen, ob branchenorientierte Kenntnisse für Teilnehmer verfügbar sind (andernfalls werden `EXTERNAL_SKILLS_UNSUPPORTED` von der Anforderung zurückgegeben). Fragen Sie den **Autor** nach der Kenntnisstufe und den Credits, die dem abgeschlossenen Inhalt zugewiesen sind, um eine erworbene Kenntnis zu erhalten.
3. Wiederholen Sie den korrekten Lesevorgang, nachdem Sie das Lernergebnis bestätigt haben. Ein Interesse allein gewährt keine Credits oder beweist nicht, dass eine Qualifikationsstufe erreicht wurde.

### Benachrichtigungen fehlen oder die falsche Benutzeranforderung schlägt fehl.

1. Verwenden Sie `GET /user` und fordern Sie Benachrichtigungen für dieselbe Benutzer-ID an, einschließlich mit einem Administratortoken. Überprüfen Sie `read`, `announcementsOnly`, `language` und die ausgewählten Kanäle.
2. Bitten Sie den **Administrator**, die für das Ereignis relevante Benachrichtigungs- oder Ankündigungsgruppe zu überprüfen. Wenden Sie sich an den **Administrator** oder **Autor**, um den Zeitpunkt für Kurserinnerungen zu erfahren, um **Benachrichtigungswarnungen** für die beabsichtigte Kursinstanz zu überprüfen.
3. Verwenden Sie einen zurückgegebenen Cursor und prüfen Sie, ob sich die Seiten wiederholen. Eine Änderung der Benutzeroberflächenrolle kann nicht dazu führen, dass dieser Endpunkt den Posteingang eines anderen Benutzers liest, und eine Listing-Benachrichtigung markiert nicht, dass dieser Endpunkt gelesen oder gesendet wird.

### Eine Teilnehmer-Self-Service-Anforderung wird abgelehnt (Avatar, Kalender, Benachrichtigungsaktualisierung, Einstellungen oder Ressourcenklasse)

1. Überprüfen Sie den Textkörper auf den Vorgang. Der Avatar-Upload übernimmt ein flaches JSON-Objekt mit `imageUrl`. Ein Benachrichtigungsupdate verwendet einen JSON:API-style-Body mit `attributes.read`. &quot;Markierungslesen&quot; nimmt ein einfaches JSON-Array mit `Content-Type: application/json;charset=UTF-8` an. Eine Einstellungsaktualisierung nimmt `data.id` im Format `<userId>_setting` und ein `dndSetting`-Objekt mit mindestens einem booleschen Wert ein.
2. Verwenden Sie die ID des angemeldeten Teilnehmers. Ein anderer Benutzer gibt `Unauthorized Access` für eine Benachrichtigungsaktualisierung und `USER_MISMATCH` für Markierungslesen, eine Einstellungsaktualisierung und eine Ressourcenqualität zurück. Ein Administratortoken wird von diesen Vorgängen nicht akzeptiert.
3. Senden Sie für den Kalender ein Fenster und befolgen Sie dessen Regeln: `year` benötigt `month`, `currentMonthOnly` ist nicht mit `month`, `year` oder `quarter` kombiniert und `month` ist nicht mit `quarter` kombiniert. Bitten Sie den **Administrator**, die Registrierungen des Teilnehmers, den Katalogzugriff und das finanzielle Startdatum zu überprüfen. Für einen Fehler bei der Anforderungsformatierung ist keine Autorenänderung erforderlich.

### Beispiele für Antworten

Verwenden Sie den HTTP-Status und alle Details in der Antwort, um die entsprechenden Schritte zur Fehlerbehebung auszuwählen. Das folgende Beispiel zeigt eine Fehlerantwort. Eine leere erfolgreiche Antwort muss nicht als JSON analysiert werden.

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {"info": "48213"}
}
```

## Wichtige Hinweise zur Verwendung

1. Benutzervorgänge haben unterschiedliche Berechtigungen. Einige sind nur vom Administrator eingerichtet, und einige Teilnehmervorgänge sind auf die eigenen Informationen des Anrufers beschränkt. Überprüfen Sie jeden Endpunkt, bevor Sie die Anwendungsberechtigungen auswählen.
2. **Der Administrator ist keine unbegrenzte Datenüberschreibungsmöglichkeit.** Benachrichtigungen sind selbst unter &quot;admin:read&quot; eigenständig. Die Prüfungen der Eigentümer von Datensätzen/Benutzern gelten weiterhin für Registrierungen, Kenntnisse und Abzeichen.
3. **Die bei einem Zurücksetzvorgang aufgelisteten Lesebereiche machen das Zurücksetzen nicht sicher.** Klassifizieren Sie es nach seinen Änderungen und verwenden Sie einen explizit autorisierten Arbeitsablauf.
4. **Lesemodelle sind keine zulässigen Schreiblisten.** Eine Teilnehmerprofil-PATCH kann nicht durch Bearbeiten von willkürlich zurückgegebenen Benutzerfeldern erstellt werden.
5. **Der aktuelle Benutzer und der Zielbenutzer sind wichtig.** /user hat kein Pfadziel. /users/{id} ist ein explizit als Ziel vorgesehener Lesevorgang mit Sichtbarkeitsüberprüfungen.
6. **Interne/externe Populationen sind nicht austauschbar.** Die externe Teilnehmersichtbarkeit kann auf das Registrierungsprofil begrenzt sein, und POST/Benutzer erstellt nur INTERNAL.
7. **Die Benutzererkennung kann absichtlich einen leeren Erfolg zurückgeben.** Durch Gamification für Konten/Sichtbarkeit in sozialen Medien und Populationsregeln kann die Teilnehmerliste unabhängig von einer gültigen Authentifizierung eingeschränkt werden.
8. **Peer-Benutzerfelder sind geschwärzt.** Eine Liste gemeinsam genutzter Felder in der API-Referenz garantiert den Teilnehmern keinen Zugriff auf E-Mail, eindeutige ID, Rollen, aktive/benutzerdefinierte Felder, Profile, Gebietsschema/Zeitzone, Datum der letzten Anmeldung oder Manager für einen anderen Benutzer. Die Kontobeziehung wurde nicht geschwärzt.
9. **Aktive Felder sind die Kontokonfiguration.** Feldnamen/-werte, Bearbeitbarkeit, erforderliche Identifizierungen und Upstream-Eigentümer sind unterschiedlich. Die Nutzlast eines Kontos ist nicht die Feldliste eines anderen Kontos.
10. **PATCH ändert nie den Status, und die beiden Rollen bearbeiten verschiedene Felder.** Ein `state`-Wert wird ignoriert. Die Admin-PATCH ist keine Übermenge der Teilnehmer-PATCH, und die bedingte asynchrone Feldverarbeitung ist ein Grund für das Zurücklesen und nicht die Annahme atomarer teilweiser Aktualisierungen.
11. **Alle fünf Pfade für die Benutzerregistrierung sind Admin-only.** Eine Selbst-Benutzer-ID konvertiert sie nicht in Teilnehmerendpunkte.
12. **Die Registrierungserstellung verwendet Abfrageparameter.** Ein JSON-Text, der von einer anderen API kopiert wurde, kann ignoriert werden oder die Bindung schlägt fehl.
13. **Die Registrierungs-PATCH ist nur &quot;lastAccessDate&quot; des Kurses.** Dieses Feld ist das Enddatum des Inhaltszugriffs, nicht die letzte Aktivität, der Fortschritt, die Punktzahl oder der Abschlussstatus.
14. **Registrierungsvorgänge für Arbeitshilfen sind nicht symmetrisch.** Wenn Sie über einen generischen Registrierungspfad gelistet/erstellbar sind, wird die Abmeldung von Arbeitshilfen nicht unterstützt.
15. **Für mehrere Instanzen ist eine explizite Identität erforderlich.** Eine primäre LO-Registrierung ist nicht der vollständige Verlauf mehrerer Instanzen. Die Modulzuweisung erfordert courseInstance für die Registrierung mehrerer Instanzen. Für eine zusätzliche Registrierung ist `allowMultiEnrollment=true` für den Administratorvorgang erforderlich, sie verfügt über eine eigene Registrierungs-ID und ist nicht in der Standardliste enthalten. Durch Entfernen der primären Registrierung kann eine zusätzliche Registrierung heraufgestuft werden.
16. **Das Zurücksetzen des Moduls ist nur für Kurse und rollenspezifisch.** Teilnehmer steuern, dass die API-Referenzzeichen optional in der Praxis erforderlich sind; Das Zurücksetzen durch den Administrator lehnt Kurse ab, die Teil eines Lernprogramms oder einer Zertifizierung sind.
17. **Die Modulstufe ist nicht partiell.** Fehlende Flags/Punktzahlen werden zu false/zero. Erstellen Sie den vollständigen beabsichtigten Zustand und verwenden Sie die exakten Kurs-/Modul-/KursInstance-Beziehungen.
18. **Die Gradationsantwort spiegelt die Anforderung wider.** Die Identifizierung ist keine gespeicherte Noten-ID, kein neu berechnetes Transkript oder der Nachweis, dass jedes nachgelagerte Abzeichen/jede Qualifikation/jede Benachrichtigung sofort angezeigt wird.
19. **Interessen sind keine Erfolge.** skillInterests und userSkills beantworten verschiedene Fragen; eine branchenorientierte Unterstützung ist eine Abhängigkeit und der Zinssatztyp ist obligatorisch.
20. **Die Seitenumbrüche für die Abzeichenliste unterscheiden sich je nach Rolle.** Offset für Teilnehmer, Admin-Cursor Pro-LO-Badges sind Admin-only und melden &quot;keine Vergabe&quot; als HTTP 400. Kein Cursor sollte als gespeicherte Position für eine spätere Synchronisation beschrieben werden.
21. **Assertionen sind keine Downloads.** assertionUrl verweist auf JSON und nicht auf ein Baking geführt Bild oder eine PDF. Bildmaterial ist eine Abzeichendefinition und nicht automatisch eine teilnehmerspezifische, herunterladbare Zugangsberechtigung.
22. **Die Benachrichtigungs-GET ist schreibgeschützt.** Es kennzeichnet keine gelesenen oder gesendeten Nachrichten. Ein Benachrichtigungsstream ist kein kanonisches Fertigstellungs-/Zuschlagskonto.
23. **Falsch formatierte Benachrichtigungscursor können Daten wiederholen.** Ein nicht numerischer Cursor wird auf die erste Seite zurückgesetzt. vor Ort bewachen und wiederholte Fortsetzung erkennen.
24. **Fehler bei Umfang/Sichtbarkeit können 400 sein.** Nicht jede an die Autorisierung angrenzende Bedingung verwendet 401, und fehlende Datensätze verwenden häufig nicht 404.
25. **Die Formen der Fehlerantwort sind unterschiedlich.** Behandeln Sie Code/Titel/Quelle der obersten Ebene, Metadatendiagnose, erfolgreiche leere Schreibvorgänge und Nicht-JSON-Gateways.
26. **Veröffentlichte Seitenabschlüsse und tatsächliches Verhalten können abweichen.** tragbare Nutzung von 10; Einige Listen akzeptieren bis zu 100 ohne include, und jede Anforderung mit include ist auf 10 beschränkt. Batch-IDs bleiben getrennt.
27. **Die Preise haben Einheiten.** 500 U/min sind viel enger als 500 U/min. Verwenden Sie keinen Parallelvergleich für einen Export pro Benutzer, als ob jeder Endpunkt ein Kontingent gemeinsam hätte.
28. **Externe Punktereignisse sind doppelungssensitiv.** Hier wurde keine Eigenschaft zum Verhindern von Duplikaten, Schlüssel/Ereignis-ID, festgelegt. timestamp/source sind keine dedup-Garantie.
29. **Die Einlösung ist kein Setter für den Gesamtsaldo.** Belohnungsgenehmigung/-erfüllung und ein Verarbeitungsprotokoll aufbewahren; keine negativen/mehrdeutigen Werte als Point-Reset-API verwenden.
30. **Löschen ist keine Bereinigung.** Die Entfernung von Benutzern ist eine weiche Löschung und kein Versprechen unwiderruflicher Löschungen in der gesamten Identität, in Berichten, während des Lernens oder in jedem verbundenen System.
31. **Die Registrierung ist nicht abgeschlossen.** Ein erstellter Datensatz ist kein Beweis für die Bestätigung per E-Mail, Anmeldung, abgeschlossenes Onboarding oder automatische Berechtigung für Inhalte.
32. **Die E-Mail-Kontoermittlung ist keine Authentifizierung.** Eine Kontozuordnung erstellt keinen angemeldeten Benutzer und autorisiert nicht zum Lesen des Profils dieser Person.
33. **Die konfigurierten Auszeichnungen und die tatsächlich verdienten Auszeichnungen unterscheiden sich.** Ein Abzeichen/eine Qualifikation in der Kurskonfiguration ist kein Beweis dafür, dass ein Benutzer es verdient hat; Das Schreiben einer Entgeltgruppe kann nachgelagerte Auswirkungen haben, die durch Abschlussregeln geregelt werden.
34. **Für verzögerte Lesemodelle sind Ergebnisüberprüfungen erforderlich.** Verarbeitung, Berichte, Cache und Leistungen von Kontofeldern müssen nicht alle gleichzeitig aktualisiert werden; keine universelle Vermehrungsverpflichtung wird hier veröffentlicht.
35. **Die Self-Service-Vorgänge für Teilnehmer sind nur für Teilnehmer verfügbar.** Avatar, Kalender, Benachrichtigungsdetails, Benachrichtigungsaktualisierung, Markierungslesen, Einstellungen und Lesevorgänge auf Ressourcen (Endpunkte 26 bis 34) sind im Administratorkontext nicht verfügbar. Ein Administrator-Token kann nicht über einen Teilnehmer im Namen dieses Teilnehmers handeln.
36. **Einige der neuen Schreibvorgänge geben keinen Text zurück.** Benachrichtigungs-Update und Markierungsleseertrag geben HTTP 204 zurück. Avatar-Upload und -Entfernung geben die Benutzerressource zurück, und die Einstellungsaktualisierung gibt die Einstellung zurück. JSON von einem 204 nicht erforderlich.
37. **Mark-read ist nicht JSON:API.** Es wird ein einfaches JSON-Array mit dem Inhaltstyp &quot;`application/json`&quot; verwendet, im Gegensatz zu den anderen Schreibvorgängen in diesem Handbuch.
38. **Der Kalender ist ein Fenster, kein Feed.** Es gibt kein Paging. einen Monat, ein Quartal, ein Jahr mit einem Monat oder den aktuellen Monat auswählen. Eine leere Liste ist kein Beweis für fehlende Sitzungen.

### Verhalten von UI und API

| UI-Beobachtung | API-Interpretation | Richtige Aktion |
| --- | --- | --- |
| Der Administrator kann externe Registrierungsprofile erstellen. | POST /Benutzer akzeptiert weiterhin nur INTERNAL | Verwenden Sie den unterstützten externen Onboarding-Arbeitsablauf |
| Die Benutzeroberfläche zeigt den Namen eines Kollegen an | Das Teilnehmerprofil kann weiterhin E-Mails/benutzerdefinierte Felder schwärzen | Optionale Felder rendern und Peer-Datenschutz respektieren |
| Benutzer kann ausgewählte Profileinstellungen bearbeiten | Teilnehmer-PATCH ist keine willkürliche Bearbeitung des Administratorprofils | Verwenden des rollenspezifischen Feldsatzes und der konfigurierten Funktion für die Selbstaktualisierung |
| Die Benutzeroberfläche bietet viele Registrierungsaktionen | Diese Pfade weisen Admin-Geltungsbereiche und typspezifische Einschränkungen auf. | Verwenden des tatsächlich autorisierten Vorgangs und Validieren der Instanzidentität |
| Benutzeroberfläche zeigt Aktivität &quot;Letzter Zugriff&quot; an | API-Registrierung lastAccessDate bedeutet hier Enddatum des Zugriffs | Verwenden eines separat unterstützten Aktivitäts-/Berichtsfelds für die letzte angezeigte Zeit |
| Teilnehmer sieht mehrere Versuche | Steuerelemente zum Zurücksetzen von Teilnehmern verwalten das Schließen von Versuchen/das neue Verhalten | Realepochsekunden verwenden und Schließen der Rangfolge korrigieren |
| Der Administrator hat eine Option zum Zurücksetzen. | Kursregistrierung/Modul/Version und Lernprogramm oder Zertifizierungsprüfungen können den API-Aufruf weiterhin ablehnen | Überprüfen Sie die Voraussetzungen, bevor Sie eine Zurücksetzung anbieten. |
| Die Benutzeroberfläche zeigt Kenntnisse als Interesse an | Es kann sein, dass es nicht erreicht wird und kein Datum hatAchieved | Lesen Sie &quot;skillInterests&quot; getrennt von &quot;userSkills&quot;. |
| UI lädt eine Abzeichen-PDF/ein Abbild herunter | userBadge gibt Assertion-URL und zugehörige Definition zurück | Assertion-JSON nicht für den UI-Download ersetzen |
| Administratoren können Organisationsdaten anzeigen | Der Benachrichtigungsendpunkt überprüft weiterhin die Benutzer-ID des Benutzers. | Erstellen Sie keinen Inbox-Proxy für einen beliebigen Benutzer |
| UI aktualisiert eine Punkt-/Belohnungsanzeige | Externe Vergabe und Einlösung sind verschiedene Schriftstücke | Ein Ereignis-/Einlösungsjournal aufbewahren und das Ergebnis mehrdeutiger Ergebnisse überprüfen |
| Die Benutzeroberfläche verfügt über eine Lösch-/Löschverwaltung | DELETE-Benutzer ist ein Soft-Delete-Workflow, kein dokumentierter Bereinigungs-Workflow. | Befolgen unterstützter Lebenszyklus-/Aufbewahrungsaktionen |

## Häufige Workflows erstellen

### Authentifiziertes Teilnehmerprofil und Dashboard

1. Bootstrap der Identität mit GET /user und Beibehaltung des tatsächlichen Aufrufer-/Kontokontexts.
2. Rufen Sie Daten zu Self Badge, Skill-Interest, Skill, Group und Notification mit rollenspezifischen Paginierungsfunktionen und erforderlichen Filtern für jeden Endpunkt ab.
3. Das Verhältnis zwischen Interesse und Leistung sowie die Definition des Abzeichens und der verdienten Auszeichnung sollten klar definiert sein.
4. Rendern fehlender/geschwärzter Felder und leerer Listen in der Regel Teillastfehler untersuchen.
5. Aktualisieren Sie nur unterstützte Teilnehmervoreinstellungen über PATCH /users/{id} mit der eigenen ID des Aufrufers. Lesen Sie die Werte erneut, die von der asynchronen/konfigurierten Feldverarbeitung betroffen sind.

**Abhängigkeiten:** lizenzierter authentifizierter Teilnehmer, Kontofunktionen, konfigurierte Interessen/Gruppen/Inhalte. **Vermeiden Sie:** Administratoranmeldeinformationen im Browsercode, Selektoren für beliebige Benutzer, ein überall kopiertes Paginierungsschema und fertige Aktivitäts-/Leistungsfelder.

### Gesteuerte Bereitstellung für interne Benutzer

1. Ermittelt die zuverlässige Identitätsquelle und eine stabile, auf der Integration basierende Personenkartierung.
2. Erstellen Sie eine POST /users ohne data.id und die erforderlichen INTERNAL-/name/email-Werte sowie unterstützte Felder für erforderliche Konten.
3. Bestehen Sie nach erfolgreicher Eingabe auf der zurückgegebenen ALM-ID. Führen Sie separat unterstützte Manager-/Feld-/Profilaktualisierungen nur durch, wenn sie autorisiert sind und dieser Integration gehören.
4. Lösen Sie nach einem Timeout, ob der Datensatz bereits vorhanden ist, bevor Sie es erneut versuchen. Ändern Sie E-Mail/UUID nicht beiläufig, um &quot;die Erstellung zum Erfolg zu führen&quot;.
5. Registrierung/Anmeldung/Berechtigung separat überprüfen Eine zurückgegebene Benutzerressource schließt nicht alle Onboarding-Aufgaben ab.

**Abhängigkeiten:** Richtlinie für aktive Felder/eindeutige ID, gültiger Manager, Eigentümer der Identitätslizenz, OAuth-Berechtigungen. **Vermeiden Sie es:**, die POST als Add-or-Update oder externe Registrierungs-API zu behandeln.

### Administratorenliste und Gruppenrevision

1. Verwenden Sie Lesevorgänge für Administratorbenutzer und Gruppenmitglieder. Ordner- und Gamification-Filteranforderungen getrennt halten.
2. Seiten mit den tatsächlich unterstützten Fortsetzungs-/Versatzgrenzen und der aktuellen ID-Sortierung durchlaufen.
3. Vergleichen Sie Gruppenmitgliedschaft und Benutzerstatus, ohne Duplikate als unterschiedliche Personen zusammenzufassen.
4. Behandeln Sie Lebenszyklusänderungen und gelöschte/ausgeblendete Datensätze absichtlich. Rufen Sie einen Lesevorgang nicht als dauerhaften Löschvorschub auf.
5. Schwärzen Sie persönliche/benutzerdefinierte Felder in Protokollen/Exporten und dem Zugriff auf den Bereichsbericht.

**Abhängigkeiten:** gültige Gruppen-IDs, Kontoberechtigungen, Aufbewahrungs-/Datenschutzrichtlinien. **Vermeiden Sie:** einen Teilnehmerverzeichnisexport, veraltete Namenssortierannahmen und behandeln Sie ReadOnly-Gruppen als direkt bearbeitbar.

### Kurs zuweisen und die tatsächliche Instanzregistrierung überprüfen

1. Entdecken Sie den beabsichtigten Kurs und seine Instanzen über Content-APIs.
2. Validierung der Zielbenutzer-/Zielkonto- und Zuweisungsrichtlinie explizit allowMultiEnrollment-Verhalten auswählen. Verwenden Sie `true` nur, um eine Registrierung in einer zweiten Instanz für einen Teilnehmer hinzuzufügen, der bereits über eine aktive primäre Registrierung im Kurs verfügt.
3. POST der Abfrageparameter für die Administratorregistrierung.
4. Behalten Sie die zurückgegebene Registrierungs-ID bei, lesen Sie sie mit learningObject/loInstance includes zurück und überprüfen Sie ihren aktuellen Status.
5. Überprüfen Sie die aktuelle Registrierung, bevor Sie eine mehrdeutige Zuweisung erneut senden. Lassen Sie Kursabschlüsse/-bewertungen und Terminänderungen für den Inhaltszugriff von der Zuweisung getrennt.

**Abhängigkeiten:** Veröffentlichung, Instanzkonfiguration, Benutzergültigkeit, Lizenzen/Fristen/Richtlinie, Setup für mehrere Registrierungen. **Vermeiden Sie:** geratene Instanz-IDs und behandeln Sie 200 als Beweis für eine brandneue abgeschlossene Registrierung.

### Ändern des Fensters für den Kurszugriff

1. Lesen Sie die richtige Benutzerregistrierung und bestätigen Sie, dass es sich bei dem Ziel um eine Kursregistrierung handelt.
2. Genehmigung für das Enddatum des beabsichtigten Inhaltszugriffs einholen.
3. PATCH lastAccessDate mit entsprechender URL/Body ID und einem gültigen ISO-Zeitstempel innerhalb der Obergrenze von 2038.
4. Datum zurücklesen; keine Rückschlüsse auf eine Änderung an &quot;Abgabetermin&quot; oder der zuletzt angezeigten Aktivität.

**Abhängigkeiten:** Kontoautorisierung und beabsichtigte Zugriffsrichtlinie. **Vermeiden Sie:** willkürliche Felder für den Fortschritt/Abschluss und Nicht-Kursziele.

### Einspeisung externer Module

1. Ordnen Sie den externen Teilnehmer, die Kursinstanz, die Kursinstanz und das Modul den exakt unterstützten Ressourcen-Identitäten zu.
2. Lesen/Erstellen des vollständigen beabsichtigten Flag-/Score-/Zeitstempelstatus keine nur partiellen Nutzlasten für Punktzahlen ausgeben.
3. Geben Sie die Teilnehmer-/Modul-/Kursbeziehungen und die erforderliche Instanz für die Registrierung für mehrere Instanzen an.
4. Führen Sie nur dann Beiträge mit autorisierter Quellattribution durch, wenn beide unterstützte Quellparameter erforderlich sind.
5. Registrierung/Bewertung/Berichterstattung nach Verarbeitung überprüfen; die Nutzlast/ID der Antwort ist kein autorisierendes, neu berechnetes Transkript.

**Abhängigkeiten:** Registrierung, korrekte Inhaltsversion, Abschluss-/Gradebook-Regeln, Schreibberechtigung. **Vermeiden Sie:** einen blinden Wiederholungsversuch, eine falsche Instanz und behandeln Sie die Aufnahme von Schulnoten als Tastaturbefehl, der ein Abzeichen ausstellt.

### Arbeitsablauf zum sicheren Zurücksetzen des Supports

1. Überprüfen Sie Teilnehmer/Registrierung, Kursressourcen-/Modulversion, aktuellen Versuch und die Richtlinie zum zulässigen Zurücksetzen.
2. Unterscheiden Sie zwischen den Steuerelementen zum Schließen des Teilnehmers und zum Zurücksetzen des Administrators.
3. Geben Sie für den Lernfluss reale Epochensekunden und explizite boolesche Werte an. Sie verstehen, dass sie Vorrang haben.
4. Überprüfen Sie für den Admin-Flow die Einschränkung für das Lernprogramm/den Zertifizierungskurs und die Einstellungen für Versuche (mehrere Versuche deaktiviert oder erschöpft).
5. den Fortschritt/das Ergebnis des Versuchs vor jeder Wiederholung bestätigen; ein geschwärztes Audit-Protokoll der genehmigten Rücksetzabsicht beizubehalten.

**Abhängigkeiten:** Nur-Kurs-Ziel, gültige Registrierung, Konto-/Inhalts-Zurücksetzen/Versuch-Konfiguration. **Vermeiden Sie es:**, das Zurücksetzen aufgrund der Lesebereiche und der erstellten Zeitstempel als schreibgeschützt zu behandeln.

### Externe Gamification-Ereignisbrücke

1. Validieren Sie vertrauenswürdige externe Ereignisse mit einer stabilen externen Ereignis-ID in Ihrem eigenen System.
2. Pflegen eines dauerhaften Deduplizierungs-/Verarbeitungsprotokolls; genau Teilnehmer, Uhrzeit, Punkte und Quelle aufzeichnen.
3. Senden Sie eine flache JSON mit allen vier Feldern, Ganzzahl 1..100000, Quellzeichen &lt;=128 Zeichen und einem gültigen Ereigniszeitstempel, den Sie selbst validiert haben (die API akzeptiert eine nicht analysierbare Zeit).
4. Markieren Sie unsichere Ergebnisse für Ergebnisüberprüfungen, anstatt sie sofort wiederzugeben.
5. Punkteauszeichnungen sollten nicht auf Einlösung, native Aufgabenbewertung, Kenntnisse, Abzeichen und Lernabschluss beschränkt sein.

**Abhängigkeiten:** Belohnungsautorisierung, Gamification-Konfiguration für das Konto, gültiger Zielteilnehmer. **Vermeiden Sie:**, wenn source+timestamp ein vom Server unterstützter Schlüssel zur Vermeidung von Duplikaten ist.

### Autorisierte Prämienrückzahlung

1. Authentifizieren/autorisieren Sie den Anforderer und belohnen Sie die Auswahl auf einem vertrauenswürdigen Backend.
2. Prüfen Sie die unterstützten Kontoauszugs-/Kontorichtlinien und erstellen Sie einen eigenen Einlösungsabsichtsdatensatz.
3. Senden Sie unter admin:write das erforderliche pointsToBeReeded-Feld.
4. Akzeptieren Sie eine erfolgreiche leere Antwort. Erfüllungskontrolle und Punktergebnisse durch den unterstützten Arbeitsablauf.
5. Nach einer Zeitüberschreitung nie doppelt einlösen, ohne zu überprüfen, ob die vorherige Aktion angewendet wurde.

**Abhängigkeiten:** Belohnungs-/Ausgleichs-Richtlinie, sichere Verwaltung, Archivierung und Datenschutzanforderungen. **Vermeiden Sie:** vom Client bereitgestellte willkürliche Benutzer-IDs, Tricks mit negativen Punkten oder eine Erwartung für die zurückgegebene Gesamtsumme, die nicht in der API-Referenz enthalten ist.

### Berechtigungsfreigabe, ohne das Benutzerverzeichnis legen

1. Verwenden Sie autorisierte Self/Admin Reads, um das tatsächliche userBadge und die Definition aufzulösen.
2. Fügen Sie include=learner nur hinzu, wenn ein einvernehmlicher Name erforderlich und zulässig ist.
3. Binden einer Freigabereferenz an einen autorisierten Teilnehmer/eine autorisierte Auszeichnung Nur genehmigte Anzeigefelder veröffentlichen.
4. Support-Ablaufdatum/-Widerruf und Verwendung der Aussteller-/Anbieterverifizierung für die Gültigkeit.
5. Legt keinen anonymen Admin-Token-Proxy oder einen generischen Teilnehmer-Feed; Vergewissern Sie sich, dass die beabsichtigte externe Freigabe unterstützt wird.

**Abhängigkeiten:** Zustimmung, legitime Auszeichnung, Datenschutzkontrollen, Anbieterverifizierung. **Vermeiden Sie:** vollständige Offenlegung von einbezogenen Benutzern, Assertion-as-PDF-Annahmen und uneingeschränkte öffentliche Zuschlag-IDs.

### Arbeiten Sie durch die Benachrichtigungen eines Teilnehmers

1. Listen Sie die Benachrichtigungen für den angemeldeten Teilnehmer (Endpunkt 22) auf, z. B. mit `read=false`, und behalten Sie die zurückgegebenen IDs bei.
2. Öffnen Sie eine Benachrichtigung anhand ihrer ID (Endpunkt 29), wenn die Anwendung die vollständige Nachricht und ihre Referenzen benötigt.
3. Wenn der Teilnehmer es liest oder darauf reagiert, senden Sie `PATCH` (Endpunkt 30) mit `read` und, falls relevant, `actionTaken`. Um einen Stapel zu löschen, senden Sie einen `PUT` (Endpunkt 31) mit einem JSON-Array von IDs.
4. Listen Sie die Benachrichtigungen erneut mit `read=false` auf, um das Ergebnis zu bestätigen. Behandeln Sie HTTP 204 als erfolgreich und analysieren Sie keinen Text.

**Abhängigkeiten:** ein Teilnehmertoken mit `learner:read` und `learner:write` und die ID des angemeldeten Teilnehmers von `GET /user`. **Vermeiden Sie:** ein Administrator-Token, eine Benutzer-ID im Benachrichtigungsdetailpfad und eine Anforderung zum Markieren von Lesevorgängen pro Benachrichtigung.

## Beheben von Problemen und Vorbereiten des Starts

### Fehlerbehebungstabelle

| Symptom | Wahrscheinliche Erklärung/Aktion |
| --- | --- |
| Registrierungsanforderung für Teilnehmer schlägt sogar mit eigener ID fehl | Diese fünf Pfade für die Benutzerregistrierung sind nur auf Administratorebene verfügbar. |
| Administratorbenachrichtigungen für einen anderen Benutzer fehlgeschlagen | Die Nur-Selbst-Prüfung gilt für beide Rollen. |
| /users gibt eine leere Teilnehmerliste zurück | Die Sichtbarkeit kann von der Gamification-/sozialen und Benutzerpopulation abhängen; nicht automatisch Fehler beim Token |
| E-Mail-Adresse/Rollen/Manager eines anderen Benutzers fehlt | Peer-Field-Schwärzung für Teilnehmer Die Liste der freigegebenen Felder garantiert diese Werte nicht |
| ID-Benutzerabfrage schlägt fehl | Batch > 10 oder kombiniert mit filter/userId; Separate direkte Suche von Gamification-Ansichten. Jeder Wert muss eine Benutzer-ID, E-Mail-Adresse sein:<address> oder uuid:<unique ID>mit: codiert als %3A in der URL |
| gamificationAll schlägt als Administrator fehl | Es ist nur im Teilnehmerkontext verfügbar, obwohl es in der Administratorfeldliste angezeigt wird |
| Fehler bei der Namenssortierung | Standardmäßig abgelehnt. ID/-ID bei Veröffentlichung verwenden |
| Großer Offset schlägt fehl | /Benutzer Versatzgrenze (500 standardmäßig, kann je Konto abweichen); Cursor-Paging mit sort=id für Administratoren verwenden |
| Benutzererstellung schlägt mit EXTERNAL fehl | Nur-INTERN-Betrieb; Unterstütztes externes Onboarding verwenden |
| Minimale Benutzererstellung schlägt immer noch fehl | Für das Konto erforderliche aktive Felder, UUID, Identitätskonflikt, Manager oder Upstream-Richtlinie |
| Profiländerungen verschwinden später | Eine andere HR/Directory/Verbindung-Quelle kann Felder besitzen und überschreiben. |
| Teilnehmer-PATCH ignoriert kopierte Administratorfelder | Schmale bearbeitbare Teilmenge; lesbares Modell schreibt keine genehmigte Feldliste |
| PATCH hat den Benutzerstatus nicht geändert | PATCH ignoriert den Status. Der Status kann mit diesem Vorgang nicht geändert werden. |
| Aktualisierte aktive Felder werden nicht sofort wiedergegeben | Bedingte asynchrone Verarbeitung/Cache; erneut lesen, ohne eine feste Verzögerung anzunehmen |
| DELETE-Benutzer erfolgreich, aber JSON-Analyse schlägt fehl | Expliziter 204/kein Inhalt in API |
| DELETE-Benutzer gibt 400 &quot;Benutzer konnte nicht gefunden werden&quot; zurück. | Unbekannte Benutzer-ID die Bedingung nicht temporär ist, korrigieren Sie daher die ID |
| Die Aufhebung der Registrierung gibt keine Daten zurück | Erfolgreicher leerer Körper kann normal sein; JSON:API-Daten sind nicht erforderlich |
| jobAid-Abmeldefehler | Explizit nicht unterstützt von dieser API |
| In der Administratorregistrierungsliste fehlen Kurse | Standardmäßig werden Kurse ausgeblendet, die über Lernprogramm- oder Zertifizierungsregistrierungen absolviert wurden, sowie Lernprogramme, die in einer anderen verschachtelt sind. Zusätzliche Registrierungen, die mit allowMultiEnrollment=true erstellt wurden, können ebenfalls fehlen. |
| Die PATCH der Registrierung für die Punktzahl/den Fortschritt hat keine Wirkung | Unterstützte Änderung ist nur &quot;lastAccessDate&quot; des Kurses |
| lastAccessDate unterscheidet sich von der letzten Benutzeroberflächenaktivität | Das bedeutet Enddatum des Inhaltszugriffs, nicht das Datum der letzten Anzeige |
| PATCH des Registrierungsdatums abgelehnt | Erforderliches ISO-Format/Obergrenze 2038-01-19T03:14:07.000Z |
| Das Zurücksetzen schlägt ohne Teilnehmerbooleans/time fehl. | Die API-Referenz markiert sie als optional, aber Teilnehmeranforderungen erfordern sie |
| Zurücksetzen lehnt einen sichtbaren Kurs ab | Registrierung/Modul/Version, Nicht-Kursziel oder Lernprogramm/Zertifizierungseinschränkung |
| Falsches Zeitintervall für den Versuch nach dem Zurücksetzen | Versendete Epoche in Millisekunden anstelle von Sekunden, falsche Zeit oder missverständte Priorität in der Nähe |
| Fehler bei der Liste der erforderlichen Kenntnisse und Interessen | Erforderlicher ADMIN\_DEFINED/INDUSTRY\_ALIGNED-Filter fehlt oder Funktion deaktiviert |
| Es gibt zwar Interessen, aber kein Erreichungsdatum für Kenntnisse. | Interesse wird nicht erreicht Geschicklichkeit; userSkills separat prüfen |
| Die Abzeichenlisten-Paging unterscheidet sich nach Token | Offset für Teilnehmer im Vergleich zum Administrator-Cursor |
| Per LO-Badge-Aufruf wird der Wert 400 zurückgegeben. Es ist kein Benutzer-Badge vorhanden... | Der Benutzer hat keine Auszeichnung für dieses Lernobjekt, oder loId hat kein Typpräfix (z. B. course:77341) |
| JSON wird von der Badge-Zusicherung heruntergeladen | Erwartet; es sich nicht um ein Baking geführt Image/eine PDF handelt |
| Benutzer-Kenntnisse/Abzeichen-ID unter Administrator abgelehnt | Der Datensatz muss immer noch zum Zielbenutzer/Konto gehören. |
| Die erste Seite der Benachrichtigung wird wiederholt | Ein nicht numerischer Cursor wird auf null zurückgesetzt. Wiederholungen prüfen und erkennen |
| Kalenderanforderung gibt 400 zurück | `year` benötigt `month`; `currentMonthOnly` ist nicht mit `month`, `year` oder `quarter` kombiniert; `month` ist nicht mit `quarter` kombiniert; ein Fenster, das mehr als 2 Jahre vor uns liegt, wird abgelehnt |
| Kalenderliste ist leer | Eine leere Liste ist kein Beweis für fehlende Sitzungen: Überprüfen Sie das Fenster `filter.catalogIds`, `filter.allSessions` und die Registrierungen des Teilnehmers. |
| Avatar-Upload gibt 400 mit `Missing attribute imageUrl in the request body` zurück | Senden eines flachen JSON-Objekts mit einem nicht leeren `imageUrl` |
| Die PATCH von Benachrichtigungen oder Lesezeichen gibt keinen Text zurück. | HTTP 204 ist die Erfolgsantwort; JSON nicht analysieren |
| Lesezeichen- oder Einstellungsaktualisierung wurde mit nicht übereinstimmendem Benutzer abgelehnt | Verwenden Sie die ID des angemeldeten Teilnehmers. &quot;`data.id`&quot; für Einstellungen ist &quot;`<userId>_setting`&quot;. |
| Es wird keine zusätzliche Registrierung erstellt | Die Administrator-POST benötigt `allowMultiEnrollment=true`, eine aktive Primärregistrierung in einer anderen Instanz, einen Kurs, der eine Mehrfachregistrierung zulässt, und eine Instanz, die die Registrierung sofort aktiviert. |
| Es fehlt ein Benachrichtigungsereignis. | Kanal/Konfiguration/Generierung/Filter/Verlauf ist keine vollständige Garantie für den Lernverlauf |
| Grade Write setzt Flags/Scores unerwartet zurück. | Fehlerhafte Felder, die dem Wert &quot;false/zero&quot; zugeordnet sind; volles Soll-Konstrukt |
| Die Bewertung hat eine ID zurückgegeben, aber die nachgelagerte Fertigstellung unterscheidet sich | Die Antwort schließt sich dem Antrag an; Überprüfen Sie die tatsächlich verarbeitete Registrierung/Bewertung/den Bericht. |
| Mehrinstanzabstufung auf falschen Kontext angewendet | Fehlende/falsche courseInstance- oder Modulidentität |
| Eingelöste/externe Punkte dupliziert | Mehrdeutige Anforderungen wurden ohne Ergebnisüberprüfung wiederholt. in der API-Referenz ist keine Doppelprävention festgelegt. |
| Externe Punkte zeigen ein Datum von 1970 | Die API akzeptiert eine nicht analysierbare eventTime und zeichnet sie unter 1970-01-01 auf. strikte lokale Eingabevalidierung erzwingen |
| Externes Punktgremium abgelehnt | Flache Form, alle vier Felder, Ganzzahl 1..100000, Quelle &lt;=128, String userId und Quelle |
| Leerer Erfolgsfehler | Endpunkt ohne Antwortkörper; Körper nur dann dekodieren, wenn nicht leer |
| 400 anstelle der erwarteten 404/409 verwendet | Zuordnung von Anwendungsfehlern Verfügbaren Code/Titel/Quelle/Meta überprüfen |
| Client mit Abstürzen, die nicht JSON-Gatewayfehler sind | Status/geschwärzte Diagnose vor dem Analysieren von Annahmen beibehalten |
| Schnelle Exportdrosselung durch Administratoren | rph und rpm sowie gemeinsame Kontingente prüfen; Platzanfragen |

### Bevor Sie den Live-Betrieb aufnehmen

Verwenden Sie die folgende Checkliste in einem Testkonto, das Ihre beabsichtigten Teilnehmer- und Administrator-Workflows darstellt.

- [ ] Korrigieren Sie Ihr regionales Konto, OAuth-Berechtigungen/effektive Rollen und die Verwendung von lizenzierten Teilnehmern.
- [ ] Trennen Sie interne und externe Teilnehmer, einschließlich verschiedener externer Profile, und fügen Sie Beispiele für Autoren/Kursleiter hinzu, sofern dies für die Sichtbarkeit relevant ist.
- [ ] Selbstprofil, zulässiges Peerprofil, verborgener Peer, Administratorprofil und Prüfungen zum Schwärzen sensibler Felder.
- [ ] Gültige/ungültige Gruppen, Gruppen, die von Regeln abgeleitet oder schreibgeschützt sind, Gruppen, die auf Ankündigungen abzielen, und mindestens zwei Seiten mit Benutzern/Membern.
- [ ] Benutzer-Suche mit IDs nach Benutzer-ID, E-Mail:<address> und uuid:<unique ID>, einschließlich einer gemischten Liste und eines unbekannten Werts.
- [ ] Benutzererstellung mit erforderlichen aktiven Feldern/Identifizierung, doppelter Identität, ungültiger E-Mail-Adresse, unzulässiger angegebener ID und EXTERNER Ablehnung.
- [ ] Der Administrator unterscheidet sich von der Liste der zulässigen Felder für die Teilnehmer-PATCH, der Pfad/die Text-ID stimmt nicht überein, die Bestätigung, dass der PATCH den Status nicht ändert, der Upstream-Synchronisierungseigentümer und das Rückleseverhalten.
- [ ] DELETE-Benutzer in einer Einwegvorrichtung, erwartete 204-Verarbeitung und explizite Trennung der Bereinigungs-/Aufbewahrungsrichtlinie.
- [ ] Die Registrierung für den Kurs/das Lernprogramm/die Zertifizierung/jobAid wird mit expliziten LO-Typen gelesen. Standardkursverhalten wurde überprüft.
- [ ] Gültige und nicht übereinstimmende LO/Instanz-IDs; die genaue Eigentümerschaft des Benutzers/der Registrierung; Auswahl der Registrierung für mehrere Instanzen.
- [ ] Registrierungskurs im DELETE und nicht unterstützte jobAid; leere Erfolgsantwort-Verarbeitung.
- [ ] Letztes AccessDate-Update des Kurses, ungültiges Format, Grenzwert über 2038, Validierung der Text-/URL-Gleichheit und Ablehnung von Nicht-Kurszielen.
- [ ] Teilnehmer mit erforderlichen booleschen Werten/Sekunden zurückgesetzt, Rangfolge schließen, ungültige Registrierung, korrektes Modul/korrekte Version und Einschränkungen für das Lernprogramm/die Zertifizierung als Administrator.
- [ ] ADMIN\_DEFINED und INDUSTRY\_ALIGNED aktiviert/deaktiviert Interessenabfragen, Selbstbeschränkungen und Unterscheidung zwischen Interesse und erreichter Qualifikation.
- [ ] Teilnehmer-Badge-Offset und Administrator-Badge-Cursor; gültige und vom Eigentümer falsche Auszeichnungen/Qualifikationsstapel; LO-Badge-Call mit vorangestellter loId, mit und ohne Prämie.
- [ ] Das Benachrichtigungs-Selbstverhalten und das Verhalten anderer Benutzer unter beiden Rollen, Kanalfilter, Lokalisierung, ungültigen/wiederholten Cursors und leeren Terminalseiten.
- [ ] Self-Service-Vorgänge für Teilnehmer: Avatar-Upload und -Entfernung, Kalenderfenster und die Leerliste, Benachrichtigungsdetails, Aktualisierung und Markierungslesen (204, reiner Array-Text), teilweises Update der DND-Einstellungen und eine Ressourcenklasse für den Anrufer und für einen anderen Benutzer.
- [ ] Mehrere Registrierungen: Administrator `allowMultiEnrollment=true` und `false`, eine vorhandene Registrierung in der angeforderten Instanz, Entfernen einer zusätzlichen und der primären Registrierung und erneutes Auflisten der IDs danach.
- [ ] Ressourcen-/Beziehungstypen für Modulstufen, erforderliche Instanz, vollständige Flags/Punktzahlen, gekoppelte Quellattribution und Ergebnisüberprüfungen nach dem Downstream.
- [ ] Externe Punkte 1 und 100000; null/negativ/string/float/oversize points, eine nicht analysierbare Zeit (aufgezeichnet am 1970-01-01), fehlende Quelle, >128 Quelle und Recovery bei doppelten Ereignissen.
- [ ] Validierungs-/Saldenausgleichs-Workflow für die Punktrückerstattung, Vermeidung von Duplikaten, leere Antwort und Ergebnisüberprüfungen mit mehrdeutigem Timeout.
- [ ] Einschließen/Tiefe/Seitenabschlüsse, optionaler größerer No-Include-Modus, strikte lokale Filtervalidierung und Teillastdiagnose.
- [ ] Kontingent-Tempo, Wiederholen nach, Netzwerkfehler, leerer Erfolg, Nicht-JSON-Fehler und keine automatische Schreibwiedergabe.
- [ ] Keine Inhabertoken/Clientgeheimnisse/vollständigen persönlichen Objekte in Clientbündeln, Protokollen, URLs, Analysen oder öffentlichen Freigaben.

## Häufig gestellte Fragen

**Kann ein Administrator jeden Endpunkt für jeden Benutzer anrufen?**
Anzahl Die Benachrichtigungsliste ist selbst mit Administrator :read eigenständig. Die Besitzrechte an Datensätzen/Konten und andere Endpunktprüfungen gelten weiterhin. Die Kontoermittlung erfordert keine Authentifizierungsprüfung. , die keine allgemeine Administratorfunktion ist.

**Wie registriere ich einen Teilnehmer für eine zweite Instanz desselben Kurses?**
Verwenden Sie den Administratorregistrierungsvorgang (Endpunkt 10) mit der ID der anderen Instanz und `allowMultiEnrollment=true`. Der Kurs muss eine mehrfache Registrierung zulassen, und die primäre Registrierung des Teilnehmers muss aktiv sein. Die Standardliste gibt die zusätzliche Registrierung nicht zurück. Halten Sie sich daher die ID, die die Anforderung zurückgibt.

**Kann meine Anwendung den Avatar oder die Benachrichtigungseinstellungen eines Teilnehmers ändern?**
Ja, nur in einem Teilnehmer-Token. Verwenden Sie &quot;`POST /avatar`&quot; mit &quot;`imageUrl`&quot;, &quot;`DELETE /avatar`&quot; und &quot;`PATCH /userSettings`&quot; für die &quot;Bitte nicht stören&quot;-E-Mail-Einstellungen. Administratortoken werden bei diesen Vorgängen nicht akzeptiert.

**Gibt der Kalendervorgang jede Sitzung zurück, für die der Teilnehmer registriert ist?**
Nicht standardmäßig. Die früheste Sitzung jedes Kurses im ausgewählten Fenster wird zurückgegeben, sofern Sie nicht `filter.allSessions=true` festgelegt haben. Wählen Sie einen Monat, ein Quartal, ein Jahr mit einem Monat oder den aktuellen Monat aus, da für den Vorgang kein Paging erfolgt.

**Kann ein Teilnehmer die Registrierungspfade hier für die Selbstregistrierung verwenden?**
Anzahl Die /users/{id}/enrollments-Vorgänge sind Admin-only. Verwenden Sie stattdessen den separat dokumentierten Arbeitsablauf für die Teilnehmerregistrierung.

**Bedeutet /users/{id} immer den aktuellen Benutzer?**
Anzahl /user löst den aktuellen Aufrufer auf. /users/{id} identifiziert ein explizites Ziel, das der Sichtbarkeit unterliegt, und /users/{id} PATCH verfügt über rollenspezifische Berechtigungen.

**Kann ich Benutzer nach E-Mail-Adresse oder eindeutiger ID statt nach Benutzer-ID suchen?**
Ja. Bei GET /users kann jeder Wert in `ids` eine Benutzer-ID, `email:<email address>` oder `uuid:<unique ID>` sein, und die Formulare können in einer Anforderung mit bis zu 10 Werten gemischt werden. Codieren Sie `:` als `%3A`, `,` als `%2C` und `@` als `%40` in der URL (siehe die Beispiele in Endpunkt 3).

**Warum kann ein Teilnehmer den Namen eines Kollegen sehen, aber nicht die E-Mail oder den Manager?**
Einige persönliche Profilfelder sind in der Teilnehmeransicht eines anderen Benutzers nicht verfügbar. Zeigen Sie die zulässigen Felder an, die von der API zurückgegeben werden, und halten Sie private Informationen von öffentlichen Seiten fern.

**Kann POST/Benutzer externe Teilnehmer erstellen?**
Nicht diese Operation. Es ist userType=INTERNAL erforderlich. Für die externe Registrierung/Bereitstellung wird der unterstützte separate Arbeitsablauf/die unterstützte Konfiguration verwendet.

**Reicht das Beispiel für die Erstellung von drei Feldern für jedes Konto aus?**
Geben Sie `name`, `email` und `userType=INTERNAL` sowie zusätzliche für Ihr Konto erforderliche Profilwerte an. Bitten Sie den Administrator, die erforderlichen aktiven Felder, eindeutigen Identifizierungen und Informationen zum Manager zu bestätigen.

**Handelt es sich beim Profil-PATCH um ein JSON-Patch-Array oder um eine willkürliche Bearbeitung eines zurückgegebenen Benutzers?**
Weder noch. Verwenden Sie eine Nutzlast für Benutzerdaten/ID/Typ/Attribute, gleichen Sie die Pfad-ID ab und berücksichtigen Sie die bearbeitbaren Felder der Rolle. Für unbekannte/schreibgeschützte Felder und Nullebenen sind &quot;set/clear&quot;-Befehle nicht garantiert.

**Kann der PATCH den Benutzerstatus ändern?**
Anzahl Ein `state`-Wert im Haupttext wird ignoriert. Daher ist das Aktivieren, Anhalten oder Deaktivieren eines Benutzers durch diesen Vorgang nicht möglich.

**Kann die PATCH eines Kurses als abgeschlossen markieren?**
Es wird hier keine generelle Vervollständigungsschreibweise festgestellt. Die API ändert nur das lastAccessDate des Kurses (Enddatum des Inhaltszugriffs) mit der dokumentierten oberen Grenze.

**Warum haben einige erfolgreiche Schreibvorgänge kein Datenobjekt?**
Mehrere Vorgänge geben keinen Haupttext oder einen unformatierten Diensttext statt einer JSON:API-Ressource zurück, und der DELETE-Benutzer gibt explizit 204 zurück. Eine generische JSON:API-Antwortanforderung ist für diese Vorgänge falsch.

**Warum liest die moduleResetPost-Liste die Berechtigungen?**
Der Vorgang ändert den Fortschritt weiterhin. Verwenden Sie einen genehmigten Arbeitsablauf zum Zurücksetzen und bitten Sie den Integrationsadministrator, die Anwendungsberechtigungen zu bestätigen, bevor Sie ihn in der Anwendung aktivieren.

**Sind boolesche Werte für das Zurücksetzen durch Teilnehmer optional?**
Die API-Referenz markiert sie als optional, aber Teilnehmeranforderungen erfordern i\_qp\_reset, i\_qp\_started\_time und close. Die Zeit beträgt Epochensekunden und das Schließen hat Vorrang vor dem Starten eines neuen Versuchs.

**Verwendet userModuleGrade ausgelassene Werte?**
Nicht sicher. Die API setzt die ausgelassenen Flags standardmäßig auf &quot;false&quot; und die ausgelassenen Scores auf null. Es handelt sich nicht um eine PATCH der Teilklasse; Vorbereitung und Überprüfung des vollständigen beabsichtigten Zustands.

**Welches Anforderungsformat sollte ich für eine Modulstufe verwenden?**
Verwenden Sie `type=userModuleGrade` mit den Beziehungen zu Teilnehmer, Kurs und Modul im Beispiel. `courseInstance` für die Registrierung für mehrere Instanzen einschließen.

**Warum unterscheiden sich &quot;skillInterests&quot; und &quot;userSkills&quot;?**
Man bekundet Interesse; die andere Option verfolgt den Fortschritt/das Erreichen benutzerspezifischer Kenntnisse. Für ein Interesse muss kein Qualifikationsdatensatz/-datum vorliegen.

**Kann ich den Cursor der letzten Nacht wiederverwenden, um nur neue Datensätze abzurufen?**
Starten Sie einen neuen Scan für einen neuen Synchronisationslauf oder verwenden Sie einen separat unterstützten Änderungs-/Synchronisationsarbeitsablauf. Verwenden Sie zurückgegebene Cursors, um die aktuelle Anforderungssequenz fortzusetzen, nicht als garantierten gespeicherten Ausgangspunkt für einen späteren Start.

**Lädt assertionUrl eine PDF herunter oder belegt es, dass derzeit eine Berechtigung gültig ist?**
Anzahl Es identifiziert Assertion JSON. Verwendung unterstützter Workflows für den Download und die Verifizierung von Ausstellern und Anbietern Public Sharing erfordert Zustimmung und Genehmigung.

**Verhindert der Server doppelte externe Punkte mit derselben Quelle und derselben eventTime?**
Gehen Sie nicht davon aus, dass es so ist. Behalten Sie Ihre eigene stabile Ereignis-ID/-Journal bei und überprüfen Sie das Ergebnis unsicherer Ergebnisse. die Nutzlast hat keinen festgelegten Schlüssel zur Vermeidung von Duplikaten.

**Bedeutet ein 400, dass mein JSON immer fehlerhaft ist?**
Anzahl Dies kann eine Eingabevalidierung, Benutzer-/Datensatzkonflikte, nicht verfügbare/ausgeblendete Daten, nicht unterstützte Vorgänge oder einen generischen Fehler bedeuten. Aktuelle Diagnosefelder und -status von Inspect.

**Verwendet das DELETE die DSGVO-Bereinigungs-API?**
Eine solche Garantie ist nicht gegeben. DELETE ist ein Soft-Delete. Verwenden Sie den unterstützten Workflow für Aufbewahrung und Bereinigung von Konten/Benutzern, um unwiderrufliche Löschanforderungen zu erfüllen.

**Authentifiziert die E-Mail-Kontensuche eine Person?**
Anzahl Es gibt Kontozuordnungen zurück, nicht den Nachweis der Identität oder Autorisierung für das Profil eines anderen Benutzers.

## Weitere Informationsquellen

Erweitern Sie Ihre Integration mit diesen Adobe Learning Manager-Ressourcen weiter:

- [Entwicklerhandbuch: Authentifizierung, API-Modelle, Parameter und Beispiele](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual).
- [Swagger-API-Referenz nach Region](#test-in-the-swagger-api-reference). Wählen Sie die Rolle aus, die Ihrer Anwendung entspricht.
- [Benutzer hinzufügen und verwalten](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/user-management/add-users-user-groups).
- [Kataloge einrichten und freigeben](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/catalogs).
- [Kurse erstellen und Instanzen konfigurieren](https://experienceleague.adobe.com/en/docs/learning-manager/using/authors/courses).
- [Gamification einrichten](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/gamification).

Wenden Sie sich für einen dauerhaften Fehler an den Adobe Learning Manager-Support mit dem Endpunkt, den betroffenen Konto-/Datensatz-IDs, dem Antwortstatus und den geschwärzten Fehlerdetails. Fügen Sie niemals Zugriffstoken oder Clientgeheimnisse hinzu.
