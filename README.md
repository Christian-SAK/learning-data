# Learning Data — dépôt d'exercices

Fichiers de départ des exercices du site **Learning Data**
([learning-data.datakanu.com](https://learning-data.datakanu.com)), à partir de la
leçon « Une tâche de bout en bout sur GitHub ».

C'est un **dépôt modèle** : vous ne travaillez pas ici, mais dans **votre copie**.
Vous y jouez tous les rôles d'une équipe : écrire la tâche, la faire, la relire,
la fusionner.

## Créer votre copie

1. Connectez-vous à GitHub.
2. Sur cette page, cliquez sur le bouton vert **Use this template**, puis sur
   **Create a new repository**.
3. **Owner :** votre nom d'utilisateur. **Repository name :** `learning-data`.
4. Choisissez **Private** (conseillé) ou **Public**, laissez **Include all branches**
   décoché, puis **Create repository**.
5. Récupérez votre copie dans le terminal Ubuntu (adresse SSH de **votre** dépôt,
   bouton **Code**, onglet **SSH**) :

   ```bash
   cd ~/projets
   git clone git@github.com:votre-nom/learning-data.git
   cd learning-data
   ```

La suite est expliquée pas à pas dans la leçon « Une tâche de bout en bout sur GitHub » du site.

## Contenu

| Fichier ou dossier | Sert à |
|---|---|
| `exercices/` | Vos fichiers d'exercices. Chaque exercice part d'un modèle `modele-*.md`. |
| `journal/` | Votre point quotidien (leçon « Les bonnes habitudes en équipe ») : un fichier par jour, copié de `journal/modele.md`. |
| `notes-equipe.md` | Notes d'une équipe imaginaire, modifiées par un « collègue » simulé (leçon « Une tâche de bout en bout sur GitHub »). |
| `RELECTURE.md` | La grille pour relire une pull request. |
| `.github/ISSUE_TEMPLATE/` | Le modèle d'issue **Exercice**. |
| `.github/pull_request_template.md` | Le modèle de description des pull requests. |
| `.gitignore` | Les fichiers que Git ne doit jamais proposer d'ajouter (dont `.env`). |

## Les règles

1. Une **issue** par tâche, assignée à vous.
2. Une **branche** par tâche, créée depuis un `main` à jour :
   `git checkout main`, `git pull`, puis `git checkout -b exercice/<numéro>-<sujet>`.
3. Une **pull request** avec `Closes #<numéro de l'issue>`, relue avec
   [`RELECTURE.md`](RELECTURE.md) avant la fusion.
4. Jamais d'envoi direct sur `main` depuis votre ordinateur, jamais de
   `git push --force`.
5. **Jamais de secret ni de donnée personnelle** : pas de mot de passe, de clé, de
   fichier `.env`, ni de nom, téléphone ou adresse de quelqu'un, même dans une copie
   privée.

## Besoin d'aide ?

Chaque leçon commence par une section « Si quelque chose ne marche pas ». Si elle ne
suffit pas, posez votre question dans les
[Discussions de ce dépôt](https://github.com/Christian-SAK/learning-data/discussions),
catégorie **Q&A** : ce que vous essayez de faire, l'erreur exacte (en texte), ce que
vous avez essayé. N'y collez jamais un mot de passe, une clé ou une donnée personnelle.

N'ouvrez pas d'issue ni de pull request **ici** : elles sont faites pour votre copie.
