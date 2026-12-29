# Compiler DEMSGEST 1.2.0

## Prérequis Windows
- Flutter stable récent (Dart 3.9 ou plus récent)
- Android Studio + Android SDK
- Visual Studio 2022 avec « Desktop development with C++ » pour le build Windows
- Git

Vérifier les installations avec `flutter doctor -v`.

## Préparer le projet
Décompresser l'archive `DEMSGEST_1.2.0_project.zip`, ouvrir le dossier `DEMSGEST`, puis exécuter une seule fois :

```powershell
scripts\\bootstrap_platforms.bat
flutter pub get
flutter test
```

## APK Android
Connecter le téléphone avec le débogage USB activé, puis :

```powershell
flutter devices
scripts\\build_android.bat
```

L'APK est copié dans `dist\\DEMSGEST.apk`.

## Windows 64 bits

```powershell
scripts\\build_windows.bat
```

Conserver tout le dossier `dist\\windows\\` : l'EXE utilise les DLL et ressources voisines.

## Synchronisation Supabase
Avant le script de build, définir les deux variables d'environnement dans PowerShell :

```powershell
$env:SUPABASE_URL = 'https://gnxhfnheoeyjxrykbugq.supabase.co'
$env:SUPABASE_PUBLISHABLE_KEY = '<CLE_PUBLISHABLE>'
```

La clé publishable se récupère dans Supabase > Project Settings > API Keys. Ne jamais utiliser la clé `service_role`.

Compiler Android et Windows l'un après l'autre sur un PC avec 8 Go de RAM.