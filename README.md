# Yuzu pour Android

Yuzu Android est le client mobile de [Yuzu](https://github.com/SouSouleBarbu/Yuzu), une application de listes de courses à auto-héberger. Ouvrez une liste en ligne une première fois pour pouvoir la modifier hors connexion. Quand le réseau revient, l’application envoie les modifications à votre serveur, même en arrière-plan.

## Aperçu

Ces captures du projet Yuzu montrent l’interface web utilisée dans le client Android.

| Liste en mode clair | Liste en mode sombre | Suggestions de produits |
| --- | --- | --- |
| <img src="screenshots/yuzu-mobile-light.png" alt="Liste de courses Yuzu en mode clair" width="230"> | <img src="screenshots/yuzu-mobile.png" alt="Liste de courses Yuzu en mode sombre" width="230"> | <img src="screenshots/yuzu-mobile-history.png" alt="Ajout d’un produit avec les suggestions de l’historique" width="230"> |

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

Le code du client Android sur la branche principale est publié sous [GNU GPL v3](LICENSE). Le tag `v1.0.8` a été publié sous MIT. Les bibliothèques et outils inclus sont documentés dans les [mentions des composants tiers](THIRD_PARTY_NOTICES.md).
