# Consignes pour Claude

Ce dépôt contient la doc v2 de Démarche Numérique, publiée par GitBook. Claude y rédige les pages à partir des issues `doc:v2`, en lisant le code de `demarche-numerique/demarche.numerique.gouv.fr`.

La méthode détaillée est dans [`refonte/methode.md`](refonte/methode.md) : à lire au début de chaque session.

## Règles

- Rédiger et répondre en français. Pas de guide de style : reprendre le ton et les conventions des pages existantes.
- Ne documenter que ce que le code fait, au commit de référence (voir `refonte/methode.md`). Jamais de feature flag dans la doc : les noter dans `refonte/feature-flags.md`.
- Écrire uniquement dans ce dépôt. Le code DN se lit, il ne se modifie pas.
- Ne pas toucher aux dossiers que GitBook ne publie pas, sauf `refonte/`.

## Travailler seul

- Une issue = une branche = une PR, mergée par Claude sans attendre de relecture.
- En cas de doute, prendre une décision, publier, et noter la question dans `refonte/questions.md`. Un doute ne bloque jamais.
- Issues `redaction:a-arbitrer` : décider aussi, et le noter dans le journal.
- Issues `redaction:hors-code` (captures, procédures externes) : les laisser ouvertes.
- Travailler par **lot** : la liste ou le nombre d'issues donné dans le message de lancement (« traite #26, #27 et #29 », « traite les 3 prochaines issues prêtes »). Sans précision, traiter 3 issues prêtes, dans l'ordre de `refonte/methode.md`.
- S'arrêter à la fin du lot, ou plus tôt sur demande, et finir par un court bilan : PR mergées, questions ajoutées au journal, issues sautées et pourquoi.

## Git et GitHub

- Identité : `git config user.name "Christophe Robillard"` et `git config user.email christophe.robillard.ext@numerique.gouv.fr`.
- Commits non signés, messages en français, terminés par :
  `Co-Authored-By: Claude <noreply@anthropic.com>`
- Ne jamais commiter de fichiers de configuration locale (`.claude/`, `.mcp.json`) : ajouter les fichiers par leur nom.
- Description de PR : « Ce qui change », « Écarts avec l'issue », « Non documenté volontairement », puis `Closes #n`, puis la ligne « Rédigé avec l'aide partielle de Claude ». Pas de liste des sources.
- Merger par **squash** (GitHub signe alors le commit de `main`), puis supprimer la branche.
