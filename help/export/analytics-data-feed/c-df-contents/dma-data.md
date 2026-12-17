---
title: Données DMA dans les flux de données
description: Découvrez la modification à venir des données DMA Nielsen dans les flux de données et comment continuer à recevoir des données DMA si votre entreprise dispose d’une licence avec Nielsen.
feature: Data Feeds
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b8734a57-d5fb-44a8-8ee1-65225cecaeae
    internal-label: Data configuration and collection
subfeature_v2:
  - id: ede9f3ba-4ee4-4497-9d8e-e9da5848bda0
    internal-label: Data feeds
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: b7bde4b2df8a34316d8c55ed2a42f8c3fdbeec89
workflow-type: tm+mt
source-wordcount: '442'
ht-degree: 1%
---
# Données DMA dans les flux de données

Nielsen a mis à jour les conditions de licence de ses données de zone de marché désignée (DMA) en ce qui concerne les flux de données. À compter du **31 mars 2027**, les données DMA au niveau de l’événement dans les flux de données ne seront renseignées que si votre entreprise a conclu un accord de licence directement avec Nielsen. Cette modification peut avoir une incidence sur vos processus d’entreprise.

>[!IMPORTANT]
>
>Les modifications apportées aux pipelines de données existants peuvent nécessiter une planification. Évaluez les dépendances en aval des données DMA et, si nécessaire, terminez le processus de licence avec Nielsen avant le 31 mars 2027 afin d’éviter toute interruption. Voir [Continuer à recevoir des données DMA dans les flux de données](#keep-receiving-dma-data).

## Changements en cours {#changing}

À compter du 31 mars 2027, les colonnes de flux de données suivantes ne seront renseignées que pour les organisations qui ont un accord de licence direct avec Nielsen :

* `geo_dma`
* `m_geo_dma`

Pour les organisations sans contrat de licence direct, ces colonnes restent dans les flux de données afin que les configurations et les schémas de flux existants continuent à fonctionner. Toutefois, dans les fichiers de flux de données nouvellement diffusés, ces colonnes contiennent une chaîne vide (`""`) au lieu d’une valeur DMA.

## Ce qui ne change pas {#not-changing}

* **Données DMA dans Analysis Workspace, Data Warehouse et les rapports planifiés :** Les données DMA de ces outils ne sont pas affectées. Aucune licence supplémentaire avec Nielsen n’est nécessaire pour continuer à l’utiliser.
* **Fichiers de flux de données précédemment diffusés :** Les fichiers de flux de données diffusés avant le 31 mars 2027 continuent d’inclure des valeurs DMA. Les fichiers ne sont pas modifiés après la diffusion.

## Continuer à recevoir des données DMA dans les flux de données {#keep-receiving-dma-data}

Effectuez les étapes suivantes pour déterminer si votre organisation a besoin de données DMA dans les flux de données et, le cas échéant, pour continuer à les recevoir après le 31 mars 2027.

### Étape 1 : déterminer si vous utilisez des données DMA

Examinez la manière dont votre organisation utilise les flux de données et déterminez si des processus ou des requêtes en aval reposent sur les colonnes `geo_dma` ou `m_geo_dma`.

* Si vous dépendez des données DMA, passez à l’[Étape 2](#obtain-license).
* Si vous n’avez pas besoin de données DMA, assurez-vous que votre flux de données fonctionne correctement lorsque ces colonnes sont vides.

### Étape 2 : obtenir une licence de Nielsen {#obtain-license}

Pour discuter des données de licence DMA pour votre cas d’utilisation, contactez votre représentant Nielsen ou envoyez un e-mail à l’adresse [nielsendma@nielsen.com](mailto:nielsendma@nielsen.com).

Entamez ce processus bien avant le 31 mars 2027 afin d&#39;éviter une interruption de service.

### Étape 3 : confirmer votre licence Nielsen avec Adobe

Une fois votre accord avec Nielsen en place, [contactez l’assistance clientèle](https://experienceleague.adobe.com/fr?support-solution=Analytics?lang=fr#support). Adobe peut ensuite activer les données DMA pour votre organisation.

Une fois que les données DMA sont activées, les colonnes `geo_dma` et `m_geo_dma` continuent à être renseignées dans les fichiers de flux de données nouvellement diffusés.

Si vous avez des questions sur l’impact de cette modification sur votre implémentation, contactez votre équipe de compte Adobe.
