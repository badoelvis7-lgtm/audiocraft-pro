# 📱 Guide d'Installation sur Smartphone & Publication Google Play Store
**Application :** AudioCraft Pro — Le Grand Guide du Son & Banc d'Essai
**Auteur :** Elvis Nicaise Barnabé Toyiboula BADO

---

## 🚀 PARTIE 1 : Installer Directement sur Smartphone (En 10 Secondes, Zéro Frais)

L'application est configurée comme une **PWA (Progressive Web App)** complète avec mode hors-ligne.

### Sur Android (Google Chrome / Samsung Internet / Firefox) :
1. Déposez les fichiers sur un hébergement web HTTPS gratuit (ex: **GitHub Pages**, **Netlify**, **Vercel** ou votre serveur).
2. Ouvrez le lien sur votre téléphone.
3. Appuyez sur le menu **(⋮) en haut à droite** puis sélectionnez **« Ajouter à l'écran d'accueil »** ou **« Installer l'application »**.
4. L'icône du mandala d'ondes sonores africain apparaît sur votre écran d'accueil et l'application se lance en plein écran sans barre d'adresse, comme une application native, et fonctionne **même sans connexion Internet (100% hors-ligne)**.

### Sur iPhone / iPad (Safari) :
1. Ouvrez le lien dans **Safari**.
2. Appuyez sur le bouton de **Partage (le carré avec la flèche vers le haut)** en bas de l'écran.
3. Faites défiler vers le bas et appuyez sur **« Sur l'écran d'accueil »**.
4. Appuyez sur **Ajouter**.

---

## 🏪 PARTIE 2 : Publier sur le Google Play Store (Via TWA / Bubblewrap / PWABuilder)

Google permet de transformer directement une PWA en fichier `.aab` (Android App Bundle) publiable sur le Play Store grâce à la technologie officielle **TWA (Trusted Web Activity)**.

### Méthode 1 : La méthode en 2 minutes via PWABuilder (Recommandée)
1. Hébergez votre dossier web sur une URL HTTPS (ex: `https://audiocraft-pro.netlify.app` ou votre nom de domaine).
2. Rendez-vous sur **[PWABuilder.com](https://www.pwabuilder.com/)**.
3. Entrez l'URL de votre application et cliquez sur **« Start »**.
4. PWABuilder analyse votre `manifest.json` et `sw.js` (déjà parfaits à 100%).
5. Cliquez sur **« Package for Stores »** puis choisissez **« Google Play »**.
6. Renseignez :
   * **Package ID :** `com.audiocraft.pro.nicaisebado`
   * **App Name :** `AudioCraft Pro`
7. Téléchargez le fichier `.aab` généré signé.
8. Connectez-vous sur votre **Google Play Console** (compte développeur Google) et téléversez le `.aab` !

### Méthode 2 : Via l'outil officiel en ligne de commande Bubblewrap (Google CLI)
Si vous utilisez un terminal avec Node.js :
```bash
npm install -g @bubblewrap/cli
bubblewrap init --manifest=https://votre-domaine.com/manifest.json
bubblewrap build
```
Le fichier `app-release-bundle.aab` est prêt à être soumis sur le Google Play Store.

---

## 📂 Contenu du Package PWA Fourni :
* `index.html` : L'application complète avec les 6 motifs africains, le moteur audio, calculateurs et quiz.
* `manifest.json` : Fichier de configuration PWA (nom, icônes, plein écran, orientation).
* `sw.js` : Service Worker assurant le cache et le fonctionnement hors-ligne sur les tournages.
* `icons/icon-192.png` & `icons/icon-512.png` : Icônes haute définition aux couleurs sahéliennes et mandala cauris.
* `.well-known/assetlinks.json` : Clé de vérification Digital Asset Links pour le Play Store.
