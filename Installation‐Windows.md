# Installer Nova sous Windows

## Prérequis

Nova a besoin de `Node.js 22` ou plus récent. Télécharge Node.js sur [nodejs.org](https://nodejs.org/), puis vérifie la version avec `node --version`.

## Installer

1. Télécharge le dépôt avec **Code → Download ZIP**, puis décompresse-le, ou clone-le avec Git.
2. Ouvre le dossier Nova et double-clique sur `Installer Nova.exe` ou `Installer Nova.cmd`.
3. Suis les étapes de l’assistant pour choisir l’emplacement et les options.
4. Ferme les terminaux déjà ouverts et ouvre-en un nouveau.
5. Essaie ces commandes :

```powershell
nova --version
nova examples bonjour
```

L’installateur ajoute Nova au PATH du compte Windows courant; il ne demande pas les droits administrateur. Node.js doit être installé séparément.

## Menu de lancement

Double-clique sur `Lancer Nova.cmd` pour ouvrir le menu des exemples, des commandes et du shell.

## Désinstaller

Dans Paramètres Windows → Applications, sélectionne Nova et lance la désinstallation. Tu peux aussi exécuter `Desinstaller Nova.cmd` dans son dossier d’installation.

Voir aussi [Dépannage](Depannage).