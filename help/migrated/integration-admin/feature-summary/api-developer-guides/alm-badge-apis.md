---
title: Adobe Learning Manager Badge APIs - Entwicklerhandbuch
description: Zeigen Sie Lernerfolge an und verknüpfen Sie verdiente Abzeichen mit Ihren Lernerfahrungen.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: badge
endpoint_count: 5
http_methods:
  - GET
source-git-commit: fd7dd17f95d1d3f3483c6d25455e1a6f60909474
workflow-type: tm+mt
source-wordcount: '11148'
ht-degree: 1%
---

# Adobe Learning Manager Badge APIs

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

Bringen Sie Leistungen von Teilnehmern in die von Ihnen erstellten Erlebnisse ein. Mit Adobe Learning Manager Abzeichen-APIs können Sie Abzeichen-Sammlungen anzeigen, verdiente Anmeldeinformationen anzeigen und Leistungsinformationen mit Ihrem Lernportal, Ihrer Talentplattform oder Ihren Reporting-Tools verknüpfen.

Verwenden Sie dieses Handbuch, um die Einrichtung von Abzeichen zu verstehen, die richtige Teilnehmer- oder Administrator-API auszuwählen, verwandte Informationen mit `include` zu lesen und häufige Probleme zu lösen. Die fünf Endpunkte in diesem Leitfaden rufen Abzeicheninformationen ab. Die Erstellung und Konfiguration von Abzeichen wird in Adobe Learning Manager verwaltet.

**Bevor Sie beginnen:** Registrieren Sie Ihre Anwendung, rufen Sie ein Zugriffstoken mit den erforderlichen Berechtigungen ab und verwenden Sie den API-Host für Ihre Kontoregion.

