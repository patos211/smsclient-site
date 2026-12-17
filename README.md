# smsclient-site

Site vitrine et blog de **SMSclient** (smsclient.fr) : logiciel d'envoi de SMS pour les commerçants, avec rédaction par IA.

## Contenu

| Dossier | Contenu |
| --- | --- |
| `site/index.html` | Maquette complète en un seul fichier (accueil, essai, tarifs, FAQ, blog, article avis Google, pages légales). Référence pour les textes, le design et les interactions. |
| `site/assets/` | `logo.svg`, `favicon.svg`, `favicon-48.png`, `apple-touch-icon.png` (180 px), `logo-512.png`, `og-image.png` (1200 × 630) |
| `seo/` | `robots.txt`, `sitemap.xml`, `llms.txt` à poser à la racine du domaine |
| `blog/articles/` | 80 articles en Markdown, nommés par date de publication : 30 au lancement (datés 2026-12-21), 50 à partir du 1er janvier 2027 |

## GitHub Pages

Le site publié est assemblé par [`.github/workflows/pages.yml`](.github/workflows/pages.yml) à chaque push sur `main` :

- contenu de `site/` (donc `/` sert `site/index.html`)
- `seo/robots.txt`, `seo/sitemap.xml` et `seo/llms.txt` à la racine
- un fichier `.nojekyll` pour que GitHub ne passe pas le site par Jekyll

Dans le dépôt : **Settings → Pages → Build and deployment → Source : GitHub Actions**. L’URL du site projet est `https://patos211.github.io/smsclient-site/`.

## À savoir

- La maquette ouvre le blog et les pages légales en volets (`#blog`, `#mentions`…). En production, **chaque page doit avoir sa propre adresse** avec son texte dans le HTML livré : `/`, `/blog`, `/blog/<slug>`, `/mentions-legales`, `/confidentialite`, `/cgv`.
- Les volets `#flow-post-envoi` et `#seo-blog` sont des documents internes : **ne pas les publier**.
- Les textes en rouge (classe `todo`) sont des informations à compléter par Patrick avant la mise en ligne.
- Couleurs, typographie et composants : voir les variables `--ds-*` et `--ai*` dans `site/index.html`. Couleur IA (mauve) : `#7C5CF4`.
- Règles SMS : 160 caractères GSM par SMS, 70 dès qu'un caractère hors GSM apparaît (emoji, ê, ç, â, î, ô, û, apostrophe courbe). Le symbole € compte pour 2.

## Todo et calendrier

Todo technique et calendrier de publication : document « SMSclient – Todo technique et calendrier blog » (lien envoyé par Patrick).


## Documents (dossier documents/)

- Todo technique Mathias.docx : ce qu'il faut faire pour mettre le site en ligne.
- Audit SEO complet v2.docx : l'audit et le plan d'action.
- calendrier-publication-blog/ : le mode d'emploi et le calendrier (00), puis un fichier par mois avec les articles prêts à copier-coller.

Les versions en ligne, toujours à jour :
- Todo : https://claude.ai/artifact/NjccrjAQepAQ1tc4ssRPxK
- Calendrier : https://claude.ai/artifact/1QuGXPWwJ482C84G4nWwLg
- Audit : https://claude.ai/artifact/H17HnLSmieURxCahV3Khir
- Site : https://claude.ai/artifact/NBH2P1ZNUDfTZSP7WUHoz5
