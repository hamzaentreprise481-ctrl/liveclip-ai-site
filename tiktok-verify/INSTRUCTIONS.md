# Vérification de propriété d'URL (TikTok)

1. Dans le portail TikTok → votre app → **Verify URL properties**.
2. Choisir **URL prefix** (ex. `https://votre-domaine.pages.dev/`).
3. Télécharger le fichier de signature fourni par TikTok.
4. Placer ce fichier **à la racine** de `LiveClip/site/` (même niveau que `index.html`).
5. Redéployer le site statique.
6. Cliquer **Verify** dans TikTok.

Ne committez pas de fichiers contenant des secrets ; le fichier de vérification TikTok est public par design.