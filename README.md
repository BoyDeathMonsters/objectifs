# Objectifs 2026/27

Application de suivi d'habitudes, installable sur téléphone. Elle lit et écrit dans un Google Sheet personnel via un script Google. Aucune donnée n'est stockée dans ce dépôt.

App : https://boydeathmonsters.github.io/objectifs/

## Installation

### 1. Créer le script Google (sur ordinateur)

1. Ouvre le Google Sheet, puis **Extensions > Apps Script**.
2. Remplace tout le contenu par celui de `apps-script/Code.gs` (fichier local, jamais envoyé sur GitHub), puis enregistre.
3. Clique sur **Déployer > Nouveau déploiement**, roue dentée, **Application Web**.
4. Choisis **Exécuter en tant que : Moi** et **Qui peut accéder : Tout le monde**, puis **Déployer**.
5. Autorise l'accès. Si Google affiche « application non validée » : **Paramètres avancés**, puis **Accéder au projet**.
6. Copie l'URL qui finit par `/exec`, et ajoute juste après le contenu de `apps-script/MA-CLE.txt`.

Le lien final a cette forme : `https://script.google.com/macros/s/…/exec?key=…`

Envoie-le sur ton téléphone par un canal privé, par exemple une note ou un message à toi-même.

### 2. Installer l'app (sur téléphone)

- **iPhone :** ouvre l'adresse de l'app dans Safari, **Partager > Sur l'écran d'accueil**.
- **Android :** ouvre l'adresse dans Chrome, menu **⋮ > Installer l'application** ou **Ajouter à l'écran d'accueil**.

### 3. Connecter le Sheet

Ouvre l'app depuis son icône, colle le lien, puis **Connecter**.

## En cas de problème

- **« Impossible de joindre ton script Google » :** vérifie que le déploiement donne accès à « Tout le monde ». Si ton compte Google est celui d'une école ou d'une entreprise, cette option peut être bloquée : fais une copie du Sheet sur un compte Google personnel et recommence.
- **Tu modifies `Code.gs` :** **Déployer > Gérer les déploiements**, crayon, **Version : Nouvelle version**. L'URL reste la même.
- **Le lien a fuité :** change la valeur de `KEY` dans le script, publie une nouvelle version, puis mets le nouveau lien dans l'app avec **Objectifs > Changer le lien du script Google**.
