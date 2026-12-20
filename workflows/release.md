# Workflow — Préparation d'une livraison

## Préparation

- Confirmer version, branche, périmètre et environnement cible.
- Vérifier que les changements sont revus.
- Exécuter build, lint, tests et contrôles de sécurité disponibles.
- Vérifier migrations, variables d'environnement et dépendances.
- Confirmer sauvegarde et procédure de retour arrière si des données ou services critiques sont concernés.

## Autorisation

Aucun déploiement en production, changement DNS, migration destructive, rotation de secrets ou action pouvant générer un coût ne doit être effectué sans autorisation explicite.

## Après livraison

- Vérifier le statut du déploiement et les parcours critiques.
- Contrôler logs et erreurs sans exposer de secrets.
- Documenter version, commit, résultats et incidents.
- Préparer le retour arrière si les critères de santé ne sont pas satisfaits.

## Rapport

Utiliser `templates/agent-report.md` et mentionner ce qui a réellement été vérifié.
