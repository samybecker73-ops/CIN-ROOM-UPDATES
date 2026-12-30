# CINÉROOM STUDIO — Canal public de mises à jour

Ce dépôt publie uniquement les métadonnées publiques des mises à jour et les installateurs Windows officiels de CINÉROOM STUDIO.

- Dépôt source privé : [CIN-ROOM](https://github.com/samybecker73-ops/CIN-ROOM)
- Manifeste utilisé par l'application : [latest.json](./latest.json)
- Notes de version : [CHANGELOG.md](./CHANGELOG.md)
- Procédure de publication : [RELEASE-PROCESS.md](./RELEASE-PROCESS.md)

## Fonctionnement

CINÉROOM lit le manifeste public depuis :

`https://raw.githubusercontent.com/samybecker73-ops/CIN-ROOM-UPDATES/main/latest.json`

L'application n'embarque aucun token GitHub. Les futures versions sont attachées à des GitHub Releases publiques. Avant de proposer l'installation, CINÉROOM vérifie le lien GitHub Release et la somme SHA-256 du fichier téléchargé.

## État initial

Le canal est initialisé, mais la première version téléchargeable n'est pas encore publiée. Le manifeste reste en état `pending` tant qu'un installateur Windows n'a pas été compilé, testé et joint à une publication GitHub. Ne passez pas le manifeste à `published` avant que l'asset soit accessible publiquement.

## Sécurité

Ne jamais déposer ici de Bot Token Discord, clé privée, secret GitHub ou fichier de configuration utilisateur. Ce dépôt est public.
