# Fonctionnalités derrière un feature flag

Liste interne, non publiée par GitBook. Une fonctionnalité derrière un feature flag n'est pas documentée dans la doc v2 : on la consigne ici, et on la documente quand le flag est retiré du code.

Pour vérifier qu'un flag existe encore : `config/initializers/flipper.rb` et `feature_enabled?(:nom_du_flag)` dans le code DN.

| Flag | Fonctionnalité | Page cible | Issue | Vu au commit |
|---|---|---|---|---|
| `annotation_condition_champs_public` | Conditionner un champ du formulaire usager par une annotation privée | `guide-administrateur/edition-dun-formulaire/champs-conditionnel.md` et `guide-administrateur/configuration-dune-demarche/annotations-privees.md` | #32 | `0876d56` |
