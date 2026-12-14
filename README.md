# scoop-bucket

Bucket Scoop personnel, pensé pour être piloté depuis UniGetUI.

| Paquet | Source | Mise à jour |
|---|---|---|
| `system-bridge` | [timmo001/system-bridge](https://github.com/timmo001/system-bridge) (zip Windows) | Action toutes les 6 h |

## Ajouter le bucket

```powershell
scoop bucket add mooky https://github.com/mooky31/scoop-bucket
scoop install mooky/system-bridge
```

Dans UniGetUI : **Paramètres → Gestionnaires de paquets → Scoop → Buckets**, ajouter `mooky` avec l'URL ci-dessus.

## Comment le manifeste est mis à jour

Le workflow `.github/workflows/update-system-bridge.yml` :

1. lit la dernière release stable de `timmo001/system-bridge` ;
2. télécharge `system-bridge-<version>-windows-x86_64.zip` ;
3. vérifie que son SHA-256 correspond au digest enregistré par GitHub à l'upload ;
4. vérifie l'attestation de provenance (Sigstore) : le zip doit avoir été construit par
   `.github/workflows/build-and-package-application.yml` du dépôt amont, à partir du tag de
   la release, sur un runner hébergé par GitHub ;
5. seulement alors, met à jour `version`, `url` et `hash`, puis commite.

Si une vérification échoue, le workflow échoue et le manifeste ne bouge pas.

## Réglages UniGetUI pour System Bridge (obligatoire)

Scoop refuse de mettre à jour un paquet dont un processus tourne encore, et ce contrôle
a lieu avant les hooks du manifeste. Dans UniGetUI, sur le paquet → **Options
d'installation** → processus à fermer avant l'opération :

- `system-bridge.exe`
- `NowPlaying.exe`

Le hook `post_install` relance `system-bridge backend` après chaque installation ou mise à jour.

## Notes System Bridge

- Binaires non signés, régulièrement signalés par Defender (faux positif connu, cf. issues
  amont). Prévoir une exclusion sur `%USERPROFILE%\scoop\apps\system-bridge` (et
  `%USERPROFILE%\scoop\cache` si le zip est mis en quarantaine au téléchargement).
- Réglages et token dans `%LOCALAPPDATA%\system-bridge\v5\` : conservés entre versions.
- Démarrage auto : l'activer depuis les réglages de System Bridge lancé via le raccourci
  du menu Démarrer, pour que le raccourci de démarrage pointe vers `...\current\`.
