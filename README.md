# Clé — authentification à deux facteurs

Site TOTP statique en français. Le code est calculé dans le navigateur avec Web Crypto ; la clé secrète n'est pas envoyée au serveur ni enregistrée.

## Lancer en local

```powershell
python main.py
```

Ouvrez ensuite http://127.0.0.1:8000. `main.py` sert le contenu de `site/` en local.

## Publier sur GitHub Pages

1. Créez un dépôt GitHub et ajoutez-y les fichiers de ce dossier. Le workflow attend une branche `main`.
2. Dans le dépôt, ouvrez **Settings → Pages**, puis choisissez **GitHub Actions** comme source de publication.
3. Envoyez les fichiers sur `main`. Le workflow `.github/workflows/pages.yml` publiera automatiquement `site/`.

L'adresse sera `https://<nom-utilisateur>.github.io/<nom-du-depot>/`. Pour une adresse sans chemin, nommez le dépôt `<nom-utilisateur>.github.io` ; le site sera alors à `https://<nom-utilisateur>.github.io/`.

GitHub Pages héberge le site statique, mais n'exécute pas Python : `main.py` reste uniquement le serveur local. Aucun backend n'est nécessaire pour générer les codes TOTP.
