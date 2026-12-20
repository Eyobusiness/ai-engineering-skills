# AI Engineering Skills Library

Bibliothèque portable de compétences et de consignes pour assistants et agents IA spécialisés en ingénierie logicielle.

## Objectifs

- Réutiliser les mêmes standards sur plusieurs projets et environnements IA.
- Charger chaque compétence indépendamment au moyen d'un `SKILL.md`.
- Coordonner les interventions avec des règles communes et des workflows explicites.
- Contrôler les changements par des tests, des revues et des rapports vérifiables.

## Principes d'architecture

1. **Portable** : Markdown + YAML frontmatter, sans dépendance à un fournisseur IA.
2. **Modulaire** : une compétence = un dossier contenant un `SKILL.md`.
3. **Progressif** : ne charger que les compétences utiles à la tâche.
4. **Vérifiable** : distinguer les faits observés, les hypothèses et les actions réalisées.
5. **Sécurisé** : aucun secret dans Git ; aucune opération destructive ou de production sans autorisation explicite.
6. **Humain dans la boucle** : le superviseur recommande et contrôle ; les décisions sensibles restent soumises à validation.

## Démarrage

1. Lire `AGENTS.md`.
2. Lire `agents/orchestrator.md` pour router une demande.
3. Charger les `SKILL.md` nécessaires depuis `skills/`.
4. Suivre le workflow adapté dans `workflows/`.
5. Produire un rapport avec `templates/agent-report.md`.

## Structure

```text
.
├── AGENTS.md
├── README.md
├── agents/
│   ├── orchestrator.md
│   └── supervisor.md
├── skills/
│   ├── _template/SKILL.md
│   ├── backend/laravel/SKILL.md
│   ├── frontend/angular/SKILL.md
│   ├── database/mysql/SKILL.md
│   ├── language/typescript/SKILL.md
│   ├── integration/api-integration/SKILL.md
│   ├── quality/functional-testing/SKILL.md
│   ├── design/ui-ux-design/SKILL.md
│   ├── business/marketing/SKILL.md
│   └── operations/supervision/SKILL.md
├── workflows/
│   ├── feature-development.md
│   ├── bug-fix.md
│   └── release.md
└── templates/
    ├── task.md
    ├── bug-report.md
    └── agent-report.md
```

## Ajouter une compétence

Copier `skills/_template/SKILL.md` dans un nouveau dossier de compétence. Respecter les règles de `docs/skill-authoring.md` (à ajouter dans une prochaine itération) et garder les instructions ciblées, testables et indépendantes du fournisseur.

## Compatibilité

Cette bibliothèque fournit des instructions. Elle ne lance pas elle-même des agents, ne leur attribue pas automatiquement des outils et ne garantit pas qu'un environnement lira tous les fichiers. L'intégration dépend du runtime IA utilisé.
