# 📱 Bijouterie Dramane.H Touré — Guide d'installation PWA

## Fichiers à mettre en ligne ensemble
- `index.html` (le fichier principal renommé)
- `manifest.json`
- `sw.js`
- `icon-192.png` (à créer, voir ci-dessous)
- `icon-512.png` (à créer, voir ci-dessous)

## 🔑 Mot de passe d'accès
Le mot de passe par défaut est : **DHT2024**
(Modifiable dans le fichier index.html, ligne contenant `APP_PASSWORD`)

## 🚀 Comment mettre en ligne (hébergement gratuit)

### Option 1 — GitHub Pages (recommandé, gratuit)
1. Créez un compte sur github.com
2. Créez un nouveau dépôt (repository) public
3. Uploadez tous les fichiers
4. Allez dans Settings > Pages > Source : main branch
5. Votre app sera accessible sur : https://votrenom.github.io/votre-repo/

### Option 2 — Firebase Hosting (gratuit)
1. Dans la console Firebase, cliquez sur "Hosting"
2. Suivez les instructions d'installation Firebase CLI
3. `firebase deploy`

## 📲 Installation sur téléphone/tablette/PC

### Android (Chrome)
1. Ouvrez l'URL de l'app dans Chrome
2. Menu (⋮) > "Ajouter à l'écran d'accueil"
3. L'app s'installe comme une vraie application

### iPad / iPhone (Safari)
1. Ouvrez l'URL dans Safari
2. Bouton partager (□↑) > "Sur l'écran d'accueil"
3. L'app s'installe sur l'écran d'accueil

### PC (Chrome ou Edge)
1. Ouvrez l'URL dans Chrome ou Edge
2. Icône d'installation (⊕) dans la barre d'adresse
3. Cliquez "Installer"

## 🎨 Créer les icônes
Utilisez un service en ligne comme https://realfavicongenerator.net
ou https://pwa-image-generator.com
avec une image dorée / logo bijouterie.
Téléchargez les tailles 192x192 et 512x512 en PNG.

## ☁️ Firebase Firestore — Règles de sécurité
Dans Firebase Console > Firestore > Règles, mettez :
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```
(Suffisant pour usage personnel — votre mot de passe app protège l'accès)
