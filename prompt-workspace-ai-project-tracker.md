# Prompt de reconstruction — Workspace "AI Project Tracker" pour Ascenzia

> **Document généré le 21 août 2026.**
> Prompt exhaustif pour reconstruire de bout en bout un workspace de suivi de projets clients IA, tel qu'affiné itérativement avec l'assistant AgentDB. Copiez-collez le bloc principal (sections 1 à 6) dans une nouvelle conversation pour reproduire ~80-90 % du workspace en un seul message.

---

## 1. Contexte & objectif

> Je suis Ascenzia, éditeur de **Sentinel** : une solution de création et de gestion d'agents IA avec monitoring, suivi des coûts, mise en conformité, sécurisation et suivi du shadow AI. Nous sommes une équipe de 2 à 10 personnes qui livre des projets d'agents IA sur mesure à nos clients (secteur public, cabinets de conseil, PME).
>
> Crée-moi un workspace de **suivi de projets clients** qui permettra à toute mon équipe de voir en temps réel : l'avancée du développement des fonctionnalités, le suivi et la correction des bugs, les versions et les demandes d'évolution client, la conformité au cahier des charges, le calendrier de livraison, et le pipeline complet de validation intermédiaire (revue de code → tests → UAT → sign-off client → go-live). Point de départ : le template **AI Project Tracker**. Saisie manuelle via formulaires, complétée par une synchronisation semi-automatique depuis GitLab (section 6).

---

## 2. Schéma de données à mettre en place

Enrichis le template avec les **7 tables métier** suivantes, en plus des trois tables du template (`projects`, `milestones`, `tasks`) :

### `clients`
Nom, industrie, contact principal (nom / email / téléphone), type de contrat (`poc` / `pilot` / `production` / `enterprise`), dates de début et fin de contrat, `msa_signed` (booléen), notes libres.

### `features`
Code type `FEAT-XXX-000`, titre, description, module Sentinel concerné, statut suivant le pipeline `backlog → specified → in_development → code_review → in_testing → ready_for_uat → delivered → rejected`, priorité `p0/p1/p2/p3`, owner, release cible, `estimated_days`, `progress_pct` (0-100), dates start / target / completed, `requirement_ref` pour tracer l'exigence contractuelle liée, FK projet.

### `bugs`
Code `BUG-XXX-000`, titre, description, `steps_to_reproduce`, sévérité `blocker/critical/major/minor/trivial`, priorité `p0-p3`, statut `open → triaged → in_progress → fixed → in_testing → closed / wontfix / duplicate`, `reported_by`, `assignee`, environnement `dev/staging/preprod/production`, versions détectée / corrigée, dates reported / resolved, `client_reported` (booléen), FK projet et feature.

### `releases`
Version (ex. `v1.0.0`), type `major/minor/patch/hotfix`, statut `planned → in_development → in_testing → in_uat → ready_to_deploy → deployed → rolled_back`, dates planifiée / effective, environnement, release notes, `breaking_changes`, `client_notified`, FK projet.

### `change_requests`
Code `CR-XXX-000`, titre, description, justification métier, `requested_by`, statut `submitted → under_review → estimated → approved / rejected → in_development → delivered / deferred`, priorité, `estimated_effort_days`, `estimated_cost`, impact assessment, release cible, dates approval / delivery, FK projet et client.

### `requirements`
Code `REQ-XXX-000`, titre, description, catégorie (`fonctionnel` / `non-fonctionnel` / `sécurité` / `conformité` / `performance` / `UX`), module Sentinel, priorité `must_have / should_have / nice_to_have`, statut de conformité `not_started → in_progress → implemented → validated / non_compliant / waived`, **critères d'acceptation** (champ clé), FK feature liée, evidence de validation, `validated_by` / `validated_date`, FK projet.

### `validation_gates`
Étapes du pipeline de livraison. Type parmi : `code_review`, `unit_tests`, `integration_tests`, `security_audit`, `performance_tests`, `internal_qa`, `staging_deploy`, `client_uat`, `preprod_validation`, `go_no_go`, `prod_deploy`, `client_sign_off`, `go_live`. Statut `pending → in_progress → passed / failed / skipped / waived`. Champs : `sequence_order` (ordre logique dans le pipeline projet), owner, dates planned / actual, `result_notes`, `blocker_notes`, `evidence_link`, `approved_by`, FK projet et release.

### Enrichir aussi la table `projects` avec :

`client_id`, `project_manager`, `tech_lead`, `environment`, `sentinel_modules` (texte, ex : `monitoring,cost_tracking,compliance,security,shadow_ai,agent_builder,agent_ops`), `planned_go_live_date`, `actual_go_live_date`, `client_sign_off` (booléen), `client_sign_off_date`, `health` (`on_track` / `at_risk` / `off_track` / `blocked`).

