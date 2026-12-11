---
description: Ajoutez ou activez des canaux marketing dans le Gestionnaire de canaux marketing. Dans le cas des suites de rapports sans canaux marketing, une configuration automatique vous permet de créer plusieurs canaux, ainsi que leurs règles. Vous pouvez modifier les canaux prédéfinis en fonction de vos besoins, ou créer vos propres canaux (avec un maximum de 25 canaux).
subtopic: Marketing channels
title: Gestion des canaux marketing
feature: Marketing Channels
exl-id: a768a4c2-f922-4d96-a9fb-78a1dfac04d8
role: Admin
TQID: 'https://experienceleague.adobe.com/iA1x22LASs8YEFNmh1lgy0cr6pggrW9kI9Qd-S2JlvI'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
  - id: ff9b434a-2221-4df7-81d1-5bcbf5f80bce
    internal-label: Admin Tools
subfeature_v2:
  - id: c80b99d6-98b9-4aeb-b5c4-933ef2ef705c
    internal-label: Marketing Channels
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 38cd05960c27b0bec0a713cb833907f4a658013e
workflow-type: tm+mt
source-wordcount: '746'
ht-degree: 100%
---
# Gestion des canaux marketing

>[!NOTE]
>
> Pour obtenir des informations générales sur les canaux marketing, voir [Prise en main des canaux marketing](/help/components/c-marketing-channels/c-getting-started-mchannel.md).
>
> Afin d’optimiser l’efficacité des canaux marketing pour Attribution et Customer Journey Analytics, nous avons publié quelques [bonnes pratiques révisées](/help/components/c-marketing-channels/mchannel-best-practices.md).

**[!UICONTROL Analytics]** > **[!UICONTROL Admin]** > **[!UICONTROL Suites de rapports]** > **[!UICONTROL Modifier paramètres]** > **[!UICONTROL Canaux marketing]** > **[!UICONTROL Gestionnaire de canaux marketing]**.

Ajoutez ou activez des canaux marketing dans le Gestionnaire de canaux marketing. Dans le cas des suites de rapports sans canaux marketing, une configuration automatique vous permet de créer plusieurs canaux, ainsi que leurs règles. Vous pouvez modifier les canaux prédéfinis en fonction de vos besoins, ou créer vos propres canaux (avec un maximum de 25 canaux).

L’ajout de canaux à la page [!UICONTROL Canaux marketing] est indépendant de la création de règles sur la page [Règles de traitement des canaux marketing](/help/admin/tools/manage-rs/edit-settings/marketing-channels/mc-proc-rules.md). Vous associez des règles aux canaux lors de la création de règles.

Voici quelques consignes concernant la création de canaux :

* Planifiez en dressant la liste de tous vos canaux afin que tous les hits des visiteurs soient classés dans le canal approprié.
* Incluez les canaux dans les catégories de hits [internes](/help/admin/tools/manage-rs/edit-settings/marketing-channels/mc-proc-rules.md).
* Incluez un canal fourre-tout « Autres campagnes », à placer après les canaux payants et avant les canaux organiques.


## Conditions préalables {#prereqs}

* Configuration de l’accès aux dimensions du Canal marketing.

  Voir [autorisations des canaux marketing](/help/components/c-marketing-channels/c-channel-report-access.md).

## Ajout de canaux marketing {#add-mktg-channels}

Ajoutez des canaux marketing dans le Gestionnaire de canaux marketing.

>[!NOTE]
>
>Il est impossible de supprimer un canal. Si vous ne souhaitez pas utiliser un canal, vous pouvez le désactiver ou le renommer, et le conserver pour une utilisation ultérieure.

1. Cliquez sur **[!UICONTROL Analytics]** > **[!UICONTROL Admin]** > **[!UICONTROL Suites de rapports]**.
1. Sur la page [!UICONTROL Gestionnaire de Report Suites], sélectionnez une suite de rapports.

   Si vous sélectionnez plusieurs suites de rapports, sélectionnez un modèle qui copie les paramètres du modèle vers les suites sélectionnées.

   Voir [Appliquer des paramètres d’un modèle de suite de rapports à plusieurs suites de rapports](/help/components/c-marketing-channels/c-getting-started-mchannel.md).

