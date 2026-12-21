# Card2Contact — Scanner de cartes de visite vers Google Contacts ou répertoire local

<p align="center"><img src="assets/img/logo-card2contact.png" alt="Logo Card2Contact" width="128" height="128"></p>

Application Android native permettant de photographier une carte de visite (**Recto** ou **Recto-Verso**), d'en extraire automatiquement les coordonnées et le **logo de l'entreprise** (utilisé comme avatar du contact), puis d'enregistrer la fiche directement dans le compte **Google Contacts** de votre choix ou dans le **répertoire local du téléphone**.

Développé par **Evolys**.

---

## Téléchargement (APK Android officiel)

- **Dernière version Android (v1.3.1)** : [**Télécharger Card2Contact-v1.3.1.apk**](https://github.com/ftiers/Card2Contact-apk/releases/download/v1.3.1/Card2Contact-v1.3.1.apk)
- **Dernière version iPhone (v1.3.1 — iOS 16+)** : [**Télécharger Card2Contact-v1.3.1.ipa**](https://github.com/ftiers/Card2Contact-apk/releases/download/v1.3.1/Card2Contact-v1.3.1.ipa)
- **Page des versions** : [Toutes les releases](https://github.com/ftiers/Card2Contact-apk/releases/latest)

### Installation sur Android (8.0+)
1. Téléchargez `Card2Contact-v1.3.1.apk` sur votre smartphone Android.
2. Ouvrez le fichier sur le téléphone et autorisez l'installation depuis cette source si Android le demande.
3. Au premier lancement, accordez les permissions **Appareil photo** et **Contacts**.

---

## Installation directe sur Apple iPhone (iOS 16+) — Sans App Store

Card2Contact existe également en **application native iOS (SwiftUI)**. Pour l'installer directement sur iPhone sans passer par l'Apple App Store :

1. **Prérequis sur l'iPhone (iOS 16 / 17 / 18)** :
   - Activez le **Mode développeur** : **Réglages → Confidentialité et sécurité → Mode développeur → Activer → Redémarrer**.
   - Après installation, approuvez le certificat : **Réglages → Général → VPN et gestion de l'appareil → Faire confiance**.
2. **Méthode 1 — Sans Mac (Windows, macOS ou Linux) avec Sideloadly** *(gratuit)* :
   - Installez **[Sideloadly](https://sideloadly.io/)**, branchez l'iPhone en USB, glissez `Card2Contact-v1.3.1.ipa`, saisissez votre Apple ID et cliquez sur **Start**.
   - *Validité : 7 jours avec un Apple ID gratuit (renouvelable automatiquement en Wi-Fi par Sideloadly) ou 1 an avec un compte Apple Developer.*
3. **Méthode 2 — Renouvellement autonome sur l'iPhone** :
   - Utilisez **[SideStore](https://sidestore.io/)** ou **[AltStore](https://altstore.io/)** pour installer l'`.ipa` depuis l'app *Fichiers* et renouveler la signature en Wi-Fi.
4. **Méthode 3 — Depuis un Mac avec Xcode** :
   - Ouvrez `Card2Contact.xcodeproj` dans Xcode, sélectionnez votre *Personal Team* (0 €) ou équipe Apple Developer dans *Signing & Capabilities* et cliquez sur **▶ Run**.
5. **Méthode 4 — Déploiement interne d'entreprise (Ad Hoc, 1 an)** :
   - Avec un compte Apple Developer (99 $/an), signez un `.ipa` **Ad Hoc** valable **1 an** pour jusqu'à 100 iPhones sans revue App Store.

---

## Nouveautés v1.3.1

- **Cartographie des sociétés & interlocuteurs** : regroupement automatique des personnes d'une même société (nom normalisé + domaine e-mail/web pro), vue **Organigramme** par service/niveau (*Direction*, *Management*, *Équipe*) et vue **Liste**, filtre *Même société 2+* et export CSV/vCard par société.
- **Découverte & Aide RGPD (build 15)** : lien de découverte *« testez l'outil »* vers Card2Contact dans les messages de suivi (Email, WhatsApp, SMS) et bouton d'information `(i)` sur *Traitement d'image & Suivi RGPD*.

## Nouveautés v1.3.0

- **Scanner QR en direct** : détection instantanée CameraX des QR codes (vCard, MeCard, URL) sans prendre de photo.
- **Pré-analyse Mode Salon en arrière-plan** : lancement de l'extraction sur toute la file d'attente pour une ouverture instantanée.
- **Mémo vocal rapide 🎙️** : dictée vocale sur la dernière carte en rafale, le contexte de rencontre et les notes (sans permission `RECORD_AUDIO`).
- **Raccourcis d'icône Android & Partage** : accès direct (*Ma vCard QR*, *Rafale Salon*, *Scanner QR*) et import d'images / `.vcf` partagés vers Card2Contact.
- **Redressement automatique de perspective (4 coins)** avant analyse OCR.
- **Filtres d'historique & suivi de relance** : filtres *Tous / À relancer / Relancés ✓* et par salon/libellé, export CSV/vCard filtré (colonne `Relancé`), relances **Email / WhatsApp / SMS** avec modèles personnalisables.

## Nouveautés v1.2.5

- **Mode Rafale « Salon »** : nouveau viseur photo continu pour enchaîner les cartes à la volée (1 face Recto ou 2 faces Recto + Verso) sans quitter l'appareil photo, puis analyser la file d'attente au calme.
- **Enregistrement dans le répertoire local du téléphone** : choisissez librement d'enregistrer vos contacts scannés dans un compte Google Contacts **ou directement dans le répertoire local du téléphone** (`Répertoire local (Téléphone)`), avec détection et fusion des doublons locaux (`Compléter` / `Remplacer`).
- **Recherche et téléchargement des mises à jour** : vérification automatique au démarrage (et à la demande depuis *Paramètres* ou *À propos*) de la disponibilité d'une nouvelle version ou d'un nouveau build, avec téléchargement via le gestionnaire système Android (*Téléchargements*).
- **Sauvegarde Cloud de « Ma vCard »** : lorsque l'option *Sauvegarde Cloud Evolys* est activée, votre propre carte de visite (`Ma vCard` + photo) est également sauvegardée et restaurée automatiquement.
- **Mode Sombre (Système par défaut)** : adaptation automatique au thème sombre ou clair du téléphone, avec choix manuel (*Système*, *Clair*, *Sombre*) dans *Paramètres*.

---

## Fonctionnalités principales

1. **Capture Recto / Recto-Verso & Retouche rapide** : viseur intégré avec cadre guide carte de visite, flash, autofocus au toucher, galerie, auto-recadrage des bords, contraste + et rotation 90°.
2. **Extraction Hybride (IA + Hors-ligne + QR Code)** :
   - **IA Google Gemini Vision** (clé API configurable dans *Paramètres* via Google AI Studio, modèle `gemini-3.5-flash-lite` par défaut) : extraction haute précision recto + verso et détection automatique du logo.
   - **OCR Local 100 % hors-ligne** (Google ML Kit embarqué) : fonctionne sans clé API ni connexion Internet, et prend automatiquement le relais en mode Hybride si Gemini est indisponible.
   - **Lecture QR Code hors-ligne** (vCard, MECARD, LinkedIn, URL) fusionnée automatiquement avec l'OCR/IA.
3. **Mode « Rafale / Salon » & Libellés Contacts** : file d'attente hors-ligne pour enchaîner les photos en salon sans attendre l'analyse, avec libellé (`GroupMembership`) et contexte de rencontre.
4. **Logo de l'entreprise en avatar du contact** : découpe automatique sur la carte (IA), recherche HD via le domaine web professionnel et outil tactile **« Recadrer le logo sur la carte »**.
5. **Enregistrement dans Google Contacts ou Répertoire local** : sélection parmi les comptes Google présents sur le téléphone ou le répertoire local du téléphone, avec gestion des doublons (**Compléter**, **Remplacer** ou **Créer un nouveau contact**).
6. **Ma carte de visite (QR Code vCard 3.0 & Partage Android)** : saisie ou import répertoire, QR Code en surimpression compatible Mode Salon et partage Android `.vcf` / `.png`.
7. **Suivi RGPD & Webhook CRM** : e-mail de suivi pré-rempli avec mention RGPD (Art. 14), recherche/ouverture LinkedIn, relance Google Agenda (J+7) et synchronisation Webhook CRM HTTPS (n8n, Make, Apps Script, etc.).
8. **Sauvegarde Cloud Evolys (Gratuit, opt-in CGU)** : sauvegarde et restauration multi-appareils par clé de récupération, avec suppression RGPD à la demande.
9. **Historique, Exports & Manuel intégré** : historique local avec recherche, ré-ouverture/renvoi vers un autre répertoire, export **CSV (UTF-8 BOM)** et **vCard 3.0 (`.vcf` avec logo)**, et écran **« À propos & Manuel d'utilisation »**.

---

## Confidentialité & RGPD

- Vos cartes, votre historique et vos paramètres restent stockés localement sur votre téléphone.
- L'application écrit directement dans votre compte Google Contacts ou dans le répertoire local du téléphone via l'API système Android.
- La sauvegarde Cloud Evolys et la synchronisation Webhook CRM sont **désactivées par défaut** (opt-in explicite).

---

## Historique des versions

- **v1.3.1 (17/12/2026)** : Cartographie des sociétés & interlocuteurs (organigramme par service/niveau, regroupement par nom + domaine pro, export par société).
- **v1.3.0 (17/12/2026)** : Scanner QR en direct, pré-analyse Mode Salon, mémo vocal 🎙️, raccourcis Android, partage vers l'app, redressement de perspective 4 coins, filtres & suivi de relance (Email / WhatsApp / SMS) + modèles personnalisables.
- **v1.2.5 (17/12/2026)** : Caméra Rafale « Mode Salon » (1 ou 2 faces), répertoire local téléphone ou Google Contacts, vérification auto des mises à jour au démarrage (via DownloadManager), sauvegarde Cloud de « Ma vCard » & Mode Sombre (Système par défaut).
- **v1.2.4 (17/12/2026)** : Ma carte de visite (saisie ou import depuis le répertoire), QR Code vCard 3.0 en surimpression sans interrompre le Mode Salon & partage natif Android (`.vcf` / `.png`).
- **v1.2.3 (16/12/2026)** : Sauvegarde Cloud Evolys gratuite (opt-in CGU), restauration multi-appareils & suppression RGPD.
- **v1.2.2 (16/12/2026)** : Écran « À propos & Manuel d'utilisation », infos développeur Evolys, date et changelog.
- **v1.2.1** : Modèle IA par défaut `gemini-3.5-flash-lite` + sélecteur rapide.
- **v1.2.0** : Lecture QR Code, Libellés Google Contacts, Mode Salon, Auto-recadrage/Contraste, Actions de suivi RGPD & Webhook CRM.
- **v1.1.0** : Détection des contacts existants (Compléter ou Remplacer la fiche).
- **v1.0.0** : Lancement initial (Recto/Verso, Gemini + ML Kit, Logo entreprise, Historique & Exports).
