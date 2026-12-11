---
jcr-language: en_us
title: Bericht über Report Builder herunterladen, freigeben und abonnieren
description: Erstellen Sie Berichte, geben Sie sie für andere Administratoren frei und planen Sie die Bereitstellung für Berichte in Adobe Learning Manager Report Builder.
contentowner: mmanuel
product_v2:
  - id: ed12e5b7-96e3-45e7-a17f-de222065ebcb
    internal-label: Learning Manager
source-git-commit: 95c2bacbc78fa155a28c6ef69aa7e82db86a6f18
workflow-type: tm+mt
source-wordcount: '733'
ht-degree: 2%
---

# Report herunterladen, weitergeben und abonnieren

## Übersicht

Laden Sie Berichte herunter, teilen Sie Berichte mit anderen Administratoren, und planen Sie die Berichtslieferung für Benutzer in Ihrem Adobe Learning Manager-Konto, unabhängig von den ihnen zugewiesenen Rollen.

Nachdem Sie einen Bericht im Report Builder gespeichert haben, können Sie ihn nach Bedarf herunterladen, für andere Administratoren in Ihrem Konto freigeben oder eine wiederkehrende E-Mail-Bereitstellung für Benutzer und Benutzergruppen in Ihrem Adobe Learning Manager-Konto planen. Abonnementempfänger können Berichte unabhängig von ihren zugewiesenen Rollen erhalten und herunterladen.

## Herunterladen eines Berichts

1. Suchen Sie auf der Registerkarte **Berichte** den Bericht, den Sie herunterladen möchten.
2. Wählen Sie **Herunterladen**.
3. Klicken Sie auf **OK**.

   ![](assets/report-builder-0048.png)

   Die Berichterstellung wird asynchron ausgeführt. Sie erhalten eine In-App-Benachrichtigung, wenn die Datei bereit ist.

4. Öffnen Sie die Benachrichtigung und laden Sie die Datei herunter.

>[!NOTE]
>
>Wenn Ihr Bericht keine übereinstimmenden Daten enthält, weil z. B. Filter keine Ergebnisse zurückgeben, wird weiterhin eine leere Datei generiert. Sie erhalten keine Fehlermeldung. Die heruntergeladene Datei enthält Kopfzeilen, aber keine Zeilen.

## Bericht im Report Builder freigeben und abonnieren

Geben Sie gespeicherte Berichte für andere Administratoren frei und konfigurieren Sie die geplante E-Mail-Bereitstellung für Benutzer und Benutzergruppen in Adobe Learning Manager.

Das Dialogfeld &quot;**Freigeben und abonnieren**&quot; verfügt über zwei unabhängige Funktionen:

* Freigeben: Gewähren Sie anderen Administratoren Zugriff auf einen im Report Builder gespeicherten Bericht.
* Abonnieren: Planen Sie die Berichtsbereitstellung für Benutzer in Ihrem Adobe Learning Manager-Konto, unabhängig von den zugewiesenen Rollen.

Sie können die Freigabe und Abonnements unabhängig konfigurieren.

## Berechtigungen für Berichtsfreigabe und Abonnement

| Fähigkeit | Teilen | Abonnieren |
|---|---|---|
| Zweck | Zugriff auf einen gespeicherten Bericht gewähren | Berichtszustellung planen |
| Berechtigte Empfänger | Administratoren | Alle Benutzer im ALM-Konto |
| Benutzergruppen | Nur für Administratoren freigegebene Einschränkungen | Alle Mitglieder erhalten die Abonnement-E-Mail |
| Berichtszugriff | Durchgehender Report Builder | Über die Abonnement-E-Mail |
| Herunterladen | Durchgehender Report Builder | Von der Abonnement-E-Mail |
| Wiederkehrende Auslieferung | Nein | Täglich, wöchentlich oder monatlich |


## Bericht für andere Administratoren freigeben

Freigegebene Administratoren können den Bericht anzeigen, duplizieren und bearbeiten.

1. Öffnen Sie den Bericht, den Sie freigeben möchten.
2. Wählen Sie **Aktion** > **Freigeben und abonnieren**.

   ![](assets/report-builder-0049.png)

