# CONTEXT — Card2Contact-apk

## Rôle
Dépôt de distribution des versions Android (APK) et iOS (IPA) de Card2Contact, avec README d'installation et assets (logo).

## Stack & structure
- Contenu : `README.md`, `assets/img/` (logo), releases GitHub portant les binaires APK/IPA.
- Aucun code source applicatif ici : le code vit dans `ftiers/Card2Contact`.

## Commandes
- Pas de build local : publier les binaires via les releases GitHub (`v1.3.1`, etc.).
- Vérifier les liens de téléchargement du README après chaque release.

## Points d'attention
- Dépôt lié à `Card2Contact` ; toute nouvelle version doit être publiée en release avec un tag cohérent.
- Ne pas ajouter de secrets ni de fichiers utilisateurs (contacts/cartes scannées).
