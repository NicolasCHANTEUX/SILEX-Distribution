# SILEX — distribution

Ce dépôt distribue les versions jouables de **Projet SILEX**. Il ne contient aucun code source.

Pour jouer : installer le **SILEX Launcher**, qui télécharge le jeu, le tient à jour et le lance.

| Élément | Rôle |
|---|---|
| `canaux/stable.json` | la version courante du canal stable, et où trouver son manifeste |
| `versions.json` | l'historique des versions et leurs notes |
| `actualites.json` | les actualités affichées par le launcher |
| Releases `jeu-v<version>` | les fichiers de chaque version : paquets, manifeste, signature |

Chaque manifeste est signé. Le launcher refuse toute version dont la signature ne correspond pas à sa clé publique.
