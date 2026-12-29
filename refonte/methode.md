# Méthode de rédaction de la doc v2

## Ordre de travail

1. Guide administrateur : les issues `doc:v2` + `guide:admin` au statut « Prêt » du projet « Documentation », par priorité (haute, moyenne, basse).
2. Mise à jour du guide administrateur sur le code courant (voir « Changer de commit de référence »), seulement quand le message de lancement le demande.
3. Guide instructeur, de la même façon. Ne pas travailler sur le guide usager pour l'instant.
4. Deuxième passe : reprendre `questions.md` avec l'équipe et corriger les pages publiées.

## Commit de référence

Chaque guide est rédigé sur un commit figé du code DN, puis mis à jour sur le code courant une fois complet. La doc n'est pas encore publique : ce décalage est sans conséquence.

- Guide administrateur : `8fb1b23b84590202602ef0f3431c24300abd36b1` (`main` du 26/11/2026).

Lire un fichier du code à ce commit :

```
gh api -H "Accept: application/vnd.github.raw" "repos/demarche-numerique/demarche.numerique.gouv.fr/contents/<chemin>?ref=8fb1b23b84590202602ef0f3431c24300abd36b1"
```

## Traiter une issue

1. **Lire l'issue** (`gh issue view <n>`) et ses références croisées, que `gh issue view` n'affiche pas :
   `gh api repos/demarche-numerique/doc-v2.demarche.numerique.gouv.fr/issues/<n>/timeline`, événements `cross-referenced`.
   Une référence croisée signale souvent une page qui attend un lien : faire la mise à jour dans la même PR (ex. #26 Zones → ajouter le lien depuis le prérequis de `guide-administrateur/publication-dune-demarche/publier.md`).
2. **Lire la page cible et le code** au commit de référence : vues, composants, traductions `fr.yml`, modèles, validateurs. Les traductions donnent les libellés exacts de l'interface.
3. **Vérifier toute la page**, pas seulement la partie visée par l'issue : les sections voisines peuvent être fausses aussi.
4. **Rédiger** sur une branche partie de `main` à jour. Retirer les captures d'écran qui ne correspondent plus à l'interface ; si de nouvelles captures sont nécessaires, créer une issue `redaction:hors-code`.
5. **Mettre à jour `refonte/sources-doc.md`** : une ligne par page, avec l'issue, la PR, le commit et les fichiers lus.
6. **Commiter, pousser, ouvrir la PR, merger par squash**, supprimer la branche.

## Issues de suivi

Quand le travail révèle un manque (fonction non couverte, captures à faire, point hors code), créer une issue :

- labels : `doc:v2`, le `guide:*` concerné, un `redaction:*` existant (`gh label list`) ;
- pas de mention `@`, pas d'assignation ;
- l'ajouter au projet « Documentation » avec le statut « Prêt » et la priorité moyenne :
  - `gh project item-add 4 --owner demarche-numerique --url <url de l'issue>`
  - statut : `gh project item-edit --project-id PVT_kwDOBvPEis4BpF-V --id <item> --field-id PVTSSF_lADOBvPEis4BpF-VzhnjHP8 --single-select-option-id 61e4505c`
  - priorité (champ d'issue de l'organisation) : mutation GraphQL `setIssueFieldValue`, champ `IFSS_kgDOAWbPdQ`, option Medium `IFSSO_kgDOAnPTnA`, avec l'id de nœud de l'issue (`gh issue view <n> --json id --jq .id`).

## Journal des questions

Chaque doute va dans `refonte/questions.md`, au format :

```
## Q<numéro> — <titre court>

- **Issue / PR :** #<issue> / #<pr>
- **Doute :** ce qui n'est pas clair, avec le fichier de code en cause.
- **Décision prise :** ce que la page dit maintenant, et pourquoi.
- **Pages concernées :** chemins.
- **Si la décision est mauvaise :** ce qu'il faudrait changer.
- **Réponse :** (vide, à remplir pendant la deuxième passe)
```

Regrouper les questions de même nature sous une seule entrée qui liste toutes les pages concernées.

## Changer de commit de référence

Le commit de référence ne change **que sur demande**, dans le message de lancement (« passe le guide administrateur sur le code courant », « commence le guide instructeur »). Jamais de sa propre initiative.

- Quand toutes les issues d'un guide sont traitées, le bilan de fin de lot le signale, pour que la mise à jour puisse être demandée.
- Chaque changement est noté dans la section « Commit de référence » ci-dessus, avec sa date.

À chaque changement, deux vérifications :

1. **Pages existantes** : les fichiers sources de chaque page (colonne de `sources-doc.md`) ont-ils changé ? Comparer l'empreinte des fichiers entre les deux commits (`gh api repos/demarche-numerique/demarche.numerique.gouv.fr/git/trees/<commit>?recursive=1`), puis lire les changements des fichiers modifiés. La comparaison globale de GitHub (`compare`) s'arrête à 300 fichiers : ne pas s'y fier.
2. **Nouvelles fonctions** : parcourir les commits de l'intervalle (d'abord les `feat(...)`, puis les nouvelles vues et traductions), classer chaque nouveauté (guide administrateur, instructeur, usager, hors doc) et la rattacher à une issue existante ou créer une issue.