1. Cliquez sur **[!UICONTROL Modifier les paramètres]** > **[!UICONTROL Canaux marketing]** > **[!UICONTROL Gestionnaire de canaux marketing]**.

   La page [Configuration automatique](/help/components/c-marketing-channels/c-getting-started-mchannel.md) s’affiche si aucun canal n’est défini dans votre suite de rapports.

1. Sur la page [!UICONTROL Gestionnaire de canaux marketing], cliquez sur **[!UICONTROL Ajouter un canal]**.

   Cette option n’est pas disponible lorsque 25 canaux ont été définis.

1. Cliquez sur **[!UICONTROL Enregistrer]**.
1. Pour configurer les règles pour le canal, cliquez sur **[!UICONTROL Règles de traitement des canaux marketing]**.

   Reportez-vous à la section [Création de règles de traitement des canaux marketing](/help/admin/tools/manage-rs/edit-settings/marketing-channels/mc-proc-rules.md).

## Application des paramètres de canal {#mktg-channel-mgr}

Plusieurs paramètres peuvent être appliqués à chaque canal sur la page [!UICONTROL Gestionnaire de canaux marketing].

| Champ | Définition |
|--- |--- |
| Activé | Active ou désactive ce canal marketing. |
| Nom du canal | Nom convivial du canal marketing. |
| Remplacer le canal Dernière touche | Cette option vous permet d’indiquer si un canal Dernière touche persistant doit être remplacé ou non par le canal sélectionné. Si vous activez cette case à cocher, un canal quelconque (y compris Direct et Interne) remplacera un canal Dernière touche existant. Cela se traduit par l’attribution d’une conversion à un canal qui ne doit peut-être pas bénéficier de crédit. Par exemple, cette option permet de s’assurer que le canal Direct ne reçoit pas de crédit pour la conversion si l’utilisateur a préalablement été acquis via le canal Référencement naturel. |
| Répartition de canal | Permet de ventiler un canal en fonction de cette valeur. Vous pouvez ajouter d’éventuelles répartitions (sous-canaux) lors de la création des [classifications de canal marketing](/help/admin/tools/manage-rs/edit-settings/marketing-channels/classifications-mchannel.md). |
| Type | Indique comment l’utilisateur est parvenu sur votre site. Vous pouvez sélectionner En ligne ou Hors ligne. Utilisez des canaux en ligne pour les visiteurs qui viennent par l’intermédiaire d’un moteur de recherche ou d’une campagne par e-mail. Les canaux hors ligne s’appliquent aux visiteurs qui ont trouvé le site par l’intermédiaire de bons dans des journaux ou de publicités dans des magazines. Les canaux hors ligne comprennent généralement les données importées via des sources de données de reporting. Voir [Sources de données](/help/import/data-sources/overview.md). Voir [Ajout de données hors ligne](/help/components/c-marketing-channels/c-getting-started-mchannel.md). |

### Bonnes pratiques : le remplacement

Il est conseillé de désélectionner l’option Remplacer le canal Dernière touche pour les canaux Direct et Interne, afin qu’ils ne puissent pas s’attribuer le crédit d’autres canaux de dernière touche persistants (ou s’attribuer mutuellement le crédit).

![](assets/int-channel2.png)

## Définition des règles de canal

Avant de pouvoir afficher les canaux et leurs données dans le rapport, créez les canaux et les règles sous-jacentes qui traitent les données. Vous pouvez également spécifier la [durée d’engagement du visiteur](/help/admin/tools/manage-rs/edit-settings/marketing-channels/visitor-engagement.md).

Lors d’une [configuration automatique](/help/components/c-marketing-channels/c-getting-started-mchannel.md), Adobe fournit plusieurs canaux prédéfinis que vous pouvez modifier en fonction de vos besoins. De plus, vous pouvez modifier cette configuration et définir des règles personnalisées dans les [règles de traitement des canaux marketing](/help/admin/tools/manage-rs/edit-settings/marketing-channels/mc-proc-rules.md).

>[!NOTE]
>
>Adobe conseille de définir le rapport dans une suite de rapports à utiliser comme modèle pour les tests. Vous pouvez utiliser le modèle pour appliquer globalement des ensembles de canaux et des jeux de règles à une ou plusieurs suites de rapports de production.
>
>Voir [Appliquer des paramètres d’un modèle de suite de rapports à plusieurs suites de rapports](/help/components/c-marketing-channels/c-getting-started-mchannel.md).
