# HelloBudget — notice de confidentialité

Date : 30 décembre 2026.

HelloBudget est une application de gestion budgétaire personnelle réservée au propriétaire des comptes associés. Elle n'est ni une banque ni un service commercial de gestion de comptes.

## Données traitées

Avec l'autorisation du titulaire, l'application consulte via Enable Banking les informations des comptes de paiement, leurs soldes et opérations. Les données saisies ou importées localement comprennent les budgets, catégories, règles d'affectation, corrections et historiques de transactions. Les informations servent exclusivement à afficher les comptes, classifier les dépenses, détecter les transferts internes et calculer la projection budgétaire. L'application n'initie aucun paiement.

## Stockage et accès

La version Android conserve les données localement dans sa base de données. Le laboratoire indépendant sur Raspberry Pi conserve sa configuration et ses références de sessions sur l'appareil ; les transactions récupérées pour un test restent en mémoire, jusqu'à remplacement ou redémarrage. Le propriétaire peut autoriser un accès au rapport de diagnostic pour le développement et les tests. Les données réelles et clés privées ne font pas partie du dépôt de code. Les données ne sont pas envoyées à un service tiers de catégorisation.

Enable Banking est le prestataire de consultation des comptes utilisé par HelloBudget. Les banques et Enable Banking appliquent leurs propres politiques de confidentialité et conditions : https://enablebanking.com/privacy/ et https://enablebanking.com/terms/.

Le propriétaire peut retirer son consentement auprès du prestataire ou de sa banque, supprimer les données locales et arrêter le laboratoire. La suppression des données locales n'entraîne pas automatiquement une révocation bancaire. Les conditions de conservation du service tiers sont distinctes.

## Contact

Le contact pour toute question est le propriétaire de l'application, via l'adresse de protection des données renseignée dans le panneau Enable Banking.