[Öffnen Sie die Swagger-API-Referenz für Ihre Kontoregion](#test-in-the-swagger-api-reference).

## Inhaltsverzeichnis

1. [Was ist die Abzeichen-Funktion und wer richtet sie ein?](#what-is-the-badges-feature-and-who-sets-it-up)
2. [Wo Teilnehmer Abzeichen auf der Benutzeroberfläche sehen](#where-do-the-learners-see-badges-on-the-ui)
3. [Die Abzeichen-API-Familie: overview](#the-badge-api-family-overview)
4. [Von jedem Endpunkt verwendete gängige Konventionen](#common-conventions-used-by-every-endpoint)
5. [Referenz: Objektfeldtabellen](#reference-object-field-tables)
6. [Endpunkt 1: GET/Abzeichen](#endpoint-1-get-badges)
7. [Endpunkt 2: GET /badges/{id}](#get-badges)
8. [Endpunkt 3: GET /users/{userId}/userBadges](#get-user-badges)
9. [Endpunkt 4: GET /users/{userId}/userBadges/{id}](#get-users-userbadges)
10. [Endpunkt 5: GET /users/{userId}/learningObjects/{loId}/userBadges](#get-users-learning-objects)
11. [Warum gibt es keine POST/PATCH für Abzeichen?](#why-there-is-no-postpatch-for-badges)
12. [Admin-Umfang und Teilnehmerumfang: was ist eigentlich anders?](#admin-scope-vs-learner-scope-whats-actually-different)
13. [Wichtige Hinweise zur Verwendung](#important-usage-notes)
14. [Vergleiche die Ergebnisse der Benutzeroberfläche und der API.](#compare-the-ui-and-api-results)
15. [Badge-Erlebnisse.](#build-badge-experiences)
16. [Verknüpfen Sie Abzeichen mit Lerndaten](#connect-badges-with-learning-data)
17. [Beheben häufiger Probleme](#resolve-common-issues)
18. [Häufig gestellte Fragen](#faq)

Genaue JSON-Schlüssel und Schritte zum Erweitern des sauberen Aufrufs finden Sie unter [Verwenden von include zum Abrufen zugehöriger Informationen](#use-include-to-retrieve-related-information).

## Kurzanleitung

| # | Methode | Pfad | Ressource | Zweck | Teilnehmertoken | Admin-Token | `include` | `ids` | Paging |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | GET | `https://learningmanager.adobe.com/primeapi/v2/badges` | `badge` | Listen Sie den Abzeichenkatalog auf | ✅ | ✅ | ❌ | ✅ (max. 10) | Offset |
| 2 | GET | `https://learningmanager.adobe.com/primeapi/v2/badges/{id}` | `badge` | Eine Abzeichendefinition abrufen | ✅ | ✅ | ❌ | – | – |
| 3 | GET | `https://learningmanager.adobe.com/primeapi/v2/users/{userId}/userBadges` | `userBadge` | Auflisten von Abzeichendatensätzen für einen Benutzer (gesammelt, wenn `dateAchieved` vorhanden ist) | Nur ✅ selbst | ✅ beliebiger Benutzer | ✅ | ✅ (max. 10) | Teilnehmer: Versatz; Administrator: Cursor |
| 4 | GET | `https://learningmanager.adobe.com/primeapi/v2/users/{userId}/userBadges/{id}` | `userBadge` | Abrufen eines Abzeichendatensatzes (verdient, wenn `dateAchieved` vorhanden ist) | Nur ✅ selbst | ✅ beliebiger Benutzer | ✅ | – | – |
| 5 | GET | `https://learningmanager.adobe.com/primeapi/v2/users/{userId}/learningObjects/{loId}/userBadges` | `userBadge` | Abzeichendatensätze für einen Benutzer und ein Lernobjekt (erworben, wenn `dateAchieved` vorhanden ist) | ❌ | ✅ beliebiger Benutzer | ✅ | ❌ | Administrator: Cursor |

**Schlüsselbeschränkungen:** Standardseitengröße **10** (einige Listen akzeptieren bis zu 100, wenn `include` nicht verwendet wird; Jede Anforderung mit `include` ist auf 10 beschränkt. ・ `ids` max. **10** ・ Jeder `include`-Pfad max. **7** durch Punkte getrennte Segmente ・ Validierungsfehler und einige Fehler aufgrund fehlender Datensätze geben **HTTP 400** zurück. API-Rollenfehler geben **HTTP 401** zurück, und es können andere Status auftreten. den Status und die verfügbaren Fehlerfelder zusammen überprüfen.

## Was ist die Abzeichen-Funktion und wer richtet sie ein?

Ein **Abzeichen** in Adobe Learning Manager (ALM) ist ein kleiner, gemeinsam nutzbarer digitaler Berechtigungsnachweis - ein Symbol plus ein Name -, der einem Teilnehmer als Anerkennung für eine Leistung gewährt wird. Abzeichen gehören neben Zertifikaten zu den **Errungenschaften** von ALM.

Abzeichendefinitionen werden von einem **Administrator** konfiguriert - nie von Teilnehmern und nie über diese öffentliche API.

### Arbeitsablauf für Administratoren

1. **Erstellen Sie das Abzeichen.**
Öffnen Sie in der Admin-Benutzeroberfläche **Abzeichen** im linken Bereich und erstellen Sie ein Abzeichen, indem Sie ihm einen Namen geben und ein Bild hochladen. Zu diesem Zeitpunkt ist das Abzeichen als eigenständiges Objekt im Abzeichen-Katalog des Kontos vorhanden und ist noch an nichts angehängt. Informationen zu den unterstützten Bildformaten und -größen finden Sie in der Hilfe zu Adobe Learning Manager.

2. **Hängen Sie das Abzeichen an etwas an, das ein Teilnehmer erreichen kann.** Ein Abzeichen ist nur dann sinnvoll, wenn es mit einem der folgenden Elemente verknüpft ist:

   | Ziel anhängen | Konfiguration |
   | --- | --- |
   | **Kurs** | Die Einstellung **Abzeichen** in der Kursinstanz (z. B. Standardinstanz) |
   | **Lernprogramm** | Die Abzeicheneinstellung beim Bearbeiten der Lernprogramminstanz |
   | **Zertifizierung** | Die Zielerreichungseinstellungen der Zertifizierung zusammen mit den Zertifikateinstellungen |
   | **Kenntnisstufe** | Pro Stufe innerhalb einer Qualifikation (siehe unten) |

   **Kenntnisstufen:** Mit der ALM-Kenntnisfunktion können Administratoren mehrere Kenntnisstufen innerhalb einer Kenntnis definieren (z. B. Stufe 1, Stufe 2 und Stufe 3 oder Ihre eigenen Ebenennamen). Jeder Stufe kann ein anderes Abzeichen zugeordnet werden, sodass die Teilnehmer sichtbar durch eine &quot;Abzeichen-Leiter&quot; fortschreiten, während sie sich in einer Qualifikation weiterentwickeln.

3. **Ein Abzeichen einstellen (oder wieder einsetzen).**
Der Lebenszyklusstatus eines Abzeichens ist **Aktiv**, **Eingestellt** oder **Gelöscht**. Ausscheiden aus dem Abzeichen:
   - löscht **nicht**;
   - soll verhindern, dass es an neue Kurse, Programme, Zertifizierungen oder Qualifikationsstufen angehängt wird;
   - gibt sie dennoch über die API an Teilnehmer zurück (Teilnehmer-API-Aufrufe geben Aktiv- und Eingestellt-Badges zurück).

   Bestätigen Sie in Ihrem eigenen Konto, wie sich die Einstellung auf Abzeichen auswirkt, die Teilnehmer bereits besitzen, bevor Sie sich in einem Arbeitsablauf darauf verlassen.

### Wie Abzeichen vergeben werden

Abzeichen werden automatisch **&#x200B;**&#x200B;vergeben. Wenn ein Teilnehmer die zugrunde liegende Leistung erfüllt (den Kurs, das Programm oder die Zertifizierung abschließt oder die Qualifikationsstufe erreicht), erstellt ALM einen **Benutzer-Badge**-Datensatz für diesen Teilnehmer. Teilnehmerbenachrichtigungen sind von den Benachrichtigungseinstellungen Ihres Kontos abhängig. In diesem Handbuch wird keine API-Aktion zum manuellen Ausgeben eines Abzeichens beschrieben.

### Externe Kennzeichen

Das Abzeichenmodell enthält zwei Felder, `externalBadgeId` und `externalBadgeProvider`, die ein ALM-Abzeichen mit einer Abzeichenvorlage in einem externen Abzeichenausgabeservice verknüpfen. Sie werden festgelegt, wenn das Abzeichen mit diesem Dienst verbunden ist. In der aktuellen Implementierung wird dieser Link über die Credly-Verbindung hergestellt. Die Freigabe von verdienten Abzeichen für einen Badgr-Rucksack durch Teilnehmer ist eine separate Funktion und legt diese Felder nicht fest.

- **Badgr-Freigabe (eine separate Funktion; nicht in diesen Feldern widergespiegelt).** Badgr ist eine Open Badges-Plattform von Drittanbietern, Teil der Infrastruktur. Ein Administrator aktiviert die Integration unter **Einstellungen > Allgemein > Badgr-Integration**. Teilnehmer verwenden dann **Badgr konfigurieren**, um ihr ALM-Profil mit einem persönlichen Badgr-Konto zu verknüpfen. Die Badgr-Integration ist in FedRAMP-Konten nicht verfügbar.
- Verdiente ALM-Abzeichen können für diesen externen Badgr-Rucksack freigegeben werden, sodass sie außerhalb von ALM angezeigt und verifiziert werden können.
- Dies ist eine optionale Ebene über der Kernfunktion. **not** ändert die Art und Weise, wie ein Abzeichen in ALM erworben wird - nur dort, wo es angezeigt werden kann.
- Dieses Handbuch behandelt keine API für die Badgr-Verbindung selbst. Es wird in den ALM- und Badgr-Benutzeroberflächen konfiguriert und verwendet.
- `externalBadgeId` und `externalBadgeProvider` können in API-Antworten leer sein, auch wenn die Badgr-Freigabe aktiviert ist, da sie durch die Badgr-Freigabe nicht festgelegt werden. Behandeln Sie sie als optional.

### Gamification ist unabhängig

Gamification-Punkte und Leaderboards sind eine verwandte, aber unabhängige Funktion. Das Flag &quot;`gamificationEnabled`&quot; eines Benutzers steuert, ob ihm Punkte/Leaderboards angezeigt werden. Es hat **keinen Effekt** auf Abzeichen — Abzeichen werden weiterhin für Benutzer angezeigt, bei denen Gamification (Punkte) deaktiviert ist.

## Wo sehen die Teilnehmer Abzeichen auf der Benutzeroberfläche?

### Ansichten von Teilnehmerabzeichen

Die Abzeichen der Teilnehmer werden im Bereich **Eigene Leistungen** des Teilnehmerportals angezeigt. Das genaue Layout (welche Abzeichen angezeigt und wie sie gruppiert werden) kann je nach Konto und Adobe Learning Manager-Version variieren. Vergleiche daher mit deinem eigenen Portal, anstatt dich auf ein festes Layout zu verlassen.

- Abzeichen, die der Teilnehmer noch nicht erworben hat, werden abgeblendet angezeigt, sodass die Teilnehmer sehen können, worauf sie arbeiten können.
- Teilnehmer können erworbene Abzeichen herunterladen: einzeln, alle auf einmal als ZIP-Datei (**Abzeichen herunterladen**) oder als PDF von Abzeichen-Datensätzen (**Abzeichen-Datensätze herunterladen**).
- Downloads von Abzeichenbildern enthalten Abzeichenmetadaten, die dem Open Badges-Standard folgen. Die Adobe Learning Manager-Hilfe gibt an, dass sie Open Badges als Funktion nicht unterstützt. Behandeln Sie das heruntergeladene Bild daher eher als ein freigegebenes Bild mit Metadaten als als eine verifizierte Open Badges-Anmeldeberechtigung.

### Andere Oberflächen

- **Das Profil-/Startseitenbanner:** kleinere Abzeichen-Symbole können neben den Gesamtpunktzahlen und den Qualifikationsstufen der Teilnehmer angezeigt werden. Diese werden auch dann angezeigt, wenn der Punkt-/Leaderboard-Teil von Gamification deaktiviert ist.
- **Benachrichtigungen:** Teilnehmer können je nach den Benachrichtigungseinstellungen des Kontos benachrichtigt werden, wenn ein Abzeichen ausgestellt oder aktualisiert wird.

## Die Abzeichen-API-Familie: overview

Fünf **schreibgeschützte** Endpunkte für zwei Ressourcentypen:

| # | Methode und Pfad | Ressource | Zweck | Wer kann es nennen? |
| --- | --- | --- | --- | --- |
| 1 | `GET /badges` | `badge` | Listet alle im Abzeichen-Katalog des Kontos definierten Abzeichen auf | Administrator und Teilnehmer |
| 2 | `GET /badges/{id}` | `badge` | Abrufen der vollständigen Details einer bestimmten Abzeichendefinition | Administrator und Teilnehmer |
| 3 | `GET /users/{userId}/userBadges` | `userBadge` | Auflisten aller Abzeichen, die ein bestimmter Benutzer tatsächlich erworben hat | Administrator (beliebiger Benutzer) und Teilnehmer (nur Selbstbenutzer) |
| 4 | `GET /users/{userId}/userBadges/{id}` | `userBadge` | Abrufen der Details eines bestimmten Datensatzes mit verdientem Abzeichen | Administrator (beliebiger Benutzer) und Teilnehmer (nur Selbstbenutzer) |
| 5 | `GET /users/{userId}/learningObjects/{loId}/userBadges` | `userBadge` | Listen Sie die Abzeichen auf, die ein bestimmter Benutzer für einen bestimmten Kurs/ein bestimmtes Lernprogramm/eine bestimmte Zertifizierung erworben hat | Nur Administrator |

### `badge` vs. 1`userBadge`

| | `badge` | `userBadge` |
| --- | --- | --- |
| **Stellt** dar | Die *Definition* - Name, Grafik, Lebenszyklusstatus - unabhängig von jeder Person | *Tatsache*, dass ein bestimmter Teilnehmer an einem bestimmten Datum ein Abzeichen über einen bestimmten Kurs/ein bestimmtes Programm/eine bestimmte Zertifizierung/eine bestimmte Kenntnisstufe erhalten hat |
| **Form** | Einfaches Objekt (`id`, `name`, Bild, `state`, Felder für externe Anbieter) | Objekt mit Beziehungen |
| **Beziehungen** | Ohne | `badge` (die Definition), `learner` (der Benutzer), `model` (der Kurs/das Programm/die Zertifizierung oder die Kenntnisstufe, mit der/der sie erworben wurde) |

### Testen in der Swagger-API-Referenz

Öffnen Sie die Referenz für die Region, die Ihr Adobe Learning Manager-Konto hostet. Verwenden Sie für Autorisierungs- und API-Anfragen denselben regionalen Host. Wenn Sie sich nicht sicher sind, welche Region Sie verwenden sollen, bitten Sie Ihren Administrator, die Anmelderegion Ihres Kontos zu bestätigen.

| Kontobereich | Swagger-API-Referenz | API-Host |
| --- | --- | --- |
| USA | [US Swagger-API-Referenz öffnen](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| EU | [Öffnen Sie die EU Swagger-API-Referenz](https://learningmanagereu.adobe.com/docs/primeapi/v2/). | `https://learningmanagereu.adobe.com` |
| APAC | [APAC Swagger-API-Referenz öffnen](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| Frankreich | [Öffnen Sie die Frankreich-Swagger-API-Referenz](https://learningmanagerfr.adobe.com/docs/primeapi/v2/). | `https://learningmanagerfr.adobe.com` |

1. Wählen Sie in **Rolle auswählen** die Option **Teilnehmer** oder **Administrator**, wie für den Endpunkt angegeben. Wählen Sie **Autorisieren** aus und melden Sie sich beim entsprechenden Konto an. Durch Auswahl einer Rolle in der API-Referenz ändern sich die angezeigten Endpunkte. der Anwendung werden keine zusätzlichen Berechtigungen erteilt.
2. Erweitern Sie **badge**, und öffnen Sie den Endpunkt, den Sie testen möchten. Geben Sie den erforderlichen Pfad und die Abfragewerte ein.
3. Wählen Sie **Testen!** , um die Anforderung zu senden. Sie können die für Ihre Rolle und Ihr Konto verfügbaren Endpunkte ausprobieren. Überprüfen Sie **Anforderungs-URL**, den generierten **Curl**-Wert sowie den Antwortstatus und den Text auf derselben Seite. Vergewissern Sie sich, dass die Anforderungs-URL den regionalen Host Ihres Kontos verwendet.
4. Entfernen Sie alle Zugriffstoken und persönlichen Daten aus der Anforderungs-URL, dem Curl-Wert oder der Antwort, bevor Sie sie freigeben.

Alle fünf Abzeichen-Endpunkte in diesem Leitfaden sind `GET` Anforderungen. Geben Sie nur den Pfad und die Abfragewerte ein. senden Sie keine Anforderungstext.

## Von jedem Endpunkt verwendete gängige Konventionen

### Medientyp

Alle Anforderungen und Antworten verwenden den Inhaltstyp JSON:API-style:

```text
application/vnd.api+json;charset=UTF-8
```

- Antworten vom Typ &quot;Liste abrufen&quot; geben mehrere Datensätze zurück. Antworten vom Typ &quot;get one&quot; geben einen einzelnen Datensatz zurück.
- Mit `include` führt die Antwort auch die von Ihnen angeforderten zugehörigen Datensätze zurück.

### Authentifizierung und Umfang

- Für jeden Aufruf ist ein gültiges **OAuth-Trägertoken** erforderlich.
- Die Anwendungsberechtigungen und der angemeldete Benutzer des Tokens bestimmen, welche Vorgänge verfügbar sind. Verwenden Sie die für den Endpunkt erforderlichen Teilnehmer- oder Administratorberechtigungen.
- Die Endpunkte 1 bis 4 erfordern `learner:read` im Teilnehmerkontext oder `admin:read` im Administratorkontext. **Endpunkt 5 erfordert `admin:read` und ist für Teilnehmer nicht verfügbar.**

### Höchstsätze

Die folgenden Werte entsprechen den in der API-Referenz angegebenen Raten. Es handelt sich um informatorische Etiketten, nicht um erzwungene Grenzwerte; siehe den Hinweis zu den Anforderungsbeschränkungen oben in diesem Leitfaden.

| Vorgang | In der API-Referenz angezeigte Teilnehmerrate | In der API-Referenz angezeigte Administratorrate |
| --- | --- | --- |
| `GET /badges` | 15 Anfragen pro Minute | Nicht in der API-Referenz veröffentlicht |
| `GET /badges/{id}` | 20 Anfragen pro Minute | Nicht in der API-Referenz veröffentlicht |
| `GET /users/{userId}/userBadges` | 21 Anfragen pro Minute | Nicht in der API-Referenz veröffentlicht |
| `GET /users/{userId}/userBadges/{id}` | 15 Anfragen pro Minute | Nicht in der API-Referenz veröffentlicht |
| `GET /users/{userId}/learningObjects/{loId}/userBadges` | Nicht verfügbar | Nicht in der API-Referenz veröffentlicht |

Unterhalb dieser Werte platzieren Sie Anfragen und behandeln HTTP 429 wie oben in diesem Handbuch beschrieben.

### Paginierung

| Parameter | Standard | Hinweise |
| --- | --- | --- |
| `page[offset]` | `0` | Abzeichenkataloglisten und Teilnehmerbenutzer-Abzeichenlisten. Die Liste &quot;admin userBadges&quot; ignoriert sie und verwendet `page[cursor]`. |
| `page[limit]` | `10` | Verwenden Sie 10 für tragbares Verhalten. Einige Listen akzeptieren bis zu 100, wenn `include` nicht verwendet wird. mit `include` ist das Maximum 10. Größere Seiten in Ihrem Konto testen, bevor Sie sich auf sie verlassen |
| `page[cursor]` | – | Admin userBadges list endpoints (3 und 5). Teilnehmerendpunkt 3 verwendet Offset. Fahren Sie mit dem zurückgegebenen Cursor und demselben Benutzer, denselben Filtern und derselben Sortierung fort. Ein Cursor, der keine Zahl ist, wird als Anfang der Liste behandelt. |

Verwenden Sie einen zurückgegebenen `page[cursor]`-Wert nur, um die aktuelle Anforderungssequenz mit demselben Anforderungskontext fortzusetzen. Es handelt sich nicht um einen garantierten stabilen Schnappschuss, eine gespeicherte Position für eine spätere Synchronisierung oder einen Änderungsfeed. Datensätze können sich ändern, während Sie Seiten einfügen, sodass die Ergebnisse dedupliziert und erneut überprüft werden. Siehe [Caveat 9](#important-usage-notes). Die letzte Seite kann auch nach einer ganzen Seite leer sein.

### Paginierung

| Ressource | Sortierfeld | Zulässige Werte | Standard |
| --- | --- | --- | --- |
| `badge` Listen | `name` | `name`, `-name` | `name` (aufsteigend) |
| `userBadge` Listen | `dateAchieved` | `dateAchieved`, `-dateAchieved` | `dateAchieved` (aufsteigend - **älteste zuerst**) |

> Die meisten UIs mit &quot;aktuellem Erfolg&quot; wünschen `sort=-dateAchieved`.

### Filterung nach ID (`ids`)

- Unterstützt auf `GET /badges` und `GET /users/{userId}/userBadges`.
- Ruft einen bekannten Stapel von Datensätzen in einem Aufruf ab.
- **Maximal 10 ID** pro Aufruf, als durch Kommas getrennte Werte gezählt (eine wiederholte ID zählt erneut). Dies ist eine separate Chargenbeschränkung: Wenn eine größere Seite ohne Einbeziehung verwendet wird, werden nicht mehr IDs in einem Stapel autorisiert.
- Wenn `ids` angegeben wird, werden keine Paging-Parameter angewendet.
- Verwenden Sie am `GET /users/{userId}/userBadges` die für den Benutzer zurückgegebenen Zuschlag-IDs in der URL. Teilnehmeranforderungen und normale Administrator-Batchanforderungen weisen IDs zurück, die einem anderen Benutzer mit `INCORRECT_FIELD_VALUE` gehören; Der Administratorzugriff ist nicht berechtigt, Auszeichnungen von verschiedenen Zielbenutzern zu mischen.

### `include` Drillings in Beziehungen

- **Nur** wird für die `userBadge` Endpunkte unterstützt (die flache `badge`-Ressource hat nichts einzuschließen).
- Mehrere Pfade können durch Kommas getrennt übergeben werden: `include=badge,learner,model`
- **Jeder einzelne gepunktete Pfad** (z. B. `model.skill.levels`) kann bis zu **7 durch Punkte getrennte Segmente** sein. Die Begrenzung gilt pro Pfad, nicht für den kombinierten `include`-Wert.
- Pfade aus dem eigentlichen Beziehungs-Graf auswählen. Nutzketten können drei Segmente überschreiten, z. B. `model.skill.levels.badge` oder `model.skills.skillLevel.skill`; Die Sieben-Segment-Kappe ist kein Versprechen, dass jede mögliche Kette unterstützt wird. Siehe [Verwenden von include zum Abrufen zugehöriger Informationen](#use-include-to-retrieve-related-information).
- Jeder Pfad, der nicht mit einer echten Beziehung übereinstimmt, wird **vollständig zurückgewiesen**. Rechtschreibprüfung und Groß-/Kleinschreibung.

### Mit include können Sie zugehörige Informationen abrufen.

>[!NOTE]
>
>Beispiele: Beispiel-IDs und gekürzte Antworten. Ersetzen Sie IDs durch Werte aus Ihrem Konto. Verfügbare Felder und zugehörige Informationen hängen von den Berechtigungen des Anrufers und den Kontoeinstellungen ab.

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

**Das Modell ist kein universeller JSON-Schlüssel.** Auf den Abzeichenendpunkten ist es nur eine Beziehung auf `userBadge`.

Die Daten einer Beziehung können ein **{type,id}**-Objekt, ein Array solcher Objekte oder null/leer sein. Ein Typ/ID-Verknüpfungsobjekt ist nicht das vollständige zugehörige Objekt. Die vollständigen Attribute werden, wenn sie zurückgegeben werden, durch Übereinstimmungen von **Typ und ID** in Included gefunden, nicht durch Verwendung von included\[0].

#### Beginnen Sie mit einem unvoreingenommenen Anruf und erweitern Sie dann absichtlich

1. Rufen Sie den unterstützten Endpunkt &quot;**&quot; ohne &quot;include**&quot; auf, und bestätigen Sie die Rolle/das Konto, den primären Datentyp, die benötigten Attribute und jede tatsächlich zurückgegebene Beziehungsverknüpfung.
2. Wenn die gewünschte Beziehung fehlt, schließen Sie nicht sofort, dass kein zugehöriger Datensatz vorhanden ist. Bei einigen standardmäßigen/teilweisen Antworten entfällt die Verknüpfung. Inspect das Ressourcenmodell im Verweis unter der **gleichen Rolle** und bestätigen Sie, dass die vom Endpunkt veröffentlichten Inhalte enthalten sind.
3. Fordern Sie einen gültigen Beziehungsnamen an, z. B. include=model auf einem userBadge. Vorhandene Filter, Sortierung, Seitengröße und Rolle unverändert lassen. **?include= verwenden...**, wenn keine Abfrageparameter vorhanden sind; **\&amp;include= verwenden...**, wenn bereits eine Abfragezeichenfolge vorhanden ist.
4. Lesen Sie die `relationships.<name>.data` der primären Ressource. Lösen Sie jede Verknüpfung für das flache eingeschlossene Array durch das Paar **(type,id)** auf, und lesen Sie dann die Attribute der übereinstimmenden Ressource.
5. Inspect die eigenen Beziehungen der zugeordneten Ressource oder die Feldliste an. Erweitern Sie den ursprünglichen Include-Pfad um einen Punkt und den Namen der **nächsten Beziehung**, nicht um den Typ, die ID oder den Attributnamen.
6. Wiederholen Sie diesen Vorgang nur für die Informationen, die Sie tatsächlich benötigen. Die Tiefe &quot;Pfad einschließen&quot; ist auf sieben Segmente begrenzt. Ein syntaktisch gültiger Pfad überschreibt immer noch keine Berechtigungen, nicht verfügbaren Daten, Endpunktbeschränkungen oder Funktionskonfigurationen.

In den Beispielen werden zur besseren Lesbarkeit die übergeordneten Pfade und die tiefer liegenden Pfade explizit aufgeführt. Verlassen Sie sich nicht auf eine angenommene Bestellung im Lieferumfang. Eine tiefere zusammengesetzte Antwort bleibt **flach auf oberster Ebene enthalten**; ALM muss nicht das gesamte skill-Objekt in das vollständige skillLevel-Objekt verschachteln.

#### Pfadgrammatik: nur Beziehungsnamen

| Wert einschließen | Interpretation |
| --- | --- |
| **badge,model** | Zwei gleichrangige Beziehungen vom primären userBadge |
| **model.skill** | Folgen Sie dem Modell, und wählen Sie dann die Qualifikationsbeziehung der eingeschlossenen skillLevel aus. |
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
- Ein Fehler beim Laden einer eingeschlossenen Ressource führt nicht immer zu einer Fehlerantwort. `included` kann partiell sein. Vergleichen Sie alle Verknüpfungen in `data` mit `included`, bevor Sie sich auf das Ergebnis verlassen.
- Ein Modell mit Beziehungen beweist nicht selbst, dass **dieser Endpunkt/diese Rolle** Include unterstützt. Überprüfen Sie zuerst die Endpunktparametertabelle.
- Erstellen Sie keine Anschlussendpunkte durch Pluralisieren von Typ oder Splitting-IDs. Verwenden Sie nur separat dokumentierte Detail-APIs für die zurückgegebene Ressourcenfamilie und die zulässige Rolle oder einen unterstützten verwandten Link. Bevor Sie ein Bearer-Token an eine zurückgegebene URL senden, erzwingen Sie Ihre genehmigte Ursprungs- und Autorisierungsrichtlinie.
- Ungültige Beziehungsnamen können MODEL\_PATH\_DOESNT\_EXIST; Über-Deep-Pfade können zu TOO\_LONG\_MODEL\_PATH führen. Andere Endpunktbeschränkungen können als BAD\_REQUEST fehlschlagen. Inspect-Fehlerfelder enthalten eine Standardeigenschaft für Fehler, anstatt anzunehmen, dass jede Antwort eine Standardfehlereigenschaft aufweist.
- &quot;Einschließen&quot; reduziert eine zulässige größere Seite auf die normale 10-Datensatz-Obergrenze. Beginnen Sie mit Seite\[limit]=10, und behalten Sie den normalen Seitenumbruch bei. , einschließlich einer zugehörigen Sammlung, ist nicht der Nachweis, dass jeder zugehörige Datensatz ohne seine eigenen Grenzen zurückgegeben wird.
- Hierbei handelt es sich um exemplarische Vorgehensweisen in Form von Lesevorgängen, nicht um den Nachweis des abgeschlossenen Lernprozesses, einer erworbenen Berechtigung, der aktuellen Berechtigung oder der Berechtigung, die Daten öffentlich legen.

#### Include-Support-Karte für Abzeichenendpunkte

| Vorgang | Veröffentlichte einschließen für | Erste Erweiterung/tiefer gelegener Pfad | Aus dem Ergebnis auslesen |
| --- | --- | --- | --- |
| GET/Abzeichen | Keine Rolle | Keine: Abzeichendefinitionen haben keine Beziehungen | data\[].attributes.name/imageUrl/state |
| GET /badges/{id} | Keine Rolle | Ohne | data.attributes.name/imageUrl/state |
| GET /users/{userId}/userBadges | Teilnehmer selbst Administrator | badge,model; dann unten ein modelltypgerechter Pfad | Jede data\[].relations.model.data; aufgelöster Kompromiss |
| GET /users/{userId}/userBadges/{id} | Teilnehmer selbst Administrator | badge,model; dann unten ein modelltypgerechter Pfad | data.relations.model.data; aufgelöster Kompromiss |
| GET /users/{userId}/learningObjects/{loId}/userBadges | Nur Administrator | badge,model; Modellpfade für Lernobjekte | Modellverknüpfung jedes Preises; nicht nur das konfigurierte Abzeichen |

Ein sauberer /badges- oder /badges/{id}-Aufruf kann nicht erweitert werden, um anzuzeigen, wer ein Abzeichen erworben hat: Es gibt keine umgekehrte Beziehung oder Include-Parameter für diese Operationen. Verwenden Sie einen zulässigen userBadge-Vorgang pro Benutzer für Prämiendaten. Erstellen Sie weder include=users noch include=userBadges in einem Badge-Definitionsaufruf.

#### Abzeichenbeispiel A: Clean Detail Call, keine Include

Verwenden Sie die Benutzer-ID und die Prämienkennung, die für das autorisierte Konto zurückgegeben werden. Das nächste Beispiel zeigt ein Abzeichen, das beim Erreichen einer Kenntnisstufe erworben wurde. Bei einigen Antworten werden Beziehungsdetails so lange ausgelassen, bis Sie sie angefordert haben.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1065991_COMPETENCY_279445_1
```

```json
{
  "data": {
    "id": "48213_1065991_COMPETENCY_279445_1",
    "type": "userBadge",
    "attributes": {
      "dateAchieved": "2026-06-02T10:15:00.000Z",
      "modelType": "skillLevel"
    }
  }
}
```

Lesen Sie **data.type = userBadge** und **data.attributes.modelType = skillLevel**. Dies weist Sie auf die erwartete Einkommensmodellfamilie hin, aber die obige Antwort enthält **keine Identifizierung des Modells**. Extrahieren Sie keine ID aus der Prämie. Die Feldliste &quot;userBadge&quot; gibt an, dass das Modell eine Beziehung ist. Der nächste unterstützte Schritt ist daher &quot;include=model&quot;.

#### Abzeichenbeispiel B: nach dem Modell fragen

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1065991_COMPETENCY_279445_1?include=model
```

```json
{
  "data": {
    "id": "48213_1065991_COMPETENCY_279445_1",
    "type": "userBadge",
    "attributes": {
      "dateAchieved": "2026-06-02T10:15:00.000Z",
      "modelType": "skillLevel"
    },
    "relationships": {
      "model": {
        "data": {
          "id": "279445_1",
          "type": "skillLevel"
        }
      }
    }
  },
  "included": [
    {
      "id": "279445_1",
      "type": "skillLevel",
      "attributes": {
        "name": "Beginner",
        "level": "1"
      }
    }
  ]
}
```

1. Lesen Sie **data.relations.model.data**: {type: skillLevel, id: 279445_1}.
2. Suchen Sie den Eintrag in **included\[]**, dessen Typ skillLevel und id 279445_1 ist.
3. Lesen Sie die **attribute.name** (Anfänger) und **attribute.level** (&quot;1&quot;) dieses Eintrags.
4. Ein skillLevel-Modell hat eine **skill**-Beziehung. Wenn diese Verknüpfung in dieser gekürzten Antwort fehlt, bestätigen Sie sie in der Referenz zu skillLevel. nicht schließen, dass die Fähigkeit hat kein Elternteil nur aus ausgelassenen Verknüpfung.

Lesen Sie **not** data.attributes.model.name, included.model oder data.relations.model.attributes.name. Die Verknüpfung und die gesamte zugehörige Ressource sind separate JSON-Strukturen.

#### Beispiel für Abzeichen C: Drill in übergeordnete Kenntnisse und Ebenen

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1065991_COMPETENCY_279445_1?include=badge,model,model.skill,model.skill.levels
```

```json
{
  "data": {
    "id": "48213_1065991_COMPETENCY_279445_1",
    "type": "userBadge",
    "attributes": {
      "dateAchieved": "2026-06-02T10:15:00.000Z",
      "modelType": "skillLevel"
    },
    "relationships": {
      "badge": {
        "data": {
          "id": "1065991",
          "type": "badge"
        }
      },
      "model": {
        "data": {
          "id": "279445_1",
          "type": "skillLevel"
        }
      }
    }
  },
  "included": [
    {
      "id": "1065991",
      "type": "badge",
      "attributes": {
        "name": "Cloud Security Fundamentals"
      }
    },
    {
      "id": "279445_1",
      "type": "skillLevel",
      "attributes": {
        "name": "Beginner",
        "level": "1"
      },
      "relationships": {
        "skill": {
          "data": {
            "id": "279445",
            "type": "skill"
          }
        }
      }
    },
    {
      "id": "279445",
      "type": "skill",
      "attributes": {
        "name": "Cloud Security"
      },
      "relationships": {
        "levels": {
          "data": [
            {
              "id": "279445_1",
              "type": "skillLevel"
            },
            {
              "id": "279445_2",
              "type": "skillLevel"
            }
          ]
        }
      }
    },
    {
      "id": "279445_2",
      "type": "skillLevel",
      "attributes": {
        "name": "Advanced",
        "level": "2"
      }
    }
  ]
}
```

Die vollständigen Objekte sind alle gleichrangigen Objekte in **Eingeschlossen[]**. Gehen Sie folgendermaßen vor:

| Schritt | Leseschlüssel | Übereinstimmung in Daten/eingeschlossen | Wert, den Sie dann lesen können |
| --- | --- | --- | --- |
| Zuerkennung des konfigurierten Abzeichens | data.relations.badge.data | Abzeichen 1065991 | attributes.name |
| Auszeichnung auf erreichtem Niveau | data.relations.model.data | skillLevel, 279445_1 | attributes.name / level |
| Stufe erreicht für übergeordnete Kenntnisse | Matched skillLevel.relations.skill.data | Geschick, 279445 | attributes.name |
| Übergeordnete Kenntnisse auf eigener Ebene | Skill.relations.levels.data[] | jede skillLevel nach Typ/ID | attribute.name / level jeder Ebene |

Die gleiche skillLevel 279445_1 ist das primäre Modell und eine der Kenntnisstufen. Es erscheint einmal in diesem Beispiel enthalten; nie ein eingeschlossenes Objekt pro Auftreten einer Beziehung oder eine bestimmte Array-Reihenfolge annehmen.

Ein weiterer unterstützter Beziehungspfad ist **model.skill.levels.badge** (vier Segmente), um Abzeichen anzufordern, die auf den Kenntnisstufen konfiguriert sind. Für einige Ebenen ist kein Kennzeichen konfiguriert. dies schafft nicht eine oder beweist es war verdient. Behalten Sie die übergeordneten Pfade bei Bedarf bei, um eine klare zusammengesetzte Antwort zu erhalten.

#### Abzeichenbeispiel D: wenn das Modell stattdessen ein Lernobjekt ist

Wenn **attributes.modelType = learningObject** und der Typ der zurückgegebenen Modellverknüpfung learningObject ist, lösen Sie dieses Objekt zuerst auf, und überprüfen Sie **attributes.loType**. Kurse, Lernprogramme und Zertifizierungen teilen sich den Ressourcentyp learningObject . Sie verfügen nicht über die einzigartige Qualifikationsbeziehung einer skillLevel.

| Beabsichtigtes Modell | Gültige nächste Pfade | Nicht das Gleiche |
| --- | --- | --- |
| skillLevel | model.skill; model.skill.levels; model.skill.levels.badge | modelType ist kein Beziehungssegment |
| learningObject | model.skills; model.skills.skillLevel; model.skills.skillLevel.skill | model.skill ist nicht die Skill-Tag-Sammlung des LO. |

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1067320_COURSE_3750881_4186917?include=badge,model
```

Identifizieren Sie mit der ersten Anforderung den verknüpften Datensatz des Preises. Verwenden Sie für ein Abzeichen, das über einen Kurs, ein Lernprogramm oder eine Zertifizierung erworben wurde, die zurückgegebene ID dieses Awards, bevor Sie die unten aufgeführten Lernobjektbeziehungen anfordern.

```text
include=badge,model,model.skills,model.skills.skillLevel,model.skills.skillLevel.skill
```

Bei einem eingeschlossenen Lernobjekt befindet sich der Anzeigename in **attributes.localizedMetadata\[].name** und nicht in einer einfachen &quot;attributes.name&quot;. Bei einer gemischten Prämienliste wird auf jede tatsächliche Modellverbindung/jeden tatsächlichen Modelltyp verzweigt. Ich gehe nicht davon aus, dass für jede Auszeichnung ein tiefer gehender Weg sinnvoll ist. Die Gültigkeit des Grafen eines tiefer liegenden Pfads stellt nicht sicher, dass für jeden Datensatz, jede Funktion oder jede Rolle ein ausgefüllter Wert vorhanden ist.

### &quot;Erzwungene&quot; Beziehungen/Attribute

- Ein Feld mit der Markierung &quot;**\[erzwungen]**&quot; enthält möglicherweise immer noch einen leeren Wert oder verweist auf Informationen, die für den Aufrufer nicht verfügbar sind. Überprüfen Sie die zurückgegebene Beziehung und den entsprechenden `included`-Datensatz, bevor Sie die zugehörigen Attribute lesen.
- **Weder `badge` noch `userBadge` verfügen über erzwungene Felder.**
- Wenn die `model`-Elemente eines `userBadge`-Elements in ein volles Lernobjekt (Kurs/Programm/Zertifizierung) aufgelöst werden, werden mehrere der Felder von *diesem*-Objekt erzwungen. Weitere Informationen finden Sie in der [Lernobjekttabelle](#learning-object-key-fields).

### Fehlerantworten

Überprüfen Sie den Antwortstatus und die Fehlerinformationen, die mit der Anforderung zurückgegeben wurden. Fehlerdetails werden möglicherweise in `code`, `title`, `source.info` oder `meta` angezeigt. Nicht jede Antwort enthält dieselben Felder. Ordnen Sie die Nachricht den folgenden Schritten zu.

Bei Anfragevalidierungsfehlern wird in der Regel HTTP 400 und bei API-Rollenprüfungen HTTP 401 verwendet. Dienstfehler können andere Status zurückgeben, einschließlich HTTP 503. nicht alle 5xx als eine Nur-Gateway-Antwort klassifizieren. Inspect zeigt den aktuellen HTTP-Status und die verfügbaren Fehlerfelder an.

>[!IMPORTANT]
>
>Korrigieren Sie identifizierbare Validierungsfehler vor einem erneuten Versuch. Eine generische HTTP 400 identifiziert die Ursache nicht für sich selbst. Überprüfen Sie die Nachricht und die Zielkonfiguration, anstatt davon auszugehen, dass jeder dieser Fehler dauerhaft ist.

#### Fehlercode-Referenz

Verwenden Sie die folgenden Fehlernamen, wenn sie in der Antwort vorhanden sind. Die Schritte gelten auch, wenn dasselbe Problem als Nachricht beschrieben wird.

#### Zugriffstoken- oder Anmeldeproblem (`UNAUTHORIZED_ACCESS`, HTTP 401)

1. Überprüfen Sie, ob die Anforderung `Authorization: Bearer <access-token>` enthält und ob das Token zum richtigen regionalen Konto gehört. Aktualisieren Sie ein abgelaufenes Token über den unterstützten OAuth-Flow.
2. Ein Token, dessen gewährte Berechtigungen nicht mit der vom Endpunkt benötigten Rolle übereinstimmen, wird ebenfalls mit HTTP 401 abgelehnt. Bitten Sie den **Integrationsadministrator**, **Anwendungen** zu öffnen, wählen Sie die Anwendung aus und überprüfen Sie die Teilnehmer- oder Administratorberechtigungen. Bitten Sie den **Administrator** zu bestätigen, dass die Person, die die Anwendung autorisiert, über die erforderliche Rolle und ein aktives Konto verfügt.
3. Rufen Sie `GET /user` mit dem Token an, um den angemeldeten Benutzer zu bestätigen, bevor Sie die ursprüngliche Anforderung wiederholen. Ein Autor muss Kursinhalte nicht ändern, um ein Token-Problem zu beheben.

#### Der Datensatz ist nicht verfügbar (`OBJECT_DOESNT_EXIST`, HTTP 400).

1. Überprüfen Sie den Host und das Konto der Region und kopieren Sie die ID aus einer Antwort auf eine autorisierte Liste. Verwenden Sie die vollständige ID und den richtigen Ressourcentyp. Ein fehlender oder ausgeblendeter Datensatz gibt HTTP 400 zurück, nicht HTTP 404.
2. Bitten Sie den **Administrator**, zu bestätigen, dass der Benutzer oder das Abzeichen im Konto vorhanden ist und dass der Teilnehmer den gewünschten Zugriff hat.
3. Bitten Sie den **Autor** zu bestätigen, dass der mit dem Abzeichen verknüpfte Inhalt veröffentlicht wurde und die gewünschte Instanz verfügbar ist. Wenn der Datensatz absichtlich gelöscht oder zurückgezogen wird, verwenden Sie den entsprechenden verfügbaren Datensatz, anstatt dieselbe ID erneut zu versuchen.

#### Der Benutzer und der Datensatz stimmen nicht überein (`USER_MISMATCH`, `INCORRECT_FIELD_VALUE` oder eine Besitzmeldung).

1. Verwenden Sie `GET /user`, um den aktuellen Anrufer zu identifizieren. Für den Selbstzugriff nur für Teilnehmer verwenden Sie diese Benutzer-ID. Bestätigen Sie bei einer Administratoranfrage, dass der Abzeichendatensatz dem Benutzer in der URL gehört.
2. Bitten Sie den **Administrator**, den gewünschten Teilnehmer in **Benutzer** und die Leistung dieses Teilnehmers zu bestätigen. Kopieren Sie Datensatz-IDs von der entsprechenden benutzerspezifischen Lese-API, anstatt sie zu erstellen.
3. Korrigieren Sie das Benutzer-/Datensatzpaar und versuchen Sie es erneut. Durch eine Änderung der Autoren- oder Benutzeroberflächenrolle kann die Einschränkung der Selbststeuerung für Teilnehmertoken nicht entfernt werden.

#### Wert oder Datentyp nicht akzeptiert (`FIELD_TYPE_INCORRECT`, `INCORRECT_FIELD_VALUE` oder HTTP 400)

1. Überprüfen Sie den Parameternamen, die Groß-/Kleinschreibung, die zulässigen Werte und das Format in der Endpunkttabelle. Senden Sie eine Zahl als Zahl und IDs als Zeichenfolgen.
2. Wenn der Wert aus der Kontokonfiguration stammt, bitten Sie den **Administrator**, die zulässigen Auswahlmöglichkeiten zu bestätigen. Wenn er sich auf einen Kurs, ein Modul, eine Qualifikation oder eine Instanz bezieht, bitten Sie den **Autor** zu überprüfen, ob das Element wie vorgesehen konfiguriert ist.
3. Rufen Sie neue IDs über die entsprechende Lese-API ab und versuchen Sie es erneut, sobald die Anforderung korrigiert wurde. Ändern Sie keine Einstellungen für nicht zugehörige Konten, damit ein ungültiger Wert übergeben wird.

#### Ein Pfad für verwandte Informationen ist nicht verfügbar (`MODEL_PATH_DOESNT_EXIST`).

1. Entfernen Sie `include`, und bestätigen Sie, dass der einfache Aufruf erfolgreich ist. Überprüfen Sie, ob der Endpunkt und die Rolle `include` unterstützen.
2. Verwenden Sie die Antwortbeziehungen und das Modell in der Swagger-API-Referenz, um jeweils eine Beziehung hinzuzufügen. Verwenden Sie nur Beziehungsnamen, nicht `data`, `included`, Attributnamen oder IDs.
3. Wenn der Pfad gültig ist, aber ein zugehöriger Wert leer ist, bitten Sie den **Autor**, die entsprechende Kenntnis, das Abzeichen, die Instanz oder die Inhaltszuordnung zu überprüfen. Bitten Sie den **Administrator**, den Zugriff zu überprüfen. Durch eine Konfigurationsänderung kann ein nicht unterstützter Beziehungsname nicht gültig gemacht werden.

#### Ein Include-Pfad ist zu lang (`TOO_LONG_MODEL_PATH`).

1. Zählen Sie die durch Punkte getrennten Beziehungsnamen in jedem durch Kommas getrennten Include-Pfad. Positionieren Sie jeden Pfad innerhalb von sieben Segmenten.
2. Teilen Sie eine lange Anforderung in ein kleineres Include und einen separat unterstützten Detailaufruf auf. Behalten Sie das Konto und die Benutzerberechtigungen bei.
3. Für die Pfadlänge ist keine Änderung der Benutzeroberfläche für Administratoren oder Autoren erforderlich. Bestätigen Sie den Zugriff separat, wenn die kürzere Anforderung das zugehörige Element immer noch nicht abrufen kann.

#### Es wurden zu viele IDs angegeben (`BAD_REQUEST`; message: Die maximale Anzahl der IDs, die gleichzeitig übergeben werden können, beträgt 10).

1. Zählen Sie die übermittelten IDs, einschließlich Duplikate. Belassen Sie jede Anforderung auf maximal 10 IDs und verwenden Sie das exakte kommagetrennte Format, das für den Endpunkt erforderlich ist.
2. Entfernen Sie leere Einträge, Klammern oder Anführungszeichen aus kommagetrennten Abfragelisten.
3. Größere Lookups in Stapeln aufteilen. Keine Administrator- oder Autoreneinstellung erhöht dieses Anforderungslimit.

#### Die angeforderte Seitengröße ist zu groß (`PAGE_LIMIT_OVER_MAX`).

1. Legen Sie `page[limit]=10` fest und wiederholen Sie den Vorgang. Jede Anforderung mit `include` ist auf 10 Datensätze pro Seite beschränkt.
2. Behalten Sie beim Lesen nachfolgender Seiten die Rolle, die Filter und die unterstützten Fortsetzungswerte bei. Überprüfen Sie die Swagger-API-Referenz, bevor Sie eine größere Seite ohne `include` verwenden.
3. Es müssen keine Inhaltseinstellungen von einem Administrator oder Autor geändert werden. Für dauerhafte Drosselung oder Beschränkungen bitten Sie den **Integrationsadministrator**, den Anwendungsdatenverkehr zu überprüfen, und wenden Sie sich bei Bedarf an den Adobe Learning Manager-Support.

#### Die Methode bzw. die Header werden nicht akzeptiert (HTTP 400; Andere HTTP-Status können ebenfalls auftreten)

HTTP 400 kann die genauen Titel &quot;`Method Not Supported`&quot; oder &quot;`Unsupported Media Types`&quot; verwenden. Ein anderer Status identifiziert nicht per se, welcher Dienst ihn zurückgegeben hat.

1. Überprüfen Sie, ob jede Abzeichenanforderung `GET` verwendet und ob der `Accept`-Header `application/vnd.api+json` zulässt. Senden Sie keinen Anforderungstext.
2. Überprüfen Sie die URL für die Endpunkttabelle, einschließlich der Benutzer- und Datensatz-IDs.
3. Es sind keine Änderungen am Inhalt des Autors oder Administrators erforderlich. Bitten Sie den **Integrationsadministrator**, einen Proxy oder eine Middleware nur dann zu überprüfen, wenn die Methode oder die Header neu geschrieben werden.

#### Anforderungen sind eingeschränkt (HTTP 429)

1. Halten Sie Anforderungen an, und folgen Sie `Retry-After`, wenn sie zurückgegeben werden. Weitere Informationen zu den Teilnehmerlimits, die für jeden Endpunkt gelten, finden Sie unter [Ratenlimits](#rate-limits).
2. Bitten Sie den **Integrationsadministrator**, parallele Aufträge, wiederholte Abfragen und andere Anwendungen, die dasselbe Konto verwenden, zu überprüfen. Reduzieren Sie parallele Anforderungen und verwenden Sie Paging oder Stapel innerhalb der unterstützten Grenzen.
3. Wiederholen Sie den Vorgang mit einer begrenzten Verzögerung. Ein Autor muss die Lerninhalte nicht ändern.

#### Die Anforderung konnte nicht abgeschlossen werden (`ERROR_OTHER`, `ERROR_INTERNAL` oder HTTP 5xx).

1. Notieren Sie den Antwortstatus, die Fehlermeldung und jede beliebige Anforderungs-ID. Entfernen Sie Token, Geheimnisse, signierte URLs und persönliche Daten, bevor Sie die Diagnose freigeben.
2. Bei einer HTTP 5xx-Antwort versuchen Sie es nach einer kurzen, begrenzten Wartezeit erneut. Überprüfen Sie bei einem HTTP 400-Fehler mit einem generischen Fehlertitel das Ziel und die verfügbaren Informationen. Korrigieren identifizierter Anforderungsfehler; einen nicht erklärten Fehler untersuchen, bevor Sie ihn wiederholen.
3. Bitten Sie den **Administrator**, den Zieldatensatz zu überprüfen, und den **Autor**, den zugehörigen Inhalt zu überprüfen, wenn die Meldung ein Inhaltsproblem identifiziert. Wenn das Problem weiterhin besteht, wenden Sie sich mit der geschwärzten Anfrage und Antwort an den Adobe Learning Manager-Support.

#### Das Lernen ist abgeschlossen, aber ein erworbenes Abzeichen fehlt

1. Bestätigen Sie die Teilnehmer- und Lernobjekt-IDs und überprüfen Sie die `userBadges` des Teilnehmers anstelle der Abzeichenliste für das Konto. Auf dem Endpunkt für jedes Lernobjekt (Endpunkt 5) muss die Lernobjekt-ID ihr Typpräfix enthalten, und ein Teilnehmer ohne Prämie für dieses Lernobjekt erhält einen HTTP 400-Fehler und keine leere Liste. Auf den anderen Endpunkten bedeutet eine leere erfolgreiche Liste, dass keine entsprechende Prämie zurückgegeben wurde.
2. Bitten Sie den **Administrator**, **Abzeichen** zu öffnen und das Abzeichen zu bestätigen. Überprüfen Sie dann den Teilnehmer und die beabsichtigte Kurs- oder Lernprogramminstanz. Vergewissern Sie sich, dass das Abzeichen für die richtige Instanz konfiguriert wurde und wann es angehängt wurde.
3. Bitten Sie den **Autor**, die Anforderungen für den Kursabschluss oder die Kenntnisstufe zu überprüfen, die dem Abschluss zugeordnet ist. Bestätigen Sie den tatsächlichen Abschluss des Teilnehmers. Ob ein Abzeichen, das nach dem Abschluss des Kurses durch einen Teilnehmer angehängt wurde, diesem Teilnehmer verliehen wird, hängt vom Verhalten Ihres Kontos ab; mit einem Testteilnehmer bestätigen. Erstellen Sie keine Prämie, indem Sie die Leseanforderung ändern.

#### Eine Assertion-URL gibt JSON anstelle eines Abzeichenbilds oder einer PDF zurück.

1. Verwenden Sie `assertionUrl` für Prämieninformationen. Verwenden Sie die `imageUrl` des enthaltenen Abzeichens nur für die konfigurierte Grafik. Es ist nicht unbedingt ein teilnehmerspezifisches herunterladbares Abzeichen.
2. Bitten Sie den **Administrator**, das erworbene Abzeichen des Teilnehmers im Teilnehmererlebnis zu überprüfen und den unterstützten Arbeitsablauf zum Herunterladen oder Exportieren von Abzeichen zu verwenden. Wenn ein externer Anbieter verwendet wird, stellen Sie sicher, dass die Option zum Verbinden und Freigeben verfügbar ist.
3. Ändern Sie nicht die URL-Erweiterung. Es ist keine Änderung des Autoreninhalts erforderlich, um eine JSON-versus-Datei-Download-Annahme zu korrigieren.

### Beispiele für Antworten

Verwenden Sie den HTTP-Status und alle Details in der Antwort, um die entsprechenden Schritte zur Fehlerbehebung auszuwählen. Das folgende Beispiel zeigt eine Fehlerantwort. Eine leere erfolgreiche Antwort muss nicht als JSON analysiert werden.

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {"info": "6210"}
}
```

## Referenz: Objektfeldtabellen

Freigegebenes Glossar für jedes Feld und jede Beziehung an den fünf Endpunkten. Endpunktabschnitte verweisen auf diesen Abschnitt.

### Abzeichen: Felder

| Feld | Beispielwert | Bedeutung |
| --- | --- | --- |
| `id` | `6210` | Eindeutige Identifizierung dieser Abzeichendefinition |
| `type` | `badge` | Immer `badge` |
| `name` | `Cloud Security Fundamentals` | Anzeigename, angezeigt für Administratoren und Teilnehmer |
| `imageUrl` | `https://cdn.example.adobelearningmanager.com/badges/6210.png` | Gehostete URL der Badge-Grafik |
| `state` | `Active` | Lebenszyklusstatus — `Active` (weiterhin anfügbar/erreichbar), `Retired` (nicht mehr neu anfügbar) oder `Deleted`. Teilnehmeraufrufe geben nur `Active` und `Retired` Abzeichen zurück. Admin-Aufrufe können jeden Status zurückgeben |
| `externalBadgeId` | *(leer, sofern nicht verknüpft)* | Die ID der Abzeichenvorlage im verbundenen externen Abzeichendienst; nur vorhanden, wenn das Abzeichen mit diesem Dienst verknüpft ist |
| `externalBadgeProvider` | *(leer, sofern nicht verknüpft)* | Name des externen Abzeichendienstes, mit dem das Abzeichen verknüpft ist (z. B. Credly); leer, wenn nicht extern verknüpft. Badgr-Freigabe legt dieses Feld nicht fest |

Beziehungen: **keine**. Erzwungene Felder **keine**.

### UserBadge: Felder

| Feld | Beispielwert | Bedeutung |
| --- | --- | --- |
| `id` | `48213_1067320_COURSE_3750881_4186917` | Eindeutige Identifizierung dieses Datensatzes mit Verdienstabzeichen. **Eine zusammengesetzte Zeichenfolge, keine fortlaufende Zahl** — siehe Hinweis unten |
| `type` | `userBadge` | Immer `userBadge` |
| `assertionUrl` | `https://cdn.example.adobelearningmanager.com/assertions/48213_1067320_COURSE_3750881_4186917.json` | URL der Open Badges-Assertion JSON, die die Auszeichnung beschreibt; kein Baking geführt Abzeichenbild oder keine PDF-Download-URL. Zugang und unabhängige Prüfung hängen vom Aussteller/Anbieter ab |
| `dateAchieved` | `2026-06-02T10:15:00.000Z` | Wenn der Teilnehmer das Abzeichen erworben hat (ISO 8601, UTC). Ein Datensatz ohne diesen Wert stellt ein Abzeichen dar, das der Teilnehmer noch nicht erworben hat |
| `expiryDate` | *(ausgelassen, wenn kein Wert zurückgegeben wird)* | Verfallsdatum des Zuschlags, sofern angegeben; keine Ablaufrichtlinie aus einem abwesenden Wert ableiten |
| `modelType` | `learningObject` | Wie das Abzeichen erworben wurde - `learningObject` (Kurs, Lernprogramm oder Zertifizierung) oder `skillLevel` (Erreichen einer Stufe in einer Qualifikation) |

Erzwungene Felder **keine**.

#### Info zum ID-Format &quot;`userBadge`&quot;

Die ID besteht aus mehreren Segmenten, die mit Unterstrichen verbunden sind. Zwei Beispiele:

| Beispiel-ID | Verdient durch |
| --- | --- |
| `48213_1067320_COURSE_3750881_4186917` | Ein Kurs |
| `48213_1065991_COMPETENCY_279445_1` | Eine Kenntnisstufe |

- Das **erste Segment** ist die Benutzer-ID des Teilnehmers.
- &quot;Partway through&quot; ist eine **Typmarke** — `COURSE`, `LP` (Lernprogramm), `CERTIFICATION` oder `COMPETENCY` (Kenntnisstufe) — detaillierter als `modelType`.
- Die verbleibenden Segmente sind Referenznummern, deren Anzahl und Bedeutung sich je nach Typ unterscheiden.

**Die gesamte ID als Zeichenfolge behandeln.**

- Verwenden Sie die vollständige ID genau so, wie sie zurückgegeben wird. Ihre einzelnen Teile werden nicht als Möglichkeit unterstützt, IDs für andere Anforderungen zu erstellen.
- Eingebettete Verweisnummern sind nicht unbedingt mit den an anderer Stelle verwendeten öffentlichen IDs (z. B. in der `model`-Beziehung) identisch.
- Das Format kann sich ohne Vorankündigung ändern.

Verwenden Sie sie nur, um denselben Datensatz zu identifizieren und erneut anzufordern (z. B. in `GET /users/{userId}/userBadges/{id}`). Teilen Sie es nicht auf, um eine Kurs-ID, eine Kenntnisse-ID oder eine Abzeichen-ID für andere API-Aufrufe zu extrahieren.

### UserBadge: Beziehungen

| Beziehung | trifft auf | Bedeutung |
| --- | --- | --- |
| `badge` | `badge` | Auf welche Abzeichen-Definition (Name/Bildmaterial) sich dieser Preis bezieht |
| `learner` | `user` | Welcher Teilnehmer hat es verdient? |
| `model` | `learningObject` **oder** `skillLevel` | Der Kurs/das Programm/die Zertifizierung oder die Kenntnisstufe, durch die das Abzeichen erworben wurde. Überprüfen Sie das gleichrangige `modelType`-Feld, um zu erfahren, welche Form zu erwarten ist. |

### Teilnehmer (Benutzer): Schlüsselfelder mit `include=learner` zurückgegeben

| Feld | Beispielwert | Bedeutung |
| --- | --- | --- |
| `id` | `48213` | Eindeutige Identifizierung des Benutzers |
| `type` | `user` | Immer `user` |
| `name` | `Jordan Lee` | Anzeigename |
| `email` | `jordan.lee@example.com` | E-Mail-Adresse |
| `avatarUrl` | `https://.../avatar.png` | Profilbild-URL |
| `roles` | `["Learner"]` | Abgelegte Rollen - Administrator, Autor, Manager, Teilnehmer, Integrationsadministrator (mehrere möglich) |
| `state` | `ACTIVE` | Rückgabe des Lebenszykluswerts des Benutzers; die Groß-/Kleinschreibung beibehalten, anstatt die Zustandsbeschriftungen für die Badge-Definition zu kopieren |
| `userType` | `Internal` | `Internal` oder `External` |
| `userUniqueId` | `E1234567` | Die eigene eindeutige ID der Organisation für diese Person (z. B. Mitarbeiter-ID) |
| `pointsEarned` / `pointsRedeemed` | `1200` / `300` | zurückgegebene Gamification-Summen; eine deaktivierte Anzeigeeinstellung allein stellt nicht fest, dass die Felder nicht vorhanden sind. |
| `gamificationEnabled` | `true` | Ob Punkte/Leaderboard für diesen Benutzer aktiviert sind |
| `profile` | `Sales` | Unternehmensprofil/Segment |
| `bio` | *(Freier Text)* | Selbst geschriebene Biografik, falls eingestellt |
| `uiLocale` / `contentLocale` | `en_US` | Bevorzugte Sprache für die ALM-Oberfläche / für Inhalte |
| `timeZoneCode` | *(zurückgegebener Code)* | Registrierter ALM-Zeitzonencode aus einer Antwort eines autorisierten Benutzers; den Wert nicht von einem Anzeigenamen ableiten |
| `lastLoginDate` | `2026-07-18T09:00:00.000Z` | Letzte Anmeldefrist |
| `preferredResolution` | `1080px` | Bevorzugte Auflösung der Videowiedergabe |
| `fields` / `metadata` | *(Objekt)* | Benutzerdefinierte, kontodefinierte Benutzerfelder/Attribute |
| `manager` | *(Beziehung)* → `user` | Manager dieser Person, falls zugewiesen |
| `account` | *(Beziehung)* → `account` | Das ALM-Konto, zu dem dieser Benutzer gehört |

Erzwungene Felder **keine**.

### Kenntnisse: Felder

Relevant, wenn die `model`-Abzeichen eines Abzeichens über eine Kenntnisstufe aufgelöst werden.

| Feld | Beispielwert | Bedeutung |
| --- | --- | --- |
| `id` | `410` | Eindeutige Identifizierung der Kenntnisse |
| `type` | `skill` | Immer `skill` |
| `name` | `Spreadsheet Analysis` | Anzeigename |
| `description` | *(Freier Text)* | Von einem Administrator verfasste Beschreibung |
| `state` | `Active` | `Active` oder `Retired` |
| `levels` | *(Beziehung)* → Liste von `skillLevel` | Jede Kompetenzstufe, die unter dieser Qualifikation definiert ist |

### Kenntnisstand: Felder

| Feld | Beispielwert | Bedeutung |
| --- | --- | --- |
| `id` | `410_2` | Identifizierung der Ressourcen auf Qualifikationsniveau; den von der Kenntnis-API zurückgegebenen Wert verwenden |
| `type` | `skillLevel` | Immer `skillLevel` |
| `name` | `Advanced` | Anzeigename |
| `level` | `"2"` | Identifizierung auf Zeichenfolgenebene innerhalb ihrer Kenntnisse |
| `maxCredits` | `30.0` | Zulässige Höchstbeträge für die Erreichung dieses Niveaus |
| `skill` | *(Beziehung)* → `skill` | Übergeordnete Kenntnisse |
| `badge` | *(Beziehung)* → `badge` | Das Abzeichen (falls vorhanden), das dieser Ebene zugeordnet ist |

### Kenntnisse zu Lernobjekten: Felder

Der Link zwischen einem Kurs/Programm/einer Zertifizierung und einem Kenntnis-Tag darauf.

| Feld | Beispielwert | Bedeutung |
| --- | --- | --- |
| `id` | `course:77341_410` | Lernobjekt-Kenntnisse-Identifizierung, die von der Lernobjekt-Kenntnisse-Beziehung zurückgegeben wird |
| `type` | `learningObjectSkill` | Immer `learningObjectSkill` |
| `credits` | `10.0` | Credits, die dieses Lernobjekt zur Kenntnis bringt |
| `learningObjectId` | *(Zeichenfolge, wenn angegeben)* | Zugehörige Lernobjekt-Identifizierung; Verwenden Sie zurückgegebene Werte, anstatt ein Format zu erfinden. |
| `skillLevel` | *(Beziehung)* → `skillLevel` | Auf welche Qualifikationsstufe wird der Abschluss dieses Lernobjekts angerechnet? |

### Lernobjekt: Schlüsselfelder

Kurs/Lernprogramm/Zertifizierung, relevant, wenn die `model`-Abzeichen eines Abzeichens in ein Abzeichen aufgelöst werden. Die vollständige Feldliste gehört zur separaten Lernobjekt-API-Dokumentation von ALM. Die wichtigsten Felder sind:

| Feld/Beziehung | Beispielwert | Bedeutung | Erzwungen? |
| --- | --- | --- | --- |
| `id` | `course:77341` | Öffentliche Lernobjekt-Identifizierung mit ihrem Typpräfix | – |
| `type` | `learningObject` | Immer `learningObject` (bestimmte Art in `loType`) | – |
| `loType` | `course` | `course`, `learningProgram`, `certification` oder `jobAid` | – |
| `imageUrl` | *(URL)* | Miniaturbild | – |
| `state` | `Published` | `Published` oder `Expired` | – |
| `dateCreated` / `datePublished` | *(Datum)* | Bei Erstellung/Veröffentlichung | – |
| `duration` | `3600` | Gesamtdauer in Sekunden (derzeit die kombinierte Dauer von Modulen zum Selbststudium) | – |
| `authorNames` | `["Jane Author"]` | Namen der Autoren | – |
| `uniqueId` | *(Text)* | Der eigene Referenzcode der Organisation für dieses Element | – |
| `localizedMetadata` | *(Array, ein Eintrag pro Sprache)* | Wo der Anzeigename, die Beschreibung und die Übersicht tatsächlich existieren. **Es ist kein flaches `name`-Feld vorhanden**. Lesen Sie den Eintrag, der dem gewünschten Gebietsschema (oder dem Kontostandard) entspricht. | – |
| `catalogs` | `["Onboarding"]` | Kataloge, zu denen dieses Element gehört | **Ja** |
| `catalogLabels` | *(array)* | Benutzerdefinierte Katalogbeschriftungen/Tags | **Ja** |
| `sections` | *(Array, nur Lernprogramme)* | Geordnete Abschnitte, die ein Lernprogramm bilden | **Ja** |
| `authors` | *(Beziehung)* → Liste von `user` | Die Autoren | Nein |
| `skills` | *(Beziehung)* → Liste von `learningObjectSkill` | Kenntnisse, die für dieses Element getaggt sind. Für ein Lernprogramm oder eine Zertifizierung sammelt dieser **bereits** die Kenntnisse jedes Unterelements - es ist nicht erforderlich, jedes Sub-LO zu durchlaufen | Nein |
| `instances` | *(Beziehung)* → Liste von `learningObjectInstance` | Instanz(en) dieses Postens (z. B. unterschiedliche Zeitpläne desselben Kurses) | **Ja** |
| `subLOs` | *(Beziehung)* → Liste von `learningObject` | Untergeordnete Elemente (z. B. Kurse innerhalb eines Lernprogramms) | **Ja** |

>[!NOTE]
>
>loType` can be `jobAid` elsewhere in the ALM API, but this guide covers badges earned through `course`, `learningProgram`, or `certification` only. The per-learning-object badge endpoint (Endpoint 5) rejects `jobAid&grave; IDs.

## Endpunkt 1: GET/Abzeichen

| | |
| --- | --- |
| **Zweck** | Listet jedes Abzeichen im Abzeichen-Katalog des Kontos auf (Name, Grafik, Lebenszyklusstatus - nicht diejenigen, die es erworben haben) |
| **URL** | `GET https://learningmanager.adobe.com/primeapi/v2/badges` |
| **Wer kann es nennen** | Teilnehmer- und Admin-Token |
| **Rückgaben** | Liste von [Abzeichen](#badge-fields)-Datensätzen |
| **`include`** | ❌ Nicht unterstützt (das Abzeichen hat keine Beziehungen) |

### Abfrageparameter

| Parameter | Typ | Erforderlich | Standard | Hinweise |
| --- | --- | --- | --- | --- |
| `page[offset]` | Ganzzahl | Nein | `0` | Startindex der Seite |
| `page[limit]` | Ganzzahl | Nein | `10` | Standard 10. Größere Seiten (bis zu 100) können in diese Liste aufgenommen werden. Dieser Leitfaden verwendet 10 für das Verhalten von tragbaren Computern. |
| `sort` | Zeichenfolge | Nein | `name` | `name`, `-name` |
| `ids` | Feld | Nein | – | Durch Kommas getrennte Kennzeichen-IDs; **max 10**. Paging-Parameter werden nicht angewendet, wenn `ids` angegeben wird. |

### Beispielanforderung

```http
GET https://learningmanager.adobe.com/primeapi/v2/badges?page[limit]=10&sort=-name
Authorization: Bearer <token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Antwort

Eine Liste der Abzeichen-Datensätze mit den Feldern: `id`, `type`, `name`, `imageUrl`, `state`, `externalBadgeId`, `externalBadgeProvider`

### Admin und Teilnehmer im Vergleich

- Zurückgegebene Attribute sind **identisch** für beide Rollen.
- **Teilnehmer-Kontext**-Aufrufe geben nur Abzeichen zurück, deren `state` `Active` oder `Retired` ist.
- **Admin-context**-Aufrufe werden **nicht nach Status gefiltert** und können auch `Deleted` Abzeichen zurückgeben. Behandeln Sie jeden `state` Wert in Ihrer Integration (siehe [Caveat 4](#important-usage-notes)).

### Anforderungsfehler lösen

1. Überprüfen Sie die Fehlerdetails und befolgen Sie die entsprechenden Schritte unter [Fehlerantworten](#error-responses). Bestätigen Sie Token, Region, Benutzer und Datensatz-ID.
2. Bitten Sie den Administrator, Abzeichen zu öffnen und die Abzeichendefinitionen und ihren aktuellen Status zu bestätigen.
3. Für Fehler beim Auslagern, Sortieren oder Formatieren von Katalogen ist keine Änderung des Autors erforderlich.

### Mögliche Fehler

`UNAUTHORIZED_ACCESS` (ungültiges/fehlendes Token); `BAD_REQUEST` (Meldung: Die maximale Anzahl von IDs, die gleichzeitig übergeben werden können, beträgt 10) (mehr als 10 Werte in `ids`). Siehe [Fehlercodeverweis](#error-code-reference).

## Endpunkt 2: Abrufen eines Abzeichens nach ID {#get-badges}

**`GET /badges/{id}`**

| | |
| --- | --- |
| **Zweck** | Vollständige Details eines einzelnen Abzeichens - Name, Bild-URL, aktueller Status |
| **URL** | `GET https://learningmanager.adobe.com/primeapi/v2/badges/{id}` |
| **Wer kann es nennen** | Teilnehmer- und Admin-Token |
| **Rückgaben** | Ein einzelner [Abzeichen](#badge-fields)-Datensatz |
| **`include`** | ❌ Nicht unterstützt |

### Pfadparameter

| Parameter | Typ | Erforderlich | Hinweise |
| --- | --- | --- | --- |
| `id` | Zeichenfolge | Ja | Die ID des Abzeichens |

### Beispielanforderung

```http
GET https://learningmanager.adobe.com/primeapi/v2/badges/6210
Authorization: Bearer <token>
```

### Staatliche Filterungen

Die Suche nach einem einzelnen Datensatz folgt derselben Zustandsregel wie der Listenendpunkt (siehe [Caveat 4](#important-usage-notes)):

- **Teilnehmertoken:** Eine gelöschte Definition ist nicht verfügbar. Im Gegensatz zum Listenendpunkt gibt diese Suche mit einer einzelnen ID HTTP 400 `OBJECT_DOESNT_EXIST` mit dem Titel `Object doesn't exist` zurück, wenn die angeforderte Definition fehlt oder herausgefiltert wird.
- **Admin-Token:** Das Abzeichen wird in jedem `state` zurückgegeben.

### Anforderungsfehler lösen

1. Überprüfen Sie die Fehlerdetails und befolgen Sie die entsprechenden Schritte unter [Fehlerantworten](#error-responses). Bestätigen Sie Token, Region, Benutzer und Datensatz-ID.
2. Bitten Sie den Administrator, Abzeichen zu öffnen und zu bestätigen, dass die Abzeichen-ID zu diesem Konto gehört.
3. Verwenden Sie eine Abzeichen-ID aus der Kontoliste. Eine userBadge-Prämienkennung ist eine andere Identifizierung.

### Mögliche Fehler

| Szenario | Fehlercode | HTTP-Status |
| --- | --- | --- |
| Die ID im Pfad ist nicht vorhanden. | `OBJECT_DOESNT_EXIST` | **400** (nicht 404) |
| Fehlendes/ungültiges Token | `UNAUTHORIZED_ACCESS` | 401 |

## Endpunkt 3: Auflisten von Abzeichen-Datensätzen für einen Benutzer {#get-user-badges}

| | |
| --- | --- |
| **Zweck** | Listen Sie die Abzeichen-Datensätze für einen Benutzer über das gesamte Konto auf (Kurse, Lernprogramme, Zertifizierungen und Kenntnisstufen gemischt in einer Liste). Verdiente Abzeichen haben einen `dateAchieved`-Wert. Die Liste kann auch Abzeichen enthalten, die der Benutzer noch nicht erworben hat. Siehe [Verdiente und noch nicht verdiente Datensätze](#earned-and-not-yet-earned-records) |
| **URL** | `GET https://learningmanager.adobe.com/primeapi/v2/users/{userId}/userBadges` |
| **Wer kann es nennen** | Admin (beliebiger `userId`); Teilnehmer (**nur `userId` eigene** — strikt durchgesetzt) |
| **Rückgaben** | Liste von [UserBadge](#userbadge-fields)-Datensätzen |
| **`include`** | ✅ `badge`, `learner`, `model` (und tiefere Pfade) |

### Pfadparameter

| Parameter | Typ | Erforderlich | Hinweise |
| --- | --- | --- | --- |
| `userId` | Zeichenfolge | Ja | Der Benutzer, dessen Abzeichendatensätze Sie verwenden möchten |

### Verdiente und noch nicht verdiente Datensätze

Behandeln Sie einen `userBadge`-Datensatz nur dann als **verdient, wenn `dateAchieved` einen Wert** hat. Die `userBadges`-Endpunkte geben auch Datensätze für Abzeichen zurück, die der Benutzer noch nicht erworben hat. Diese werden als normale Datensätze ohne `dateAchieved`-Wert zurückgegeben:

- eine Registrierung, die noch nicht abgeschlossen ist, in einer Kurs- oder Lernprogramminstanz, an die ein Abzeichen angehängt ist;
- einer Kenntnisstufe, an die ein Abzeichen angehängt ist.

Filtern Sie in Ihrer Anwendung nach `dateAchieved`, wenn Sie nur erworbene Abzeichen benötigen. Die gleiche Regel gilt für `GET /users/{userId}/userBadges/{id}` und für die Lernobjektliste in Endpunkt 5.

### Abfrageparameter

| Parameter | Typ | Erforderlich | Standard | Hinweise |
| --- | --- | --- | --- | --- |
| `include` | Zeichenfolge | Nein | – | Siehe Beziehungs-Drilldown unten |
| `page[offset]` | Ganzzahl | Nein | `0` | Nur Teilnehmerrolle: Startindex. Die Administratorrolle ignoriert sie. |
| `page[limit]` | Ganzzahl | Nein | `10` | Verwenden Sie 10 mit `include` (das Maximum, wenn `include` verwendet wird). Größere Seiten können ohne `include` akzeptiert werden. |
| `page[cursor]` | Zeichenfolge | Nein | – | Nur Administratorrolle: Fortsetzungscursor, keine gespeicherte Position für eine spätere Synchronisierung |
| `sort` | Zeichenfolge | Nein | `dateAchieved` | `dateAchieved`, `-dateAchieved` |
| `ids` | Feld | Nein | – | Bestimmte userBadge-IDs **max 10**. Paging-Parameter werden nicht angewendet, wenn `ids` angegeben wird. |

### Bohren von drei Ebenen

`model` ist **verknüpft**, daher ist der nützliche Include-Pfad von `modelType` abhängig.

**A. Verdient über Kenntnisstufe (`modelType = "skillLevel"`)**

```text
include=badge,learner,model,model.skill,model.skill.levels
```

Lösungen: das Abzeichen → Teilnehmers → die Kenntnisstufe, die → der übergeordneten Kenntnis dieser Stufe erreicht wurde, → jede Stufe unter dieser Kenntnis (aktiviert &quot;Sie befinden sich auf Stufe 2 von 4, hier ist, was als Nächstes kommt&quot;).

**B. Verdient über einen Kurs/ein Lernprogramm/eine Zertifizierung (`modelType = "learningObject"`)**

```text
include=badge,learner,model,model.skills,model.skills.skillLevel
```

Lösungen: das Abzeichen → Teilnehmers → das Lernobjekt abgeschlossen → die Kenntnisse, die darauf → der Kenntnisstufe markiert sind, die jedem Kenntnistag gutgeschrieben wird.

### Beispielanforderung

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges?include=badge,learner,model&sort=-dateAchieved&page[limit]=10
Authorization: Bearer <token>
```

### Antwort

Eine Liste von UserBadge-Datensätzen. Bei `include=badge,learner,model` enthält die Antwort zusätzlich den vollständigen Badge-, Teilnehmer- (Benutzer) und Modelldatensatz (jeweils `learningObject` oder `skillLevel` pro `modelType`), wobei der [Verweis verwendet wird: Abschnitt Objektfeldtabellen](#reference-object-field-tables).

### Admin und Teilnehmer im Vergleich

- Identische Attributform.
- **Teilnehmer-Token:** nur seine eigene Benutzer-ID im Pfad. Jede andere ID → einen Fehler, auch mit einem gültigen Token.
- **Das Admin-Token:** fordert einen vorhandenen Benutzer im Konto an. Eine leere Zuschlagsliste stellt nicht fest, dass der Benutzer vorhanden ist. bestätigen Sie den Benutzer bis `GET /users/{id}`, bevor Sie das Ergebnis interpretieren.
- Teilnehmer- und normale Administratorstapel erfordern, dass jede angegebene Zuschlag-ID zum Benutzer in der URL gehört. Ein nicht übereinstimmender Stapel gibt `INCORRECT_FIELD_VALUE` zurück.

### Anforderungsfehler lösen

1. Überprüfen Sie die Fehlerdetails und befolgen Sie die entsprechenden Schritte unter [Fehlerantworten](#error-responses). Bestätigen Sie Token, Region, Benutzer und Datensatz-ID.
2. Bitten Sie den Administrator, den Teilnehmer und das Abzeichen zu bestätigen.
3. Bitten Sie den Autor, die beabsichtigte Kursinstanz oder den Erfolg auf Qualifikationsniveau und den tatsächlichen Abschluss zu überprüfen, wenn eine Auszeichnung fehlt.

### Mögliche Fehler

`USER_MISMATCH` ・ `BAD_REQUEST` (Meldung: Die maximale Anzahl von IDs, die gleichzeitig übergeben werden können, beträgt 10) ・ `MODEL_PATH_DOESNT_EXIST` / `TOO_LONG_MODEL_PATH` (ungültig: `include`) ・ `UNAUTHORIZED_ACCESS`. Siehe [Fehlercodeverweis](#error-code-reference).

## Endpunkt 4: Abrufen eines Abzeichen-Datensatzes für einen Benutzer {#get-users-userbadges}

| | |
| --- | --- |
| **Zweck** | Ein spezifischer Earned-Badge-Datensatz im Detail |
| **URL** | `GET https://learningmanager.adobe.com/primeapi/v2/users/{userId}/userBadges/{id}` |
| **Wer kann es nennen** | Admin (beliebiger Benutzer) Teilnehmer (nur Selbststudium, als Endpunkt 3) |
| **Rückgaben** | Ein einzelner [UserBadge](#userbadge-fields)-Datensatz |
| **`include`** | ✅ `badge`, `learner`, `model` sowie tiefere Pfade von `model` (z. B. `model.skill`) |
| **Seitenumbruch/Sortierung** | Keine (einzelner Datensatz) |

### Pfadparameter

| Parameter | Typ | Erforderlich | Hinweise |
| --- | --- | --- | --- |
| `userId` | Zeichenfolge | Ja | Der Benutzer, dem dieser Abzeichendatensatz gehört |
| `id` | Zeichenfolge | Ja | Die eigene ID des userBadge-Datensatzes |

### Abfrageparameter

| Parameter | Typ | Erforderlich | Hinweise |
| --- | --- | --- | --- |
| `include` | Zeichenfolge | Nein | Gleiche drei Beziehungen wie Endpunkt 3 plus tiefere Pfade von `model` |

### Beispielanforderung

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1065991_COMPETENCY_279445_1?include=badge,model,model.skill,model.skill.levels
Authorization: Bearer <token>
```

### Antwort

Ein einzelner UserBadge-Datensatz plus (mit den oben aufgeführten) das zugehörige Abzeichen, die Kenntnisstufe, über die es erworben wurde, die übergeordnete Kenntnisstufe dieser Ebene und jede Ebene unter dieser Kenntnisstufe.

### Anforderungsfehler lösen

1. Überprüfen Sie die Fehlerdetails und befolgen Sie die entsprechenden Schritte unter [Fehlerantworten](#error-responses). Bestätigen Sie Token, Region, Benutzer und Datensatz-ID.
2. Bitten Sie den Administrator, zu bestätigen, dass der Preis dem Zielteilnehmer gehört.
3. Fragen Sie den Autor nach dem Abschluss des Lernens nur, wenn die erwartete Auszeichnung nicht verdient wurde.

### Mögliche Fehler

| Szenario | Fehlercode | HTTP-Status |
| --- | --- | --- |
| Die `userId`/`id`-Kombination ist nicht vorhanden. | `OBJECT_DOESNT_EXIST` | 400 |
| `id` ist vorhanden, gehört aber nicht zu `userId` im Pfad. | `INCORRECT_FIELD_VALUE` oder `USER_MISMATCH` | 400 |
| Teilnehmertoken, das mit `userId` einer anderen Person verwendet wird | `USER_MISMATCH` | 400 |
| Fehlendes/ungültiges Token | `UNAUTHORIZED_ACCESS` | 401 |

## Endpunkt 5: Abrufen von Abzeichen-Datensätzen für ein Lernobjekt {#get-users-learning-objects}

| | |
| --- | --- |
| **Zweck** | Für einen Benutzer und ein Lernobjekt (Kurs, Lernprogramm oder Zertifizierung) die Abzeichen-Datensätze für dieses Lernobjekt. Ein Datensatz wird verdient, wenn `dateAchieved` vorhanden ist. |
| **URL** | `GET https://learningmanager.adobe.com/primeapi/v2/users/{userId}/learningObjects/{loId}/userBadges` |
| **Wer kann es nennen** | **Nur Administrator** — kein Teilnehmerbereich; Ein Teilnehmertoken wird unabhängig von `userId` abgelehnt (einschließlich seines eigenen). |
| **Geplante Verwendung** | Berichterstellung für Administrator/Manager (&quot;Hat diese Person das Abzeichen für diesen Kurs erworben?&quot;), nicht für den Teilnehmer-Self-Service |
| **Rückgaben** | Liste von [UserBadge](#userbadge-fields)-Datensätzen, wenn übereinstimmende Ergebnisse verfügbar sind; Kein passender Datensatz ist ein Fehler. |
| **`include`** | ✅ Gleiche Beziehungen wie Endpunkte 3 und 4 |
| **`ids`** | ❌ Nicht unterstützt: Dies ist eine Bereichsliste von Benutzer + Lernobjekt, kein Endpunkt für einzelne Nachschlagevorgänge. |

### Pfadparameter

| Parameter | Typ | Erforderlich | Hinweise |
| --- | --- | --- | --- |
| `userId` | Zeichenfolge | Ja | Der Benutzer, dessen Abzeichen Sie verwenden möchten |
| `loId` | Zeichenfolge | Ja | Die Lernobjekt-ID **mit dem Typpräfix**: `course:77341`, `learningProgram:<id>` oder `certification:<id>` Eine ID ohne Präfix oder eine `jobAid:`-ID wird mit HTTP 400 abgelehnt. |

### Abfrageparameter

| Parameter | Typ | Erforderlich | Standard | Hinweise |
| --- | --- | --- | --- | --- |
| `include` | Zeichenfolge | Nein | – | Gleiche Beziehungen wie bei den Endpunkten 3 und 4 |
| `page[limit]` | Ganzzahl | Nein | `10` | Verwenden Sie 10 mit `include` (das Maximum, wenn `include` verwendet wird). Größere Seiten können ohne `include` akzeptiert werden. |
| `page[cursor]` | Zeichenfolge | Nein | – | Cursor aus der vorherigen Antwort fortsetzen |
| `sort` | Zeichenfolge | Nein | `dateAchieved` | `dateAchieved`, `-dateAchieved` |

### Beispielanforderung

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/learningObjects/course:77341/userBadges?include=badge
Authorization: Bearer <admin-token>
```

### Antwort

UserBadge-Datensätze, die mit dem angegebenen Benutzer und dem Lernobjekt übereinstimmen. Gehen Sie nicht von einem erfolgreichen Null-Rekord-Ergebnis oder einem universellen Limit von einer Vergabe aus.

**Kein übereinstimmender Datensatz → HTTP 400, keine leere Liste.** Wenn der Benutzer vorhanden ist und die Lernobjekt-ID gültig ist, aber kein entsprechender Datensatz vorhanden ist, gibt die API HTTP 400 mit der Meldung &quot;Für die gegebene Kombination aus Benutzer und Lernobjekt ist kein Benutzerabzeichen vorhanden&quot; zurück. Dies geschieht, wenn der Benutzer nicht für das Lernobjekt registriert ist, wenn die Instanz, für die der Benutzer registriert ist, kein Abzeichen angehängt hat oder wenn der Benutzer das Lernobjekt abgeschlossen hat, ohne das Abzeichen erhalten zu haben. Eine falsch eingegebene Lernobjekt-ID sieht gleich aus, überprüfen Sie also zuerst das ID-Format.

**Eine nicht abgeschlossene Registrierung gibt HTTP 200 zurück.** Wenn der Benutzer für eine Instanz registriert ist, die über ein Abzeichen verfügt, dieses jedoch nicht abgeschlossen hat, gibt die API einen Datensatz ohne `dateAchieved`-Wert zurück. Behandeln Sie einen Datensatz nur dann als verdient, wenn `dateAchieved` vorhanden ist.

### Anforderungsfehler lösen

1. Überprüfen Sie die Fehlerdetails und befolgen Sie die entsprechenden Schritte unter [Fehlerantworten](#error-responses). Bestätigen Sie das Token, die Region, den Benutzer und die Datensatz-ID, und bestätigen Sie, dass `loId` das Typpräfix trägt (z. B. `course:77341`).
2. Bitten Sie den Integrationsadministrator, den Lesezugriff des Administrators zu bestätigen und den Administrator, den Teilnehmer und das Lernobjekt zu bestätigen.
3. Bitten Sie den Autor, das Abzeichen, das an die gewünschte Instanz angehängt ist, und die Abschlussanforderungen zu überprüfen, wenn keine Auszeichnung zurückgegeben wird.

### Mögliche Fehler

| Szenario | Ergebnis |
| --- | --- |
| Teilnehmer-Token oder ungültiges/abgelaufenes Admin-Token | Der Antrag wird abgelehnt. Siehe [Problem mit Zugriffstoken oder Anmeldung](#access-token-or-sign-in-problem-unauthorized_access-http-401) |
| `loId` ohne Typpräfix oder `jobAid:`-ID | HTTP 400 &quot;Für die angegebene Kombination aus Benutzer und Lernobjekt ist kein Benutzerabzeichen vorhanden&quot; |
| Gültiges Lernobjekt, aber der Benutzer hat keine übereinstimmende Registrierung mit einem Abzeichen (nicht registriert, kein Abzeichen in der Instanz oder abgeschlossen ohne einen Preis) | HTTP 400 mit der gleichen Meldung |
| Gültiges Lernobjekt, Benutzer registriert in einer Instanz mit einem Abzeichen, aber noch nicht abgeschlossen | HTTP 200 mit einem Datensatz ohne `dateAchieved` |
| Unbekannt `userId` | HTTP 400 &quot;invalid userId&quot; |
| `userId` stimmt nicht mit dem Benutzer überein, der Eigentümer des Prämiendatensatzes ist. | `INCORRECT_FIELD_VALUE` oder `USER_MISMATCH`, HTTP 400 |

## Warum gibt es keine POST/PATCH für Abzeichen?

Alle fünf Endpunkte sind **schreibgeschützt (GET)**. Es gibt keine öffentlich dokumentierte Möglichkeit, über diese API:

- ein Abzeichen erstellen
- Aktualisieren des Namens, der Grafik oder des Status eines Abzeichens
- ein Abzeichen an einen Kurs/ein Programm/eine Zertifizierung/eine Kenntnisstufe anhängen;
- ein Abzeichen manuell an einen Teilnehmer ausgeben.

Verwalten Sie Abzeichendefinitionen in **Abzeichen** (linker Bereich der Admin-Benutzeroberfläche) und fügen Sie das Abzeichen in den entsprechenden Einstellungen für Kurse, Lernprogramme, Zertifizierungen oder Kenntnisstufen an. Verwenden Sie die fünf gelesenen APIs, um Abzeichendefinitionen und verdiente Auszeichnungen abzurufen.

Folglich gibt es keine Anforderungs-Payload, keine Beispiel-Payload-JSON und keine obligatorischen Payload-Felder zum Dokument. Wenn für Ihre Integration ein Abzeichen vorhanden sein muss, das angehängt wird und für das ein Zuschlag erteilt werden muss, richten Sie es zuerst in der ALM-Admin-Benutzeroberfläche ein. Die Aufgabe der API besteht ausschließlich darin, **den Abzeichenkatalog und die erworbenen Abzeichen jedes Teilnehmers für externe Systeme (LMS-Integrationen, HR-Systeme, benutzerdefinierte Portale, Berichterstellung usw.)** zurückzulesen.

## Admin-Umfang und Teilnehmerumfang: was ist eigentlich anders?

Die Abzeichen-API-Familie ändert **nicht** Attribute nach Rolle. Teilnehmer- und Admin-Token sehen dieselben Felder auf `badge` und `userBadge`. Die Unterschiede sind **, deren Daten** Sie anfordern können, und **, welche Abzeichenzustände** zurückgegeben werden.

| Aspekt | Teilnehmertoken | Admin-Token |
| --- | --- | --- |
| `GET /badges`, `GET /badges/{id}` | Nur `Active` und `Retired` Abzeichen | Jedes Abzeichen, einschließlich `Deleted` |
| `GET /users/{userId}/userBadges(/{id})` | Nur, wenn `userId` = eigene ID des Anrufers | `userId` im Konto |
| `GET /users/{userId}/learningObjects/{loId}/userBadges` | Überhaupt nicht zugänglich | Vollständiger Zugriff, jeder Benutzer |
| In `/badges` sichtbare Abzeichenlebenszyklusstatus | Eingeschränkt auf `Active` / `Retired` | Nicht nach Status gefiltert |

**In der Praxis:**

- **Funktionen für Teilnehmer** (persönliche Seite &quot;Meine Abzeichen&quot;, Flow &quot;Meine Anmeldeinformationen freigeben&quot;): Endpunkte 1-4 mit einem Teilnehmertoken, `userId` = selbst.
- **Funktionen für Administratoren/Manager** (unternehmensweite Abzeichen-Audits, Abschluss pro Kurs + Abzeichen-Reporting, Massenexport für eine LMS-Migration): alle fünf Endpunkte mit einem Admin-Token.

## Wichtige Hinweise zur Verwendung

1. **&quot;Nicht gefunden&quot; wird als HTTP 400 und nicht als 404 zurückgegeben.**
Fehlende Abzeichen-/Benutzer-/BenutzerBadge-Datensätze geben normalerweise `400 Bad Request` zurück, mit `code: "OBJECT_DOESNT_EXIST"`, wenn sie von der API bereitgestellt werden. Inspect stellt den aktuellen Status und die verfügbaren `code`, `title`, `source.info` oder Metadatendiagnosen bereit, anstatt ein einfaches `error`-Feld anzunehmen. Eine `400` kann auch eine fehlerhafte Eingabe oder eine fehlende Übereinstimmung des Teilnehmer-/Benutzerzugriffs bedeuten. `401` weist auf einen Authentifizierungs- oder Autorisierungsfehler hin, einschließlich eines Tokens ohne die erforderlichen Berechtigungen. Es können auch andere Zustände auftreten, einschließlich Dienstausfallreaktionen. nicht auf ihren Ursprung allein aus dem Status schließen. Siehe [Fehlerantworten](#error-responses).

2. **Durch das Zurückziehen eines Abzeichens wird es nicht aus der API ausgeblendet.**
Ein eingestelltes Abzeichen wird weiterhin in `GET /badges` (Administrator- und Teilnehmertoken) mit `state: "Retired"` angezeigt. Um nur Abzeichen anzuzeigen, die derzeit vergeben werden, filtern Sie selbst nach &quot;`state == "Active"`&quot;.

3. **Das bereits verdiente Abzeichen eines Teilnehmers ist von einem späteren Eintritt in den Ruhestand nicht betroffen.**
Wenn Abzeichen X eingestellt wird, nachdem ein Teilnehmer es verdient hat, wird sein `userBadge`-Datensatz weiterhin normal aufgelöst - dieselbe Assertion-URL, dasselbe Bild. Der Ausscheiden aus dem Dienst ist nur zukunftsorientiert. werden verdiente Auszeichnungen nicht aus der API entfernt.

4. **Abzeichenstatus und wer sie sieht.**
Ein Abzeichen ist `Active`, `Retired` oder `Deleted`. Für **Teilnehmer**-Token geben `GET /badges`, der `ids`-Filter und `GET /badges/{id}` alle nur `Active` und `Retired` Abzeichen zurück. Ein `Deleted`-Abzeichen wird in den erfolgreichen Listen-/Batchergebnissen ausgelassen, während die Suche mit einer einzelnen ID HTTP 400 zurückgibt, wenn die angeforderte Definition nicht verfügbar ist. **Admin**-Token werden nicht gefiltert. Behandeln Sie `Deleted` daher in Admin-Integrationen, und behandeln Sie &quot;nicht `Retired`&quot; nicht als &quot;sicher zu behandeln als aktiv&quot;.

5. **`modelType`hat nur zwei Werte: 1 oder 2`learningObject`&#x200B;`skillLevel`**
Nie `course`, `certification` oder `learningProgram` direkt - alle drei werden zu `learningObject` reduziert. Um zu erfahren, welche, `include=model` und lesen Sie die `loType` des aufgelösten Objekts.

6. **Teilnehmertoken sind für ihre eigenen `userId` fest gesperrt.**
Alle anderen Benutzer-IDs - selbst eine gültige - werden abgelehnt, normalerweise mit `USER_MISMATCH`. Dies ist eine strenge Überprüfung pro Anforderung, die einen Teilnehmer daran hindert, den Abzeichenverlauf eines anderen Teilnehmers zu lesen.

7. **`/badges`und `/badges/{id}` haben keinen `include`-Parameter.**
Nur die drei `userBadge` Endpunkte unterstützen `include`. Um den Namen/das Bild eines Abzeichens neben einem `userBadge` abzurufen, verwenden Sie `include=badge` für den `userBadge`-Aufruf.

8. **Jeder `include`-Pfad ist auf 7 durch Punkte getrennte Segmente begrenzt.**
Der Grenzwert gilt für jeden durch Kommas getrennten Pfad (z. B. `model.skill.levels` = 3 Segmente), nicht für den gesamten `include`-Wert. Die exemplarische Vorgehensweise umfasst nützliche Ketten mit vier Segmenten. Validierung jedes Segments anhand der tatsächlichen Modell- und Endpunktbeschränkungen; nicht auf gültige Pfade allein aus der maximalen Tiefe schließen. Ein Problem beim Laden einer eingeschlossenen Ressource kann dazu führen, dass `included` ohne Fehler unvollständig bleibt. Vergleichen Sie daher die Verknüpfungen mit `included`.

9. **Beginnen Sie mit `page[limit]=10`.**
Einige Anforderungen für Listen mit Benutzer-Badge können größere Seiten akzeptieren, wenn `include` ausgelassen wird. Durch das Hinzufügen von `include` wird die Seite auf 10 beschränkt. Überprüfen Sie den Endpunkt in der Swagger-API-Referenz, bevor Sie die Seitengröße erhöhen. ID-Stapel bei 10 belassen. Verwenden Sie Offset-Paging für Teilnehmerabzeichenlisten und zurückgegebene Cursor für Administratorabzeichenlisten. Die Administratorlisten ignorieren `page[offset]` und behandeln einen Cursor, der keine Zahl ist, als Beginn der Liste. Auf eine vollständige Seite kann eine leere letzte Seite folgen. Starten Sie für die geplante Synchronisierung einen neuen Scan, und aktualisieren Sie die Datensätze mit der ID `userBadge`. Ein gespeicherter Cursor ist kein garantierter Ausgangspunkt für eine spätere Synchronisierung.

10. **`ids`bleibt eine separate Batch-Obergrenze von 10.**
Das Übergeben von 25 IDs in einem Aufruf schlägt fehl. Partie in 10er-Gruppen.

11. **`expiryDate`und `assertionUrl` sind optional.**
Behandeln Sie `expiryDate` als optional und leiten Sie keine Ablaufrichtlinie von einem fehlenden Wert ab. Überprüfen Sie, ob `assertionUrl` vorhanden ist, bevor Sie es verwenden.

12. **Die Teilnehmergrenzwerte werden pro Vorgang veröffentlicht.**
Die API-Referenz listet 15, 20, 21 und 15 Anfragen pro Minute für die vier Operationen auf, auf die Teilnehmer Zugriff haben (siehe [Ratenlimits](#rate-limits)). Es wird kein Limit für die Administratorrolle veröffentlicht. Für Synchronisierungsaufträge, die in Schleife über viele Benutzer laufen, fügen Sie absichtliches Tempo hinzu und behandeln Drosselungsantworten als Signal, um sie zu verlangsamen, anstatt es sofort zu wiederholen. Bestätigen Sie die Grenzwerte für Ihr Konto mit ALM-Unterstützung - die Schwellenwerte können sich ändern.

13. **Abzeichennamen sind nicht lokalisiert.**
Ein einzelnes `name` wird zurückgegeben — kein Array pro Gebietsschema, im Gegensatz zu den Kursen/Programmen/Zertifizierungen (gelegt `localizedMetadata`). In mehrsprachigen Organisationen wird der Abzeichenname in einer Sprache (in der Regel der Kontostandard) angezeigt, nicht pro Teilnehmer-Gebietsschema.

14. **Jeder ALM-Bereich ist ein vollständig separates System.**
Unternehmen/USA, EU und APAC teilen keine Daten - ein Token, eine Benutzer-ID oder eine Abzeichen-ID aus einer Region bedeutet nichts auf einer anderen. Rufen Sie immer den regionalen Host an, von dem Ihr Konto lebt.

15. **Endpunkt 5 meldet &quot;Kein übereinstimmender Datensatz&quot; als Fehler.**
Im Gegensatz zu den Endpunkten 3 und 4 erhält ein Benutzer ohne entsprechenden Abzeichendatensatz für das angeforderte Lernobjekt HTTP 400 und keine leere Liste. Ein Benutzer mit einer noch nicht abgeschlossenen Registrierung für eine Instanz mit einem Abzeichen erhält HTTP 200 und einen Datensatz ohne `dateAchieved` (siehe [Endpunkt 5](#get-users-learning-objects)).

## Vergleiche die Ergebnisse der Benutzeroberfläche und der API.

| Verhalten der Benutzeroberfläche | API-Verhalten | Implikation |
| --- | --- | --- |
| Die **Abzeichen**-Einstellung für einen Kurs oder eine Lernprogramminstanz | Kein äquivalenter boolescher Wert. Ein konfiguriertes Abzeichen wird nur als Anwesenheit (oder Abwesenheit) der `badge`-Beziehung in der Lernobjektinstanz angezeigt. | Um zu überprüfen, ob diese Instanz über ein Abzeichen verfügt, überprüfen Sie, ob die Beziehung aufgelöst wird - nicht für ein Flag. |
| Teilnehmeransichten zeigen **nicht verdiente Abzeichen abgeblendet** (Download deaktiviert) | `userBadges` kann Datensätze für Abzeichen zurückgeben, die der Teilnehmer **noch nicht erworben hat** (eine Registrierung in Bearbeitung für eine Instanz, die ein Abzeichen hat, oder eine Kenntnisstufe, die ein Abzeichen hat). Diese Datensätze haben keinen `dateAchieved`-Wert. | Behandeln Sie einen Datensatz mit `dateAchieved` als verdient. Um einen gesperrten Raster zu erstellen, ermitteln Sie, welche Abzeichen vorhanden sind und an Inhalte angehängt sind, für die der Teilnehmer registriert ist oder zu denen er berechtigt ist, und vergleichen Sie sie dann mit ihrem `userBadges`-Client |
| Teilnehmer können **mehrere Massen herunterladen** erworbene Abzeichen | Diese fünf Endpunkte dokumentieren keinen Massenvorgang zum Herunterladen von Baking geführt Images oder PDF. `assertionUrl` identifiziert Assertion JSON; Das `imageUrl`-Element des enthaltenen Abzeichens ist Definitionsgrafik, nicht unbedingt ein teilnehmerspezifisches Baking geführt Bild | Führen Sie `userBadges` auf, um die Zuschlagsmetadaten/Zusicherungen zu erfassen. Verwenden Sie den unterstützten Arbeitsablauf zum Herunterladen der Benutzeroberfläche oder eine separat dokumentierte Exportfunktion für Baking geführt Bilder/PDF. Abrufassertion JSON reproduziert diese Downloads nicht |
| Abzeichenbild, das in die Admin-Benutzeroberfläche hochgeladen wurde | Es wird nur ein aufgelöstes `imageUrl` zurückgegeben. | Sie können den ursprünglich hochgeladenen Dateityp nicht ableiten |
| Das Abzeichen einer Kenntnisstufe wird von einem Administrator **pro Stufe** konfiguriert. | `skillLevel` sagt nicht explizit &quot;kein Abzeichen&quot; - die `badge`-Beziehung wird einfach nicht aufgelöst. | Gehen Sie nicht davon aus, dass jede Kenntnisstufe ein Abzeichen hat, nur weil Kenntnisse aktiviert ist |

## Badge-Erlebnisse.

1. **Nightly HRIS/LMS-Synchronisierung der Brieftasche mit dem vollständigen Abzeichen eines Teilnehmers**
   - Endpunkt: `GET /users/{userId}/userBadges?include=badge&sort=-dateAchieved`
   - Starten Sie eine neue Anforderungssequenz für jeden geplanten Start. Teilnehmer-Endpunkt 3 verwendet das veröffentlichte Offset-Paging. Admin Endpoint 3 verwendet zurückgegebene Cursors nur innerhalb dieses Laufs, wobei der Benutzer, Filter und Sortiervorgang erhalten bleiben.
   - Fügen Sie Datensätze mithilfe der `userBadge`-ID hinzu oder aktualisieren Sie sie, und entfernen Sie Duplikate. Überprüfen Sie dann, ob das Ergebnis die Datensätze enthält, die Ihre Integration benötigt. Der Cursor eines vorherigen Laufs ist kein garantierter inkrementeller Kontrollpunkt oder kein Änderungsfeed. versprechen nicht, dass es nur neue oder aktualisierte Auszeichnungen erhält.
   - Notieren Sie den Abzeichennamen + das Bild + das erreichte Datum in das externe Talent-/HR-System, ohne eine zweite Suche nach Abzeichendetails durchzuführen.

2. **Seite für die organisationsweite &quot;Erfolgswand&quot; für ein Intranetportal**
   - Endpunkt: `GET /badges?sort=name&page[limit]=10`, in einer Schleife auf allen Seiten abgespielt.
   - Erstellt einen statischen, durchsuchbaren Katalog mit jedem angebotenen Abzeichen. Er ist nützlich für eine Onboarding-Seite &quot;Hier ist, was du verdienen kannst&quot;, die nach einem Zeitplan aktualisiert wird.

3. **Überprüfung der Abzeichenkatalogintegrität**
   - Endpunkt: `GET /badges` (Admin), vollständige Liste wird regelmäßig abgerufen.
   - Markieren Sie Abzeichen im Status &quot;`Retired`&quot; oder &quot;`Deleted`&quot;, sodass L&amp;D über eine laufende Liste verfügt, um nach Wiederverwendung oder Bereinigung zu suchen, wobei abgeglichen wird, für die noch aktive Teilnehmer in ihrem verknüpften Kurs/Programm registriert sind.

4. **Bericht über den Abzeichen-Manager pro Kursabschluss**
   - Endpunkt: `GET /users/{userId}/learningObjects/{loId}/userBadges` (admin) pro direktem Bericht für eine angegebene Kurs-ID mit ihrem Typpräfix (z. B. `course:77341`).
   - Erstellt einen &quot;abgeschlossenen Kurs&quot; im Vergleich zu Tabelle &quot;Abzeichen abgeschlossen und verdient&quot;. Behandeln Sie die HTTP 400-Antwort &quot;Kein Abzeichen&quot; als &quot;Kein übereinstimmender Abzeichendatensatz&quot; und einen Datensatz ohne `dateAchieved` als &quot;In Bearbeitung, nicht verdient&quot;. Ob ein Abzeichen, das nach Abschluss einiger Teilnehmer hinzugefügt wurde, an diese vergeben wird, hängt vom Verhalten Ihres Kontos ab. Bestätigen Sie es daher mit einem Teilnehmer, der das Abzeichen getestet hat.

5. **Seite &quot;Überprüfen dieser Anmeldeinformationen&quot;, die auf der Zustimmung basiert**
   - Autorisierte serverseitige Suche: `GET /users/{userId}/userBadges/{id}?include=badge,learner` `include=learner` ruft den zugehörigen Benutzer ab, wenn ein einwilligter Teilnehmername benötigt wird. `include=badge` allein stellt sie nicht bereit.
   - Für jeden ALM-Aufruf ist weiterhin ein gültiges OAuth-Token erforderlich: Ein Teilnehmertoken ist auf das `userId`-Token dieses Teilnehmers beschränkt. Bei jeder zulässigen administrativen Suche wird ein Token mit angemessenem Umfang verwendet, das nur in einem vertrauenswürdigen Backend gespeichert ist. Halten Sie Inhabertoken und Clientgeheimnisse außerhalb von öffentlichen Seiten, Browsercode, URLs und Protokollen.
   - Authentifizieren Sie die Person, die die Freigabe initiiert, und überprüfen Sie, ob sie berechtigt ist, diese bestimmte Berechtigung freizugeben. Binden Sie jede Freigabe an einen autorisierten Teilnehmer/Award mithilfe einer nicht zu verwendenden Freigabereferenz. Es wird kein uneingeschränkter Proxy gelegt, der willkürliche `userId`/badge-id-Paare unter einem Admin-Token akzeptiert.
   - Holen Sie die ausdrückliche Zustimmung des Teilnehmers zu den genau angegebenen Informationen ein. Gibt nur eine genehmigte Nutzlast zurück, z. B. einen Namen mit Zustimmung, eine Abzeichen-Grafik und das Erreichungsdatum. Leiten Sie niemals das vollständig enthaltene Teilnehmerobjekt weiter oder veröffentlichen Sie E-Mails, benutzerdefinierte Felder, interne Identifizierungen oder eine potenziell identifizierende Assertion-URL standardmäßig. Unterstützung des Ablaufs/Widerrufs der Freigabe und Vermeidung der Speicherung öffentlicher/zwischengespeicherter Daten, nachdem die Freigabe widerrufen wurde.
   - Behandeln Sie eine öffentliche Überprüfungsseite als separat autorisierten Anwendungsarbeitsablauf und nicht als anonymen ALM-Endpunkt. Teilnehmer-APIs dürfen nicht als anonymer/freigegebener Benutzer-Feed neu verwendet werden. zu bestätigen, dass die beabsichtigte Verwendung der externen Verifizierung den von ALM unterstützten Nutzungs- und Datenschutzanforderungen entspricht. Validierung des Ausstellers und der aktuellen Gültigkeit der Anmeldeinformationen durch den vom Aussteller/Anbieter unterstützten Verifizierungsprozess; Das Anzeigen von Bildmaterial oder einer Assertion-URL alleine ist keine unabhängige Verifizierung.

## Verknüpfen Sie Abzeichen mit Lerndaten

1. **Seite für umfassende Kenntnisse und Meisterwerk**
   - Kombinieren Sie `GET /users/{userId}/userBadges?include=model,model.skill,model.skill.levels` (Abzeichen auf aktueller Kenntnisstufe, seine Kenntnisse, jede Stufe dieser Kenntnisse) mit `GET /users/{userId}/userSkills` (aktueller Fortschritt/aktuelle Credits).
   - Unterstützt eine Seite: &quot;Wie deine aktuelle Stufe aussieht, welches Abzeichen du dafür hast und wie die nächste Stufe aussieht.&quot;

2. **Kursabzeichen-Vorschau vor der Registrierung, dann Bestätigung nach**
   - **Verwenden Sie vor der Registrierung:** die `badge`-Beziehung der Kursinstanz selbst (über die Endpunkte der Kurs-/Programmdetails außerhalb des Geltungsbereichs dieses Handbuchs), um &quot;Führen Sie diesen Vorgang durch, um Folgendes zu erfahren: [Abzeichenname/Bild].&quot;
   - **Nach Abschluss:** `GET /users/{userId}/learningObjects/{loId}/userBadges` verwenden (Administrator, Manager-Dashboard; `loId` mit seinem Typpräfix) oder `GET /users/{userId}/userBadges` (eigene Seite des Teilnehmers), um den Preis zu bestätigen.
   - Dieses zweistufige Muster (Vorvervollständigung der Lernobjektbeziehung, `userBadges` nach Vervollständigung) ist der Standardfluss &quot;Sie verdienen dies&quot; → &quot;Sie haben diesen Wert verdient&quot;.

3. **Unternehmensweites Leaderboard für Top-Badge-Teilnehmer**
   - Als Administrator können Sie `GET /users/{userId}/userBadges` in einer Benutzergruppe als Schleife abrufen und alle unterschiedlichen Abzeichen-IDs erfassen.
   - Lösen Sie Namen/Bilder über `GET /badges?ids=<up to 10 ids>` in Stapeln anstelle einer Suche pro Abzeichen auf - ein N-Anrufproblem wird auf eine Handvoll Anrufe reduziert.

4. **Kombinierter Export von Zertifikat-und-Badge-Anmeldeinformationen**
   - Für Lernobjekte vom Zertifizierungstyp sollten Sie das erworbene Abzeichen (`userBadges`, `modelType = learningObject`, `model`, das zur Zertifizierung aufgelöst wird) mit den eigenen Abschluss-/Registrierungsdaten der Zertifizierung (außerhalb des Geltungsbereichs dieses Handbuchs) koppeln.
   - Erzeugt eine PDF oder Webseite, die sowohl das Abschlusszertifikat als auch das Abzeichen enthält. Dies ist nützlich für Compliance-/Audit-Pakete.

5. **Übergabe der externen Verifizierung**
   - `GET /users/{userId}/userBadges?include=badge` abrufen.
   - Bieten Sie dem Teilnehmer für ein eingeschlossenes Abzeichen mit einer `externalBadgeProvider`, die nicht NULL ist, einen Link zu den extern gehosteten Anmeldeinformationen an. Verwenden Sie dabei das von diesem Anbieter dokumentierte URL-Format neben der `assertionUrl`-ID von `userBadge`. Erstellen Sie aus &quot;`externalBadgeId`&quot; keine Anbieter-URL, es sei denn, der Anbieter dokumentiert dieses Muster.
   - Dieser Pfad gilt für Abzeichen, die mit einem externen Abzeichendienst verknüpft sind. Ein Abzeichen, das ein Teilnehmer für einen Badgr-Rucksack freigibt, hat keinen `externalBadgeProvider`-Wert. Erwarten Sie daher keines für dieses Abzeichen.
   - Bietet Teilnehmern einen Pfad zu den extern gehosteten, unabhängig überprüfbaren Anmeldeinformationen (z. B. für LinkedIn).

## Beheben häufiger Probleme

| Symptom | Wahrscheinliche Ursache/Aktion |
| --- | --- |
| **400** wird abgerufen, wo Sie **404** erwartet haben | Allgemein für diese API-Familie ([Caveat 1](#important-usage-notes)). Inspect den aktuellen Status plus verfügbare `code`, `title`, `source.info` oder Metadatendiagnosen; nicht davon ausgehen, dass jede Antwort flache `error`/`detail` Felder aufweist |
| Das Teilnehmertoken wurde für `userId` abgelehnt, wenn Sie sicher sind, dass es korrekt ist | Wahrscheinlich übergeben Sie die ID eines anderen Benutzers. Teilnehmertoken sind auf ihre eigene ID an jedem `userBadges`-Endpunkt beschränkt. |
| Teilnehmertoken auf `/users/{userId}/learningObjects/{loId}/userBadges` schlägt sogar mit eigener ID fehl | Erwartet: Dieser Endpunkt hat keinen Teilnehmerbereich. Verwenden eines Admin-Tokens |
| Endpunkt 5 gibt 400 &quot;Kein Benutzerabzeichen vorhanden...&quot; zurück. | Überprüfen Sie, ob `loId` über das Typpräfix verfügt (`course:`, `learningProgram:`, `certification:`). Wenn das Format richtig ist, hat der Benutzer keinen entsprechenden Datensatz: Wenn sie nicht für dieses Lernobjekt registriert sind, hat die registrierte Instanz kein Abzeichen oder sie hat es abgeschlossen, ohne das Abzeichen erhalten zu haben |
| `ids` Anforderung fehlgeschlagen | Sie bestehen mehr als 10 IDs |
| Fehler bei `include` mit einem Pfadfehler | Prüfen der Rechtschreibung/Groß-/Kleinschreibung von Beziehungen Bestätigen, dass kein einzelner gepunkteter Pfad 7 Segmente überschreitet |
| Ein eingestelltes Abzeichen wird immer noch überall angezeigt | Erwartet - Wenn sie eingestellt wird, wird sie nicht von `/badges` oder von Teilnehmern entfernt, die sie verdient haben. Filter auf `state` clientseitig |
| Ein gelöschtes Abzeichen fehlt für ein Teilnehmertoken | Erwartet - Teilnehmeranrufe geben nur `Active` und `Retired` Abzeichen zurück. |
| Ein Abzeichen, das der Teilnehmer nicht erworben hat, wird in `userBadges` angezeigt | Es wird eine laufende Registrierung für eine Instanz erwartet, die ein Abzeichen hat, und für eine Kenntnisstufe, die ein Abzeichen hat. Der Datensatz hat keinen `dateAchieved`-Wert. Filtern nach `dateAchieved`, um nur verdiente Abzeichen aufzulisten |
| Der abgeschlossene Kurs/das abgeschlossene Programm/die abgeschlossene Zertifizierung erzeugt keine `userBadge` | Bestätigen Sie in der Admin-Benutzeroberfläche, dass ein Abzeichen an diese bestimmte Instanz angehängt ist und ob es vor oder nach Abschluss des Teilnehmers angehängt wurde. Die Auszeichnung an frühere Vollständiger hängt vom Verhalten Ihres Kontos ab. mit einem Testteilnehmer bestätigen |
| Langsamer Durchsatz/Drosselung bei Abzeichen-Lookups in einer Schleife | Die API-Referenz zeigt 15-21 Anforderungen pro Minute für Teilnehmervorgänge an, und das erzwungene Limit kann abweichen (siehe den Hinweis zu den Anforderungslimits oben in diesem Handbuch). `Retry-After` auf HTTP 429 berücksichtigen, Backup und Tempo hinzufügen und Limits für Ihr Konto mit ALM-Unterstützung bestätigen |
| Abzeichenname in der falschen Sprache (mehrere Gebietsschemas) | Erwartet - Der Abzeichenname ist eine einzelne, nicht lokalisierte Zeichenfolge. |
| Anforderung gibt &quot;nicht gefunden&quot; zurück oder leer unerwartet | Bestätigen Sie, dass der Host (Abschnitt 3) und das Token mit der Region Ihres Kontos übereinstimmen. |

## Häufig gestellte Fragen

**Q: Kann ich ein Abzeichen über die API erstellen oder aktualisieren?**
Anzahl Das Erstellen, Bearbeiten, Zurückziehen und Anhängen an einen Kurs/ein Programm/eine Zertifizierung/eine Kenntnisstufe ist nur auf der Benutzeroberfläche des Administrators möglich. Die API ist schreibgeschützt. es gibt kein Nutzlastformat.

**Q: Kann ein Teilnehmer über diese API die Abzeichen eines anderen Teilnehmers sehen?**
Nicht mit einem Token mit Teilnehmerbereich - es ist auf eine eigene Benutzer-ID für jeden Endpunkt pro Benutzer beschränkt. Die Abzeichen eines anderen Benutzers erfordern ein Token mit Administratorbereich.

**Q: Warum unterstützt `GET /badges/{id}` `include` nicht?**
Die Badge-Ressource hat keine Beziehungen - es ist ein flaches Definitionsobjekt. Nur `userBadge` hat Beziehungen (`badge`, `learner`, `model`).

**Q: Gibt `userBadges` nur die Abzeichen zurück, die ein Teilnehmer erworben hat?**
Anzahl Es kann auch Datensätze für Abzeichen zurückgeben, die der Teilnehmer noch nicht erworben hat: eine laufende Registrierung für eine Instanz mit einem Abzeichen oder eine Kenntnisstufe mit einem Abzeichen. Diese Datensätze haben keinen `dateAchieved`-Wert. Behandeln Sie einen Datensatz nur dann als verdient, wenn `dateAchieved` vorhanden ist.

**Q: Woher weiß ich, ob ein `userBadge`-Wert über einen Kurs im Vergleich zu einer Kenntnisstufe erworben wurde?**
`modelType` überprüfen: `"learningObject"` deckt Kurse, Lernprogramme und Zertifizierungen ab (verwenden Sie `include=model` und lesen Sie `loType`, um herauszufinden, welche); `"skillLevel"` bedeutet, dass es durch das Erreichen einer Kenntnisstufe in einer Qualifikation erworben wurde.

**Q: Wird ein Abzeichen, das Sie bereits erworben haben, durch den Eintritt in den Ruhestand entfernt?**
Anzahl Ein Ausscheiden aus dem Dienst wirkt sich nur darauf aus, ob es neu angehängt werden kann. Bestehende Inhaber behalten sie unverändert.

**Q: Was bedeutet &quot;externes Abzeichen&quot; und benötige ich etwas Spezielles, um es über API zu lesen?**
Es bezieht sich auf ein Abzeichen, das mit einem externen Abzeichen-ausstellenden Dienst (der Credly-Verbindung in der aktuellen Implementierung) verknüpft ist. Es ist kein besonderer Anruf erforderlich: Wenn ein Abzeichen extern verknüpft ist, werden `externalBadgeId` / `externalBadgeProvider` auf demselben Abzeichenobjekt aufgefüllt. Das Freigeben eines erworbenen Abzeichens für einen Badgr-Rucksack ist eine separate Funktion und füllt sie nicht aus.

**Q: Wie viele Abzeichen/Benutzer-Abzeichen kann ich maximal in einem Anruf abrufen?**
Verwenden Sie eine Seitengröße von 10 tragbaren Elementen und höchstens 10 Werte in einem `ids`-Stapel. Einige Listenanforderungen akzeptieren bis zu 100 Datensätze ohne `include`. jede Anforderung mit `include` ist auf 10 beschränkt. Überprüfen Sie jede größere Seitenoptimierung auf dem Zielendpunkt, anstatt davon auszugehen, dass sie für die gesamte Produktfamilie gilt.

**Q: Ich habe eine 401 - was bedeutet das hier, verglichen mit einer 400?**
401 weist auf einen Authentifizierungs- oder Autorisierungsfehler hin (fehlende, ungültige oder nicht ausreichend große Token). Fehlende Datensätze und ungültige Eingabe verwenden 400; Teilnehmer/Benutzer-Nichtübereinstimmungen verwenden ebenfalls 400, und Gatewayfehler können andere Status verwenden. Inspect den Status und die tatsächlich zurückgegebenen Felder, anstatt eine flache `{error, detail}`-Antwortstruktur oder einen Code für jeden Fehler anzunehmen; Siehe [Fehlerantworten](#error-responses).

**Q: Kann ich eine &quot;gesperrte&quot; Liste von Abzeichen, die ein Teilnehmer noch nicht erworben hat, direkt von der API erhalten?**
Nicht direkt. `userBadges` gibt nur verdiente Abzeichen zurück. Bestimmen Sie, welche Abzeichen vorhanden sind und mit Inhalten verknüpft sind, mit denen der Teilnehmer interagiert, und vergleichen Sie dann ihre echte `userBadges`-Liste.

**Q: Kann ich diese Endpunkte ausprobieren, ohne zuerst Code zu schreiben?**
Ja - jeder Endpunkt befindet sich auf den interaktiven API-Referenzseiten von ALM (Abschnitt 3) unter dem Tag &quot;`badge`&quot;, eine pro Region. Authentifizieren Sie sich dort und senden Sie Live-Anfragen von Ihrem Browser.

**Q: Mein Konto ist bei der EU oder der APAC-Instanz. Ändert sich etwas?**
Anzahl Endpunkte, Parameter, Felder und Verhalten sind in den verschiedenen Regionen identisch. Nur die Referenzseite für den Veranstalter und die Region ändert sich. Regionen sind vollständig unabhängige Kopien desselben Systems, sodass Token und IDs von einem auf dem anderen nicht funktionieren.
