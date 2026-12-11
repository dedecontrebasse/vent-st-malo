# Site Vent Saint-Malo

## Contenu
- `index.html` : page de téléchargement
- `assets/icon.png` : icône de l'application
- `downloads/` : déposer ici l'APK signé

## 1. Ajouter l'APK
Copier ton APK signé dans `downloads/` et le nommer exactement :

`Vent-Saint-Malo-1.0.apk`

Le bouton de téléchargement de la page pointe vers ce chemin. Si ton APK a un autre nom, modifie le lien dans `index.html`.

## 2. Publier sur GitHub Pages
1. Connecte-toi à GitHub avec le compte `dedecontrebasse`.
2. Crée un dépôt public nommé `vent-saint-malo`.
3. Dans le dépôt, clique sur **Add file > Upload files**.
4. Dépose tous les éléments de ce dossier (le fichier `index.html`, les dossiers `assets` et `downloads`).
5. Clique sur **Commit changes**.
6. Va dans **Settings > Pages**.
7. Dans **Build and deployment**, choisis **Deploy from a branch**.
8. Choisis la branche `main` et le dossier `/ (root)`, puis **Save**.

L'adresse du site sera :
https://dedecontrebasse.github.io/vent-saint-malo/

La publication peut prendre quelques minutes.

## 3. Tester
Ouvre l'adresse du site sur un ordinateur et sur un téléphone Android. Vérifie que le bouton télécharge bien l'APK. Le QR code se génère automatiquement et renvoie vers la page du site.

## Sécurité et mises à jour
- Ne téléverse jamais le fichier de clé `.jks`, ni les mots de passe.
- Conserve la même clé de signature pour les mises à jour de l'application.
- À chaque nouvelle version, augmente `versionCode` dans Android Studio, remplace l'APK et adapte le nom du fichier et le lien dans `index.html`.
- Un APK public peut être téléchargé par tout le monde. Ne publie pas d'informations privées ou de clés secrètes dans l'application.
