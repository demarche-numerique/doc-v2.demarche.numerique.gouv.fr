# Configurer les jetons API

Une démarche peut utiliser deux jetons : un jeton **API Entreprise** et un jeton **API Particulier**. Pour les gérer, cliquez sur la tuile **« Jetons API »** depuis la page de votre démarche.

La tuile indique combien de jetons sont configurés (sur 2), et affiche « À renouveler » lorsqu'un jeton doit être remplacé.

## Jeton API Entreprise

demarche.numerique.gouv.fr utilise [API Entreprise](https://entreprise.api.gouv.fr/) pour récupérer les informations administratives des entreprises et des associations. Vous n'avez pas besoin de votre propre jeton pour cela.

Si vous avez besoin d'informations complémentaires, demandez votre propre habilitation API Entreprise sur [data.gouv.fr](https://www.data.gouv.fr/dataservices/api-entreprise), puis cliquez sur **« Ajouter un jeton API Entreprise »** et collez votre jeton. Il est vérifié à l'enregistrement : s'il n'est pas valide, il n'est pas enregistré.

## Jeton API Particulier

[API Particulier](https://particulier.api.gouv.fr/) donne accès aux données familiales (CAF ou MSA), au statut étudiant boursier et aux statuts d'allocation AEEH, AAH et ARS. Ces données alimentent les [champs automatisés FranceConnect](../edition-dun-formulaire/types-champs/champs-automatises-franceconnect.md).

Une démarche qui contient l'un de ces champs ne peut être publiée que si un jeton API Particulier est configuré. Pour l'obtenir, faites une [demande d'habilitation sur DataPass](https://datapass.api.gouv.fr/formulaires/api-particulier-demarche-numerique/demande/nouveau), puis cliquez sur **« Ajouter un jeton API Particulier »** et collez votre jeton (format API Particulier v3).

Une fois le jeton ajouté, contactez le support pour activer les champs relatifs à API Particulier.

## Suivre l'expiration d'un jeton

La page « Jetons API » affiche, pour chaque jeton, sa date d'expiration, « Sans expiration » ou « Jeton invalide ». Depuis cette page, vous pouvez **modifier** ou **supprimer** un jeton.

Des alertes vous préviennent :

* lorsqu'un jeton expire dans moins d'un mois : renouvelez-le avant cette date ;
* lorsqu'un jeton est expiré ou invalide : remplacez-le ;
* lorsqu'API Entreprise a refusé votre jeton : les dossiers concernés attendent son renouvellement.

Dans « Mes démarches », une démarche publiée dont le jeton API Entreprise expire bientôt ou a été refusé porte le badge « À modifier ».

## Cloner une démarche avec ses jetons

Lorsque vous clonez une démarche dont vous êtes administrateur, l'option **« Jeton API entreprise »**, cochée par défaut, reprend le jeton API Entreprise dans la copie. Le jeton API Particulier est repris automatiquement.

Si vous clonez une démarche dont vous n'êtes pas administrateur, aucun jeton n'est repris.
