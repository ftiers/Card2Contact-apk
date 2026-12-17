# Card2Contact — Scanner de cartes de visite vers Google Contacts

Application Android native permettant de photographier une carte de visite (**Recto** ou **Recto-Verso**), d'en extraire automatiquement les coordonnées et le **logo de l'entreprise** (utilisé comme avatar du contact), puis d'enregistrer la fiche directement dans le compte **Google Contacts** de votre choix sur le téléphone.

Développé par **Evolys**.

---

## Téléchargement (APK Android officiel)

- **Dernière version (v1.2.4)** : [**Télécharger Card2Contact-v1.2.4.apk**](https://github.com/ftiers/Card2Contact-apk/releases/download/v1.2.4/Card2Contact-v1.2.4.apk)
- **Page des versions** : [Toutes les releases](https://github.com/ftiers/Card2Contact-apk/releases/latest)

### Installation sur Android (8.0+)
1. Téléchargez `Card2Contact-v1.2.4.apk` sur votre smartphone Android.
2. Ouvrez le fichier sur le téléphone et autorisez l'installation depuis cette source si Android le demande.
3. Au premier lancement, accordez les permissions **Appareil photo** et **Contacts**.

---

## Nouveautés v1.2.4

- **Ma carte de visite (vCard & QR Code)** : renseignez vos propres coordonnées ou importez directement votre fiche depuis le répertoire Android (y compris la fiche profil « Moi » et sa photo).
- **QR Code en surimpression compatible Mode Salon** : affichez votre QR Code vCard 3.0 haute luminosité depuis la barre supérieure, l'appareil photo ou l'écran de vérification, **sans jamais interrompre** les captures, l'analyse en arrière-plan ni la file d'attente du Mode Salon.
- **Partage natif Android** : partagez en un geste votre fiche **`.vcf`** (avec photo) ou l'image du **QR Code (`.png`)** via le menu Partager d'Android.

---

## Fonctionnalités principales

1. **Capture Recto / Recto-Verso & Retouche rapide** : viseur intégré avec cadre guide carte de visite, flash, autofocus au toucher, galerie, auto-recadrage des bords, contraste + et rotation 90°.
2. **Extraction Hybride (IA + Hors-ligne + QR Code)** :
   - **IA Google Gemini Vision** (clé API configurable dans *Paramètres* via Google AI Studio, modèle `gemini-3.5-flash-lite` par défaut) : extraction haute précision recto + verso et détection automatique du logo.
   - **OCR Local 100 % hors-ligne** (Google ML Kit embarqué) : fonctionne sans clé API ni connexion Internet, et prend automatiquement le relais en mode Hybride si Gemini est indisponible.
   - **Lecture QR Code hors-ligne** (vCard, MECARD, LinkedIn, URL) fusionnée automatiquement avec l'OCR/IA.
3. **Mode « Rafale / Salon » & Libellés Google Contacts** : file d'attente hors-ligne pour enchaîner les photos en salon sans attendre l'analyse, avec libellé Google (`GroupMembership`) et contexte de rencontre.
4. **Logo de l'entreprise en avatar du contact** : découpe automatique sur la carte (IA), recherche HD via le domaine web professionnel et outil tactile **« Recadrer le logo sur la carte »**.
5. **Enregistrement direct dans Google Contacts & Gestion des doublons** : sélection parmi les comptes Google présents sur le téléphone sans configuration OAuth Cloud, avec choix **Compléter**, **Remplacer** ou **Créer un nouveau contact**.
6. **Ma carte de visite (QR Code vCard 3.0 & Partage Android)** : saisie ou import répertoire, QR Code en surimpression compatible Mode Salon et partage Android `.vcf` / `.png`.
7. **Suivi RGPD & Webhook CRM** : e-mail de suivi pré-rempli avec mention RGPD (Art. 14), recherche/ouverture LinkedIn, relance Google Agenda (J+7) et synchronisation Webhook CRM HTTPS (n8n, Make, Apps Script, etc.).
8. **Sauvegarde Cloud Evolys (Gratuit, opt-in CGU)** : sauvegarde et restauration multi-appareils par clé de récupération, avec suppression RGPD à la demande.
9. **Historique, Exports & Manuel intégré** : historique local avec recherche, ré-ouverture/renvoi vers un autre compte, export **CSV (UTF-8 BOM)** et **vCard 3.0 (`.vcf` avec logo)**, et écran **« À propos & Manuel d'utilisation »**.

---

## Confidentialité & RGPD

- Vos cartes, votre historique et vos paramètres restent stockés localement sur votre téléphone.
- L'application écrit directement dans votre compte Google Contacts via l'API système Android.
- La sauvegarde Cloud Evolys et la synchronisation Webhook CRM sont **désactivées par défaut** (opt-in explicite).

---

## Historique des versions

- **v1.2.4 (17/12/2026)** : Ma carte de visite (saisie ou import depuis le répertoire), QR Code vCard 3.0 en surimpression sans interrompre le Mode Salon & partage natif Android (`.vcf` / `.png`).
- **v1.2.3 (16/12/2026)** : Sauvegarde Cloud Evolys gratuite (opt-in CGU), restauration multi-appareils & suppression RGPD.
- **v1.2.2 (16/12/2026)** : Écran « À propos & Manuel d'utilisation », infos développeur Evolys, date et changelog.
- **v1.2.1** : Modèle IA par défaut `gemini-3.5-flash-lite` + sélecteur rapide.
- **v1.2.0** : Lecture QR Code, Libellés Google Contacts, Mode Salon, Auto-recadrage/Contraste, Actions de suivi RGPD & Webhook CRM.
- **v1.1.0** : Détection des contacts existants (Compléter ou Remplacer la fiche).
- **v1.0.0** : Lancement initial (Recto/Verso, Gemini + ML Kit, Logo entreprise, Historique & Exports).
