# BIDEEW BOU BESS — site officiel

Site du groupe de hip-hop sénégalais **BIDEEW BOU BESS**.

| Dossier | Contenu |
|---|---|
| `bidew-site/` | Aperçu statique du site (HTML/CSS/JS), publié sur GitHub Pages |
| `bidew-theme/` | Thème WordPress complet (`bidew-theme`) à installer sur un hébergement WordPress |
| `.github/workflows/publier.yml` | Publication automatique + recherche quotidienne des nouveautés |

## Voir le site en ligne (GitHub Pages)

1. Créez un dépôt sur GitHub et envoyez-y le contenu de ce dossier.
2. **Settings → Pages → Source : GitHub Actions**.
3. Onglet **Actions** → « Mise à jour et publication du site » → **Run workflow**.
4. Le lien apparaît dans Settings → Pages (`https://VOTRE-COMPTE.github.io/NOM-DU-DEPOT/`).

> Sur un compte gratuit, GitHub Pages exige un dépôt **public**. Les photos et les textes seront donc visibles de tous.

## Actualités automatiques

Chaque jour, le workflow interroge la chaîne YouTube officielle et Deezer, ajoute les nouveautés à `bidew-theme/data/content.json`, régénère le site et le republie. Pour l'activer en local : `node bidew-theme/tools/update-news.js`.

Les réseaux sans flux public (Instagram, TikTok, Facebook, X) ne se lisent pas automatiquement : ajoutez ces annonces à la main dans `data/content.json` (section `headline` pour une annonce en vedette, `news` pour les actualités).

## Contenu à modifier

Tout le texte du site est dans `bidew-theme/data/content.json`. Après modification : `node bidew-theme/tools/build-preview.js` régénère `bidew-site/`.

## Installer le thème sur WordPress

Compressez le dossier `bidew-theme` en `.zip` → WordPress : **Apparence → Thèmes → Ajouter → Téléverser**. Réglages (e-mail de booking, réseaux, bandeau d'annonce, publication automatique) : **Réglages → Général**.

## À compléter avant la mise en ligne publique

- Mentions légales : éditeur, hébergeur, crédits photo.
- Liens Facebook, TikTok, X.
- Confirmation des droits sur les photos et les pochettes.
- Les chiffres (Spotify, YouTube) sont figés à la date du relevé.