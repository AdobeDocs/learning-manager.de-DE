---
description: API-Änderungen in ALM
jcr-language: en_us
title: API-Änderungen in der Version August 2026 von Adobe Learning Manager
product_v2:
  - id: ed12e5b7-96e3-45e7-a17f-de222065ebcb
    internal-label: Learning Manager
source-git-commit: f00d2be7e631c4c16cde39f504897731a12acd37
workflow-type: tm+mt
source-wordcount: '4879'
ht-degree: 2%
---

# API-Änderungen in der Version August 2026 von Adobe Learning Manager

## Admin-API für Benutzergruppen in Adobe Learning Manager

In dieser Version werden drei neue öffentliche API-Endpunkte mit Administratorbereich für die programmgesteuerte Verwaltung benutzerdefinierter Benutzergruppen hinzugefügt. Sie können benutzerdefinierte Benutzergruppen ohne die Admin-App erstellen, umbenennen und löschen. So können Sie die Gruppenverwaltung als Teil Ihrer Identitäts- oder Bereitstellungsarbeitsabläufe automatisieren.

Diese Endpunkte funktionieren nur mit benutzerdefinierten Benutzergruppen. Systemverwaltete Gruppen wie die Gruppe Alle Benutzer und automatisch generierte Benutzergruppen verfügen über den Schreibschutz: true in der API-Antwort und kann nicht über diese Endpunkte geändert oder gelöscht werden.

