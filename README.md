# Yuzu pour Android

Yuzu Android affiche vos listes de courses depuis votre serveur Yuzu. Après une première ouverture en ligne, vous pouvez modifier vos listes hors connexion. WorkManager envoie les modifications quand le réseau revient, même lorsque l’application est en arrière-plan.

## Installation

1. Déployez un [serveur Yuzu compatible](https://github.com/SouSouleBarbu/Yuzu/releases/tag/v1.0.6). La synchronisation Android nécessite le serveur Yuzu 1.0.6 ou une version ultérieure qui prend en charge le même protocole.
2. Installez l’APK de la [dernière version stable](https://github.com/SouSouleBarbu/Yuzu-Android/releases/latest) sur un téléphone sous Android 8 ou ultérieur avec Android System WebView à jour.
3. Ouvrez Yuzu, saisissez l’adresse HTTPS de votre serveur et connectez-vous. Ouvrez une liste en ligne pour préparer l’accès hors connexion.

Android décide du moment d’exécution des tâches d’arrière-plan. Après un arrêt forcé, ouvrez de nouveau l’application pour reprendre les envois. Si votre session a expiré, reconnectez-vous au même compte et au même espace.

## Compilation

Ouvrez ce dépôt à sa racine dans Android Studio, ou utilisez le wrapper Gradle avec un JDK 17 et le SDK Android 36. Le tag `v1.0.8` correspond à la version publiée avec le SDK Android 35.

```sh
./gradlew :app:assembleDebug :app:testDebugUnitTest
```

Sous Windows, utilisez `gradlew.bat` à la place de `./gradlew`. L’APK de test est généré dans `app/build/outputs/apk/debug/`.

## Test de la synchronisation

1. Ouvrez une liste en ligne sur Android et dans le navigateur d’un autre appareil.
2. Activez le mode avion sur le téléphone. Ajoutez un produit et cochez un produit existant.
3. Quittez Yuzu normalement, rétablissez le réseau puis verrouillez le téléphone.
4. Vérifiez sur l’autre appareil que le nouveau produit apparaît une seule fois et que le produit coché a le bon état.

## Licence

Le client Android est publié sous [licence MIT](LICENSE). Consultez les [mentions des composants tiers](THIRD_PARTY_NOTICES.md).
