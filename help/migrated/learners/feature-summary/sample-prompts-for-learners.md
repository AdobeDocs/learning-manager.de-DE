---
description: Hier finden Sie Beispielaufforderungen, die Teilnehmer in Claude oder ChatGPT Enterprise bitten können, Kurse zu suchen, Anmeldungen zu überprüfen und Lernpfade zu erstellen
jcr-language: en_us
title: Beispielaufforderungen für Adobe Learning Manager-Teilnehmer
exl-id: e5d64ac4-03e9-49bc-95d0-bb074d55987f
source-git-commit: 4dd14225ae90a344f9090e7a415077c3b449240b
workflow-type: tm+mt
source-wordcount: '260'
ht-degree: 1%
---

# Beispielaufforderungen für Adobe Learning Manager-Teilnehmer

## Übersicht

Verwenden Sie diese Eingabeaufforderungen in Claude oder ChatGPT Enterprise, um Kurse zu suchen, Anmeldungen zu überprüfen und Lernpfade zu erstellen.

Verbinde zuerst deinen AI-Client. [&#x200B; anzeigen: Verbinden Sie Ihren AI-Client mit Adobe Learning Manager](/help/migrated/learners/feature-summary/connect-ai-client-to-alm-learner.md). Jede Eingabeaufforderung ist einem Tool in der [Referenz für Teilnehmerwerkzeuge](/help/migrated/learners/feature-summary/learner-tools-reference.md) zugeordnet.

>[!TIP]
>
>Benennen Sie die benötigten Informationen, z. B. ein Thema, einen Kursstatus oder einen Abgabetermin. Spezifische Anforderungen helfen dem AI-Client, das richtige Tool auszuwählen. Bei Fragen zu Lerninhalten können Sie auch ein Antwortformat oder eine Detailstufe anfordern, z. B. eine kurze Zusammenfassung oder eine Schritt-für-Schritt-Erklärung. Der AI-Client bestimmt die endgültige Präsentation, sodass das Ergebnis vom Adobe Learning Manager Learning Assistant abweichen kann.

## Registrierungen

| **Eingabeaufforderung** | **Tool** |
|------------------------------------------|------------------------------|
| Für welche Kurse bin ich registriert? | list_my_learning_enrollments |
| Welche meiner Kurse laufen demnächst ab? | list_my_learning_enrollments |

## Suchen

| **Eingabeaufforderung** | **Tool** |
|-----------------------------------------|-----------------------|
| Welche Führungskurse gibt es? | search_learning_items |
| Zeigt mir verfügbare Sicherheitsschulungen an. | search_learning_items |

## Wissen

| **Eingabeaufforderung** | **Tool** |
|----|----|
| Was bedeutet Management von Lieferkettenrisiken in FedRAMP? | answer_learning_content_question |
| Erläutern Sie die Anforderungen in meinem Compliance-Kurs. | answer_learning_content_question |
| Erläutern Sie die Anforderungen in meinem Compliance-Kurs in drei kurzen Aufzählungspunkten, und fügen Sie die Quellreferenzen hinzu. | answer_learning_content_question |
| Erläutern Sie schrittweise die Anforderungen in meinem Compliance-Kurs, und fügen Sie die Quellverweise hinzu. | answer_learning_content_question |

## Lernpfade

| **Eingabeaufforderung** | **Tool** |
|----|----|
| Helfen Sie mir, eine Reihe von Kursen zu finden, die Kenntnisse im Projektmanagement erweitern. | personalized_learning_path |
| Speichern Sie diesen Lernpfad. | personalized_learning_path |
