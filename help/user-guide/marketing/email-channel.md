---
title: Erstellen von E-Mails und Hinzufügen zu Journey
description: Erstellen Sie E-Mails als eigenständige Assets in Programmen und Ordnern und fügen Sie E-Mail-Aktionsknoten zu Personen-Journeys hinzu, um zielgerichtete Kommunikation in Marketo Optimizer zu ermöglichen.
feature: Email Authoring, Person Journeys
role: User
TQID: 'https://experienceleague.adobe.com/tCJStmR66eVoB8cvzcQWc5UO-klwTjnNfK-4K5Nz-S0'
product_v2:
  - id: a8deb403-4b0c-4f5a-95c6-5e5bedc292ed
    internal-label: Marketo Optimizer
feature_v2:
  - id: 64b90904-e4f0-5c1b-a871-8c6a40b204a1
    internal-label: Journeys
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 2c26dd06e5aad24308b3220ab2e276fbe8773730
workflow-type: tm+mt
source-wordcount: '2830'
ht-degree: 8%
---
# Erstellen von E-Mails und Hinzufügen zu Journeys

[!DNL Adobe Marketo Optimizer] bietet B2B-Marketern ein modernes, für Unternehmen geeignetes Erlebnis zum Erstellen und Versenden von E-Mails, damit Sie E-Mails aus Ihren Programmen und Journeys erstellen, veröffentlichen und senden können.

