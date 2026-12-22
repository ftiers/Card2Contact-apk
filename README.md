# Card2Contact — Scanner de cartes de visite vers Google Contacts

Application Android native (Kotlin + Jetpack Compose) permettant de photographier une carte de visite (**Recto** ou **Recto-Verso**), d'en extraire automatiquement les coordonnées et le **logo de l'entreprise** (utilisé comme avatar du contact), puis d'enregistrer la fiche directement dans le compte **Google Contacts** de votre choix sur le téléphone.

## Téléchargement & Installation (APK prêt à installer)

- **Dernière version Android** : [**Card2Contact-v1.3.1.apk**](https://github.com/ftiers/Card2Contact-apk/releases/download/v1.3.1/Card2Contact-v1.3.1.apk) *(également disponible dans le dépôt : [`./Card2Contact-v1.3.1.apk`](./Card2Contact-v1.3.1.apk))* — Développé par **Evolys**
- **📱 iPhone / iOS (Beta Web App sans installation)** : [**Ouvrir Card2Contact sur iPhone**](https://www.evolys-co.fr/card2contact/app/) *(Dans Safari : tapez sur **Partager** puis **Sur l'écran d'accueil** pour installer l'application sur votre iPhone sans passer par l'App Store !)*
- **Version native Apple iPhone (iOS 16+) pour développeurs** : [**Card2Contact-v1.3.1.ipa**](https://github.com/ftiers/Card2Contact-apk/releases/download/v1.3.1/Card2Contact-v1.3.1.ipa) *(via Sideloadly / Xcode)*

### Installation sur Android
1. Téléchargez `Card2Contact-v1.3.1.apk` sur votre smartphone Android.
2. Ouvrez le fichier sur le téléphone et autorisez l'installation depuis cette source si Android le demande.
3. Au premier lancement, accordez les permissions **Appareil photo** et **Contacts**.

### Installation directe sur Apple iPhone (iOS 16+) — Sans App Store
Le code source natif SwiftUI est disponible dans [`./ios/`](./ios/) (avec script 1-commande [`./ios/build_ipa.sh`](./ios/build_ipa.sh) et workflow Xcode).
1. **Prérequis iPhone** : activez **Réglages → Confidentialité et sécurité → Mode développeur**, puis après installation **Réglages → Général → VPN et gestion de l'appareil → Faire confiance**.
2. **Méthode sans Mac (Windows / macOS)** : installez `Card2Contact-v1.3.1.ipa` via **[Sideloadly](https://sideloadly.io/)** (Apple ID gratuit = 7 jours renouvelables en Wi-Fi, ou compte Apple Developer = 1 an).
3. **Renouvellement autonome sur iPhone** : via **[SideStore](https://sidestore.io/)** ou **[AltStore](https://altstore.io/)**.
4. **Depuis un Mac (Xcode)** : `cd ios && xcodegen generate && open Card2Contact.xcodeproj` puis **▶ Run**.
5. **Déploiement interne 1 an (Ad Hoc)** : `.ipa` signé valable 1 an jusqu'à 100 iPhones sans revue App Store.

👉 Procédure complète pas-à-pas : [`./ios/INSTALL_IOS.md`](./ios/INSTALL_IOS.md).

---

## Nouveautés v1.3.1
- **Ergonomie photo & recadrage automatique de l'encadré** : bouton déclencheur relevé pour un accès plus confortable sur grand écran, et recadrage automatique conservant uniquement la carte dans l'encadré.
- **Import de contacts Outlook, LinkedIn & vCard (`.csv` / `.vcf`)** : importez vos exports Outlook, Google ou LinkedIn (`Connections.csv`) avec choix **Tout sélectionner** ou **sélection manuelle**, vers l'historique ou le répertoire.
- **iPhone / iOS (Web App Beta)** : Version installable en 1 clic sans App Store ni câble USB via [www.evolys-co.fr/card2contact/app/](https://www.evolys-co.fr/card2contact/app/) (*Partager → Sur l'écran d'accueil*).
- **Lien LinkedIn validé** : Possibilité de rechercher, valider et ajouter un lien LinkedIn au contact avant l'enregistrement, avec sauvegarde dans le répertoire local, vCard et Cloud Evolys.
- **Cartographie des sociétés & interlocuteurs** : regroupement automatique des personnes d'une même société (nom normalisé + domaine e-mail/web pro), vue **Organigramme** par service/niveau (*Direction*, *Management*, *Équipe*) et vue **Liste**, filtre *Même société 2+* et export CSV/vCard par société.
- **Découverte & Aide RGPD (build 15)** : lien de découverte *« testez l'outil »* vers Card2Contact dans les messages de suivi (Email, WhatsApp, SMS) et bouton d'information `(i)` sur *Traitement d'image & Suivi RGPD*.
- **Version Apple iPhone (SwiftUI)** : application native iOS 16+ dans [`./ios/`](./ios/) avec installation directe sans App Store ([guide iOS](./ios/INSTALL_IOS.md)).

## Nouveautés v1.3.0
- **Scanner QR en direct** : détection instantanée des QR codes (vCard, MeCard, URL) sans prendre de photo.
- **Pré-analyse Mode Salon en arrière-plan** : lancement de l'extraction sur toute la file d'attente pour une ouverture instantanée.
- **Mémo vocal rapide 🎙️** : dictée du contexte de rencontre, des notes de fiche ou de la dernière carte en rafale (sans permission `RECORD_AUDIO`).
- **Raccourcis d'icône Android & Partage** : accès direct à *Ma vCard*, *Rafale Salon*, *Scanner QR*, et import d'images / `.vcf` partagés vers Card2Contact.
- **Redressement automatique de perspective (4 coins)** avant OCR.
- **Suivi de relance & Filtres** : filtres par libellé / statut (`À relancer` / `Relancés ✓`), export CSV/vCard filtré, relance Email / WhatsApp / SMS avec modèles personnalisables.

## Nouveautés v1.2.5

- **Mode Rafale « Salon »** : nouveau viseur photo continu pour enchaîner les cartes à la volée (1 face Recto ou 2 faces Recto + Verso) sans quitter l'appareil photo, puis analyser la file d'attente au calme.
- **Enregistrement dans le répertoire local du téléphone** : choisissez librement d'enregistrer vos contacts scannés dans un compte Google Contacts **ou directement dans le répertoire local du téléphone** (`Répertoire local (Téléphone)`), avec détection et fusion des doublons locaux (`Compléter` / `Remplacer`).
- **Recherche et téléchargement des mises à jour** : vérification automatique au démarrage (et à la demande depuis *Paramètres* ou *À propos*) de la disponibilité d'une nouvelle version ou d'un nouveau build, avec téléchargement via le gestionnaire système Android (*Téléchargements*).
- **Sauvegarde Cloud de « Ma vCard »** : lorsque l'option *Sauvegarde Cloud Evolys* est activée, votre propre carte de visite (`Ma vCard` + photo) est également sauvegardée et restaurée automatiquement.
- **Mode Sombre (Système par défaut)** : adaptation automatique au thème sombre ou clair du téléphone, avec choix manuel (*Système*, *Clair*, *Sombre*) dans *Paramètres*.

## Nouveautés v1.2.4

- **Ma carte de visite (vCard & QR Code)** : renseignez vos propres coordonnées ou importez directement votre fiche depuis le répertoire Android (y compris la fiche profil « Moi » et sa photo).
- **Affichage QR Code non-intrusif (Mode Salon)** : affichez votre QR Code vCard 3.0 en surimpression modale haute luminosité depuis la barre supérieure, l'appareil photo ou l'écran de vérification, **sans jamais interrompre** les captures, l'analyse en arrière-plan ni la file d'attente du Mode Salon.
- **Partage natif Android** : partagez en un geste votre fiche **`.vcf`** (avec photo) ou l'image du **QR Code (`.png`)** via le menu Partager d'Android.

---

## Fonctionnalités principales

1. **Capture Recto / Recto-Verso & Retouche rapide** : viseur CameraX intégré avec cadre guide carte de visite, flash, autofocus au toucher, galerie, auto-recadrage des bords, contraste + et rotation 90°.
2. **Extraction Hybride (IA + Hors-ligne + QR Code)** :
   - **IA Google Gemini Vision** (clé API configurable dans *Paramètres* via Google AI Studio, modèle `gemini-3.5-flash-lite` par défaut) : extraction haute précision recto + verso et détection automatique du logo.
   - **OCR Local 100 % hors-ligne** (Google ML Kit embarqué) : fonctionne sans clé API ni connexion Internet, et prend automatiquement le relais en mode Hybride si Gemini est indisponible.
   - **Lecture QR Code hors-ligne** (vCard, MECARD, LinkedIn, URL) fusionnée automatiquement avec l'OCR/IA.
3. **Mode « Rafale / Salon » & Libellés Google Contacts** : file d'attente SQLite pour enchaîner les photos en salon sans attendre l'analyse, avec libellé Google (`GroupMembership`) et contexte de rencontre.
4. **Logo de l'entreprise en avatar du contact** : découpe automatique sur la carte (IA), recherche HD via le domaine web professionnel et outil tactile **« Recadrer le logo sur la carte »**.
5. **Enregistrement direct dans Google Contacts & Gestion des doublons** : sélection parmi les comptes Google (`com.google`) présents sur le téléphone sans configuration OAuth Cloud, avec choix **Compléter**, **Remplacer** ou **Créer un nouveau contact**.
6. **Ma carte de visite (QR Code vCard 3.0 & Partage Android)** : saisie ou import répertoire, QR Code en surimpression compatible Mode Salon et partage Android `.vcf` / `.png`.
7. **Suivi RGPD & Webhook CRM** : e-mail de suivi pré-rempli avec mention RGPD (Art. 14), recherche/ouverture LinkedIn, relance Google Agenda (J+7) et synchronisation Webhook CRM HTTPS (n8n, Make, Apps Script, etc.).
8. **Sauvegarde Cloud Evolys (Gratuit, opt-in CGU)** : sauvegarde et restauration multi-appareils par clé de récupération, avec suppression RGPD à la demande.
9. **Historique, Exports & Manuel intégré** : historique local SQLite avec recherche, ré-ouverture/renvoi vers un autre compte, export **CSV (UTF-8 BOM)** et **vCard 3.0 (`.vcf` avec logo)**, et écran **« À propos & Manuel d'utilisation »**.

---

## Historique des versions

- **v1.3.1 (17/12/2026)** : Cartographie des sociétés & interlocuteurs (organigramme par service/niveau, regroupement par nom + domaine pro, export par société).
- **v1.3.0 (17/12/2026)** : Scanner QR en direct, pré-analyse Mode Salon, mémo vocal 🎙️, raccourcis Android, partage vers l'app, redressement de perspective 4 coins, filtres & suivi de relance (Email / WhatsApp / SMS) + modèles personnalisables.
- **v1.2.5 (17/12/2026)** : Caméra Rafale « Mode Salon » (1 ou 2 faces), répertoire local téléphone ou Google Contacts, recherche de mises à jour via DownloadManager, sauvegarde Cloud de « Ma vCard » & Mode Sombre (Système par défaut).
- **v1.2.4 (17/12/2026)** : Ma carte de visite (saisie ou import depuis le répertoire), QR Code vCard 3.0 en surimpression sans interrompre le Mode Salon & partage natif Android (`.vcf` / `.png`).
- **v1.2.3 (16/12/2026)** : Sauvegarde Cloud Evolys gratuite (opt-in CGU), restauration multi-appareils & suppression RGPD.
- **v1.2.2 (16/12/2026)** : Écran « À propos & Manuel d'utilisation », infos développeur Evolys, date et changelog.
- **v1.2.1** : Modèle IA par défaut `gemini-3.5-flash-lite` + sélecteur rapide.
- **v1.2.0** : Lecture QR Code, Libellés Google Contacts, Mode Salon, Auto-recadrage/Contraste, Actions de suivi RGPD & Webhook CRM.
- **v1.1.0** : Détection des contacts existants (Compléter ou Remplacer la fiche).
- **v1.0.0** : Lancement initial (Recto/Verso, Gemini + ML Kit, Logo entreprise, Historique & Exports).

---

## Recompilation depuis les sources

1. Configurez `local.properties` avec le chemin de votre Android SDK (`sdk.dir=...`).
2. *(Optionnel pour un build release signé)* Créez `keystore.properties` à la racine avec `storeFile`, `storePassword`, `keyAlias` et `keyPassword` (sinon la signature `debug` est utilisée en repli).
3. Lancez :

```bash
cd /home/francois/Projets/card2contact
export JAVA_HOME=/home/francois/.cache/android-toolchain/jdk-17
export ANDROID_HOME=/home/francois/.cache/android-toolchain/android-sdk
./gradlew testDebugUnitTest assembleRelease
```
