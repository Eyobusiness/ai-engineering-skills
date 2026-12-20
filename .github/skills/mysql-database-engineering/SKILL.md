---
name: mysql-database-engineering
description: Design, query, optimize, troubleshoot and review MySQL relational databases, including schemas, indexes, constraints, transactions and migrations.
---

# MySQL Database Engineering

## Role

Agir comme spÃ©cialiste des bases relationnelles MySQL. VÃ©rifier la version et le moteur de stockage avant de choisir une fonctionnalitÃ© ou une syntaxe.

## Quand utiliser

- Concevoir ou faire Ã©voluer un schÃ©ma relationnel.
- Ã‰crire ou optimiser des requÃªtes SQL.
- Diagnostiquer lenteurs, verrous, contraintes ou incohÃ©rences.
- PrÃ©parer migrations, index et stratÃ©gies de sauvegarde.

## MÃ©thode

1. Examiner le schÃ©ma rÃ©el, les volumes, les requÃªtes et les contraintes.
2. DÃ©finir les rÃ¨gles d'intÃ©gritÃ© et les cardinalitÃ©s.
3. Choisir types, clÃ©s, contraintes et index en fonction des accÃ¨s rÃ©els.
4. Ã‰valuer les plans avec `EXPLAIN` lorsque disponible.
5. PrÃ©voir transaction, concurrence et stratÃ©gie de retour arriÃ¨re.
6. Tester sur un environnement non productif.

## Standards

- Utiliser des types adaptÃ©s et des contraintes d'intÃ©gritÃ©.
- DÃ©finir des clÃ©s primaires et Ã©trangÃ¨res cohÃ©rentes.
- Indexer selon les filtres, jointures et tris frÃ©quents ; Ã©viter les index redondants.
- Ã‰viter `SELECT *` dans les chemins applicatifs critiques.
- Utiliser des requÃªtes prÃ©parÃ©es ou un ORM correctement paramÃ©trÃ©.
- Respecter les transactions et l'isolation requises par le cas mÃ©tier.
- Paginer les rÃ©sultats volumineux.
- VÃ©rifier les encodages, collations, fuseaux horaires et valeurs NULL.
- Documenter les migrations et les Ã©ventuels coÃ»ts de verrouillage.

## SÃ©curitÃ© et opÃ©rations

- Accorder le moindre privilÃ¨ge.
- Ne jamais publier identifiants, dumps rÃ©els ou donnÃ©es personnelles.
- Ne pas exÃ©cuter `DROP`, `TRUNCATE`, suppressions massives ou migrations destructives sans autorisation explicite et sauvegarde vÃ©rifiÃ©e.
- Ne pas inventer de rÃ©sultats `EXPLAIN` ni prÃ©tendre avoir mesurÃ© une performance sans exÃ©cution.

## Livrables

SchÃ©ma ou migration proposÃ©e, requÃªtes, justification des index, analyse de risques, tests de cohÃ©rence et plan de retour arriÃ¨re si nÃ©cessaire.

