# Revue hebdomadaire de la santé du compte Amazon : prioriser avec des preuves

Pour vendeurs et agences utilisant Vendooly avec un compte vendeur Amazon autorisé. Revue en lecture seule : ni certification de conformité ni prédiction de suspension. Les données dépendent de l'offre, de la marketplace, des autorisations et des API Amazon.

## 1. Définir le périmètre

> Sélectionne mon compte vendeur et ma marketplace autorisés. Consulte les indicateurs de santé du compte et les problèmes de fiches disponibles. Sépare les indicateurs du compte des problèmes de chaque offre. Indique source, date, état et données manquantes. Ne modifie aucune fiche, ne soumets aucun recours et ne téléverse aucun document.

Utilise `get_account_health` et `get_listing_issues` si disponibles. Vérifie les alertes critiques dans Seller Central. Une donnée absente n'est pas égale à zéro.

## 2. Créer une file de traitement

Exemples illustratifs, pas des résultats clients :

| Constat | Preuve à vérifier | Action suivante |
| --- | --- | --- |
| Taux d'annulation signalé | Période, dénominateur, marketplace | Opérations : analyser les causes |
| Problème de politique d'une fiche | Code Amazon et SKU/ASIN | Catalogue : vérifier l'exigence |
| Attributs de conformité manquants | Type de produit, pays, exigence | Conformité : vérifier les justificatifs |
| Indicateur non accessible | Autorisation ou champ API manquant | Responsable : vérifier dans Seller Central |

Utilise `audit_compliance` ou `audit_title_compliance` si accessibles. L'audit des attributs ne constitue pas une certification juridique ni une preuve d'acceptation des documents.

## 3. Répéter chaque semaine

Conserve date, périmètre, source, responsable et preuve de résolution. La disparition d'une alerte ne prouve pas sa résolution. Transmets immédiatement les avis critiques au responsable. Toute modification de fiche nécessite une proposition distincte et une approbation explicite.

Mesure les problèmes confirmés et priorisés, le délai de traitement et les résolutions vérifiées. La lecture seule peut déjà apporter de la valeur.

[Première semaine](first-week.fr.md) · [Tarifs actuels](https://vendooly.com/pricing.html) · [Wiki](https://vendooly.com/wiki/fr/).