---

## 3. Configuration des vues natives (layout)

Pour chaque table clé, configure les vues natives par défaut avec les bons champs de regroupement et les bons `card_fields` :

- **`bugs`** — vue Kanban par défaut groupée par `status`, coloration par `severity`. Cartes : code, titre, sévérité, priorité, assignee, environnement, `client_reported`.
- **`features`** — Kanban par `status` (coloration par priorité), + vue Calendrier sur `target_date`.
- **`releases`** — Calendrier par défaut sur `planned_date` (coloration par status), + Kanban par status.
- **`requirements`** — Table groupée par projet, + Kanban par `compliance_status`.
- **`change_requests`** — Kanban par status, groupé par client dans la vue table.
- **`validation_gates`** — Kanban par status (coloration par `gate_type`), table triée par `sequence_order`, calendrier sur `planned_date`.
- **`projects`** — Kanban par status (coloration par `health`), galerie, calendrier sur `planned_go_live_date`.
- **`clients`** — Galerie, avec form dédié.

Applique un **`column_config` complet** avec des couleurs de badge sur toutes les colonnes d'énumération (status, priorité, sévérité, health, compliance_status, gate_type, environment, category, contract_type…). Rouge pour les états critiques (P0, blocker, non_compliant, off_track, failed), vert pour les états positifs (delivered, passed, validated, on_track), jaune pour les états intermédiaires, gris pour les états neutres.

**Sidebar** : ordonnance les tables dans un ordre logique métier : Dashboard → vues interactives → `projects` → `clients` → `features` → `bugs` → `releases` → `requirements` → `change_requests` → `validation_gates` → `milestones` → `tasks`.

---

## 4. Vues interactives sur mesure à créer

### Vue 1 — Matrice de conformité CDC

Vue interactive workspace-scope, avec filtre par projet, qui affiche :

- **KPIs en haut** : total exigences, taux de conformité (`validated + implemented / total`), validées, non conformes, non démarrées
- **Barres de conformité par module Sentinel** : pour chaque module, une barre segmentée montrant la répartition `validated / implemented / in_progress / non_compliant / not_started` avec le taux de conformité en pourcentage
- **Tableau détaillé** requirements × features liées, avec pour chaque exigence : code, titre, projet, module, priorité (badge), statut de conformité (badge), feature liée avec son code + statut + barre de progression, date de validation + validateur

Design : palette claire chaleureuse (fond crème `#f7f6f2`, cartes blanches, accent vert `#2d6b4f`), typographie soignée, `font-variant-numeric: tabular-nums` sur tous les nombres. Support light/dark mode. Empty state clair si aucune exigence.

### Vue 2 — Pipeline de validation

Vue interactive workspace-scope, avec sélecteur de projet en haut, qui affiche pour le projet sélectionné :

