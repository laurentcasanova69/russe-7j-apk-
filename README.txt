# Russe 7J : Sens & Son

Projet web Capacitor fourni avec les 7 leçons, l'audio russe/français et le mode d'écoute continue.

## Fichiers
- `package.json` : dépendances et commandes.
- `capacitor.config.json` : configuration de l'application.
- `www/index.html` : application et contenu des leçons.

## Création du projet Android
Prérequis : ordinateur avec Node.js (version LTS), Android Studio et le SDK Android installés.

Dans un terminal ouvert dans ce dossier, exécuter :

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```

Dans Android Studio : attendre la synchronisation Gradle, puis choisir **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
L'APK de débogage sera généralement créé dans `android/app/build/outputs/apk/debug/app-debug.apk`.

## Audio
Le projet utilise `@capacitor-community/text-to-speech` sur Android et conserve un repli vers Web Speech API.
La voix russe/française disponible dépend des voix installées sur le téléphone Android et de ses paramètres de synthèse vocale.
