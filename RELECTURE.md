# Grille de relecture

À passer point par point dans l'onglet **Files changed** de la pull request, avant
la fusion. Relisez comme si c'était le travail de quelqu'un d'autre.

## 1. La pull request

- [ ] Le titre dit ce que fait la pull request.
- [ ] La description contient `Closes #<numéro>` avec le bon numéro d'issue.
- [ ] La branche part de `main` et porte le numéro de l'issue (`exercice/<numéro>-<sujet>`).
- [ ] Seuls les fichiers prévus par l'issue sont modifiés (rien d'oublié, rien en trop).

## 2. Le contenu

- [ ] Chaque critère de fin de l'issue est rempli.
- [ ] Les informations sont exactes : une version ou un résultat cité vient d'une
      commande réellement tapée.
- [ ] Le texte se comprend sans explication orale : phrases courtes, pas d'abréviation obscure.
- [ ] Le Markdown s'affiche bien (onglet **Preview** ou affichage du fichier sur GitHub).

## 3. La sécurité

- [ ] Aucun mot de passe, clé, jeton ni fichier `.env`.
- [ ] Aucune donnée personnelle (nom complet, téléphone, adresse, e-mail d'une autre personne).

## 4. Les commentaires

- [ ] Au moins un commentaire précis (« la ligne 3… » plutôt que « pas clair »).
- [ ] Un mot sur ce qui est bien, pas seulement sur ce qui ne va pas.
- [ ] Chaque remarque propose une solution ou pose une question.
- [ ] Les commentaires portent sur le travail, jamais sur la personne.

## Décision

- **Comment** : des remarques, sans bloquer.
- **Approve** : la pull request peut être fusionnée (impossible sur sa propre pull request).
- **Request changes** : à corriger avant la fusion.
