# جدول التحدي – APK Android

## Obtenir l'APK sans Android Studio (le plus simple)

1. Créez un compte gratuit sur https://github.com et un nouveau dépôt (Repository).
2. Envoyez-y tout le contenu de ce dossier (bouton « Add file » → « Upload files »).
   Le dossier caché `.github` doit être inclus.
3. Ouvrez l'onglet **Actions** : la compilation démarre toute seule (3 à 6 minutes).
4. Une fois terminée (✔ vert), ouvrez l'exécution et téléchargez **tahadi-apk** dans « Artifacts ».
5. Dézippez : vous obtenez `app-debug.apk`. Envoyez-le sur le téléphone et installez-le
   (autorisez « Sources inconnues » si Android le demande).

## Avec Android Studio (option)

```
npm install
npx cap add android
npx cap sync android
npx cap open android
```
Puis Build → Build APK(s).

## Modifier l'application
Le code est dans `www/index.html`. Après modification, relancez la compilation.

## Remarques
- L'APK « debug » s'installe sur tous les Android, mais ne peut pas être publié sur le Play Store.
  Pour le Play Store il faut un APK/AAB signé (compte développeur Google, 25 $).
- L'icône est celle par défaut de Capacitor ; elle peut être remplacée dans
  `android/app/src/main/res/mipmap-*` après `npx cap add android`.
