# Simulateur PID boucle d'eau : app Android (PWA)

Contenu du dossier :
- `index.html` : le simulateur (identique à l'artefact, plus le mode app)
- `manifest.webmanifest` : nom, icône, couleurs de l'app
- `sw.js` : fonctionnement hors ligne
- `icons/` : icônes de l'app

## 1. Mettre en ligne (gratuit, une seule fois)

L'app doit être servie en **HTTPS** pour pouvoir s'installer. Le plus simple :

**Netlify Drop** : ouvrir https://app.netlify.com/drop, glisser le dossier entier, récupérer l'adresse `https://…netlify.app`.

**Ou GitHub Pages** : créer un dépôt, y déposer tous les fichiers (à la racine), puis Settings → Pages → Branch `main` → Save. Adresse : `https://<utilisateur>.github.io/<depot>/`.

## 2. Installer sur Android

1. Ouvrir l'adresse dans **Chrome** sur le téléphone.
2. Menu ⋮ → **Installer l'application** (ou « Ajouter à l'écran d'accueil » → Installer).
3. L'icône apparaît avec les autres apps. L'app s'ouvre en plein écran et marche **hors ligne** après la première ouverture.

## 3. (Option) Obtenir un vrai fichier APK / Play Store

Une fois l'app en ligne : aller sur https://www.pwabuilder.com, coller l'adresse, choisir **Android** → **Generate**.
On obtient un `.apk` à installer directement (autoriser les sources inconnues) et un `.aab` pour le Play Store.

## Mettre à jour l'app

Modifier `index.html`, changer `VERSION` dans `sw.js` (ex. `pid-v2`), remettre en ligne. Les téléphones récupèrent la nouvelle version à la prochaine ouverture avec du réseau.

## Désinstaller

Appui long sur l'icône → Désinstaller (ou Paramètres → Applications).
