---
description: Découvrez tout ce que vous pouvez faire avec Advertising Analytics, y compris les autorisations requises, ainsi que les dimensions et mesures disponibles.
title: Advertising Analytics
feature: Advertising Analytics
exl-id: bc18b74a-0317-4871-b2e0-ec0977ef1731
TQID: https://experienceleague.adobe.com/BY9Zpnhu8FzGDHePD-MuWtyMWOuJKRgC-wTr42-rlyU
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
  - id: b3f03848-ae12-48b2-8aab-cad18567eb32
    internal-label: Metrics
  - id: c153fd90-23e1-4614-81d3-3cc7571227f7
    internal-label: Analysis Workspace
  - id: eb9732ab-8232-4b21-bc4c-89de86dbe4d7
    internal-label: Integrations
  - id: fd307ce7-56f5-4ee3-af68-a7833ff6e85e
    internal-label: API
subfeature_v2:
  - id: a9364d69-0c51-44bf-8b5f-6d99c04493b8
    internal-label: Advertising Analytics
  - id: ac8a38fa-dec3-4581-8f64-178fde9f64e8
    internal-label: Report Builder
  - id: c80b99d6-98b9-4aeb-b5c4-933ef2ef705c
    internal-label: Marketing Channels
  - id: ef60b66e-5984-4336-ba72-6d978b1b6f87
    internal-label: Report suites
  - id: f1f1a2d4-0976-4881-b091-c2bb8de7ffac
    internal-label: Events
  - id: f836f655-eebe-4b76-82bc-697955ec1ce3
    internal-label: Calculated Metrics
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 7d733a6375f6c6009563bc53f5a3ff090dbc48ed
workflow-type: tm+mt
source-wordcount: '1132'
ht-degree: 69%
---
# Advertising Analytics

Advertising Analytics vous permet de voir toutes vos données de référencement payant Google Ads et Microsoft Advertising côte à côte dans Adobe Analytics. Auparavant, toutes les publicités Google ou données Microsoft Advertising devaient être affichées dans Adobe Advertising ou dans chaque interface publicitaire respective. Vous pouvez désormais obtenir des données sur les impressions, les clics et les coûts directement à partir des moteurs de recherche ainsi que des instances AMO ID (instances de clics).

En réunissant les données des moteurs de recherche dans Adobe Analytics, vous pouvez analyser les mêmes données en utilisant la puissance d’Analysis Workspace. Le nouveau modèle [Performance de référencement payant](/help/integrate/c-advertising-analytics/c-adanalytics-workflow/aa-report-ad-data-an.md) dans Workspace facilite cette analyse.

![](assets/aa_aw.png)

Cette intégration est destinée aux audiences ci-dessous :

* Les **analystes** qui doivent collecter des rapports de performance pour les spécialistes marketing du référencement payant.
* Les **spécialistes marketing du référencement payant** qui souhaitent répondre à ces questions : quelle est la quantité de trafic que j’envoie vers notre site et que les clients convertissent ? Quelles sont mes campagnes publicitaires rentables ?


## Conditions préalables {#prerequisites}

