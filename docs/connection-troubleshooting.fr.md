# Résoudre les problèmes de première connexion à Vendooly

Vous êtes inscrit mais ChatGPT ou Claude ne vous donne pas encore de réponse utile ? Identifiez l'étape qui échoue avant de recommencer toute la configuration.

| Étape | Vérification | Résultat attendu |
| --- | --- | --- |
| 1. Vendooly | Connectez-vous à votre propre organisation. | L'application s'ouvre. |
| 2. Seller / Vendor | Autorisez la bonne relation Amazon et la bonne région via OAuth officiel. | La connexion apparaît dans l'application. |
| 3. Amazon Ads | Autorisez Ads séparément si nécessaire. | Le profil Ads voulu est disponible. |
| 4. Assistant IA | Suivez le guide [Claude](connect-claude.md) ou [ChatGPT](connect-chatgpt.md). | Le connecteur distant est autorisé. |
| 5. Première lecture | Sélectionnez le vendeur et la marketplace, puis posez une question ciblée. | Les données correspondent à l'outpost et à la période choisis. |

Endpoint : `https://mcp.vendooly.com/mcp`. Les connecteurs personnalisés dépendent de l'offre et de la configuration de votre client IA.

## Prompt de diagnostic (lecture seule)

> Vérifie uniquement la connexion Vendooly. Indique si tu peux découvrir les outils et lister mes comptes Seller et marketplaces autorisés. En cas d'échec, distingue l'authentification, les droits/l'offre, l'indisponibilité des données Amazon et l'erreur du service. Ne répète pas les tentatives en boucle, ne demande aucun mot de passe, token ou clé API. Ne modifie rien sur Amazon. Demande-moi de sélectionner l'outpost avant de lire des données opérationnelles.

La découverte publique des outils et un ping réussi ne prouvent pas l'accès aux données du vendeur.

- Connecteur absent : vérifier la prise en charge du MCP distant avec OAuth.
- Autorisation refusée : vérifier l'organisation et les droits de l'administrateur Amazon.
- Seller accessible mais Ads indisponible : vérifier l'autorisation Ads distincte et le profil.
- Historique absent : vérifier la source, les dates et la synchronisation ; absence de données ne signifie pas zéro.
- Essai ou abonnement : vérifier le statut de facturation et les [tarifs actuels](https://vendooly.com/pricing.html), sans supposer de prolongation ni d'offre gratuite permanente.

## Assistance

Écrivez à hello@vendooly.com avec le client IA, l'heure et le fuseau, l'étape, le message d'erreur non sensible, la région/marketplace et le résultat de la même lecture dans l'application. Masquez identifiants, tokens, codes OAuth et données client.

Poursuivez avec le [guide de la première semaine](first-week.fr.md) pour choisir un workflow reproductible. Ce document n'est pas un test en direct et ne garantit pas la disponibilité des outils.