- **Carte projet complète** : nom du projet, nom du client + badge « Contrat signé le [date] » à côté (vert si `msa_signed = true`, gris sinon), description, badge de santé (`on_track / at_risk / off_track / blocked`), % d'avancement, méta-infos (chef de projet, tech lead, environnement, dates go-live prévue / effective, modules Sentinel)
- **Bannière de sign-off différenciée** : « ⧗ En attente de signature de mise en production — Étape finale, à obtenir après UAT client et avant le go-live » (jaune) ou « ✓ Mise en production validée » (vert). **Important** : cette bannière parle du sign-off FINAL (fin projet), pas du contrat commercial (début projet) — bien distinguer les deux
- **Barre de progression segmentée** : validées / en cours / échouées / écartées / en attente
- **Timeline verticale** des gates ordonnées par `sequence_order`, chaque gate en carte avec : type (label FR), nom, description, statut (badge coloré), dates prévue / effective (alerte « en retard » si prévue < today et pas d'actual), responsable, approbateur, release associée, résultats, blocages (encart rouge), lien vers preuve

Design : palette sombre par défaut avec fallback light mode. Chaque type de gate a sa couleur propre (`client_uat` rose, `prod_deploy` vert émeraude, `go_live` vert vif, etc.).

### Vue 3 — Dashboard « Project Overview » (à adapter du template)

Remplace les 4 KPIs `tasks` du template par des KPIs orientés projets clients :

- **Active Projects** — `COUNT(*) FROM projects WHERE status = 'active'`
- **At-Risk Projects** — `COUNT(*) FROM projects WHERE health IN ('at_risk', 'off_track', 'blocked') AND status = 'active'` (rouge si > 0)
- **P0 Bugs Open** — `COUNT(*) FROM bugs WHERE priority = 'p0' AND status IN ('open', 'triaged', 'in_progress', 'in_testing')` (rouge si > 0)
- **Overdue Features** — `COUNT(*) FROM features WHERE target_date < CURRENT_DATE AND status NOT IN ('delivered', 'rejected')` (rouge si > 0)

Remplace « Tasks by Status » par **« Features by Status »** (donut avec ordre logique : `delivered → ready_for_uat → in_testing → code_review → in_development → specified → backlog → rejected`).

**Corriger** la requête `upcoming_milestones` pour qu'elle filtre bien `status NOT IN ('completed', 'missed', 'cancelled')` ET `target_date >= CURRENT_DATE OR IS NULL`, triée croissante — sinon elle affiche des jalons passés déjà terminés.

---

## 5. Comportements attendus de l'assistant

- **Mise à jour cohérente multi-tables** : quand l'utilisateur dit « le contrat est signé le [date] », mettre à jour `clients.msa_signed`, `clients.contract_start_date`, `projects.status` (`planning → active`), `projects.start_date`, le milestone correspondant, et la validation_gate « Atelier de cadrage » si elle existe.

- **Import de projets depuis PDF** : quand l'utilisateur fournit un mémoire technique, un devis signé ou un kick-off, extraire systématiquement : contexte client, contacts, architecture technique, exigences quantifiées (SLA, métriques qualité), périmètre contractuel, jalons, phases de déploiement. Créer client + projet + features + requirements + release + validation_gates + milestones en cohérence. **Toujours poser une question quand deux documents divergent** (ex. 5 vs 20 dossiers de validation, ou périmètre du kick-off vs proposition initiale).

- **Détection d'anomalies** : signaler les copier-collés visibles d'un autre mémoire, les incohérences de dates, les retards contractuels. Créer un `bug` de sévérité `major` avec `client_reported = false` quand une date de livraison contractuelle est dépassée.

- **Distinction stricte entre les deux signatures** : `clients.msa_signed` = signature du contrat commercial (début projet), `projects.client_sign_off` = signature de mise en production (fin projet, après UAT). Ne jamais les confondre dans l'interface.

- **Synchronisation GitLab** : appliquer les règles de la section 6 quand l'utilisateur lance une sync ou fournit des données issues de GitLab (MRs, branches, pipelines).

- **Toujours utiliser le tool `agentdb_ask_questions`** pour toute question ouverte, avec des options bien formulées et une recommandation par défaut — jamais de questions en texte brut. Une seule question card par tour, puis attendre la réponse.

- **Enregistrer le contexte dans les notes** après chaque import ou décision importante : sources des données, décisions clés de l'utilisateur, anomalies détectées, prochaines étapes.

- **Persister les alertes projet** dans plusieurs tables cohérentes : un retard de livraison doit se voir dans `milestones.status = 'missed'`, `validation_gates.status = 'failed'`, `requirements.compliance_status = 'non_compliant'`, `bugs` (nouvelle entrée), et `projects.health = 'at_risk'`.

---

## 6. Synchronisation GitLab (semi-automatique)

### Architecture retenue

- **Exécution semi-automatique depuis le poste de travail** : la sync est lancée par une session Claude Code locale quand le tunnel Teleport est ouvert — via une commande dédiée (`/sync-gitlab`) ou en début de session de travail. Pas de webhooks (le GitLab interne `gitlab-100001-ascenzia-prod-gitlab.ascenzia.local` est injoignable depuis l'extérieur) ni de cron non surveillé (la session Teleport expire et exige un OTP humain).
- **Transport : curl + API REST**, via le proxy local `http://127.0.0.1:9999/api/v4`, header `PRIVATE-TOKEN` avec le PAT `GITLAB_TOKEN` de `.env.prod` (⚠️ pas `GITLAB_MANAGEMENT_TOKEN`, pas le token du credential helper git — 401 sur l'API REST). Toujours `--noproxy '*'` et `-w "HTTP=%{http_code}"`. **Pas de serveur MCP GitLab** : le serveur de référence ne couvre ni les pipelines ni les traces de jobs et échoue silencieusement à l'expiration du tunnel. La procédure opérationnelle complète (ouverture du tunnel, dépannage, pièges) est documentée dans `gitlab.md`.
- La sync **lit GitLab et écrit uniquement dans le tracker** — aucune écriture côté GitLab (le piège du non-ASCII sur les POST/PUT via le proxy Teleport ne s'applique donc pas à ce flux).

### Convention de mapping (à respecter par l'équipe)

Le lien entre GitLab et le tracker passe par les **codes portés par les noms de branche et les titres de MR**, extraits par la regex `(FEAT|BUG)-[A-Z0-9]+-\d{3}` :

- branches : `feat/FEAT-LLM-012-rate-limiting`, `fix/BUG-CHAT-003-timeout`
- ou titres de MR : `FEAT-LLM-012 — Rate limiting par agent`

Table des repos GitLab (les project IDs ne se déduisent pas des noms, il faut les connaître) ; le mapping repo → projet client du tracker est maintenu dans la configuration de la sync :

| Repo | ID GitLab |
|---|---|
| svc-llm (`2-svc-llm`) | 15 |
| svc-chat | 18 |
| svc-tomorrowfood (`14-svc-tomorrowfood`) | 21 |
| packages | 23 |
| svc-pptx-skills | 5 |
| monorepo `100003-tomorrowfood/mvp` | 11 |

Nuance : ce sont les **repos synchronisés par service** qui portent les jobs CI (`svc-llm:build:dev` → projet 15), pas le monorepo 11.

### Portée des mises à jour automatiques

**Dans le périmètre** :

1. **Statuts features & bugs** —
   - MR ouverte (non-draft) référençant un code `FEAT` → `features.status = code_review` (seulement si le statut courant est antérieur dans le pipeline)
   - MR mergée sur `dev` → `features.status = in_testing`
   - MR ouverte référençant un code `BUG` → `bugs.status = in_progress` ; MR mergée → `fixed`
   - La sync **fait uniquement avancer** un statut, jamais reculer ; un revert de MR est signalé comme anomalie, sans changement de statut automatique.
2. **Santé & progression projet** —
   - `features.progress_pct` recalculé depuis le statut (barème : `specified` 10 %, `in_development` 40 %, `code_review` 60 %, `in_testing` 75 %, `ready_for_uat` 90 %, `delivered` 100 %)
   - avancement projet = moyenne des features pondérée par `estimated_days`
   - `projects.health = at_risk` si des features sont en retard (`target_date < today` sans `delivered`) ou si des bugs `blocker`/`p0` restent ouverts.

**Hors périmètre — volontairement manuel** : les `validation_gates` CI, les `releases`/déploiements et les `milestones` ne sont pas alimentés par la sync ; ils restent pilotés à la main ou via les comportements de la section 5.

### Autonomie hybride

- **Écriture directe** (faits techniques objectifs) : transitions de statut jusqu'à `in_testing` inclus, `progress_pct`, `health`, dates de début effectives.
- **Proposition à valider** (via `agentdb_ask_questions`) : passage à `ready_for_uat`, `delivered`, `rejected` ou `wontfix` ; passage de `health` à `off_track` ou `blocked` ; création d'une entrée quand un code trouvé dans GitLab n'existe pas dans le tracker.
- **Jamais automatique** : `projects.client_sign_off` et `clients.msa_signed` — les deux signatures restent des décisions humaines (cf. section 5).

### Journal & anomalies

Après chaque run, enregistrer une note de sync : horodatage, curseur `updated_after` utilisé, changements appliqués, propositions en attente, anomalies détectées (code présent dans GitLab mais absent du tracker, MR sans code détectable, plusieurs codes dans une même MR — tous sont pris en compte, revert de MR).

---

## Ce qui n'est PAS dans ce prompt (à faire à la volée avec l'utilisateur)

Volontairement, ce prompt ne fixe pas :

- **Le contenu des projets clients** — il sera importé au fil de l'eau depuis les PDF de l'utilisateur (mémoires techniques, devis signés, kick-offs)
- **Les couleurs exactes des badges** — laisser un peu de liberté à l'assistant tant que la logique rouge/jaune/vert/gris est respectée
- **Les dates précises** — l'utilisateur les donnera au fur et à mesure
- **La procédure opérationnelle Teleport/GitLab** — elle vit dans `gitlab.md` (tunnel, tokens, dépannage), pas dans le prompt du workspace
- **Le mapping repo GitLab → projet client du tracker** — à compléter dans la configuration de la sync au fur et à mesure des projets

Ce que ça remplace en efficacité : au lieu d'une vingtaine de tours pour construire l'existant, ce prompt en un seul message reproduirait 80-90 % du workspace. Les 10-20 % restants sont vos décisions personnelles (choix de périmètre contractuel, arbitrages entre deux documents contradictoires, formatage préféré des vues) qui ne peuvent qu'émerger d'un dialogue.

---

## Annexe — Modules Sentinel suggérés

Utilisables dans `projects.sentinel_modules` et `features.module` / `requirements.module` :

- `monitoring`
- `cost_tracking`
- `compliance`
- `security`
- `shadow_ai`
- `agent_builder`
- `agent_ops`

---

*Fin du prompt de reconstruction.*
