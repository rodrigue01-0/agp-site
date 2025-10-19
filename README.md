# AGP — Site statique (Netlify + Decap CMS + Formspree)

## Déploiement rapide
1. Créez un dépôt GitHub (privé de préférence) et poussez le contenu de ce dossier.
2. Connectez votre dépôt à **Netlify** (New site from Git → GitHub → votre repo).
3. Build command: *(aucune)* ; Publish directory: `./` (racine).
4. Activez **Identity** (Netlify) → Enable Identity.
5. Activez **Git Gateway** (Netlify Identity → Settings → Git Gateway → Enable).
6. Invitez les rédactrices (2–3) via **Identity → Invite users** (elles recevront un e-mail).
7. Ouvrez `/admin/` pour accéder au CMS visuel et éditer les contenus.

## Formspree (formulaires)
- Remplacez dans `index.html` les URLs `https://formspree.io/f/XXXXXXXX`, `YYYYYYYY`, `ZZZZZZZZ` par vos endpoints Formspree.
- Alternative: Netlify Forms (ajouter `netlify` et `name` aux formulaires).

## HelloAsso (adhésions)
- Créez une page de paiement HelloAsso pour l’adhésion et mettez le lien dans la section **Adhérer** (contenu géré via le CMS).

## Analytics (facultatif et RGPD-friendly)
- Plausible: décommentez le script dans `<head>` et remplacez `data-domain` par votre domaine.

## Sécurité & bonnes pratiques
- Évitez les scripts externes non nécessaires.
- Les rédactrices passent par `/admin/` (HTTPS requis).

---
Généré le 2025-10-19.
