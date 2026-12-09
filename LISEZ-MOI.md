# Gold Rain — mise en ligne

Le dossier contient un site statique complet. Il n'y a rien à installer ni à compiler.

| Fichier | Outil |
|---|---|
| `index.html` | Page d'accueil (tuiles vers tous les outils) |
| `sources.html` | Sources des données, méthodes, avertissement, vie privée |
| `investment-calculator.html` | Calculateur d'investissement |
| `withdrawal-calculator.html` | Calculateur de décaissement (international) |
| `retirement-canada.html` / `retraite-canada.html` | Retraite, édition canadienne (EN / FR) |
| `retirement-usa.html` | Retraite, édition américaine |
| `debt-calculator.html` | Remboursement de dettes |
| `stock-market.html` | Le coffre à la bourse (S&P 500 depuis 1871) |
| `vault.html`, `vault-3d.html` | **The Gold Rain** (2D, 3D — bouton pour passer de l'un à l'autre) |
| `vault-christmas.html`, `vault-3d-christmas.html` | The Gold Rain, édition de Noël (2D, 3D) |
| `vault-pharaoh.html`, `vault-3d-pharaoh.html` | The Gold Rain, édition Pharaon (2D, 3D) — série « trésors antiques » |
| `vault-mansa-musa.html`, `vault-3d-mansa-musa.html` | The Gold Rain, édition Afrique de l'Ouest — trésor de Mansa Musa (2D, 3D) |
| `vault-emperor.html`, `vault-3d-emperor.html` | The Gold Rain, édition Empereur — trésor de la Chine impériale (2D, 3D) |
| `og-image-pharaoh.jpg` | Image d'aperçu des partages pour l'édition Pharaon |
| `og-image-emperor.jpg` | Image d'aperçu des partages pour l'édition Empereur |
| `og-image-gold-rain.jpg` | Image d'aperçu des partages pour The Gold Rain 2D |
| `og-image-gold-rain-3d.jpg` | Image d'aperçu des partages pour The Gold Rain 3D |
| `og-image-christmas.jpg` | Image d'aperçu des partages pour l'édition de Noël (2D et 3D) |

## Option 1 — GitHub Pages (gratuit, recommandé)

1. Créez un compte sur github.com.
2. Créez un nouveau dépôt **public**, par exemple `goldrain`.
3. Dans le dépôt, choisissez **Add file → Upload files**, glissez-y tous les fichiers du dossier, puis cliquez sur **Commit changes**.
4. Allez dans **Settings → Pages**. Sous *Build and deployment*, choisissez **Deploy from a branch**, puis la branche `main` et le dossier `/ (root)`. Cliquez sur **Save**.
5. Après une minute ou deux, le site est en ligne à l'adresse `https://VOTRE-NOM.github.io/goldrain/`.

Pour mettre un outil à jour, téléversez simplement le nouveau fichier sous le même nom : il remplace l'ancien.

## Option 2 — Netlify Drop (le plus rapide)

Ouvrez app.netlify.com/drop et glissez-y le dossier complet. Le site est en ligne tout de suite. Créez un compte gratuit pour garder l'adresse et la renommer.

## Votre propre nom de domaine (facultatif)

Achetez le domaine chez un registraire (par exemple `goldrain.ca` s'il est libre). Ensuite, dans GitHub (**Settings → Pages → Custom domain**) ou dans Netlify (**Domain settings**), entrez le domaine et suivez les instructions DNS affichées.

## À garder en tête

- Tout fonctionne dans le navigateur : aucune donnée n'est envoyée nulle part.
- Les pages 3D sont plus lourdes : un vieux téléphone peut ralentir.
- Les données de Statistique Canada exigent l'attribution, déjà présente dans `sources.html` et au bas du calculateur canadien.

## Référencement Google (SEO)

Chaque page contient déjà un titre et une description pour Google, des données structurées (application et FAQ) et un texte explicatif avec FAQ sous l'outil. `sitemap.xml`, `robots.txt` et `og-image.png` (l'image d'aperçu pour les partages) sont prêts. The Gold Rain 2D (`og-image-gold-rain.jpg`), The Gold Rain 3D (`og-image-gold-rain-3d.jpg`) et les éditions Noël (`og-image-christmas.jpg`), Pharaon (`og-image-pharaoh.jpg`) et Empereur (`og-image-emperor.jpg`) ont chacune leur propre image d'aperçu ; les autres pages utilisent `og-image.png`.

Quand le nom de domaine sera choisi :
1. Dans `sitemap.xml` et `robots.txt`, remplacez `https://YOUR-DOMAIN` par votre adresse (par exemple `https://goldrain.ca`). Ou demandez à Claude de le faire : il ajoutera aussi les liens canoniques, les liens FR/EN (hreflang) et l'image d'aperçu dans chaque page.
2. Inscrivez le site dans **Google Search Console** (search.google.com/search-console), vérifiez la propriété, puis soumettez `sitemap.xml`.
3. Partagez les outils là où les gens en parlent (forums de finances personnelles, groupes d'enseignants) : les liens d'autres sites sont ce qui fait le plus monter un site dans Google.