E-Mails sind eigenständige Assets, sodass Sie keine Journey benötigen, um eine zu erstellen. [Erstellen Sie eine E-Mail](#create-email-from-programs) innerhalb eines Programms oder eines seiner Ordner, [veröffentlichen Sie sie](#publish-email), wenn sie bereit ist, und [senden Sie sie dann von einer beliebigen Journey in diesem Programm](#add-email-from-journey).

## E-Mail-Lebenszyklus {#lifecycle}

Eine E-Mail befindet sich immer in einem der folgenden Status:

| Land | Beschreibung |
| ----- | ----------- |
| **Entwurf** | Jede neue E-Mail beginnt als Entwurf, der mit einem roten Umschlagsymbol in der Programmstruktur angezeigt wird. Sie können die Eigenschaften, Aktionen und Inhalte bearbeiten und personalisieren, analysieren, umbenennen oder löschen. |
| **Veröffentlicht** | Eine veröffentlichte E-Mail ist gesperrt und kann gesendet werden. Sie wird mit einem grünen Umschlagsymbol angezeigt. Sie kann nicht bearbeitet oder die Veröffentlichung rückgängig gemacht werden und wird beim Auswählen einer E-Mail auf einer Journey angezeigt. |
| **In einer Journey** | Wenn Sie in einer _Aktion zum Senden einer E-Mail_ eine veröffentlichte E-Mail auswählen, wird eine veröffentlichte Kopie erstellt, die zur Journey gehört. Die Kopie ist schreibgeschützt und ändert sich nicht, wenn das Original später dupliziert und überarbeitet wird. |

Eine E-Mail wird beim Veröffentlichen von Entwurf in Veröffentlichung verschoben. Bei Auswahl für den Aktionsknoten _E-Mail senden_ befindet sich eine Kopie auf der Journey. Um eine veröffentlichte E-Mail zu ändern, [duplizieren Sie sie](#duplicate-email). Das Duplikat wird als Entwurf mit demselben Inhalt und denselben Einstellungen erstellt.

![E-Mail-Lebenszyklus: Veröffentlichen Sie einen Entwurf, wählen Sie die veröffentlichte E-Mail aus, um eine schreibgeschützte Journey-Kopie zu erstellen, oder duplizieren Sie die veröffentlichte E-Mail, um einen neuen Entwurf zu erstellen.](./assets/email-lifecycle-diagram.svg){width="800" zoomable="yes"}

Der E-Mail-Status bestimmt die Verfügbarkeit der Aktion:

| Aktion | Entwurf | Veröffentlicht | In einer Journey |
| ------ | ----- | --------- | ------------ |
| Eigenschaften, Aktionen und Inhalte bearbeiten | Ja | Nein | Nein |
| E-Mail personalisieren | Ja | Nein | Nein |
| E-Mail analysieren | Ja | Nein | Nein |
| Veröffentlichen | Ja, wenn blockierende Warnhinweise aufgelöst werden | Bereits veröffentlicht | Automatisch veröffentlicht |
| Duplizieren | Ja | Ja | Nein |
| Umbenennen | Ja | Nein | Nein. Sie benennen die Kopie, wenn Sie sie auswählen. |
| Löschen | Ja | Nein | Nein. Löschen Sie stattdessen den Knoten _E-Mail senden_. |
| In einer Journey auswählen | Nein | Ja | Nicht zutreffend |

## Voraussetzungen {#before-you-begin}

Stellen Sie sicher, dass Ihre Benutzerrolle die folgenden [Produktberechtigungen](../start/permissions-reference.md) für die von Ihnen ausgeführten Aufgaben enthält:

* **[!UICONTROL B-Programme anzeigen]** und **[!UICONTROL B-Ordner anzeigen]** — Die Programme und Ordner anzeigen, in denen sich E-Mails befinden.
* **[!UICONTROL B-E-Mails anzeigen]** - E-Mail-Nachrichten anzeigen.
* **[!UICONTROL B-E-Mails verwalten]** - E-Mails erstellen, bearbeiten, duplizieren, umbenennen, löschen und veröffentlichen.
* **[!UICONTROL B2B-Personen-Journey verwalten]** - E-Mail-Aktionen in einer Personen-Journey hinzufügen oder ersetzen. Verwenden Sie **[!UICONTROL B-Personen-Journey anzeigen]**, um schreibgeschützten Zugriff auf Journey zu erhalten.
* **[!UICONTROL B2B-Gesprächserlebnis verwalten]** - Zugriff auf [!DNL Coworker], um eine E-Mail zu personalisieren oder zu analysieren. Für Aktionen in [!DNL Coworker] sind auch die entsprechenden E-Mail-Berechtigungen erforderlich.

Zusätzliche Berechtigungen sind nur erforderlich, wenn Sie die folgenden Einrichtungs- oder Sendeaufgaben ausführen:

* **[!UICONTROL B2B-Programme verwalten]** - Erstellen Sie ein Programm, wenn noch keines vorhanden ist.
* **[!UICONTROL B-Kanal-Konfigurationen verwalten]** und **[!UICONTROL B-E-Mail-Einstellungen anzeigen]** — Erstellen einer E-Mail-Kanal-Konfiguration. Admins benötigen außerdem **[!UICONTROL Einstellungen für B2B-E-Mails verwalten]**, um die Einstellungen für den E-Mail-Versand zu konfigurieren.
* **[!UICONTROL B2B-Personen-Journey veröffentlichen]** - Veröffentlichen Sie die Journey, die die E-Mail sendet.

Bevor Sie eine E-Mail erstellen, bestätigen Sie Folgendes:

* E-Mails befinden sich in einem Programm oder einem seiner Ordner. Definieren Sie das Programm, bevor Sie eine E-Mail erstellen. Eine Journey kann nur E-Mails aus ihrem eigenen Programm senden.
* Um eine E-Mail-Kanal-Konfiguration auszuwählen, verwenden Sie die Registerkarte E-Mail **[!UICONTROL Aktionen]**. Administratoren verwalten die Konfiguration von [E-Mail-Kanälen](../admin/email-channel-configuration.md).
* Sie können so viele E-Mails erstellen, wie Sie innerhalb eines Programms benötigen.

>[!NOTE]
>
>Wenn Sie zum ersten Mal eine E-Mail senden, stellen Sie sicher, dass die [E-Mail-Zustellbarkeit](../start/email-deliverability.md) und der erforderliche [E-Mail-Kanal](../admin/email-channel-configuration.md) konfiguriert sind.

<!-- 
* **Email channel configurations** - Manage the sender identity, reply behavior, marketing vs. transactional message types, and tracking.
* **Email deliverability controls** - Set up your email deliverability channel, including subdomain delegation (Fully Delegated and CNAME methods), DMARC, SPF/DKIM auto-configuration, and shared IP pool support.
* **Send Email action** - From a journey, add a _Send email_ action node, including personalization using profile attributes (Handlebars syntax).
* **Visual drag-and-drop email design tools** -  Design your email content with structures, content components, themes, dark-mode support, and reusable visual fragments.
* **Marketo Design Studio assets** — Choose images and assets from a one-time copy of your Marketo Engage asset library directly inside the email canvas.
* **Reusable templates and fragments** — Save common headers, footers, CTAs, and full email layouts and reuse them across journeys.
* **Role-Based Access Control (RBAC)** — Apply granular permissions for creating, editing, approving, and sending email. 
-->

>[!BEGINSHADEBOX]

## Aktuelle Einschränkungen {#limitations}

* **Testprofile, Inhalt simulieren und Testversand durchführen** sind in der aktuellen Version nicht verfügbar. Litmus-Rendering- und SpamAssassin-basierte Spam-Berichte sind für eine zukünftige Version geplant.
* **Personalisierung auf Kontoebene und Daten über benutzerdefinierte Objekte** sind in der aktuellen Version nicht verfügbar. Verwenden von Profilattributen.
* Die automatisierte Migration **von [!DNL Marketo Engage] vorhandenen Vorlagen zu Velocity-Handlebars ist auf Anfrage verfügbar.**
* **E-Mail-Kommentare und Zusammenarbeit** (Inline-Kommentare, @mentions, Workflow für die Überprüfung von Anfragen) sind für eine zukünftige Version geplant.
* Integrationen von **AEM Assets, AEM-Inhaltsfragmenten und Adobe Express** sind für eine zukünftige Version geplant.

>[!ENDSHADEBOX]

## Schlüsselkonzepte {#key-concepts}

Bevor Sie E-Mails für Personen-Journey erstellen und E-Mail-Inhalte verfassen, sollten Sie die folgenden Konzepte überprüfen:

| Konzept | in [!DNL Adobe Marketo Optimizer] |
| ------- | ---------------------- |
| **_[E-Mail-Design-Bereich](../content/email-authoring.md#email-design-tools)_** | Die visuelle Arbeitsfläche und Design-Tools, die zum Erstellen von E-Mail-Inhalten verwendet werden. Es enthält Layout-Komponenten, Vorlagen, Fragmente und Designs per Drag-and-Drop und einen Personalisierungseditor. |
| **_[Vorlage](../content/templates.md)_** | Ein wiederverwendbares E-Mail-Layout, das zum Erstellen einer neuen E-Mail verfügbar ist. Dabei kann es sich entweder um eine integrierte Beispielvorlage handeln, die von Adobe bereitgestellt wird, oder um eine benutzerdefinierte Vorlage, die von Ihrem Team erstellt wurde. |
| **_[Visuelles Fragment](../content/fragments.md)_** | Ein wiederverwendbarer Inhaltsblock (z. B. Kopf- und Fußzeile, CTA, Haftungsausschluss), der in mehrere E-Mails eingefügt werden kann. Beim Aktualisieren eines Fragments wird die Änderung an jede E-Mail weitergegeben, die es verwendet. |
| **_[Design](../content/email-authoring.md#design-from-scratch)_** | Eine wiederverwendbare Stilvorgabe (Farben, Typografie, Abstände, Schaltflächenstile), die auf eine E-Mail angewendet wird. |
| **_[Personalization-Token](../content/personalization-expressions.md)_** | Ein Handlebars-Ausdruck - z. B. `{{profile.firstName}}` - wird zum Sendezeitpunkt mithilfe der Profildaten jedes Empfängers aufgelöst. |
| **_[Eigenständige E-Mail](#lifecycle)_** | Ein E-Mail-Asset, das unabhängig von einer Journey vorhanden ist. Er wird in einem Programm oder einem seiner Ordner erstellt und wechselt von Entwurf zu Veröffentlichung. |
| **_[E-Mail-Typ](#email-types)_** | Die Klassifizierung, die Sie beim Erstellen einer E-Mail auswählen, **[!UICONTROL Marketing]** oder **[!UICONTROL Transaktion]**. Sie teilt [!DNL Marketo Optimizer] mit, wie die Nachricht zum Zweck des Einverständnisses zu behandeln ist. |
| **_[Aktion „E-Mail senden“](./action-nodes.md#add-an-action-node)_** | Der Journey-Aktionsknoten, der eine Kanalkonfiguration und E-Mail-Inhalt zum Versand einer E-Mail verwendet. |

## E-Mail-Typen {#email-types}

Wenn Sie eine E-Mail erstellen, wählen Sie ihren Typ aus. Der Typ teilt [!DNL Marketo Optimizer] mit, wie die Nachricht zum Zweck des Einverständnisses zu behandeln ist. Wählen Sie daher die Nachricht aus, die dem Grund entspricht, warum Sie sie senden.

| Typ | Verwenden von für |
| ---- | ------- |
| **[!UICONTROL Marketing]** | Werbebotschaften, z. B. eine Ankündigung zum Produktstart, ein Newsletter oder eine Ereigniseinladung. |
| **[!UICONTROL Transaktion]** | Operative Nachrichten, die eine Person aufgrund von etwas erwartet, das sie getan hat, z. B. eine Bestellung, Registrierung oder Versandbestätigung. |

Der Typ wird als E-Mail-Adresse **[!UICONTROL Kategorie]** auf der Registerkarte **[!UICONTROL Eigenschaften]** angezeigt.

## Erstellen einer E-Mail in der Programmstruktur {#create-email-from-programs}

Erstellen Sie eine E-Mail in einem Programm oder Ordner, um sie unabhängig von einer Journey zu erstellen.

1. Erweitern Sie in der linken Navigation **[!UICONTROL Marketing-Verwaltung]** und wählen Sie **[!UICONTROL Programme]** aus.

1. Klicken Sie in der Programmstruktur auf das Symbol _Mehr_ (**…**) neben dem Programm oder Ordner, in dem die E-Mail erstellt werden soll, und wählen Sie **[!UICONTROL E-Mail erstellen]**.

   ![E-Mail aus der Programmstruktur erstellen](./assets/email-create-from-programs-tree.png){width="400"}

1. Füllen Sie im Dialogfeld _[!UICONTROL E-Mail erstellen]_ die folgenden Felder aus:

   * **[!UICONTROL Übergeordnet]** - (Erforderlich) Das Programm oder der Ordner, in dem die E-Mail gespeichert wird. Es ist auf das Programm festgelegt, von dem aus Sie gestartet haben, und Sie können es in ein anderes Programm oder in einen der Programmordner ändern.

   * **[!UICONTROL E-Mail-Typ]** - Wählen Sie **[!UICONTROL Marketing]** oder **[!UICONTROL Transaktion]** (siehe [E-Mail-Typen](#email-types)).

   * **[!UICONTROL Name]** - (Erforderlich) Geben Sie einen Namen ein, der die E-Mail in der Programmstruktur identifiziert.

   * **[!UICONTROL Beschreibung]** - (Optional) Geben Sie eine Anmerkung für Ihr Team zur E-Mail und ihrem Zweck ein.

   ![Dialogfeld „E-Mail erstellen“](./assets/email-create-dialog-programs-tree.png){width="400"}

1. Klicken Sie auf **[!UICONTROL Erstellen]**.

Die E-Mail wird in einer eigenen Registerkarte geöffnet und unter dem Programm in der Programmstruktur als Entwurf angezeigt. Solange eine E-Mail geöffnet ist, werden alle [!DNL Coworker] Eingabeaufforderungen auf diese E-Mail angewendet.

Als Nächstes [richten Sie die E-Mail ein](#define-email-properties), [lösen Sie alle Warnhinweise](#alerts) und [veröffentlichen Sie sie](#publish-email).

### Definieren von E-Mail-Eigenschaften und -Aktionen {#define-email-properties}

Ein E-Mail-Entwurf hat drei Registerkarten: **[!UICONTROL Eigenschaften]**, **[!UICONTROL Aktionen]** und **[!UICONTROL Inhalt]**. Ordnen Sie sie an, und speichern Sie dann Ihre Änderungen. Die E-Mail-Seite wird geöffnet, wenn Sie eine E-Mail in der Programmstruktur erstellen. Um einen Entwurf später zu öffnen, wählen Sie die E-Mail in der Programmstruktur aus.

#### Vervollständigen Sie die Registerkarten Eigenschaften und Aktionen . {#properties-actions-tabs}

1. (Optional) Geben Sie auf der Registerkarte **[!UICONTROL Eigenschaften]** eine **[!UICONTROL Beschreibung]** und alle anderen beschreibenden Informationen ein, die Sie für die E-Mail erfassen möchten.

   Registerkarte ![E-Mail-Eigenschaften](./assets/email-properties-tab.png){width="800" zoomable="yes"}

1. Wählen Sie die Registerkarte **[!UICONTROL Aktionen]** aus und füllen Sie die Funktionseinstellungen für die E-Mail aus:

   * **[!UICONTROL E-Mail]** - Wählen oder erstellen Sie eine **[!UICONTROL E-Mail-Kanal-Konfiguration]**, die verwendet werden soll.

     Hierbei handelt es sich um den wiederverwendbaren Satz von E-Mail-Versandeinstellungen, der die Absenderidentität, die Antwortadresse, die Subdomain, den IP-Pool, den E-Mail-Typ (Marketing oder Transaktion) und das Tracking definiert. Klicken Sie auf das Symbol _Anzeigen_, um die Einstellungen für die ausgewählte Konfiguration zu überprüfen.

     Administratoren erstellen Konfigurationen in der Konfiguration [E-Mail-Kanal](../admin/email-channel-configuration.md).

   * **[!UICONTROL Geschäftsregeln]** - (Optional) Wenden Sie Begrenzungs- oder Ruhezeitregeln auf Ihre E-Mail-Aktion an, indem Sie einen Regelsatz auswählen.

     Weitere Informationen zu Geschäftsregeln und zum Definieren und Aktivieren von Regelsätzen für die Kanalkommunikation finden Sie unter [_Geschäftsregeln_](../admin/business-rules.md).

   * **[!UICONTROL Aktions-Tracking]** - Aktivieren Sie die Kontrollkästchen für die Aktionen, die Sie für die E-Mail verfolgen möchten.

   ![E-Mail-Kanal - Registerkarte „Aktionen“](./assets/email-channel-actions-tab.png){width="600" zoomable="yes"}

#### Hinzufügen der Betreffzeile und des Inhalts {#content-tab}

1. Klicken Sie auf **[!UICONTROL Inhalt bearbeiten]**, oder wählen Sie die Registerkarte **[!UICONTROL Inhalt]** aus.

   ![Registerkarte „E-Mail-Inhalt“](./assets/email-content-tab.png){width="500" zoomable="yes"}

1. Geben Sie den Text der **[!UICONTROL Betreffzeile]** ein, den Sie im Feld „Betreff“ für die E-Mail anzeigen möchten.

   Die Betreffzeile ist erforderlich.

   Klicken Sie auf das Symbol _Personalisieren_ ( ![Personalisieren-Symbol](../assets/do-not-localize/icon-personalize.svg) ), um ein Personalisierungs-Token in dem Feld zu verwenden.

1. (Optional) Aktivieren Sie das Kontrollkästchen **[!UICONTROL Größe der HTML optimieren]**, um die Größe Ihrer E-Mail-HTML während des Veröffentlichungsprozesses zu reduzieren.

   Dadurch wird verhindert, dass E-Mails in Clients wie Gmail abgeschnitten werden. Gmail kürzt Nachrichten mit einer Größe von mehr als 100 KB. Weitere Informationen finden Sie unter [_Größe der E-Mail-HTML optimieren_](#optimize-html-size).

1. Klicken Sie auf **[!UICONTROL E-Mail-Textkörper bearbeiten]**, um auf die visuellen Design-Tools zuzugreifen und mit der Erstellung von [&#x200B; Inhalten zu beginnen](../content/email-authoring.md).

   Alternativ können Sie auf **[!UICONTROL Code-Editor]** klicken, um Ihren eigenen Inhalt im Nur-HTML-Format zu codieren. Wenn Sie über HTML verfügen, das Sie für Ihr E-Mail-Design wiederverwenden können, können Sie es in den Editor einfügen.

### Prüfen von Warnhinweisen {#alerts}

Die Schaltfläche **[!UICONTROL Warnhinweise]** in der E-Mail-Kopfzeile gibt an, wie viele Probleme [!DNL Adobe Marketo Optimizer] gefunden wurden. Klicken Sie darauf, um die Liste anzuzeigen.

![Sperren von Warnhinweisen für E-Mail-Entwürfe](./assets/email-alerts-blocking.png){width="450"}

Warnhinweise gibt es in zwei Arten:

* **Probleme blockieren** - Während eines dieser Probleme weiterhin besteht, ist **[!UICONTROL Veröffentlichen]** nicht verfügbar und das Menü _Mehr_ der E-Mail zeigt **[!UICONTROL E-Mail-Warnungen zur Veröffentlichung auflösen]**. Beheben Sie alle Blockierungsprobleme, bevor Sie die E-Mail veröffentlichen.

  Zu den Beispielen gehören:

  * Absendername ist leer
  * Betreffzeile fehlt
  * E-Mail-Inhalt ist leer

* **Warnungen** - Diese Informationen weisen auf Dinge hin, die es wert sind, überprüft zu werden, hindern Sie jedoch nicht daran, sie zu veröffentlichen. Eine E-Mail kann einen Warnhinweis anzeigen und dennoch veröffentlicht werden, wenn es sich bei den verbleibenden Warnhinweisen um Warnungen handelt.

  Zu den Beispielen gehören:

  * Der Opt-out-Link ist nicht im Text der E-Mail enthalten
  * Textversion von HTML ist leer
  * Leere Links erkannt
  * E-Mail überschreitet 100 KB

## Verwalten von E-Mails in der Programmstruktur {#manage-emails}

E-Mails werden in der Programmstruktur mit einem Umschlagsymbol angezeigt. Ein roter Umschlag markiert einen Entwurf. Ein grüner Umschlag markiert eine veröffentlichte E-Mail. Klicken Sie auf das Symbol _Mehr_ (**…**) neben einer E-Mail zur Verwaltung.

![Menü „E-Mail an mehr“ in der Programmstruktur](./assets/email-tree-more-menu.png){width="400"}

Das Menü für einen E-Mail-Entwurf umfasst **[!UICONTROL Veröffentlichen]**, **[!UICONTROL E-Mail personalisieren]**, **[!UICONTROL E-Mail analysieren]**, **[!UICONTROL Duplizieren]**, **[!UICONTROL Umbenennen]** und **[!UICONTROL Löschen]**.

Für eine veröffentlichte E-Mail ist **[!UICONTROL Duplizieren]** die einzige Option.

### E-Mail personalisieren und analysieren {#personalize-analyze}

Während eine E-Mail ein Entwurf ist, enthält ihr Menü _Mehr_ zwei Inhalts-Tools. Führen Sie sie vor der Veröffentlichung aus, da eine veröffentlichte E-Mail nicht geändert werden kann.

* **[!UICONTROL E-Mail personalisieren]** - Öffnet [!DNL Coworker] mit geladener E-Mail. Um der E-Mail personalisierten Inhalt hinzuzufügen, beschreiben Sie die Zielgruppe. Weitere Informationen finden Sie unter [_Personalisieren von E-Mail-Inhalten nach Persona_](../agents/personalize-content.md).

  ![E-Mail in Kollegen personalisieren](./assets/email-personalize-coworker.png){width="700" zoomable="yes"}

* **[!UICONTROL E-Mail analysieren]** - Prüft den bereits erstellten Inhalt. Siehe [Vorhandene E-Mail analysieren](../agents/personalize-content.md#analyze-existing-email).

### Veröffentlichen einer E-Mail {#publish-email}

Veröffentlichen Sie eine E-Mail, wenn sie zum Senden bereit ist. Wenn Sie eine E-Mail in einer Journey [&#x200B; auswählen, werden nur veröffentlichte E-Mails aufgelistet](#add-email-from-journey).

1. Stellen Sie sicher, dass die E-Mail keine [Warnungen](#alerts) blockiert.

1. Klicken Sie in der Programmstruktur auf das Symbol _Mehr_ (**…**) neben der E-Mail und wählen Sie **[!UICONTROL Veröffentlichen]**.

1. Klicken Sie im Bestätigungsdialogfeld _[!UICONTROL E-Mail veröffentlichen]_ auf **[!UICONTROL Veröffentlichen]**.

   ![Dialogfeld „E-Mail veröffentlichen“](./assets/email-publish-dialog.png){width="400"}

Das E-Mail-Symbol wird grün. Wenn Sie die E-Mail auswählen, wird sie in einer schreibgeschützten Ansicht geöffnet, in der ihr Inhalt, ihre Eigenschaften und ihre Aktionen zusammengefasst sind.

![Veröffentlichte E-Mail in schreibgeschützter Ansicht](./assets/email-published-view.png){width="700" zoomable="yes"}

>[!IMPORTANT]
>
>Die Veröffentlichung ist dauerhaft. Eine veröffentlichte E-Mail kann nicht bearbeitet, umbenannt, gelöscht oder an den Entwurf zurückgegeben werden. Um Änderungen vorzunehmen, [duplizieren Sie die E-Mail](#duplicate-email).

### Duplizieren einer E-Mail {#duplicate-email}

Um eine veröffentlichte E-Mail zu ändern, duplizieren Sie sie. Um eine Variante auszuprobieren, ohne das Original zu ändern, können Sie auch einen Entwurf duplizieren.

1. Klicken Sie in der Programmstruktur auf das Symbol _Mehr_ (**…**) neben der E-Mail und wählen Sie **[!UICONTROL Duplizieren]**.

1. Ändern Sie im Dialogfeld _[!UICONTROL E-Mail duplizieren]_ bei Bedarf den **[!UICONTROL Namen]**.

   Standardmäßig wird der ursprüngliche Name gefolgt von `_copy` verwendet. Fügen Sie optional eine **[!UICONTROL Beschreibung]** hinzu.

   ![Dialogfeld „E-Mail duplizieren“](./assets/email-duplicate-dialog.png){width="400"}

1. Klicken Sie auf **[!UICONTROL Duplizieren]**.

Das Duplikat wird als Entwurf mit demselben Inhalt und denselben Einstellungen erstellt. Nehmen Sie die Änderungen vor, und veröffentlichen Sie sie dann.

## Hinzufügen einer E-Mail zu einer Journey {#add-email-from-journey}

Um eine E-Mail zu senden, fügen Sie sie einer Journey im selben Programm hinzu. Wenn Sie eine E-Mail auswählen, erstellt [!DNL Marketo Optimizer] eine Kopie davon für diese Journey und veröffentlicht die Kopie automatisch. E-Mails stammen aus der Programmstruktur. Erstellen und veröffentlichen Sie daher zuerst [die E-Mail](#create-email-from-programs).

Sie können dieselbe E-Mail in mehreren Journey verwenden. Jedes Mal, wenn Sie sie auswählen, wird eine separate Kopie für diese Journey erstellt, und Sie können jeder Kopie einen eindeutigen Namen zuweisen.

### E-Mail für die Aktion „E-Mail senden“ auswählen {#select-email-in-journey}

1. Öffnen Sie die Journey und wählen Sie einen [_Knoten ausführen_ aus oder fügen Sie ihn hinzu](action-nodes.md#add-an-action-node).

1. Wählen Sie in _[!UICONTROL Aktion auswählen]_ **[!UICONTROL E-Mail senden]**.

1. Wählen Sie unter _[!UICONTROL E-Mail-Quelle]_ eine der folgenden Optionen:

   * **[!UICONTROL E-Mail aus der Programmstruktur auswählen]** - Wählen Sie diese Option, um eine veröffentlichte E-Mail aus dem Programm oder seinen Ordnern von Journey zu verwenden.

   * **[!UICONTROL KI-personalisierte E-Mail verwenden]** - Wählen Sie diese Option, um eine von KI generierte E-Mail zu verwenden. In der E-Mail werden personabasierte Varianten als bedingte Inhalte gebündelt, sodass jeder Empfänger automatisch die Version erhält, die seiner Persona entspricht, wenn die Journey sie sendet.

   Die beiden E-Mail-Quellen funktionieren in einer Journey unterschiedlich:

   | | E-Mail aus der Programmstruktur | KI-personalisierte E-Mail |
   | --- | --- | --- |
   | Auswahl | _[!UICONTROL Dialogfeld „E-Mail auswählen]_&quot;, in dem veröffentlichte E-Mails aus dem Programm und den zugehörigen Ordnern aufgelistet werden | _[!UICONTROL Wählen Sie ein von KI generiertes E-Mail-Dialogfeld]_, in dem in der KI-Bibliothek gespeicherte E-Mails aufgelistet sind. |
   | Kanalkonfiguration | In der ausgewählten E-Mail definiert | Auf der Registerkarte **[!UICONTROL Aktionen]** ausgewählt, nachdem Sie auf **[!UICONTROL E-Mail bearbeiten]** geklickt haben |
   | Veröffentlichung läuft | Sobald Sie sie auswählen | Beim Veröffentlichen der Journey |
   | Wird bearbeitet | Schreibgeschützt | Bearbeitbar mit **[!UICONTROL E-Mail bearbeiten]**, bis die Journey veröffentlicht wird |

   ![Aktion durchführen - E-Mail-Quelle](./assets/person-action-node-email-source.png){width="600"}

   Der Knoten zeigt einen leeren E-Mail-Namen an, bis Sie eine E-Mail auswählen.

1. Klicken Sie auf **[!UICONTROL E-Mail auswählen]**.

   * **_Programmbaum-E-Mail:_** Suchen Sie im Dialogfeld _[!UICONTROL E-Mail auswählen]_ die E-Mail und wählen Sie sie aus.

     Verwenden Sie **[!UICONTROL E-Mail durchsuchen]**, um bei Bedarf zu filtern. Wählen Sie eine E-Mail in der Liste aus, um eine Vorschau anzuzeigen, und überprüfen Sie die Betreffzeile.

     ![E-Mail-Dialogfeld auswählen](./assets/email-select-dialog.png){width="600" zoomable="yes"}

     >[!NOTE]
     >
     >In diesem Dialogfeld werden nur veröffentlichte E-Mails aus dem Journey-Programm und den zugehörigen Ordnern aufgelistet. Entwürfe werden erst angezeigt, nachdem Sie [sie veröffentlicht haben](#publish-email). Wenn eine E-Mail nicht angezeigt wird, überprüfen Sie, ob sie ein veröffentlichtes (grünes Symbol) enthält und sich im richtigen Programm befindet.

     Geben Sie unter **[!UICONTROL Name]** den Namen ein, den die E-Mail auf der Journey haben soll.

     Standardmäßig wird der ursprüngliche Name gefolgt von `_copy` verwendet. Benennen Sie sie um, damit sie im Kontext der Journey Sinn ergibt.

   * **_KI-personalisierte E-Mail:_** Suchen Sie im Dialogfeld _[!UICONTROL KI-generierte E-Mail auswählen]_ die personalisierte E-Mail und wählen Sie sie aus.

     Wählen Sie eine personalisierte E-Mail aus der Liste aus. Im Dialogfeld werden die _KI-personalisierten E-Mails_ aufgelistet, die in der KI-Bibliothek gespeichert sind. Informationen zum Abschließen der Einrichtung der E-Mail einschließlich ihrer Kanalkonfiguration finden Sie unter [Gespeicherte Ausgabe und Verwendung auf einer Journey](../agents/personalize-content.md#saved-output).

     ![KI-generierte E-Mail-Dialogfelder auswählen](./assets/person-action-node-email-select-ai-generated.png){width="450" zoomable="yes"}

1. Klicken Sie auf **[!UICONTROL Auswählen]**.

### Journey Email Copy {#journey-copy}

Die Kopie wird der Journey hinzugefügt, veröffentlicht und unter der Journey in der Programmstruktur mit einem orangefarbenen Symbol aufgeführt. Es verfügt über eine eigene Aktions-ID und ist schreibgeschützt.

![Journey-Kopie der E-Mail in der Programmstruktur](./assets/email-journey-copy-tree.png){width="700" zoomable="yes"}

Die Journey behält ihre eigene Kopie. Inhalt und Konfiguration werden kopiert, sobald Sie die E-Mail auswählen. Wenn Sie das Original zu einem späteren Zeitpunkt duplizieren und überarbeiten, senden die vorhandenen Journey weiterhin die kopierte Version.

Für die optionale [Sendezeitoptimierung](email-send-time-optimization.md) konfigurieren Sie den Journey-Aktionsknoten, nachdem Sie die E-Mail ausgewählt haben.

### Aktualisieren einer E-Mail auf einer Journey {#update-email-in-journey}

Da die Journey-Kopie schreibgeschützt ist, sollten Sie sie ersetzen, anstatt sie zu bearbeiten.

1. [Duplizieren](#duplicate-email) Sie die ursprünglich veröffentlichte E-Mail, nehmen Sie Ihre Änderungen am Entwurf vor und [veröffentlichen Sie sie](#publish-email).

1. Wählen Sie auf der Journey den Knoten _E-Mail senden_ aus und löschen Sie ihn mithilfe des Papierkorbsymbols im Bedienfeld _Aktion durchführen_.

1. Fügen Sie an seiner Stelle eine neue Aktion _E-Mail senden_ hinzu und wählen Sie die aktualisierte E-Mail aus.

## Optimieren der HTML-Größe von E-Mails {#optimize-html-size}

>[!CONTEXTUALHELP]
>id="ajo-b2b-prime_email_minification"
>title="HTML-Größe reduzieren"
>abstract="Diese Option aktivieren, um die E-Mail-HTML während der Veröffentlichung zu komprimieren, indem unnötige Leerzeichen und Einzüge entfernt werden. Dadurch wird verhindert, dass E-Mails in Clients wie Gmail abgeschnitten werden. Gmail kürzt Nachrichten mit einer Größe von mehr als 100 KB."

[!DNL Marketo Optimizer] ermöglicht das Komprimieren der HTML-Version Ihrer E-Mail während des Veröffentlichungsprozesses durch Entfernen unnötiger Leerzeichen, Einrückungen und nicht erforderlicher Kommentare. Eine geringe HTML-Größe bietet folgende Vorteile:

* Verhindern des **Abschneidens von E-Mails** – einige E-Mail-Clients wie Gmail kürzen Nachrichten mit einer Größe von mehr als ca. 100 KB, sodass Empfangende den vollständigen Inhalt nicht sehen können.
* Verbessern der **Ladezeit von E-Mails** im Posteingang der Empfangenden.
* Verbessern der **Zustellbarkeit** und Reduzieren der Bandbreitennutzung.

Diese Optimierung wird nicht automatisch angewendet - Sie müssen sie auf der Registerkarte _[!UICONTROL Inhalt]_ aktivieren.

<!-- ![](assets/email-optimize-html-size.png) -->

>[!IMPORTANT]
>
> Die Größenreduzierung von HTML wird nur zum Zeitpunkt der Veröffentlichung angewendet.

Die Optimierung ist E-Mail-Client-sicher:

* Bedingte MSO/Outlook-Kommentare werden beibehalten.
* Ihre tatsächlichen Inhalte, Bilder oder Videos werden nicht geändert.

>[!NOTE]
>
>Die Reduzierung der E-Mail-Größe hängt von der ursprünglichen HTML-Struktur Ihrer E-Mail ab. Wenn der Inhalt bereits kompakt oder die E-Mail-Payload sehr groß ist, kann die Reduzierung minimal sein und das Ausschneiden möglicherweise nicht vollständig verhindern.

<!-- 
Proof and simulate workflows are not available in this release. See [Current limitations](#limitations).

### Test HTML size optimization {#optimize-html-proof}

If you have enabled the [HTML size optimization](#optimize-html-size) option, you can evaluate its impact before publishing when sending proofs. Follow the following steps.

1. In the email design space, click the _Issues_ icon on the top right. If the rendered email size exceeds 100 KB, a message is displayed to warn you that this may cause truncation in some email clients.

1. Click **[!UICONTROL Simulate content]**.

1. To test the optimized version, click the **[!UICONTROL Send proof]** button and select the **[!UICONTROL Optimize HTML size]** option. This will send a proof with the reduced HTML size to your test recipients.

    >[!NOTE]
    >
    >This setting is independent from the email editor — the proof reflects what you select in the proof, regardless of whether the option is enabled or disabled in the email itself.

1. Select the test recipients and click **[!UICONTROL Send proof]**.

1. Back in the **[!UICONTROL Simulate]** screen, click the **[!UICONTROL View Proof]** button.

1. Click the _Information_ icon next to the status of the proof.

   The optimization details are displayed in a pop-up window, including the original HTML size, the optimized HTML size, and the size reduction percentage.
    
    Use this information to validate the optimized output and confirm the email stays within the recommended 100 KB threshold before publishing.

-->
