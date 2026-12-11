RUSSE 7J – COMPILATION AUTOMATIQUE DE L'APK

Le projet est prêt pour une compilation par GitHub Actions. Aucun ordinateur ni Android Studio n'est nécessaire, mais il faut un compte GitHub gratuit et suivre les étapes ci-dessous depuis le téléphone.

1. Ouvrir https://github.com et créer un compte ou se connecter.
2. Créer un nouveau dépôt (New repository), le nommer russe-7j, choisir Public ou Private, puis Create repository.
3. Dans le dépôt, choisir Add file > Upload files.
4. Décompresser ce ZIP sur le téléphone, puis téléverser TOUS les fichiers et dossiers qu'il contient à la racine du dépôt. Important : le dossier caché .github doit aussi être téléversé. Si le navigateur ne permet pas de sélectionner les dossiers, utiliser la version ordinateur du site GitHub dans Chrome.
5. Valider avec Commit changes.
6. Ouvrir l'onglet Actions du dépôt. Le workflow « Construire APK Android » démarre automatiquement après le commit. Sinon, ouvrir ce workflow et appuyer sur Run workflow.
7. Attendre la fin avec une coche verte. Ouvrir l'exécution terminée, descendre à Artifacts et toucher Russe-7J-APK pour télécharger le fichier ZIP contenant app-debug.apk.
8. Dans Fichiers > Téléchargements, extraire le ZIP, toucher app-debug.apk et autoriser l'installation depuis cette source si Android le demande.

C'est un APK de débogage installable pour usage personnel, non signé pour publication sur le Play Store. GitHub compile le projet ; ce ZIP ne contient pas encore l'APK.