Anforderungen für die API-Authentifizierung finden Sie unter [Adobe Learning Manager API-Authentifizierung](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual#authentication-using-oauth-20).

### API-Endpunkte für Benutzergruppen

Für alle drei Endpunkte ist ein Administratorzugriffstoken mit Schreibberechtigungen (ROLE_ADMIN) erforderlich.

| **Methode** | **Pfad** | **Vorgang** | **Erfolgscode** |
|---|---|---|---|
| POST | /primeapi/v2/userGroups | Erstellen einer benutzerdefinierten Benutzergruppe | 201 Erstellt |
| PUT | /primeapi/v2/userGroups/{id} | Aktualisieren des Namens oder der Beschreibung einer Gruppe | 200 OK |
| DELETE | /primeapi/v2/userGroups/{id} | Löschen einer benutzerdefinierten Benutzergruppe | 204 Kein Inhalt |

### **Häufige Anforderungsheader**

Für alle drei Endpunkte sind die folgenden Kopfzeilen erforderlich.

```
Authorization: Bearer \<access-token\>
X-acap-user: \<user-id\>
X-acap-account: \<account-id\>
X-acap-caller-role: ROLE_ADMIN
Content-Type: application/vnd.api+json
Accept: application/vnd.api+json
```

### **Benutzergruppe erstellen**

```
POST /primeapi/v2/userGroups
```

Erstellt eine neue benutzerdefinierte Benutzergruppe mit einer anfänglichen Liste von Mitgliedern. Die Gruppe steht sofort für die Verwendung in der Admin-App zur Verfügung.

#### **Anforderungstext**

```
{
  "name": "Marketing Team",
  "description": "Custom user group for marketing onboarding",
  "data": [
    { "type": "user", "id": "11282373" },
    { "type": "user", "id": "11282374" }
  ]
}
```

#### **Anforderungsparameter**

| **Parameter** | **Erforderlich** | **Typ** | **Beschreibung** |
|---------------|--------------|----------|-------------------------------------------------------------------------------------|
| name | Ja | Zeichenfolge | Anzeigename der Gruppe. Darf nicht leer oder nur Leerraum sein. |
| Beschreibung | Nein | Zeichenfolge | Optionale Beschreibung des Zwecks der Gruppe. |
| data | Ja | Feld | Ursprüngliche Mitgliederliste. Mindestens 1 Element, maximal 100 Elemente. |
| data[].type | Ja | Zeichenfolge | Muss &quot;Benutzer&quot; sein. Andere Ressourcentypen werden nicht akzeptiert. |
| data[].id | Ja | Zeichenfolge | Zeichenfolge für numerische Benutzer-ID. Der Benutzer muss dem Konto angehören und den Status AKTIV aufweisen. |

>[!NOTE]
>
>Das Datenarray wird nur bei der Erstellung verwendet, um die anfängliche Elementliste festzulegen. Um Mitglieder nach der Erstellung hinzuzufügen oder zu entfernen, verwenden Sie die vorhandenen Endpunkte der Benutzergruppenmitgliedschaft.

#### **Antwort 201 erstellt**

```
{
  "links": {
    "self": "https://<host>/primeapi/v2/userGroups"
  },
  "data": {
    "id": "2769204",
    "type": "userGroup",
    "attributes": {
      "dateCreated": "2026-06-04T14:19:53.000Z",
      "description": "Custom user group for marketing onboarding",
      "name": "Marketing Team",
      "readOnly": false,
      "userCount": 2
    }
  }
}
```

#### **POST der Validierungsregeln**

| **#** | **Validierung** | **Fehlercode** | **Trigger** |
|-------|-------------------------------------------------------|----------------------------------------------------------|------------------------------------------------|
| 1 | Name vorhanden und nicht leer | USERGROUP_CREATE_NAME_REQUIRED | Name weggelassen oder nur Leerraum |
| 2 | Daten enthalten mindestens 1 Benutzer | USERGROUP_CREATE_USERS_REQUIRED | Daten fehlen oder leeres Array |
| 3 | enthält mindestens 100 Benutzer. | USERGROUP_USERS_MAX_LIMIT_EXCEEDED | Mehr als 100 Einträge in Daten[] |
| 4 | Alle Benutzer-IDs sind numerische Zeichenfolgen. | INVALID_USER_IDS | Nicht-numerische Zeichenfolge in [] gefunden.id |
| 5 | Alle Benutzer sind im Konto vorhanden und haben den Status AKTIV . | INVALID_USER_IDS / USERGROUP_CREATE_USERS_NOT_IN_ACCOUNT | Benutzer nicht gefunden oder nicht aktiv |
| 6 | Konto hat das Limit für benutzerdefinierte Gruppen nicht erreicht | 400 | Grenzwert auf Kontoebene für benutzerdefinierte Gruppen überschritten |

### **Benutzergruppe aktualisieren**

```
PUT /primeapi/v2/userGroups/{id}
```

Aktualisiert den Namen und/oder die Beschreibung einer vorhandenen benutzerdefinierten Benutzergruppe. Dieser Endpunkt kann keine Gruppenmitglieder hinzufügen oder entfernen.

Beide Felder können weggelassen werden. Wenn ein Feld weggelassen wird, bleibt sein aktueller Wert unverändert. Durch Übergeben des NULL-Werts für die Beschreibung wird dieser gelöscht. Das Übergeben einer leeren Zeichenfolge für den Namen wird abgelehnt.

#### **Anforderungstext**

```json
{
  "name": "Updated Group Name",
  "description": "Updated description text"
}
```

#### **Anforderungsparameter**

| **Parameter** | **Erforderlich** | **Typ** | **Beschreibung** |
|---------------|--------------|----------|---------------------------------------------------------------------------|
| name | Ja | Zeichenfolge | Neuer Anzeigename. Darf nicht leer sein, falls angegeben. Lassen Sie es unverändert. |
| Beschreibung | Nein | Zeichenfolge | Neue Beschreibung. Übergeben Sie null zum Löschen. Lassen Sie es unverändert. |

#### **Antwort 200 OK**

```
{
  "data": {
    "type": "userGroup",
    "id": "2767870",
    "attributes": {
      "name": "Updated Group Name",
      "description": "Updated description text",
      "readOnly": false,
      "state": "Active",
      "userCount": 3
    }
  }
}
```

#### **Validierungsregeln PUT**

| **#** | **Validierung** | **Fehlercode** | **Trigger** |
|-------|-------------------------------------|----------------------------------------|----------------------------------------------------------|
| 1 | Daten sind NULL oder nicht vorhanden. | USERGROUP_UPDATE_USERS_NOT_ALLOWED | Der Aufrufer hat Daten übergeben, die nicht NULL sind, um eine Änderung der Mitgliedschaft zu versuchen. |
| 2 | Name, sofern angegeben, ist nicht leer | USERGROUP_UPDATE_NAME_BLANK | Name, der als Zeichenfolge gesendet wird, der nur Leerräume enthält |
| 3 | Gruppe ist in diesem Konto vorhanden | INVALID_USER_GROUP_ID | Unbekannter {id}-Pfadparameter |
| 4 | Gruppe wurde noch nicht gelöscht | DELETED_USERGROUP | Gruppe wurde zuvor gelöscht |
| 5 | Group readOnly ist false. | READ_ONLY_USERGROUP | Vom System verwaltete Gruppe |
| 6 | Gruppe ist ein benutzerdefinierter Typ (kein System) | USERGROUP_UPDATE_OPERATION_NOT_ALLOWED | Systeminterner Gruppentyp |

### **Benutzergruppe löschen**

```
DELETE /primeapi/v2/userGroups/{id}
```

Markiert die angegebene benutzerdefinierte Benutzergruppe als gelöscht. Der Gruppendatensatz wird nicht endgültig entfernt . Sein Status ist auf GELÖSCHT festgelegt, was ihn in der Admin-App nicht sichtbar und für die Verwendung in neuen Konfigurationen nicht berechtigt macht. Die Gruppen-ID kann nicht wiederverwendet werden.

#### **Anforderungsbeispiel**

```
DELETE /primeapi/v2/userGroups/2767870
Authorization: Bearer <access-token>
X-acap-user: <user-id>
X-acap-account: <account-id>
X-acap-caller-role: ROLE_ADMIN
```

#### **Antwort 204 Kein Inhalt**

Der Antworttext ist leer.

>[!NOTE]
>
>DELETE ist nicht immun. Wenn Sie eine zweite DELETE-Anforderung an dieselbe Gruppen-ID senden, wird der Fehler 400 mit dem Code DELETED_USERGROUP zurückgegeben, nicht 204. Behandeln Sie eine 400 DELETED_USERGROUP-Antwort als Bestätigung, dass die Gruppe bereits gelöscht wurde. Das Massenlöschen wird nicht unterstützt. jede Gruppe erfordert eine separate DELETE-Anforderung.

#### **DELETE für Validierungsregeln**

| **#** | **Validierung** | **Fehlercode** | **Trigger** |
|-------|-------------------------------------|----------------------------------------|---------------------------------------------------|
| 1 | Gruppe ist in diesem Konto vorhanden | INVALID_USER_GROUP_ID | Unbekannter {id}-Pfadparameter |
| 2 | Gruppe wurde noch nicht gelöscht | DELETED_USERGROUP | Wiederholen Sie das DELETE für eine Gruppe, die bereits den Status GELÖSCHT aufweist. |
| 3 | Group readOnly ist false. | READ_ONLY_USERGROUP | Vom System verwaltete Gruppe |
| 4 | Gruppe ist ein benutzerdefinierter Typ (kein System) | USERGROUP_UPDATE_OPERATION_NOT_ALLOWED | Systeminterner Gruppentyp |

## Externe Lern-API in Adobe Learning Manager

In dieser Version werden fünf neue API-Endpunkte für Teilnehmer für die Funktion &quot;Externes Lernen&quot; hinzugefügt. Mit diesen Endpunkten können Teilnehmer externe Lernübermittlungen programmgesteuert erstellen, abrufen und aktualisieren, z. B. über eine mobile App, ein integriertes HR-System oder ein benutzerdefiniertes Lernportal.

Der externe Lern-Workflow über die API spiegelt den Workflow in der Teilnehmer-App wider: Wenn ein Teilnehmer Schulungsdetails und ein optionales Nachweisdokument einreicht, erhält sein direkter Manager eine Benachrichtigung, um die Einreichung zu überprüfen, und bei Genehmigung wird der Datensatz im Transkript des Teilnehmers angezeigt.

Alle fünf Endpunkte sind teilnehmerspezifisch. Ein Teilnehmer kann nur auf seine eigenen Einreichungen zugreifen - die API gibt einen Fehler zurück, wenn ein Teilnehmer versucht, auf die Daten eines anderen Teilnehmers zuzugreifen.

Anforderungen für die API-Authentifizierung finden Sie unter [Adobe Learning Manager API-Authentifizierung](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual#authentication-using-oauth-20).

### Externe Lern-API-Endpunkte

Alle Endpunkte erfordern ein Teilnehmerzugriffstoken (ROLE_LEARNER).

| **Methode** | **Pfad** | **Vorgang** | **Erfolgscode** |
|------------|---------------------------------------|----------------------------------|------------------|
| GET | /primeapi/v2/externalLearningSettings | Kontoformularkonfiguration abrufen | 200 OK |
| GET | /primeapi/v2/externalLearnings | Liste der Einreichungen des Anrufers | 200 OK |
| GET | /primeapi/v2/externalLearnings/{id} | Einzelne Einreichung abrufen | 200 OK |
| POST | /primeapi/v2/externalLearnings | Neue Einreichung erstellen | 201 Erstellt |
| PUT | /primeapi/v2/externalLearnings/{id} | Ausstehende Einreichung aktualisieren | 200 OK |

### Häufige Anforderungsheader

```
Authorization: Bearer <access-token>
X-acap-user: <user-id>
X-acap-account: <account-id>
X-acap-caller-role: ROLE_LEARNER
Accept: application/vnd.api+json
Content-Type: application/vnd.api+json (POST and PUT only)
```

### Lebenszyklus des Übermittlungsstatus

| **Status** | **festgelegt von** | **Bedeutung** | **Kann der Teilnehmer ein Update durchführen?** |
|------------|------------------|-----------------------------------------|-----------------------------|
| AUSSTEHEND | System beim Erstellen | Warten auf Manager-Review | Ja - über PUT |
| GENEHMIGT | Manager | Akzeptiert; wird im Teilnehmertranskript angezeigt | Nein - PUT gibt 409 zurück |
| ABGELEHNT | Manager | Abgelehnt; Überprüfungskommentar angehängt | Nein - neue Einreichung erstellen |

APPROVED (Genehmigt) und REJECTED (Zurückgewiesen) sind Terminalstatus. Eine abgelehnte Einreichung kann nicht erneut geöffnet werden. der Teilnehmer muss eine neue Einreichung erstellen.

### Kontoformularkonfiguration abrufen

```
GET /primeapi/v2/externalLearningSettings
```

Gibt die Formularkonfiguration auf Kontoebene zurück. Rufen Sie diesen Endpunkt auf, bevor Sie ein Übermittlungsformular rendern. Die Antwort definiert, welche Felder angezeigt werden sollen, welche obligatorisch sind, ihre Datentypen und alle vom Administrator konfigurierten benutzerdefinierten Felder.

Überprüfen Sie das aktivierte Attribut der obersten Ebene, bevor Sie fortfahren. Wenn &quot;false&quot;, ist die Funktion &quot;Externes Lernen&quot; für dieses Konto nicht aktiv, und die Übermittlungsendpunkte geben Fehler zurück.

#### Antwort 200 OK

```
{
  "data": {
    "id": "8627",
    "type": "externalLearningSettings",
    "attributes": {
      "enabled": true,
      "updatedAt": "2026-06-05T06:51:20.000Z",
      "coreFields": [
        { "id": "title", "type": "TEXT", "mandatory": true, "editable": false, "order": 0 },
        { "id": "description_notes", "type": "TEXT", "mandatory": false, "editable": true, "order": 1 },
        { "id": "date", "type": "TIMESTAMP", "mandatory": false, "editable": true, "order": 2 },
        { "id": "score", "type": "NUMBER", "mandatory": true, "editable": true, "order": 3 },
        { "id": "duration", "type": "TEXT", "mandatory": false, "editable": true, "order": 4 },
        { "id": "attachments", "type": "FILE_UPLOAD", "mandatory": true, "editable": true, "order": 5 }
      ],
      "customFields": [
        {
          "id": "960369b2-...",
          "type": "NUMBER",
          "mandatory": true,
          "order": 0,
          "label": { "en_US": "Employee Code" }
        },
        {
          "id": "3c6cc6d9-...",
          "type": "DROPDOWN",
          "mandatory": true,
          "order": 1,
          "label": { "en_US": "Department" },
          "options": [
            { "option_id": "opt_1", "label": { "en_US": "IT" } },
            { "option_id": "opt_2", "label": { "en_US": "HR" } },
            { "option_id": "opt_3", "label": { "en_US": "FIN" } }
          ]
        }
      ]
    }
  }
}
```

#### Kernfeldreferenz

| **Feld-ID** | **Typ** | **Standard obligatorisch** | **Hinweise** |
|-------------------|-------------|-----------------------|----------------------------------------------------------------------------------------------------------|
| title | TEXT | Ja | Schulungsname. Immer präsent. Kann vom Administrator nicht deaktiviert werden. |
| description_notes | TEXT | Nein | Freitextbeschreibung oder Notizen. |
| Datum | ZEITSTEMPEL | Nein | Datumsbereich Wert-Form: { &quot;start_date&quot;: &quot;<ISO-Z>&quot;end_date&quot;: &quot;<ISO-Z>&quot; }. Beide Werte können NULL sein. |
| Ergebnis | ZAHL | Ja | Wert-Form: { &quot;erzielte_Punktzahl&quot;: <number>, &quot;max_score&quot;: <number> }. Beide Werte müssen numerisch sein.  max_score darf nicht negativ sein. |
| Dauer | OBJEKT | Nein | Beispiel: { &quot;timeSpan&quot;: 8, &quot;Punkt&quot;: &quot;STUNDEN&quot; }. |
| Zubehörteil | FILE_UPLOAD | Ja | Abschlussnachweis. **Nicht** in Feldern übergeben[] — verwenden Sie stattdessen das übergeordnete submitUrl-Attribut. |

Benutzerdefinierte Felder werden vom Administrator definiert und in customFields[] zurückgegeben. Ihre IDs, Typen, obligatorischen Markierungen, Beschriftungen und Dropdown-Optionen variieren je nach Kontokonfiguration.

### Einreichungen auflisten

```
GET /primeapi/v2/externalLearnings
```

Gibt eine paginierte Liste der eigenen Übertragungen des authentifizierten Teilnehmers zurück, sortiert nach modifiedAt absteigend (zuletzt geändert zuerst).

#### **Abfrageparameter**

| **Parameter** | **Standard** | **Maximal** | **Beschreibung** |
|---------------|-------------|-------------|-------------------------------------------------------------------------------------------------------|
| page[offset] | 0 | 5000 | Nullbasierter Datensatzoffset. |
| page[limit] | 10 | 100 | Datensätze pro Seite. Werte über 100 werden leise auf 100 geklemmt. |
| ls_qp_status | – | – | Nach Status filtern. Für alle Ergebnisse auslassen. Gültige Werte: &quot;AUSSTEHEND&quot;, &quot;GENEHMIGT&quot;, &quot;ABGELEHNT&quot; (Groß- und Kleinschreibung werden nicht berücksichtigt). |

#### **Antwort 200 OK**

```
{
  "links": {
    "next": "/primeapi/v2/externalLearnings?page[offset]=10&page[limit]=10"
  },
  "data": [
    { "id": "1001", "type": "externalLearning", "attributes": { "status": "PENDING", ... } },
    { "id": "1002", "type": "externalLearning", "attributes": { "status": "APPROVED", ... } }
  ]
}
```

### Einreichen abrufen

```
GET /primeapi/v2/externalLearnings/{id}
```

Gibt den vollständigen Datensatz für eine einzelne Übermittlung zurück, die dem authentifizierten Teilnehmer gehört.

#### **Antwort 200 OK

```
{
  "data": {
    "id": "1001",
    "type": "externalLearning",
    "attributes": {
      "submissionUrl": "https://<cdn-url>/cert.pdf",
      "title": "Java Fundamentals Certification",
      "status": "PENDING",
      "creationSource": "LEARNER",
      "createdAt": "2026-04-14T08:30:00.000Z",
      "modifiedAt": "2026-04-16T11:45:00.000Z",
      "fields": [ "...resolved against live settings..." ]
    },
    "relationships": {
      "reviewerUser": { "data": null }
    }
  }
}
```

### Einreichung erstellen

```
POST /primeapi/v2/externalLearnings
```

Erstellt eine neue externe Lernoberfläche im Status &quot;AUSSTEHEND&quot;. Alle in den Kontoeinstellungen definierten Pflichtfelder müssen einbezogen werden. Nach einer erfolgreichen POST erhält der Manager des Teilnehmers eine plattforminterne Benachrichtigung, um die Einreichung zu überprüfen.

### **Datei-Upload**

Das Feld &quot;Anlagen&quot; wird getrennt von den anderen Feldern behandelt. Fügen Sie es nicht in die Felder &quot;[]&quot; ein. Stattdessen:

&#x200B;1. Rufen Sie eine vorsignierte S3-Upload-URL vom ALM-Datei-Upload-Endpunkt ab.

&#x200B;2. Laden Sie die Datei auf diese URL hoch.

&#x200B;3. Übergeben Sie die resultierende URL als das übergeordnete submissionUrl-Attribut in Ihrer POST-Anforderung.

#### **Anforderungstext**

```
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "submissionUrl": "<pre-signed-upload-url>",
      "fields": [
        { "id": "title", "type": "TEXT", "value": "Java Fundamentals Certification" },
        { "id": "description_notes", "type": "TEXT", "value": "Completed via online course platform." },
        { "id": "date", "type": "TIMESTAMP", "value": { "start_date": "2026-05-01T00:00:00.000Z", "end_date": "2026-05-15T00:00:00.000Z" } },
        { "id": "score", "type": "NUMBER", "value": { "achieved_score": 88, "max_score": 100 } },
        { "id": "duration", "type": "TEXT", "value": "40 hours" },
        { "id": "960369b2-...", "type": "NUMBER", "value": "1225" },
        { "id": "3c6cc6d9-...", "type": "DROPDOWN", "value": "opt_3" }
      ]
    }
  }
}
```

#### Feldwert-Formen

| **Feldtyp** | **Wert-Shape** | **Beispiel** |
|----------------|---------------------------------------------------------|----------------------------------------------------------------|
| TEXT | Zeichenfolge | &quot;Java-Grundlagen&quot; |
| ZAHL | Objekt mit erreichter_Punktzahl und maximaler_Punktzahl | { &quot;erzielte_Punktzahl&quot;: 8, &quot;max_score&quot;: 100 } |
| ZEITSTEMPEL | Objekt mit start_date und end_date (ISO 8601 oder null) | { &quot;start_date&quot;: &quot;2026-05-01T00:00:00.000Z&quot;, &quot;end_date&quot;: null } |
| DROPDOWN | option_id Zeichenfolge aus Kontoeinstellungen | &quot;Option_3&quot; |
| FILE_UPLOAD | In den Feldern &quot;[]&quot; nicht zulässig — verwenden Sie &quot;submissionUrl&quot;. | – |

#### POST der Validierungsregeln

| **#** | **Validierung** | **Trigger** |
|-------|-----------------------------------------------------------------|----------------------------------------------------------|
| 1 | Externes Lernen ist für das Konto aktiviert | Feature-Flag deaktiviert |
| 2 | Alle Pflichtfelder sind in den Feldern &quot;[]&quot; vorhanden. | Obligatorisches Feld nicht angegeben |
| 3 | Jede Feld-ID, jeder Typ und jedes Wert-Shape entsprechen den Kontoeinstellungen. | Falscher Typ oder ungültiges Wertobjekt |
| 4 | Der Typ &quot;FILE_UPLOAD&quot; ist in den Feldern &quot;[]&quot; nicht vorhanden. | Anhang in Feldern [] anstelle von &quot;submissionUrl&quot; gesendet |
| 5 | submitUrl ist eine gültige vorsignierte S3-URL. | CDN-URLs und Nicht-S3-URLs, die bei der Erstellung abgelehnt wurden |
| 6 | submitUrl vorhanden, wenn attachments.mandatory auf true festgelegt ist | Anhänge sind erforderlich, aber &quot;submitUrl&quot; fehlt. |

### Einreichung aktualisieren

```
PUT /primeapi/v2/externalLearnings/{id}
```

Aktualisiert eine vorhandene ausstehende Übermittlung. Nur ausstehende Einreichungen können aktualisiert werden. Wenn Sie versuchen, eine APPROVED- oder REJECTED-Übermittlung PUT, wird der Fehler 409 zurückgegeben.

**Dieser Endpunkt verwendet die Semantik für die vollständige Ersetzung.** Geben Sie in jeder PUT-Anforderung das vollständige Feld &quot;[]&quot; an, nicht nur die Felder, die Sie ändern. Aus dem Array ausgelassene Felder werden gelöscht.

#### Felder, die der Teilnehmer aktualisieren kann

| **Feld/Attribut** | **Teilnehmer kann** aktualisieren | **Hinweise** |
|-----------------------|------------------------|----------------------------------------------------------------------------|
| Felder [] | Ja | Vollständige Ersetzung - alle Felder einschließen, nicht nur geänderte |
| submissionUrl | Ja | CDN-URLs werden unter PUT akzeptiert. Vorsignierte S3-URLs sind nur für die POST erforderlich. |
| reviewerUserId | Nein | Vom Manager festgelegte Aktion schreibgeschützt für Teilnehmer |
| reviewAt | Nein | Vom Manager festgelegte Aktion schreibgeschützt für Teilnehmer |
| reviewerComment | Nein | Vom Manager festgelegte Aktion schreibgeschützt für Teilnehmer |
| Status | Nein | Gesteuert durch Manager: AUSSTEHEND → GENEHMIGT ODER ABGELEHNT |
| creationSource | Nein | Always LEARNER für API-erstellte Übertragungen |
| createdAt | Nein | Zur Erstellungszeit festlegen unveränderlich |

#### Anforderungstext

```
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "submissionUrl": "<cdn-url>/cert-v2.pdf",
      "fields": [
        { "id": "title", "type": "TEXT", "value": "Java Fundamentals — Updated" },
        { "id": "description_notes", "type": "TEXT", "value": "Updated notes." },
        { "id": "date", "type": "TIMESTAMP", "value": { "start_date": null, "end_date": null } },
        { "id": "score", "type": "NUMBER", "value": { "achieved_score": 92, "max_score": 100 } },
        { "id": "duration", "type": "TEXT", "value": "42 hours" },
        { "id": "960369b2-...", "type": "NUMBER", "value": "1227" },
        { "id": "3c6cc6d9-...", "type": "DROPDOWN", "value": "opt_2" }
      ]
    }
  }
}
```

## API für die lernerrelevante Zertifizierungs-ID und die Stammzertifizierungs-ID in LT

Wenn eine wiederkehrende Zertifizierung verlängert wird, erstellt Adobe Learning Manager eine neue Version der Zertifizierung und registriert automatisch aktive Teilnehmer dafür. Wenn Ihre Integration Zertifizierungsdaten direkt abfragt, anstatt sich auf das Adobe Learning Manager-Lernerlebnis zu verlassen, können Sie mit dieser API jederzeit genau bestimmen, welche Version einer wiederkehrenden Zertifizierung für einen bestimmten Teilnehmer relevant ist.

### Zweck der API

Wiederkehrende Zertifizierungen generieren bei jeder Verlängerung eine neue Zertifizierungs-ID. Im nativen Adobe Learning Manager-Lernerlebnis wird nur die Version angezeigt, die für jeden Teilnehmer relevant ist. Ältere Versionen werden automatisch ausgeblendet, wenn ein Teilnehmer zu einer neueren Version wechselt.

Wenn Ihre Integration Zertifizierungsdaten unabhängig abruft, um z. B. Zertifizierungsinformationen in einem externen Portal anzuzeigen, werden diese Filterungen möglicherweise nicht automatisch angewendet. Ohne diese Möglichkeit könnte ein Teilnehmer jede historische Version einer wiederkehrenden Zertifizierung sehen, einschließlich derjenigen, die für ihn nicht mehr relevant sind, ohne Angabe, auf welche er reagieren sollte.

Diese Lücke wurde mit dieser API geschlossen. Aufgrund der Stammzertifizierungs-ID gibt es die spezifische Zertifizierungsversion zurück, die für einen bestimmten Teilnehmer gilt, wobei dessen Registrierungsverlauf und etwaige Wiederholungen berücksichtigt werden.

### Wiederkehrende Zertifizierungen

Wenn eine Zertifizierung so konfiguriert ist, dass sie wiederholt wird, erstellt jede Verlängerung eine neue Zertifizierungsversion mit einer eigenen eindeutigen ID. Alle Versionen werden auf eine einzige **Stammzertifizierungs-ID zurückverfolgt,** auf die ID der ursprünglichen Zertifizierung, als diese erstmalig erstellt wurde.

Eine Zertifizierung, die jeden Monat wiederholt wird, kann beispielsweise zu einer Abfolge von Versionen im Zeitverlauf führen, bei denen jede neue Version automatisch generiert wird, wenn das Wiederholungsintervall erreicht wird. Teilnehmer, die aktiv registriert sind, wenn ein Wiederholungsfall auftritt, werden automatisch für die neue Version registriert.

Da jede Version eine eigene ID hat, hängt die relevante Version eines Teilnehmers von seiner individuellen Registrierungszeitleiste ab:

- Ein Teilnehmer, der sich vor einer Wiederholung registriert und seine Zertifizierung abgeschlossen hat, bevor die nächste Wiederholung stattgefunden hat, hat im Laufe der Zeit mehrere Versionen durchlaufen.

- Ein Teilnehmer, der sich teilweise über einen Wiederholungszyklus registriert, wird direkt bei der Version registriert, die zum Zeitpunkt der Registrierung aktuell ist.

### Ermitteln der entsprechenden Zertifizierungsversion

Verwenden Sie die API für die Zertifizierungsversion, um zu ermitteln, welche Version einer wiederkehrenden Zertifizierung für einen bestimmten Teilnehmer relevant ist.

Geben Sie die **Stammzertifizierungs-ID** als Eingabe an. Die API wertet den Registrierungsverlauf des Teilnehmers aus und gibt die entsprechende Version basierend auf den folgenden Regeln zurück:

| **Teilnehmerstatus** | **Von der API zurückgegebene Informationen** |
|--------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| Der Teilnehmer ist noch nicht für die Zertifizierung registriert | Die neueste verfügbare Version der Zertifizierung |
| Teilnehmer ist derzeit registriert | Die spezifische Version, in der sich der Teilnehmer derzeit registriert, wobei alle Wiederholungen berücksichtigt werden, die seit der ursprünglichen Registrierung aufgetreten sind |

Dies bedeutet, dass zwei Teilnehmer, die gleichzeitig dieselbe Stammzertifizierungs-ID abfragen, je nach individuellem Registrierungsverlauf jedes Teilnehmers unterschiedliche Ergebnisse erhalten.

>[!NOTE]
>
>Während der Erstellung der neuen Version und der Migration von Registrierungen kann es während einer Wiederholung zu einem kurzen Fenster kommen, in dem die API möglicherweise die Version zurückgibt, die bald ersetzt wird, nicht die neu erstellte.

**Beispiel**

Nehmen wir an, es handelt sich um eine Zertifizierung, die monatlich wiederholt wird und bei der im Laufe der Zeit aufgrund aufeinander folgender Wiederholungen vier Versionen erstellt wurden:

- Ein Teilnehmer, der sich für die erste Version registriert hat und jede Wiederholung durchlaufen hat, wird an die Version zurückgegeben, in der er derzeit aktiv ist. Dies spiegelt seinen eigenen Abschluss- und Wiederholungsverlauf wider, nicht unbedingt die neueste Version, die vorhanden ist.

- Ein Teilnehmer, der sich noch nicht registriert hat, wird zur zuletzt erstellten Version zurückgeleitet, da dies die Version ist, der neue Registrierungen beitreten sollten.

Dadurch kann die Integration einen Teilnehmer immer zur für ihn relevanten Zertifizierungsversion leiten, anstatt jede ältere Version anzuzeigen oder zu erraten, welche zutreffend ist.

### API-Referenz

**Erhalten Sie die entsprechende Zertifizierung für eine Stammzertifizierung**

```
GET /primeapi/v2/learningObjects/{loId}/applicableCertification
```

Löst die Zertifizierungsversion auf, die für den aktuellen Teilnehmer gilt, wenn die ID einer Stammzertifizierung angegeben wird. Bei Teilnehmern, für die eine Registrierung vorliegt, wird hiermit die Version zurückgegeben, für die sie derzeit registriert sind. Für Teilnehmer, die nicht registriert sind, gibt dies die neueste aktive Version zurück.

| **Eigenschaft** | **Wert** |
|----------------------------------------------------------|--------------------------|
| **Umfang** | Lesezugriff für Teilnehmer |
| **Rate Limit (Standardanrufe von Teilnehmern)** | 70 Anfragen pro Minute |
| **Ratenbeschränkung (erhöhte oder API-Zugangsberechtigungen auf Administratorebene)** | 500 Anfragen pro Stunde |
| **Antwortformat** | application/vnd.api+json |

>[!NOTE]
>
>Diese API gibt Versionsinformationen für jeweils einen einzelnen Teilnehmer zurück. Es wird keine Liste aller Versionen einer Zertifizierung zurückgegeben.

**Pfadparameter**

| **Parameter** | **Erforderlich** | **Typ** | **Beschreibung** |
|---------------|--------------|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| loID | Ja | Zeichenfolge | Die ID des Lernobjekts, insbesondere die Stammzertifizierung, für die die entsprechende Version angefordert wird. Dies unterliegt den Standardzugriffsberechtigungen. |

**Abfrageparameter**

| **Parameter** | **Erforderlich** | **Typ** | **Beschreibung** |
|---------------|--------------|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| mitrechnen | Nein | Zeichenfolge | Eine durch Kommas getrennte Liste verwandter Modelle, die in die Antwort neben der aufgelösten Zertifizierung aufgenommen werden sollen, z. B. Sub-LOs oder Registrierung. Verwendet dieselbe Include-Syntax wie andere Adobe Learning Manager-Lernobjektendpunkte. |

**Beispielanforderung**

```
GET /primeapi/v2/learningObjects/certification%3A167658/applicableCertification?include=subLOs
Accept: application/vnd.api+json
Authorization: oauth <access-token>
```

```
curl -X GET --header 'Accept: application/vnd.api+json' \
--header 'Authorization: oauth <access-token>' \
'https://<host>/primeapi/v2/learningObjects/certification%3A167658/applicableCertification?include=subLOs'
```

**Hinweis**: Der loId-Wert muss URL-codiert sein. Der Doppelpunkt in einer Zertifizierungs-ID wie certification:167658 ist als %3A codiert.

**Beispielantwort 200 OK**

Die Antwort verwendet dieselbe Struktur wie eine standardmäßige Lernobjektreaktion und gibt die aufgelöste Zertifizierung zurück.

>[!IMPORTANT]
>
>Das ID-Feld in der Antwort ist die ID der **aufgelösten**-Zertifizierung, die spezifische Version, die für diesen Teilnehmer gilt. Sie unterscheidet sich in der Regel von der Stammzertifizierungs-ID, die Sie als loId übergeben haben, da der gesamte Zweck dieser API darin besteht, eine Stammzertifizierung in die richtige aktuelle Version Kamera bewegen.

```
{
  "data": {
    "id": "string",
    "type": "string",
    "attributes": {
      "authorNames": [
        "string"
      ],
      "bannerUrl": "string",
      "catalogs": [
        ...
      ]
    }
  }
}
```

**Antwortcodes**

| **Status** | **Bedeutung** |
|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 200 | Die entsprechende Zertifizierung wurde erfolgreich behoben und wird als Antwort zurückgegeben. |
| 400 | Die angegebene loId ist entweder keine Zertifizierung oder keine Stammzertifizierung. Übergeben Sie die ID der ursprünglichen Zertifizierung, nicht eine Serienversion, als loId. |
| 401 / 403 | In der Anforderung fehlen gültige Teilnehmeranmeldeinformationen, oder die Anmeldeinformationen verfügen nicht über den erforderlichen Zugriff. |
| 404 | Für diese Stammzertifizierung konnte keine aktive Zertifizierung aufgelöst werden. Zum Beispiel, weil jede Version in der Kette zurückgezogen oder gelöscht wurde oder weil die Zertifizierung überhaupt keine registrierte Stammzertifizierungsreferenz hat. Ein 404-Fehler kann auch auftreten, wenn eine Version erfolgreich aufgelöst wurde, der aufrufende Teilnehmer jedoch keinen Katalogzugriff darauf hat. |
| 500 | Unerwarteter Serverfehler beim Auflösen der Zertifizierung. Wiederholen Sie die Anforderung. Wenn der Fehler weiterhin auftritt, wenden Sie sich an den Support. |

**Beispielfehlerantwort**

```
{
  "meta": {
    "error": "string",
    "detail": "string"
  }
}
```

>[!NOTE]
>
>Diese API löst die Version für einen Teilnehmer pro Aufruf auf. Es wird keine Liste aller Versionen zurückgegeben, die für eine Stammzertifizierung vorhanden sind.

**Wichtige Punkte**

* **Nicht wiederkehrende Zertifizierungen: I** Wenn die von Ihnen übergebene loId eine Zertifizierung ist, die nicht für eine erneute Zertifizierung konfiguriert ist, gibt die API diese Zertifizierung selbst zurück.
* **Übersprungene Zwischenversionen: I** Wenn die aktive Registrierung eines Teilnehmers direkt von einer früheren Version auf eine spätere verschoben wurde, ohne dass eine aktive Registrierung zwischen den Versionen stattgefunden hat, wird die API weiterhin korrekt in die aktuelle Version des Teilnehmers aufgelöst. Das Vorhandensein von Zwischenversionen, mit denen der Teilnehmer nicht aktiv interagiert hat, hat keine Auswirkungen auf die Auflösung.
* **Gelöschte und eingestellte Zertifizierungen:** Eine gelöschte Zertifizierungsversion wird vollständig von der Lösung ausgeschlossen. Eine eingestellte Zertifizierung kann je nach Status weiterhin in Betracht gezogen werden. Wenn Sie sich darauf verlassen, dass eine bestimmte Version lösbar bleibt, bestätigen Sie ihren aktuellen Status, anstatt den Eintritt in den Ruhestand allein zu akzeptieren, damit sie nicht mehr berücksichtigt wird.
* **Die Auflösung ist deterministisch:** Wenn sich die Registrierungsdaten eines Teilnehmers in einem inkonsistenten Zustand befinden (z. B. sind mehrere Registrierungen als aktuell markiert), wird die API in die zuletzt erstellte Version aufgelöst, anstatt ein unvorhersehbares Ergebnis oder einen Fehler zurückzugeben.

>[!NOTE]
>
>Ein Äquivalent dieser API, das für Administratoren vorgesehen ist, ist derzeit nicht verfügbar und wird für eine zukünftige Version bewertet.

### Diese API in Ihrer Integration verwenden

Ein häufiger Anwendungsfall ist eine externe Seite oder ein Portal, auf der bzw. in dem Zertifizierungen aufgeführt sind, auf die ein Teilnehmer zugreifen kann. Anstatt eine direkte Verknüpfung mit einer bestimmten Zertifizierungs-ID herzustellen, die nach einer Wiederholung möglicherweise veraltet ist. Verwenden Sie die Stammzertifizierungs-ID und lösen Sie die richtige Version auf, wenn der Teilnehmer sie auswählt.

* Speichern oder verweisen Sie Zertifizierungen in Ihrer Integration mit der **Stammzertifizierungs-ID,** der ID der Zertifizierung, wie sie zuerst erstellt wurde, bevor es erneut vorkommt.
* Wenn ein Teilnehmer eine Zertifizierung auswählt, die er anzeigen oder bearbeiten möchte, rufen Sie GET /primeapi/v2/learningObjects/{loId}/applicableCertification auf, wobei Sie die Stammzertifizierungs-ID als loId übergeben.
* Verwenden Sie die in der Antwort zurückgegebene Zertifizierungsversion, um den Teilnehmer zum richtigen Ziel zu leiten, unabhängig davon, ob es sich um eine Registrierungsaktion oder eine Ansicht seines aktuellen Fortschritts handelt.
* Dadurch wird sichergestellt, dass Teilnehmer immer auf der Version der Zertifizierung landen, die ihrer tatsächlichen Registrierung und ihrem Fortschritt entspricht, auch wenn die Zertifizierung im Laufe der Zeit immer wieder vorkommt und neue Versionen generiert.

## Berichte: Stammtrainings-ID im Teilnehmertranskript

Die Spalte **Stammtrainings-ID** ist standardmäßig im Teilnehmertranskript für alle Konten verfügbar.

| **Zeilentyp** | **Wert der Stammprüfungs-ID** |
|-----------------------------------------------------------------|--------------------------------------------------------------------------------|
| Für die erneute Zertifizierung konfiguriert | Die Stammzertifizierungs-ID, zu der diese Version zurückverfolgt wird |
| Die Zertifizierung ist nicht für die Wiederholung konfiguriert. | Der gleiche Wert wie die Schulungs-ID für diese Zeile |
| Ein in eine Zertifizierung eingebetteter Kurs | Die Stammzertifizierungs-ID der übergeordneten Zertifizierung, nicht die eigene ID des Kurses |
| Ein Kurs oder Lernpfad, der bzw. der nicht Teil einer Zertifizierung ist | Der gleiche Wert wie die Schulungs-ID oder die eingebettete Kurs-ID für diese Zeile. |

>[!NOTE]
>
>Bei sehr großen Konten mit einem hohen Volumen von Zertifizierungen werden die Stammtrainings-ID-Werte im Teilnehmertranskript stapelweise aufgelöst. Dies ändert die Genauigkeit der Daten nicht, aber die Erstellung sehr großer Transkripte kann länger dauern.

In dieser Spalte können Sie den vollständigen Verlauf eines Teilnehmers in jeder Version einer wiederkehrenden Zertifizierung gruppieren und Bericht erstatten, anstatt jede Wiederholung als unabhängigen, unabhängigen Datensatz zu behandeln. Jede Wiederholung wird weiterhin als eigene Zeile im Teilnehmertranskript angezeigt. Die Spalte &quot;Stammtrainings-ID&quot; gibt einfach an, welche Zeilen zu derselben zugrunde liegenden Zertifizierung gehören.

>[!NOTE]
>
>Verwenden Sie die Spalte &quot;Ursprüngliche Schulungs-ID&quot;, wenn Sie den vollständigen Teilnahmeverlauf eines Teilnehmers über eine wiederkehrende Zertifizierung nachverfolgen müssen.

## Inkrementeller Benutzerbericht (Job-API) {#incremental-user-report}

### Übersicht

Der inkrementelle Benutzerbericht von Adobe Learning Manager ist eine neue Job-API-Funktion, mit der Administratoren und Integrationsentwickler nur die Benutzer exportieren können, deren Daten sich in einem bestimmten Datum- und Uhrzeitfenster geändert haben. Anstatt jedes Mal die vollständige Benutzerliste abzurufen, können Sie ein gezieltes Slice anfordern, das nur neue oder geänderte Benutzer abdeckt.

Dieses Dokument behandelt Folgendes:

- Gründe für inkrementelle Berichte und Zeitpunkt ihrer Verwendung
- Funktionsweise - einschließlich des Änderungsverfolgungsmodells
- Die neue Job-API für inkrementelle Benutzerberichte (Payload, Parameter, Paginierung)
- So gehen Sie mit großen Konten um (über 5.000.000 Benutzer)
- Verfolgte und nicht verfolgte Felder
- Einschränkungen und Nicht-Ziele

### Gründe für die Verwendung inkrementeller Berichte

Dieser Abschnitt erläutert die Motivation für die Funktion und sollte Ihnen bei der Entscheidung helfen, ob inkrementelle oder vollständige Exporte am besten zu Ihrer Integration passen.

### Das Problem mit den Exporten für Vollbenutzer

Der aktuelle Vollbenutzerexport (generateUsers-Auftragstyp) gibt bei jeder Ausführung jeden Benutzer in einem Konto zurück. Bei Großunternehmen führt dies zu zwei erheblichen Problemen:

| Kunde | Benutzervolume |
|----------|-------------|
| Kunde A | 2,1 Millionen Anwender |
| Kunde B | 7 Millionen Anwender |
| Kunde C | über 1 Million Benutzer |
| Kunde D | 7,7 Millionen Benutzer (Migration) |

* Bei diesen Größenordnungen läuft die Export-Pipeline bei einer CPU-Auslastung von ca. 90 %, während Daten abgerufen, verarbeitet und gespeichert werden.
* Nachgeschaltete Dashboards (PowerBI, Salesforce, benutzerdefinierte Integrationen) führen bei jedem Durchlauf unveränderte Benutzerdatensätze ein, wodurch Bandbreite und Verarbeitungszeit verschwendet werden.
* Es gibt keine Möglichkeit zu fragen, &quot;welche Benutzer sich seit meinem letzten Export geändert haben?&quot; mit der aktuellen API verwenden.

### Verwendung von inkrementellen Berichten

Verwenden Sie den inkrementellen Export, wenn ein externes System mit den Adobe Learning Manager-Benutzerdaten synchronisiert bleiben muss. Typische Anwendungsfälle:

* Aktualisieren eines Unternehmens-Dashboards (PowerBI, Tableau, SFDC) mit Änderungen an Benutzerprofilen
* Einspeisung nachgelagerter Identitätsverwaltungssysteme mit Rollen-, Status- oder Metadatenänderungen.
* Delta-Sync-Pipelines werden nachts oder stündlich ausgeführt, anstatt vollständige Neuladungen vorzunehmen.
* Reduzierung der Kosten für API-Laden und -Datenübertragung für Konten mit Millionen von Benutzern.

Verwenden Sie den vollständigen Export (generateUsers), wenn Sie eine autoritative Grundlinie benötigen, z. B. bei der ersten Einrichtung oder nach einer langen Lücke zwischen den Synchronisationen.

| Exportmodus | Verwenden, wenn... |
|-------------|-----------|
| Vollständiger Export (generateUsers) | Initial-Bootstrap Konten mit weniger als 50.000 Benutzern; Wiederherstellung nach einem versäumten Synchronisationsfenster. |
| Inkrementeller Export (generateUserIncrementalReport) | Reguläre Delta-Synchronisation; Großkonten; Pipelines, die nur geänderte Datensätze benötigen |

### Aktueller vollständiger Benutzerbericht

(generateUsers) Dieser Abschnitt dokumentiert den vorhandenen Bericht des Job-API-Benutzers als Referenz. Wenn Sie bereits damit vertraut sind, fahren Sie mit dem nächsten Abschnitt fort.

### Funktionsweise

Der aktuelle CSV-Benutzerbericht wird als Auftrag über die Jobs-API gesendet. Eine Snaplogic-Pipeline nimmt den Task auf, führt eine MySQL-Abfrage für die CAPTIVATE-Datenbank aus (user, usergroup, usergroup_user-Tabellen) und generiert eine CSV-Datei.

### Verfügbare Filter

Die Nutzlast unterstützt drei optionale Filter:

* `expandMetadata` - Übergeben Sie true, um Metadaten als separate Spalte zu exportieren.
* `fetchActiveUsers` - Übergeben Sie true, um nur aktive Benutzer zu exportieren.
* `peerAccountId` - So generieren Sie den Benutzerbericht für ein Peer-Konto.

### CSV-Spalten

Die exportierte CSV-Datei enthält die folgenden Spalten:

```
internalUserID, userEmail, customerDefinedUniqueUserId, name, managerEmail,

userType, state, excludedFromGamification, pointsEarned, profile, roles,

dateCreated, lastLoginDate, dateDeleted, uiLocale, contentLocale,

timeZoneCode, userSource, group, AF_location, AF_login, AF_externalaf,

lastSocialActivityDate
```

### Nutzlast anfordern

Jobtyp: generateUsers an. Nur Administratorrolle.

```
{

  "data": {

    "type": "job",

    "attributes": {

      "description": "<description of your choice>",

      "jobType": "generateUsers",

      "payload": {

        "expandMetadata": "<true to export metadata as separate column>",

        "fetchActiveUsers": "<true to export ACTIVE users only>",

        "peerAccountId": "<peerAccountId for peer account report>"

      }

    }

  }

}
```

### Einschränkungen

* Keine datumsbasierten Filterungen - jede Ausführung exportiert alle Anwender.
* Bei großen Konten nicht möglich - Pipeline-Ressourcenauslastung über ~1 Million Benutzer.
* Keine inkrementelle oder Delta-Funktion.

### Inkrementeller Benutzerbericht (generateUserIncrementalReport)

Dieser Abschnitt dokumentiert die neu eingeführte Funktion &quot;Inkrementeller Benutzerbericht&quot;.

### Was ist ein inkrementeller Export?

Ein inkrementeller Export gibt nur Benutzer zurück, deren verfolgte Daten sich in einem angegebenen Start- und Enddatum-Zeit-Fenster geändert haben. Das Backend speichert einen Zeitstempel der letzten Änderung für die verfolgten Felder jedes Benutzers. Wenn Sie einen Bericht für ein bestimmtes Fenster anfordern, werden nur Benutzer einbezogen, deren letzte Änderung in dieses Fenster fällt.

### Funktionsweise des Änderungsverfolgungsmodells

Adobe Learning Manager behält einen Zeitstempel der letzten Änderung bei, der aktualisiert wird, wenn sich ein nachverfolgtes Feld für einen Benutzer ändert.

Wenn Sie einen inkrementellen Bericht mit einem start_date_time und end_date_time anfordern, gibt das System Benutzer zurück, deren Zeitstempel der letzten Änderung innerhalb von [start_date_time, end_date_time] liegt. Wenn ein Benutzer sowohl innerhalb als auch nach dem Fenster geändert wurde (d. h. wenn er nach end_date_time erneut geändert wurde), wird dieser Benutzer nicht in den Bericht aufgenommen, da sein Zeitstempel der letzten Änderung jetzt außerhalb des Fensters liegt.

>[!NOTE]
>
>Dies bedeutet, dass ein inkrementeller Export Benutzer erfasst, deren letzte Änderung im angegebenen Fenster vorgenommen wurde - nicht alle Benutzer, die während des Fensters berührt wurden.

### Für Änderungen verfolgte Felder

Ein Benutzer wird in einen inkrementellen Bericht aufgenommen, wenn eines der folgenden Felder geändert wurde:

| Feld | Hinweise |
|---|---|
| userEmail | E-Mail-Adresse des Benutzers |
| name | Vorname des Benutzers |
| managerId | Benutzertabelle speichert managerId. Wenn sich die managerId ändert, wird das Feld als geändert gekennzeichnet. Wenn sich nur die E-Mail-Adresse des Managers ändert (dieselbe managerId), gilt dieses Feld NICHT als geändert. |
| type | Interne oder externe Benutzerklassifizierung |
| state | Aktiv oder gelöscht |
| profile | Benutzerprofilzuweisung |
| Rollen | Hinzufügen oder Löschen von Rollen |
| uiLocale | Gebietsschema der Benutzeroberfläche |
| contentLocale | Inhaltsgebietsschema |
| timeZoneCode | Benutzerzeitzone |
| Aktive Felder (AF_*) | Alle konfigurierten aktiven Felder, z. B. AF_location, AF_login |
| Metadaten | Alle konfigurierten Metadatenfelder |

### Felder, die für Änderungen nicht verfolgt werden

Die folgenden Felder werden in der CSV-Ausgabe angezeigt, lösen aber keine Aufnahme in einen inkrementellen Export aus, wenn sie sich ändern:

* excludedFromGamification
* pointsEarned
* lastLoginDate
* dateDeleted
* dateCreated
* userSource
* lastSocialActivityDate

### Ausgabeformat

Der inkrementelle CSV-Bericht hat dieselben Spalten und dasselbe Format wie der vollständige Benutzer-CSV-Bericht. Alle Spalten werden in derselben Reihenfolge angezeigt, einschließlich aller aktiven Feld- und Metadatenspalten - unabhängig davon, welche Felder für die exportierten Benutzer geändert wurden.

>[!NOTE]
>
>Wenn ein neues aktives Feld hinzugefügt oder ein vorhandenes Feld entfernt wird, werden alle von dieser Änderung betroffenen Benutzer beim nächsten inkrementellen Export angezeigt. Neue Spalten aus neuen aktiven Feldern werden am Ende des Berichts angehängt, sodass vorhandene Integrationen, die auf die Spaltenposition geklickt werden, nicht beschädigt werden.

### Neue Job-API für inkrementellen Benutzerbericht

Der inkrementelle Benutzerbericht verwendet die Job-API zum Generieren einer CSV-Datei, die Benutzer enthält, deren verfolgte Daten im angegebenen Datum- und Uhrzeitfenster geändert wurden. Verwenden Sie für große Resultsets dasselbe Paginierungsmodell, das weiter unten in diesem Dokument beschrieben wird: reichen Sie in jeder Anforderung dasselbe Datumsfenster ein und übergeben Sie die letzte in der vorherigen Antwort erhaltene Benutzer-ID als fromUserId, um den nächsten Textbaustein abzurufen.

### Arbeitstyp

Jobtyp: generateUserIncrementalReport

### Nutzlast anfordern

```
{

    "data": {

        "type": "job",

        "attributes": {

            "description": "description of your choice",

            "jobType": "generateUserIncrementalReport",

            "payload":{

                 "fullExport": <Pass true to export all users. If fullExport is true, fromDate and toDate are ignored>,

                 "expandMetadata": <Pass true to export metadata as separate columns>,

                 "fromDate": <Start of the change window in ISO format, for example 2020-01-01T18:30:00.000Z>,

                 "toDate": <End of the change window in ISO format, for example 2020-01-31T18:30:00.000Z>,

                 "fromUserId": <For paginated requests, pass the last userId received in the previous response>

            }

        }

   }

}
```

### Nutzlastparameter

| Parameter | Typ | Beschreibung |
|---|---|---|
| fromDate | Zeichenfolge (ISO 8601) | Erforderlich für den inkrementellen Export. Beginn des Änderungsfensters. ISO 8601-Format verwenden. |
| bisDatum | Zeichenfolge (ISO 8601) | Erforderlich für den inkrementellen Export. Ende des Änderungsfensters. ISO 8601-Format verwenden. |
| fromUserId | Zeichenfolge | Optional. Übergeben Sie bei paginierten Anforderungen die letzte in der vorherigen Antwort erhaltene Benutzer-ID als fromUserId. Lassen Sie diesen Parameter für die erste Anforderung aus. |
| expandMetadata | Boolesche Wert | Optional. Wenn dieser Wert auf &quot;true&quot; gesetzt ist, werden Metadaten als separate Spalten exportiert. |

Übergeben Sie für den inkrementellen Export `fromDate` und `toDate`, um das Änderungsfenster zu definieren. Wenn die Ergebnismenge größer als ein Textbaustein ist, setzen Sie den Paginierungsvorgang fort, indem Sie dieselben `fromDate` und `toDate` senden und die letzten `userId` aus der vorherigen Antwort als `fromUserId` übergeben. Wenn fullExport auf &quot;true&quot; gesetzt ist, wird das Datumsfenster ignoriert und die API generiert einen Export für den gesamten Benutzer.

### Verarbeitung großer Konten (500.000 Benutzer und mehr)

Benutzerberichte werden mithilfe einer Datenplattform-Pipeline generiert und die Ausgabe wird in Blöcken zurückgegeben, um große Konten zu unterstützen. Wenn ein inkrementeller Export mehr als 500.000 Benutzer umfasst, wird der Bericht umbrochen.

### Paginierungsmodell

Um alle Seiten für einen großen inkrementellen Export abzurufen, übergeben Sie in jeder Anforderung die gleiche startDateTime und endDateTime und übergeben Sie außerdem die Benutzer-ID des letzten im vorherigen Textbaustein empfangenen Benutzers als fromUserId. Die API gibt die nächste Gruppe von bis zu 500.000 Benutzern zurück, deren Benutzer-ID größer ist als die übergebene fromUserId.

### Paginierungsarbeitsablauf

Schritt 1: Senden Sie die erste Anforderung ohne fromUserId.

```
// First request – no fromUserId

{

  "payload": {

    "startDateTime": "2026-05-01T00:00:00Z",

    "endDateTime": "2026-05-31T23:59:59Z"

  }

}
```

Schritt 2: Erhalten Sie den ersten Block (bis zu 500.000 Benutzer). Notieren Sie sich die letzte Benutzer-ID in der Antwort.

Schritt 3: Senden Sie die nächste Anforderung, wobei Sie dasselbe Datumsfenster und die letzte Benutzer-ID aus der vorherigen Antwort als fromUserId übergeben.

```
// Subsequent request – pass last userId from previous response as fromUserId

{

  "payload": {

    "startDateTime": "2026-05-01T00:00:00Z",

    "endDateTime": "2026-05-31T23:59:59Z",

    "fromUserId": "<last userId from previous response>"

  }

}
```

Schritt 4: Wiederholen Sie diesen Vorgang so lange, bis eine Antwort weniger als 500.000 Datensätze zurückgibt. Dies weist darauf hin, dass Sie die letzte Seite erreicht haben.

| Anforderung | fromUserId-Parameter |
|---|---|
| Erste Seite | VonUserId auslassen |
| Zweite Seite | Übergeben Sie die letzte Benutzer-ID von der ersten Seite als fromUserId. |
| Dritte Seite | Übergeben Sie die letzte Benutzer-ID von der zweiten Seite als fromUserId. |
| ... (Fortsetzung) | ... |
| Letzte Seite | Die Antwort enthält weniger als 500.000 Datensätze |

>[!NOTE]
>
>Stellen Sie sicher, dass `startDateTime` und `endDateTime` in allen paginierten Anforderungen für einen einzelnen Exportlauf identisch bleiben. Eine Änderung des Seitenumbruchs im Datumsfenster führt zu inkonsistenten Ergebnissen.

### Einschränkungen

Der inkrementelle Benutzerbericht ist absichtlich bereichsspezifisch. Die folgenden Funktionen befinden sich außerhalb des Anwendungsbereichs:

* Kein Benutzerprüfungsbericht: Es wird nicht aufgeführt, welche spezifischen Felder geändert wurden.
* Kein Vergleich alter/neuer Werte - der Bericht zeigt nur die aktuellen Feldwerte an.
* Keine Zeitstempel pro Änderung - der Zeitpunkt einzelner Feldänderungen wird nicht angezeigt.
* Keine Angabe der Anzahl der Änderungen - ein Benutzer, der einmal und ein Benutzer, der zehnmal geändert wurde, werden beim Export identisch angezeigt.
* Das vorhandene Berichtsformat bleibt unverändert - die CSV-Spaltenstruktur ist mit dem vollständigen Benutzerbericht identisch.

### Integration mit Verbindungen

Der inkrementelle Benutzerbericht wurde für die Verwendung in Adobe Learning Manager-Verbindungen (PowerBI, Salesforce und anderen) als Dropdown-Ersatz für den vollständigen Benutzerbericht in regulären Synchronisierungs-Pipelines entwickelt. Dadurch können Verbindungen, die heute generateUsers verwenden, zum inkrementellen Modell migrieren, ohne Änderungen am Downstream-Datenschema vorzunehmen.

Verbindungen können den inkrementellen Bericht für Delta-Sync verwenden und für Bootstrap oder Recovery auf den vollständigen Bericht zurückgreifen.
