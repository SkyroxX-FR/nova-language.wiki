# Commandes Nova

Cette page rassemble les commandes utiles au quotidien. La [référence complète des commandes, fonctions et modules](https://github.com/SkyroxX-FR/nova-language/blob/main/docs/COMMANDES.md) donne toutes les signatures. Depuis un terminal, `nova commands` affiche le guide; `nova commands texte` recherche un terme.

## Terminal

| Commande | Utilisation |
| --- | --- |
| `nova fichier.nova` | Exécuter un programme. |
| `nova run fichier.nova -- arg1 arg2` | Exécuter un programme et lui passer des arguments. |
| `nova -c "print(2 + 2)"` | Exécuter du code directement. |
| `nova -m nom_du_paquet` | Lancer le fichier principal d’un paquet local. |
| `nova` ou `nova repl` | Ouvrir le REPL interactif. |
| `nova shell` | Ouvrir le REPL avec navigation de dossiers. |
| `nova check fichier.nova` | Repérer les erreurs détectables avant l’exécution. |
| `nova fmt fichier.nova` | Formater un fichier; ajoute `--check` pour vérifier sans modifier. |
| `nova doc fichier.nova` | Afficher les fonctions et variables documentées. |
| `nova init dossier` | Créer un projet de départ. |
| `nova examples` | Lister les exemples inclus. |
| `nova examples bonjour` | Lancer un exemple fourni avec Nova. |
| `nova commands [mot]` | Afficher ou rechercher dans le guide des commandes. |
| `nova --help` et `nova --version` | Afficher l’aide ou la version. |

## Dossiers

| Commande | Utilisation |
| --- | --- |
| `nova pwd` | Afficher le dossier courant du terminal. |
| `nova ls [dossier]` | Lister un dossier. |
| `nova tree [dossier] --depth 2` | Afficher une arborescence. |
| `nova cd dossier` | Ouvrir le shell Nova dans ce dossier. |

Ces commandes de navigation changent le dossier du processus Nova. Elles ne changent pas celui du PowerShell ou de CMD parent.

## Paquets locaux et compilation

| Commande | Utilisation |
| --- | --- |
| `nova pkg init` | Créer la configuration des paquets locaux. |
| `nova pkg add nom chemin` | Déclarer un paquet local. |
| `nova pkg remove nom` | Retirer un paquet local. |
| `nova pkg list` | Afficher les paquets déclarés. |
| `nova pkg install` | Vérifier les dépendances locales et écrire le fichier de verrouillage. |
| `nova build fichier.nova` | Compiler en C++17 le sous-ensemble pris en charge. |
| `nova emit-cpp fichier.nova` | Générer le C++ sans lancer de compilateur. |

Le gestionnaire actuel utilise des paquets locaux, sans registre en ligne. `nova build` demande un compilateur C++17.

## Commandes de Nova shell

- `:pwd`, `:ls`, `:tree` : consulter les dossiers.
- `:cd dossier`, `:cd ..`, `:cd -`, `:up [n]`, `:back` : naviguer.
- `:mkdir dossier` : créer un dossier.
- `:commands` : afficher la référence complète.
- `:clear` : effacer l’écran.
- `:q` : quitter le shell.

## Fonctions dans un programme

Les fonctions intégrées courantes incluent `print`, `input`, `len`, `str`, `range`, `map`, `filter`, `reduce`, `sum`, `min`, `max`, `readText`, `writeText`, `pwd`, `ls`, `tree` et `parallelMap`.

Pour toutes les fonctions, méthodes et modules, consulte la [référence exhaustive](https://github.com/SkyroxX-FR/nova-language/blob/main/docs/COMMANDES.md).