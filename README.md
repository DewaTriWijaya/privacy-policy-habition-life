# Habition Life - Native Android Application

**Habition Life** adalah aplikasi Android Native berbasis Kotlin dan Jetpack Compose. Project ini dilengkapi dengan CI/CD Pipeline otomatis menggunakan **GitHub Actions**, **Gradle**, **Firebase CLI**, dan **Google Play Console**.

---

## 🛠 Tech Stack & Architecture

- **Language**: Kotlin 2.4.21
- **UI Framework**: Jetpack Compose (Material 3)
- **Architecture**: MVVM / Clean Architecture
- **Dependency Injection**: Hilt (Dagger)
- **Local Storage**: Room & DataStore Preferences
- **Networking**: Retrofit & OkHttp
- **Firebase**: App Distribution, Crashlytics, Analytics, Authentication, Realtime Database
- **Build System**: Gradle 9.6.0 (Kotlin DSL `build.gradle.kts`)
- **Target SDK**: 37 | **Min SDK**: 24

---

## 🚀 CI/CD Pipeline & Environments

Aplikasi mendukung 3 environment utama via Gradle Product Flavors:

| Environment | Product Flavor | Application ID | Distribution | Pipeline Workflow |
|---|---|---|---|---|
| **Development** | `dev` | `com.dewatriwijaya.habitionlife.dev` | Firebase App Distribution (`dev-testers`) | `.github/workflows/firebase-dev.yml` |
| **Staging** | `staging` | `com.dewatriwijaya.habitionlife.staging` | Firebase App Distribution (`qa-testers`) | `.github/workflows/firebase-staging.yml` |
| **Production** | `prod` | `com.dewatriwijaya.habitionlife` | Google Play Console (Internal & Production) | `.github/workflows/playstore-release.yml` |

---

## 💻 Local Development & Build Commands

### Clean Project
```bash
./gradlew clean
```

### Run Unit Tests
```bash
./gradlew test
```

### Run Android Lint
```bash
./gradlew lint
```

### Build APKs & Bundles
```bash
# Development Debug APK
./gradlew assembleDevDebug

# Staging Release APK
./gradlew assembleStagingRelease

# Production Release AAB
./gradlew bundleProdRelease
```

---

## 📚 Complete Documentation & User Guide

- 📘 [User Guide & Aplikasi Documentation](USER_GUIDE.md) - Panduan lengkap pengoperasian seluruh fitur aplikasi Habition Life untuk pengguna.

Seluruh dokumentasi teknis CI/CD dan pengoperasian dapat ditemukan pada direktori `docs/`:

- 📐 [CI/CD Architecture](docs/CICD_ARCHITECTURE.md) - Arsitektur workflow, diagram Mermaid, dan git branching strategy.
- 🚀 [Release Guide](docs/RELEASE_GUIDE.md) - Panduan pembuatan tag rilis dan deployment ke Firebase & Google Play.
- 🔥 [Firebase Setup](docs/FIREBASE_SETUP.md) - Konfigurasi Firebase Console, `google-services.json`, Crashlytics, dan Service Accounts.
- 🔐 [GitHub Secrets Guide](docs/GITHUB_SECRETS.md) - Daftar dan cara konfigurasi seluruh GitHub Secrets.
- 🔑 [Signing & Security Guide](docs/SIGNING_GUIDE.md) - Panduan Keystore management, Base64 encoding, dan security policy.
- 🛠 [Troubleshooting Guide](docs/TROUBLESHOOTING.md) - Panduan penanganan kendala CI/CD dan solusi error build.

---

## 📄 License

Copyright © 2026 Habition Life. All rights reserved.
