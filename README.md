# Site du Centre Alwifak

Site vitrine du Centre Alwifak (Hay Al Azhar, Bernoussi, Casablanca) : calcul mental Clever Mind, soutien scolaire, crèche, maternelle et club de vacances.

En ligne : https://centre-alwifak.netlify.app

## Contenu

| Fichier | Rôle |
|---|---|
| `index.html` | La page en français (textes, sections, liens WhatsApp) |
| `ar.html` | La même page en darija, lue de droite à gauche |
| `style.css` | Mise en forme. Les couleurs sont regroupées en haut, dans `:root` |
| `images/` | Logo (provisoire, recadré depuis le flyer) et icône d'onglet |
| `netlify.toml` | Réglages Netlify (aucune compilation, cache des images) |

Site 100 % statique : pas de base de données, pas de dépendance, rien à installer.

## Modifier le site

**Le site existe en deux langues.** Toute modification faite dans `index.html` doit aussi être faite dans `ar.html`, au même endroit (les repères sont identiques). Le bouton jaune en haut de page permet de passer d'une langue à l'autre.

Les zones à modifier souvent sont repérées dans `index.html` par des commentaires :

- `DEBUT ACTIVITES` / `FIN ACTIVITES` : activités du club de vacances (une carte par bloc `ACTIVITE`)
- `DEBUT HORAIRES` / `FIN HORAIRES`
- `DEBUT TARIFS` / `FIN TARIFS`

Chaque modification enregistrée sur la branche `main` est mise en ligne automatiquement par Netlify (une fois le dépôt relié au projet Netlify).

## Contacts affichés

WhatsApp 06 67 20 53 44 · fixe 05 22 68 55 01 · centrealwifak27@gmail.com · Instagram @centre_alwifak
