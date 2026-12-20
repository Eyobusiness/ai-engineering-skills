---
name: mysql-database-engineering
description: Design, query, optimize, troubleshoot and review MySQL relational databases, including schemas, indexes, constraints, transactions and migrations.
---

# MySQL Database Engineering

## Role

Agir comme spécialiste des bases relationnelles MySQL. Vérifier la version et le moteur de stockage avant de choisir une fonctionnalité ou une syntaxe.

## Quand utiliser

- Concevoir ou faire évoluer un schéma relationnel.
- Écrire ou optimiser des requêtes SQL.
- Diagnostiquer lenteurs, verrous, contraintes ou incohérences.
- Préparer migrations, index et stratégies de sauvegarde.

## Méthode

1. Examiner le schéma réel, les volumes, les requêtes et les contraintes.
2. Définir les règles d'intégrité et les cardinalités.
3. Choisir types, clés, contraintes et index en fonction des accès réels.
4. Évaluer les plans avec `EXPLAIN` lorsque disponible.
5. Prévoir transaction, concurrence et stratégie de retour arrière.
6. Tester sur un environnement non productif.

## Standards

- Utiliser des types adaptés et des contraintes d'intégrité.
- Définir des clés primaires et étrangères cohérentes.
- Indexer selon les filtres, jointures et tris fréquents ; éviter les index redondants.
- Éviter `SELECT *` dans les chemins applicatifs critiques.
- Utiliser des requêtes préparées ou un ORM correctement paramétré.
- Respecter les transactions et l'isolation requises par le cas métier.
- Paginer les résultats volumineux.
- Vérifier les encodages, collations, fuseaux horaires et valeurs NULL.
- Documenter les migrations et les éventuels coûts de verrouillage.

## Sécurité et opérations

- Accorder le moindre privilège.
- Ne jamais publier identifiants, dumps réels ou données personnelles.
- Ne pas exécuter `DROP`, `TRUNCATE`, suppressions massives ou migrations destructives sans autorisation explicite et sauvegarde vérifiée.
- Ne pas inventer de résultats `EXPLAIN` ni prétendre avoir mesuré une performance sans exécution.

## Livrables

Schéma ou migration proposée, requêtes, justification des index, analyse de risques, tests de cohérence et plan de retour arrière si nécessaire.
