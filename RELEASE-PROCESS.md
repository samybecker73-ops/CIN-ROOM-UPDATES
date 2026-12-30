# Procédure de publication CINÉROOM STUDIO

## Préparer une version

1. Incrémenter la version dans le `package.json` du dépôt source privé.
2. Exécuter `TEST.cmd`.
3. Exécuter `BUILD.cmd` sur Windows x64.
4. Tester l'installateur sur un poste Windows propre et sur une installation existante.
5. Vérifier la connexion Discord, les paramètres conservés et le lancement après mise à jour.

## Publier l'installateur

1. Créer une GitHub Release dans ce dépôt public.
2. Utiliser un tag correspondant à la version, par exemple `v2.2.1`.
3. Joindre l'installateur `CINEROOM-STUDIO-Setup-2.2.1.exe`.
4. Attendre la fin du téléversement et vérifier que le fichier est téléchargeable sans authentification.
5. Calculer le SHA-256 sous Windows PowerShell :

```powershell
Get-FileHash .\CINEROOM-STUDIO-Setup-2.2.1.exe -Algorithm SHA256
```

## Mettre à jour latest.json

Conserver la structure suivante et renseigner les vraies valeurs :

```json
{
  "schemaVersion": 1,
  "product": "CINÉROOM STUDIO",
  "channel": "stable",
  "releaseState": "published",
  "version": "2.2.1",
  "publishedAt": "2027-01-15T18:00:00Z",
  "minimumSupportedVersion": "2.1.0",
  "downloadUrl": "https://github.com/samybecker73-ops/CIN-ROOM-UPDATES/releases/download/v2.2.1/CINEROOM-STUDIO-Setup-2.2.1.exe",
  "sha256": "REMPLACER_PAR_LES_64_CARACTERES_SHA256_REELS",
  "sizeBytes": 123456789,
  "notes": "Résumé réel des nouveautés de cette version.",
  "notesUrl": "https://github.com/samybecker73-ops/CIN-ROOM-UPDATES/blob/main/CHANGELOG.md"
}
```

Ne publiez jamais de valeurs fictives : l'URL, le SHA-256 et la taille doivent correspondre à l'installateur attaché à la release.

## Règles

- Publier l'asset avant de basculer le manifeste sur `published`.
- Ne jamais faire pointer l'application vers un fichier non vérifié.
- Garder le dépôt source `CIN-ROOM` privé.
- Garder ce dépôt de mises à jour public et sans secrets.
- Les mises à jour sont proposées à l'utilisateur ; elles ne s'installent pas sans confirmation.
