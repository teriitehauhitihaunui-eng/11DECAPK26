# HITIHAUNUI — APK Android

`index.html` est l'application complète. Le fichier `.github/workflows/apk.yml` la transforme en APK sans la modifier.

## Obtenir l'APK
1. Onglet **Actions** → « Construire l'APK HITIHAUNUI » → **Run workflow**.
2. Attendre 5 à 8 minutes (pastille verte).
3. Ouvrir l'exécution → tout en bas, **Artifacts** → **HITIHAUNUI-apk** (ZIP).
4. Extraire `app-debug.apk` et l'installer sur le téléphone.

Chaque modification de `index.html` relance la construction automatiquement.