3. Wählen Sie unter **Administratoren mit freigegebenem Zugriff** **Bearbeiten** aus. Wählen Sie dann das Feld **Benutzer/Benutzergruppen auswählen** aus.
4. Suchen Sie nach den Administratoren oder Benutzergruppen, die Sie freigeben möchten, und wählen Sie sie aus.
5. Wählen Sie **Speichern**.

>[!NOTE]
>
>Das Freigeben und Abonnieren von Berichten sind separate Funktionen. Die Freigabe eines Berichts ist auf Administratoren beschränkt. Benutzer, die einen Bericht über ein Abonnement erhalten, können auf den Bericht in der Abonnement-E-Mail zugreifen und ihn herunterladen, aber das Abonnement gewährt ihnen keinen gemeinsamen Zugriff auf den Bericht im Report Builder. Dadurch wird verhindert, dass Report Builder den E-Mail-basierten Berichtszugriff mit den Benutzerfreigabeberechtigungen verwechseln.


Die ausgewählten Administratoren können jetzt in der Ansicht &quot;Report Builder&quot; auf den Bericht zugreifen.

Erstellen Sie einen Bericht einmal und geben Sie ihn für alle Administratoren frei, die für ihre regulären Aufgaben dieselben Daten benötigen. Dadurch werden doppelte Berichte vermieden, bei denen verschiedene Administratoren unabhängig voneinander Varianten desselben Berichts erstellen. So ist es schwieriger, Konsistenz zu wahren und die maßgebliche Version zu verfolgen. Wenn Sie einen Bericht freigeben, können die Empfänger ihn anzeigen, duplizieren und bearbeiten, sodass ein gut konfigurierter Bericht als Grundlage für alle teamspezifischen Varianten dienen kann.

>[!NOTE]
>
>Administratoren mit freigegebenem Zugriff können den Bericht anzeigen, duplizieren und bearbeiten. Um den Zugriff zu entfernen, kehren Sie zu **Freigeben und abonnieren** zurück und deaktivieren Sie den Benutzer oder die Benutzergruppe.

## Abonnieren von Benutzern für einen Bericht

Konfigurieren Sie die regelmäßige E-Mail-Zustellung eines Berichts an Benutzer oder Benutzergruppen in Ihrem Adobe Learning Manager-Konto. Abonnementempfänger können Berichte unabhängig von ihren zugewiesenen Rollen erhalten und herunterladen.

1. Öffnen Sie den Bericht, den Sie als Administrator abonnieren möchten.
2. Wählen Sie **Aktionen** **Freigeben und abonnieren**.
3. Wählen Sie unter **Administratoren mit Abonnement** die Option &quot;Bearbeiten&quot;.
4. Wählen Sie die Dropdown-Liste **E-Mail-Häufigkeit**.
5. Wählen Sie eine Häufigkeit:

   * **Täglich senden**

   * **Wöchentlich senden**

   * **Monatlich senden**

6. Suchen Sie im Feld **Benutzer/Benutzergruppen auswählen** nach den zu abonnierenden Administratoren oder Benutzergruppen und wählen Sie sie aus.
7. Wählen Sie **Speichern**.

Empfänger erhalten die E-Mail mit dem Berichtsabonnement entsprechend der ausgewählten Häufigkeit.

>[!TIP]
>
>Wenden Sie mindestens eine Sortierung auf den Bericht an, bevor Sie ein Abonnement einrichten. So wird sichergestellt, dass die Reihenfolge der Zeilen bei jeder geplanten Lieferung konsistent bleibt.

>[!NOTE]
>
>Berichtsabonnements sind nicht auf Administratoren beschränkt.


* Jeder Benutzer, der zum Adobe Learning Manager-Konto gehört, kann eine Abonnement-E-Mail erhalten, unabhängig von der ihm zugewiesenen Rolle.
* Wenn Sie eine Benutzergruppe auswählen, erhalten alle Mitglieder dieser Gruppe die Abonnement-E-Mail.
* Abonnementempfänger können auf den Bericht in der E-Mail zugreifen und ihn herunterladen.
* Wenn Sie eine Abonnement-E-Mail erhalten, erhält der Empfängeradministrator keinen Zugriff auf den Report Builder.
