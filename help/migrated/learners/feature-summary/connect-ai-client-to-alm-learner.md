---
description: Autorisieren Sie Ihren AI-Client einmal für den Zugriff auf Adobe Learning Manager, damit Sie nach Kursen, Anmeldungen und Lernpfaden in natürlicher Sprache fragen können.
jcr-language: en_us
title: KI-Client mit Adobe Learning Manager verbinden
exl-id: dfb3d08d-405d-468c-9126-71a345815d5c
source-git-commit: 4dd14225ae90a344f9090e7a415077c3b449240b
workflow-type: tm+mt
source-wordcount: '271'
ht-degree: 0%
---

# KI-Client mit Adobe Learning Manager verbinden

## Übersicht

Ihr Integrationsadministrator muss die Verbindung zuerst konfigurieren. Wenn keine Adobe Learning Manager-Verbindung angezeigt wird, wenden Sie sich an Ihren Administrator. **Die Verbindung ist nur für Adobe Learning Manager Ultimate -Konten verfügbar**. Administratoren können [Adobe Learning Manager zum AI-Client Ihres Unternehmens hinzufügen](/help/migrated/administrators/feature-summary/add-alm-to-ai-client.md) anzeigen.

1. Öffnen Sie den AI-Client Ihres Unternehmens, z. B. Claude oder ChatGPT Enterprise.
2. Suchen Sie die Adobe Learning Manager-Verbindung in der Liste der Verbindungen.
3. Wählen Sie **Verbinden**.
4. Authentifizieren Sie die Verbindung und geben Sie Ihre Adobe Learning Manager-Kontodetails an, wenn Sie dazu aufgefordert werden.
5. Stellen Sie eine Frage zum Lernen. Ideen finden Sie unter [Beispielaufforderungen für Teilnehmer](/help/migrated/learners/feature-summary/sample-prompts-for-learners.md).

>[!NOTE]
>
>Sie authentifizieren sich einmal. Anforderungen werden mit Ihren eigenen Berechtigungen ausgeführt, sodass Sie nur sehen, auf was Sie in Adobe Learning Manager zugreifen können. Antworten auf Fragen zu Lerninhalten können sich in Wortlaut, Formatierung und Detailstufe von den Antworten im Adobe Learning Manager-Lernassistenten unterscheiden. Ihr AI-Client erstellt die angezeigte Antwort anhand eines eigenen Modells und eigener Anweisungen. Dieses Verhalten ist zu erwarten.

## Fehlerbehebung

**Sie können die Verbindung nicht finden.**
Bitten Sie Ihren Administrator, die Verbindung für Sie zu aktivieren.

**Der AI-Client erinnert sich nicht an Ihre frühere Frage**
Der Server behandelt jede Anforderung als neu. Ob eine Unterhaltung fortgesetzt wird, hängt von Ihrem AI-Client ab. Geben Sie die relevanten Details in Ihrer nächsten Frage erneut an.

**Der AI-Client ruft die Adobe Learning Manager-Verbindung nicht auf.**
Benennen Sie die Inhalte in Ihrer Frage, z. B. Ihre Registrierungen oder ein Kursthema.
