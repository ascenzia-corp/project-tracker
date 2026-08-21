# project-tracker

Spécifications du workspace « AI Project Tracker » d'Ascenzia (AgentDB).

- [`prompt-workspace-ai-project-tracker.md`](prompt-workspace-ai-project-tracker.md) — prompt de reconstruction complet du workspace (schéma de données, vues, comportements de l'assistant), incluant la section 6 « Synchronisation GitLab » : mise à jour semi-automatique des statuts features/bugs et de la santé projet depuis les MRs et branches du GitLab interne (accès via tunnel Teleport + API REST, cf. `gitlab.md`).
