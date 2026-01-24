# DésDéchets

Une application mobile Flutter pour la gestion des déchets et la sensibilisation à l'environnement. L'application permet aux utilisateurs de suivre les collectes de déchets, de consulter un calendrier, une carte interactive, des conseils environnementaux et une fonctionnalité de communauté.

## Fonctionnalités

- Authentification Firebase
- Calendrier des collectes de déchets
- Carte interactive avec Google Maps
- Conseils environnementaux
- Profil utilisateur personnalisable
- Section communauté
- Système de badges et de progression
- Intégration avec Firestore pour le stockage des données
- Stockage d'images avec Firebase Storage

## Prérequis

Avant de commencer, assurez-vous d'avoir installé sur votre machine :

- [Flutter SDK](https://docs.flutter.dev/get-started/install) (version 3.0 ou supérieure)
- [Android Studio](https://developer.android.com/studio) ou [Xcode](https://developer.apple.com/xcode/) selon la plateforme ciblée
- [Git](https://git-scm.com/)
- Un compte Firebase avec un projet configuré

## Installation

### 1. Cloner le dépôt

```bash
git clone <URL_DU_DEPOT>
cd projetfinal
```

### 2. Installer les dépendances

```bash
flutter pub get
```

### 3. Configurer Firebase

L'application utilise Firebase pour l'authentification, le stockage et la base de données. Vous devez configurer Firebase dans votre projet :

1. Créez un projet Firebase sur [Firebase Console](https://console.firebase.google.com/)
2. Ajoutez une application Flutter à votre projet Firebase
3. Suivez les instructions pour télécharger le fichier `firebase_options.dart`
4. Remplacez le fichier existant dans le répertoire `lib/` par le nouveau fichier téléchargé

Assurez-vous d'activer les services suivants dans Firebase Console :
- Authentication (avec les méthodes souhaitées)
- Firestore Database
- Storage

### 4. Configuration des ressources locales

L'application utilise des ressources locales qui doivent être présentes :

1. Créez un dossier `assets/images/` dans le répertoire racine du projet
2. Ajoutez les images suivantes :
   - `logo.png` - Logo de l'application (utilisé dans le splash screen et la barre d'applications)
   - `default_avatar.png` - Image d'avatar par défaut

### 5. Configuration des API externes

L'application utilise Google Maps, vous devrez donc obtenir une clé API Google Maps :

1. Allez sur [Google Cloud Console](https://console.cloud.google.com/)
2. Créez un projet ou sélectionnez un projet existant
3. Activez l'API Google Maps SDK for Android/iOS
4. Créez une clé API
5. Ajoutez la clé API à votre application Flutter

Pour Android : ajoutez la clé dans `android/app/src/main/AndroidManifest.xml`
Pour iOS : ajoutez la clé dans `ios/Runner/AppDelegate.swift` ou `ios/Runner/AppDelegate.m`

## Exécution de l'application

### Développement

Pour exécuter l'application en mode développement :

```bash
flutter run
```

Pour spécifier une plateforme spécifique :

```bash
# Android
flutter run -d android

# iOS
flutter run -d ios
```

### Compilation

Pour compiler l'application pour une plateforme spécifique :

```bash
# Android
flutter build apk --release

# iOS
flutter build ios --release
```

## Structure du projet

```
lib/
├── data/           # Classes pour la gestion des données
├── ecrans/         # Écrans de l'application
│   ├── calendar_screen.dart
│   ├── collection_points_screen.dart
│   ├── community_screen.dart
│   ├── home_screen.dart
│   ├── index.dart
│   ├── map_screen.dart
│   ├── profile_screen.dart
│   ├── recycling_tips_screen.dart
│   ├── splash_screen.dart
│   └── tips_screen.dart
├── models/         # Modèles de données
│   └── utilisateur.dart
├── providers/      # Providers pour la gestion d'état
│   ├── index.dart
│   └── user_provider.dart
├── service/        # Services (Firebase, etc.)
│   └── firebase_service.dart
├── firebase_options.dart  # Options de configuration Firebase
└── main.dart       # Point d'entrée de l'application
```

## Dépendances principales

- firebase_core: Gestion de l'initialisation Firebase
- firebase_auth: Authentification utilisateur
- cloud_firestore: Base de données Firestore
- google_maps_flutter: Carte interactive
- provider: Gestion d'état
- image_picker: Sélection d'images
- table_calendar: Affichage du calendrier
- firebase_storage: Stockage d'images
- sqflite: Base de données locale SQLite
- logging: Journalisation des événements

## Architecture

L'application suit une architecture basée sur les principes suivants :

- **State Management**: Utilisation de Provider pour la gestion d'état
- **Architecture orientée écrans**: Chaque fonctionnalité est organisée dans son propre fichier d'écran
- **Modèles de données**: Les objets métiers sont définis dans le répertoire `models/`
- **Services**: Les intégrations tierces comme Firebase sont encapsulées dans des services

## Écrans de l'application

- **Splash Screen**: Écran d'accueil initial avec logo et animation de chargement
- **Home Screen**: Écran principal avec une grille d'options pour naviguer dans l'application
- **Calendar Screen**: Calendrier des événements liés à la gestion des déchets
- **Map Screen**: Carte interactive pour localiser les points de collecte
- **Tips Screen**: Conseils pour le recyclage et la gestion des déchets
- **Profile Screen**: Profil utilisateur avec statistiques et badges
- **Community Screen**: Section pour interagir avec la communauté

## Modèle utilisateur

L'application gère un modèle utilisateur complet avec :
- Informations personnelles (nom, email, ville, pays)
- Statistiques de tri des déchets
- Répartition des déchets triés
- Badges obtenus
- Historique de progression mensuelle
- Historique des badges obtenus

## Contribution

1. Fork le projet
2. Créez une branche pour votre fonctionnalité (`git checkout -b feature/NouvelleFonctionnalite`)
3. Committez vos changements (`git commit -m 'Ajouter une nouvelle fonctionnalité'`)
4. Poussez vers la branche (`git push origin feature/NouvelleFonctionnalite`)
5. Ouvrez une Pull Request

## Licence

Ce projet est sous licence MIT - voir le fichier [LICENSE](LICENSE) pour plus de détails.

## Support

Si vous rencontrez des problèmes avec l'installation ou l'exécution de l'application, veuillez ouvrir un ticket dans la section Issues du dépôt.