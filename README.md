# ANOH FM 92.9 — applications Android et Windows

Le lecteur web ANOH FM 92.9 est embarqué dans une **WebView native** sur chaque plateforme. Le player et sa playlist sont inclus localement dans l'application : aucun serveur n'est nécessaire pour écouter la radio ni les morceaux de la playlist.

## Téléchargement

Les applications sont disponibles dans la dernière release :

**Page de la release : <https://github.com/katchaman/anoh-fm-app/releases/latest>**

| Plateforme | Téléchargement direct | Taille | Description |
|---|---|---|---|
| Android | [AnohFm-release.apk](https://github.com/katchaman/anoh-fm-app/releases/latest/download/AnohFm-release.apk) | 72,6 Mo | APK signé, prêt à installer (Android 8.0 ou plus) |
| Android (Google Play) | [AnohFm-release.aab](https://github.com/katchaman/anoh-fm-app/releases/latest/download/AnohFm-release.aab) | 71,3 Mo | Bundle signé pour le Google Play Store |
| Windows | [AnohFm-Windows-x64.zip](https://github.com/katchaman/anoh-fm-app/releases/latest/download/AnohFm-Windows-x64.zip) | 70,9 Mo | Archive portable 64 bits : décompresser puis lancer `AnohFm.exe` |
| Empreintes | [SHA256SUMS.txt](https://github.com/katchaman/anoh-fm-app/releases/latest/download/SHA256SUMS.txt) | 262 o | Sommes SHA-256 des fichiers publiés |

### Installation

- **Android** : ouvrir le lien depuis le téléphone, télécharger l'APK, autoriser l'installation depuis une source inconnue si Android le demande, puis installer. La v1.1 est signée avec la même clé que la v1.0 : elle s'installe par-dessus l'ancienne version.
- **Windows** : télécharger et décompresser l'archive, puis lancer `AnohFm.exe`. Garder `WebView2Loader.dll` et le dossier `Assets` à côté de l'exécutable. Le WebView2 Runtime (déjà inclus avec Microsoft Edge sur Windows 10/11) est requis.

Les applications pèsent environ 70 Mo depuis la v1.1, car 65 Mo d'audio (playlist de 15 morceaux) sont intégrés pour une écoute hors connexion.

Aucune permission Android superflue ; aucun traqueur ni publicité.

## Nouveautés de la v1.1 — playlist musicale

15 morceaux (environ 71 minutes) sont intégrés au player, convertis en MP3 128 kbps à partir de vidéos MP4 :

| # | Titre | Artiste |
|---|---|---|
| 1 | Amoulanga | Magic System |
| 2 | On aime ça | Espoir 2000 |
| 3 | Déception amoureuse | Les Leaders |
| 4 | Yayacé | Les Patrons |
| 5 | Sama Lolo | Les Galliets |
| 6 | Titrologues | Les Garagistes |
| 7 | Zehimagaz | Les Marabouts d'Afrique |
| 8 | Asec Kôtôkô | Les Poussins Chocs |
| 9 | On dit quoi | Petit Yodé & L'Enfant Siro |
| 10 | Maltraitance | Molière |
| 11 | Sans papiers | Les Salopards |
| 12 | Crédit | Oxygène |
| 13 | Voler n'est pas bon | Tonton Zela |
| 14 | On a secret de ça | Kamikaze du Zouglou |
| 15 | Hôpital | Dezy Champion |

- Affichage du titre, de l'artiste et du numéro du morceau en cours (« 1 / 15 »).
- Boutons précédent, lecture/pause, suivant, boucle de la liste et liste de lecture (panneau coulissant pour choisir un titre).
- Barre de progression calée sur le morceau en cours ; passage automatique au suivant ; en fin de liste, retour au premier si la boucle est active, sinon arrêt.
- Si la playlist est vide, le player conserve son mode d'origine : boucle sur `anoh-fm.m4a` avec l'animation complète.

## Caractéristiques

- Lecture en direct du flux ANOH FM 92.9 avec pochette et métadonnées.
- Interface fidèle au player web d'origine, adaptée aux écrans mobiles et aux fenêtres Windows.
- Synchronisation audio, pause/reprise complète et contrôles masqués non cliquables.
- Application Android native (Java + WebView) et application Windows native (C# WinForms + WebView2).

## Versions et compilation

### Android

- AGP **9.5.3**, Gradle **9.6.0**, `compileSdk 37`, `buildTools 36.0.0`, `minSdk 26`, `targetSdk 34`.
- Activité en **Java** (pas de dépendance Kotlin/AndroidX).
- Depuis `android/` :
  ```
  gradlew.bat assembleDebug
  ```
- L'activité charge `file:///android_asset/www/index.html` dans une WebView avec JavaScript activé et met l'audio en pause quand elle passe en arrière-plan.

### Windows

- **.NET 8** (`net8.0-windows`), WinForms, package NuGet `Microsoft.Web.WebView2` **1.0.2365.46**.
- Publication :
  ```
  dotnet publish windows/AnohFm/AnohFm.csproj -c Release -r win-x64 --self-contained false
  ```
- La fenêtre charge la page via une carte virtuelle `https://anoh.local/` pointant sur `Assets/www`.

## Signature Android

L'APK et l'AAB de release sont signés avec la clé de publication ANOH FM (RSA 2048). Empreinte SHA-256 du certificat :

```
7f:ff:e8:a4:7c:7b:67:13:55:4a:47:a0:27:ef:0a:3d:6d:28:58:91:7d:75:7a:5b:fa:fb:97:5c:68:20:18:f8
```

La keystore et ses mots de passe restent privés et ne sont pas publiés dans ce dépôt.

## Remarques

- Le bouton « Appuyer pour lancer » est nécessaire : il respecte la politique d'autoplay des WebView.
- Icône et thème Android utilisent des ressources vectorielles (aucun PNG requis).
