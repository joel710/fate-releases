# Fate Desktop — installeurs publics

Ce dépôt ne contient pas le code de Fate : il sert uniquement à rendre les
installeurs de **Fate Desktop** téléchargeables par tout le monde. Le dépôt
source reste privé, donc ses assets de release ne sont pas accessibles depuis
un navigateur.

Chaque version publiée apparaît dans [Releases](https://github.com/joel710/fate-releases/releases).

## Linux

| Fichier | Installation |
| --- | --- |
| `Fate-<version>-amd64.deb` | Debian, Ubuntu, Mint : `apt install ./Fate-<version>-amd64.deb` (avec les droits d'administration) |
| `Fate-<version>.AppImage` | Toutes distributions : `chmod +x Fate-<version>.AppImage && ./Fate-<version>.AppImage` |

L'application embarque le navigateur intégré, le serveur local, FateCode et
l'espace web : rien d'autre à installer.

## Mises à jour

Une installation faite depuis ce dépôt se met à jour toute seule : Fate Desktop
interroge Fate Cloud, qui relaie ensuite les nouvelles versions.