* Advertising Analytics est disponible pour les SKU [Select](https://www.adobe.com/fr/data-analytics-cloud/analytics/select.html), [Prime](https://www.adobe.com/fr/data-analytics-cloud/analytics/prime.html) ou [Ultimate](https://www.adobe.com/fr/data-analytics-cloud/analytics/ultimate.html) d’Adobe Analytics.
* Cette fonctionnalité est disponible pour les clients qui n’utilisent pas Adobe Advertising.
* Vous devez être administrateur Adobe Analytics pour avoir accès à Advertising Analytics ou appartenir à un profil de produit auquel [l&#39;accès](/help/integrate/c-advertising-analytics/overview.md#permissions) à Advertising Analytics a été accordé.
* Pour toute suite de rapports dans laquelle vous souhaitez afficher les publicités Google ou les données de recherche Microsoft Advertising, vous devez [activer ces suites de rapports pour Advertising Analytics](/help/integrate/c-advertising-analytics/c-adanalytics-workflow/aa-provision-rs.md) ( **[!UICONTROL Admin]** > **[!UICONTROL Modifier les paramètres]** > **[!UICONTROL Configuration Advertising Analytics]**).
* Vous avez besoin des informations d’identification d’un utilisateur ou d’une utilisatrice disposant des autorisations de modification pour le ou les comptes de recherche que vous souhaitez intégrer à Adobe Analytics, telles qu’un ID de compte Google et un mot de passe.
* Dans le cas de Microsoft Advertising, vous avez également besoin de l’[[!UICONTROL ID de compte] et de l’[!UICONTROL ID de compte du responsable]](c-adanalytics-workflow/aa-locate-account-id.md).

## Autorisations Advertising Analytics {#permissions}

Analytics dispose de deux autorisations qui sont automatiquement accordées aux administrateurs Analytics. Ceux-ci peuvent ensuite choisir d’accorder ces autorisations à des non-administrateurs.

| Autorisation | Définition | Octroyer l’autorisation si vous êtes connecté à Adobe CX Enterprise |
| --- | --- | --- |
| Gestion Advertising Analytics | Permet aux utilisateurs de configurer, modifier ou afficher des comptes de recherche publicitaire. | Connectez-vous à [adminconsole.adobe.com](https://adminconsole.adobe.com) > [!UICONTROL Produits] > [!UICONTROL Adobe Analytics] > [!UICONTROL Profil de produit] > [!UICONTROL Onglet Autorisations] > [!UICONTROL Outils Analytics] > [!UICONTROL Gestion Advertising Analytics] |
| Configuration Advertising Analytics | Permet aux utilisateurs et utilisatrices de configurer des suites de rapports à mettre à disposition pour Advertising Analytics. | Connectez-vous à [adminconsole.adobe.com](https://adminconsole.adobe.com) > [!UICONTROL Produits] > [!UICONTROL Adobe Analytics] > [!UICONTROL Profil de produit] > [!UICONTROL Onglet Autorisations] > [!UICONTROL Outils Analytics] > [!UICONTROL Configuration Advertising Analytics] |

## Dimensions et mesures Advertising Analytics {#dimensions-metrics}

Advertising Analytics ajoute les dimensions et mesures suivantes à Analysis Workspace, Report Builder et à l’API de création de rapports d’Analytics.

### Dimensions

>[!IMPORTANT]
>
>Cette intégration crée un ensemble de dimensions à travers les classifications de la variable AMO ID. Ces nouvelles dimensions n’ont pas d’incidence ni ne modifient les canaux marketing existants ou les dimensions des variables de suivi de campagne. L’ID AMO est associé au profil d’un visiteur ou d’une visiteuse qui arrive sur le site à partir d’une annonce de référencement payant. Par conséquent, les dimensions AMO peuvent être utilisées pour ventiler les deux mesures AMO fournies par l’intégration, ainsi que toutes les données saisies en aval par le visiteur (visites, visiteurs, pages vues, taux de rebond, commandes, recettes, événements personnalisés, etc.). Elles peuvent également être ventilées par d’autres dimensions lors de la création de rapports sur d’autres mesures sur site.
>
>Les classifications pour ces mesures sont mises à jour quotidiennement. Par conséquent, si vous modifiez les métadonnées dans le moteur de recherche, il est possible que ces changements ne soient reflétés que le jour suivant la mise à jour des classifications.

| Nom de la classification (dimension) | Définition |
| --- | --- |
| **[!UICONTROL Type de correspondance de mots-clés (AMO ID)]** | Le type de correspondance de mot-clé. Les valeurs seront généralement Large, Expression, Exact ou Aucune valeur si le type d’annonce n’a aucune correspondance. |
| **[!UICONTROL Plateforme publicitaire (AMO ID)]** | Le nom du moteur de recherche. Les valeurs peuvent inclure « Google AdWords » ou « Microsoft Bing Ads ». |
| **[!UICONTROL Compte (AMO ID)]** | Le nom du compte de moteur de recherche qui est suivi. |
| **[!UICONTROL Campagne (AMO ID)]** | Le nom de la campagne dans votre compte de moteur de recherche. |
| **[!UICONTROL Groupe publicitaire (AMO ID)]** | Le nom du groupe d’annonces dans vos campagnes de moteur de recherche. |
| **[!UICONTROL Annonce publicitaire (AMO ID)]** | Le titre de l’annonce + la description de l’annonce utilisés dans votre annonce. |
| **[!UICONTROL Mot-clé (AMO ID)]** | Valeur du mot-clé de votre compte de moteur de recherche. |
| **[!UICONTROL Type de correspondance (AMO ID)]** | Le type de correspondance de mot-clé attribué à votre mot-clé. Les valeurs seront généralement Large, Expression, Exact ou Aucune valeur si le type d’annonce n’a aucun type de correspondance. |
| **[!UICONTROL Type d’annonce publicitaire (AMO ID)]** | Le type de publicité diffusée, en général « Publicité textuelle ». |
| **[!UICONTROL Titre de la publicité (AMO ID)]** | L’objet Titre utilisé dans votre annonce |
| **[!UICONTROL Description de l’annonce publicitaire (AMO ID)]** | L’objet Description de l’annonce utilisé dans votre annonce |
| **[!UICONTROL URL d’affichage de la publicité (AMO ID)]** | L’objet URL d’affichage de l’annonce utilisé dans votre annonce |
| **[!UICONTROL URL de destination de la publicité (AMO ID)]** | L’URL de la page de destination ou l’URL finale de votre annonce |
| **[!UICONTROL Réseau (AMO ID)]** | Le réseau sur lequel l’annonce est diffusée Pour Advertising Analytics, cette valeur est toujours « Recherche ». |
| **[!UICONTROL Emplacement (AMO ID)]** | Le site Web du placement géré (pour les réseaux de contenu). Seuls les placements gérés utilisent cette dimension. |
| **[!UICONTROL Cible du produit (AMO ID)]** | Le nom de la cible du produit utilisé sur les annonces de type Product Listing Ad (PLA) (il ne s’agit pas du produit réellement acheté). |
| **[!UICONTROL Optimisation (AMO ID)]** | Non utilisé par Advertising Analytics. Il est utilisé uniquement par les clients Adobe Advertising. |
| **[!UICONTROL Appareil (AMO ID)]** | Non utilisé aujourd’hui. Espace réservé à l’éventuelle amélioration future du produit pour indiquer le type d’appareil cible (p. ex. mobile, bureau) de l’annonce (et non l’appareil réel du visiteur). |

### Mesures

>[!IMPORTANT]
>
>Les mesures fournies par Advertising Analytics (répertoriées ci-dessous) sont des données synthétiques provenant des moteurs de recherche. Elles ne sont pas connectées aux profils de visiteur Analytics. Elles sont connectées uniquement à la variable AMO ID et à ses dimensions de classification associées. Par conséquent, elles ne doivent pas être utilisées dans des rapports avec d’autres segments ou dimensions que ceux basés sur les dimensions AMO ID. Si vous procédez ainsi, Analytics affichera des zéros à la place des données. Vous pouvez les inclure dans des mesures calculées avec d’autres mesures, mais ces mesures calculées doivent également être réparties uniquement selon les dimensions AMO ID.
>
>Ces mesures proviennent de données importées quotidiennement, elles ne contiennent donc aucune donnée pour le jour en cours. Elles ne doivent pas non plus être reportées sur une granularité inférieure à la granularité journalière.
>
>Il existe une mesure « Instances AMO ID » qui est renseignée lorsque la variable AMO ID est définie sur une page de destination (c.-à-d. un clic publicitaire). Cette mesure est saisie en temps réel lors du hit de page de destination et est disponible pour les répartitions avec d’autres dimensions également configurées sur la page de destination.

| Nom de la mesure | Définition |
| --- | --- |
| **[!UICONTROL Impressions AMO]** | Le nombre d’impressions publicitaires tel qu’indiqué par le moteur de recherche |
| **[!UICONTROL Clics AMO]** | Le nombre de clics sur les annonces comme indiqué par le moteur de recherche. |
| **[!UICONTROL Coût AMO]** | Le coût payé pour chaque mot-clé/annonce tel qu’indiqué par le moteur de recherche |
