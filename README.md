# Becoming

**Personal operating system / Système de pilotage personnel** · FR / EN

Site attendu après activation de GitHub Pages / Expected site after Pages is enabled: https://evenson0.github.io/Becoming/

## Français

Becoming organise le travail quotidien, hebdomadaire et les cycles de progression. BUILD (https://evenson0.github.io/BUILD/) reste le moteur de validation des compétences. Le tableau de bord lit les acquis locaux de BUILD lorsque les deux applications sont ouvertes sur le même domaine et dans le même navigateur. Cocher une tâche dans Becoming ne valide pas une compétence dans BUILD.

Le cycle actuel comprend huit semaines actives (30 novembre 2026 au 24 janvier 2027) et quatre anciennes semaines archivées. Les plans quotidiens, objectifs, routines et lectures proviennent du blog. Les bilans, notes, tâches personnalisées, modifications, reports, cases cochées et préférences sont enregistrés dans le navigateur. Le menu Réglages permet l'exportation/importation JSON. Aucune donnée personnelle saisie dans l'application n'est envoyée vers GitHub ; le stockage local n'est ni chiffré ni synchronisé entre appareils. Les fichiers sources du dépôt sont publics.

## English

Becoming organizes daily and weekly work and planning cycles. BUILD remains the skill-validation engine. The dashboard reads local BUILD achievements when both apps run on the same origin in the same browser. Completing a Becoming task does not automatically complete a BUILD skill.

The current cycle contains eight active weeks (November 30, 2026 through January 24, 2027) and four archived weeks. Daily plans, goals, routines and readings are migrated from the blog. Reviews, notes, custom tasks, edits, deferred tasks, checkboxes and preferences are stored locally. JSON backup and restore are available in Settings. User-entered data is not sent to GitHub; local storage is neither encrypted nor synced across devices. Repository source files are public.

## Structure

- `index.html`, `style.css`, `app.js`: bilingual responsive application.
- `_weeks/`: weekly plan front matter and daily tasks.
- `_data/plan/`: cycle, priorities, domains, routines and reading library.
- `_reviews/`: original review templates (no private journal records).
- `becoming.workspace.v1`: browser storage key, separate from BUILD.
- Task IDs use the original plan date/week and row index. Preserve task order when maintaining source schedules or add explicit stable IDs in a future migration.
- Changes made in the browser do not update the source repository. The old blog copy is retained; source files are not automatically synchronized between the repositories.

## GitHub Pages

Settings → Pages → Deploy from a branch → main → / (root) → Save. Jekyll is required to serialize the plan data into the HTML. No custom domain is needed. Check Actions for deployment status. Opening the raw index.html without Jekyll will not render the plan.
