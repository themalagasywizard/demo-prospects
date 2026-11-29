# ACM VITRERIE — prototype de site vitrine

Démo **statique** réalisée pour **ACM VITRERIE** (enseigne « ACM VITRERIE – BATIVERRE »),
vitrerie / miroiterie à Villeurbanne (69100).

## Ouvrir la démo

Double-cliquez sur `index.html` : le site fonctionne **hors ligne**, sans serveur, sans installation.
Aucune requête réseau, aucune police externe, aucune image distante.

## Structure

```
acm-vitrerie-demo/
├─ index.html                  page unique (toutes les sections)
├─ assets/
│  ├─ css/styles.css           design system + composants (43 Ko)
│  ├─ fonts/                   Archivo + Inter variables (woff2, sous-ensemble latin)
│  ├─ img/favicon.svg          logo (SVG)
│  ├─ img/photos/              13 visuels d'illustration (WebP · 321 Ko au total)
│  └─ js/main.js               animations, filtres, accordéon, formulaire
├─ preview-email-hero.png      ← pièce jointe e-mail · 1200 × 973 px · 218 Ko
├─ preview-email-mobile.png    ← pièce jointe e-mail · 390 × 1 477 px · 86 Ko
├─ preview-email-full.png      ← pièce jointe e-mail · 1200 × 12 883 px · 913 Ko
├─ preview-desktop-fullres.png rendu plein format 1440 px (archive, 1,7 Mo)
├─ preview-mobile-fullres.png  rendu plein format 390 px (archive, 1,3 Mo)
├─ preview-hero-fullres.png    rendu plein format 1440 px (archive, 280 Ko)
└─ README.md
```

## Sections

1. En-tête collant + menu mobile + appel en un clic
2. Bandeau d'accueil (vitrine de commerce au crépuscule, voile sombre pour la lisibilité) + marqueurs de confiance
3. Chiffres clés (données registre uniquement)
4. Prestations (8 cartes, visuel photo 4/3, icône SVG inline, halo suivant le curseur)
5. Réalisations (galerie filtrable + comparateur avant / après) — **visuels de démonstration conservés**
6. Zone d'intervention (10 communes cliquables + **carte réelle** du Grand Lyon, voir ci-dessous)
7. Méthode en 5 étapes + bande de texture + bandeau « En atelier » (3 photos)
8. Formulaire de devis (validation front-end, confirmation)
9. Témoignages (12 avis Google réels — mosaïque 3 colonnes, 1 colonne sur mobile)
10. Questions fréquentes (accordéon)
11. Bandeau d'appel à l'action + pied de page complet + mentions légales

## Carte d'intervention (fond de carte réel)

La section « Zone d'intervention » n'affiche plus une carte décorative : c'est une **vraie carte
du Grand Lyon**, dessinée à partir des données **OpenStreetMap** et **intégrée en SVG dans la
page** (63 Ko, aucun script de cartographie, aucune tuile, **zéro requête externe**).

| Couche | Contenu | Source OSM |
|---|---|---|
| Communes | 58 contours réels, découpés sur la fenêtre de la carte | `boundary=administrative` / `admin_level=8` |
| Cours d'eau | Rhône, Saône, Yzeron, canals de Miribel et de Jonage, lacs | `waterway=river`, `natural=water` |
| Voirie | A6, A7, A42, A43, rocade (M6/M7), axes principaux | `highway=motorway` / `trunk` / `primary` |
| Voies ferrées | lignes SNCF, tramway, métro | `railway=rail` / `tram` / `subway` |
| Espaces verts | parcs de la métropole | `leisure=park` |

- Projection Web Mercator (EPSG:3857), simplification Douglas-Peucker, coordonnées arrondies au
  dixième de pixel : 63 Ko pour l'ensemble, contre 0 Ko pour la carte décorative d'avant.
- Repères des 10 communes positionnés sur le **centroïde de leur polygone réel** (donc exacts) :
  Lyon 4,8364 / 45,7549 · Villeurbanne 4,8890 / 45,7711 · Meyzieu 5,0063 / 45,7772…
- Siège positionné sur l'adresse géocodée : **40 rue Maréchal Foch → 4,90535 / 45,75174**.
- Contrôle géométrique automatisé : à 45,80° de latitude, la Saône est à 4,838 et le Rhône à 4,884 ;
  à 45,76°, ils encadrent la presqu'île (4,829 et 4,839) ; l'ordre est correct du nord au sud
  (Caluire, Rillieux, Villeurbanne, Bron, Vénissieux).
- Interaction : cliquer une pastille **ou** une commune sur la carte met en évidence le contour,
  le repère et la fiche descriptive. Les contours cliquables sont les 10 communes listées.
- Mention visible en bas de carte : « © les contributeurs d'OpenStreetMap ».

> ⚠️ **Bug corrigé au passage :** les pastilles de la zone d'intervention n'avaient jamais
> fonctionné. `var pills = $('#pills .pill')` renvoyait **un seul** élément (querySelector) au lieu
> d'une liste, et l'appel `.forEach` qui suit levait une TypeError dès le chargement de la page.
> Corrigé en `$$('#pills .pill')` (querySelectorAll), tout comme `markers` et `communes`.

## Visuels photographiques (`assets/img/photos/`)

Le bandeau d'accueil, les 8 cartes de prestations et le bandeau « En atelier » sont illustrés par
13 images **générées par IA**, signalées comme telles sur la page (« Visuels d'illustration »).
La section « Réalisations » reste, elle, **sans photo** : elle conserve volontairement les
compositions vectorielles et son message invitant le dirigeant à insérer ses propres chantiers.

| Fichier | Emplacement | Dimensions | Poids |
|---|---|---|---|
| `hero-vitrine-dusk.webp` | bandeau d'accueil (fond) | 1600 × 900 | 70 370 o (68,7 Ko) |
| `service-vitrine-boutique.webp` | carte « Vitrine & devanture » | 800 × 600 | 28 998 o (28,3 Ko) |
| `service-double-vitrage.webp` | carte « Double vitrage » | 800 × 600 | 10 458 o (10,2 Ko) |
| `service-garde-corps-escalier.webp` | carte « Garde-corps » | 800 × 600 | 13 528 o (13,2 Ko) |
| `service-vitre-teintee.webp` | carte « Vitres teintées » | 800 × 600 | 11 668 o (11,4 Ko) |
| `service-paroi-douche.webp` | carte « Cloisons & paroi de douche » | 800 × 600 | 9 672 o (9,4 Ko) |
| `service-reparation.webp` | carte « Remplacement de vitre cassée » | 800 × 600 | 12 908 o (12,6 Ko) |
| `service-marquise.webp` | carte « Dépannage & intervention » | 800 × 600 | 35 894 o (35,1 Ko) |
| `detail-verre-cylindrique.webp` | carte « Miroiterie sur mesure » | 800 × 600 | 28 132 o (27,5 Ko) |
| `detail-onde-texture.webp` | bande de texture (section Méthode) | 1200 × 800 | 35 412 o (34,6 Ko) |
| `atelier-decoupe.webp` | bandeau « En atelier » — découpe | 800 × 600 | 18 788 o (18,3 Ko) |
| `atelier-chariot.webp` | bandeau « En atelier » — livraison & pose | 800 × 600 | 25 814 o (25,2 Ko) |
| `service-verriere-toiture.webp` | bandeau « En atelier » — verrière de toiture | 800 × 600 | 19 656 o (19,2 Ko) |

Les 6 autres photos disponibles (cloison de bureau, marquise, veranda, vitre collective, porte
vitrail, escalier en verre) ne sont pas utilisées : le poids de la page prime sur l'exhaustivité.
Les images sont ré-encodées en WebP qualité 78 à la taille d'affichage réelle (2× pour un écran
rétina), soit 321 Ko pour l'ensemble au lieu de 683 Ko en pleine définition.

## Données réelles utilisées

Registre national des entreprises (INSEE, API `recherche-entreprises.api.gouv.fr`, SIREN 808 431 985,
re-contrôlé le 24/11/2026) :

| Élément | Valeur |
|---|---|
| Raison sociale | ACM VITRERIE |
| Enseigne | ACM VITRERIE – BATIVERRE |
| Nom commercial | ACM VITRERIE – GENAS VITRERIE – ARTIVERRE |
| SIREN | 808 431 985 |
| SIRET (siège) | 808 431 985 00015 |
| SIRET (2ᵉ établissement) | 808 431 985 00023 — **fermé au 01/06/2023** |
| Code NAF / APE | 43.34Z (4334ZA) — Travaux de vitrerie et de miroiterie |
| Forme juridique | SAS (code 5710) |
| Dirigeant | Jérôme Alain Gabriel Chamaux — Président de SAS |
| Effectif | tranche 01 (1 à 2 salariés) |
| Création | 03/12/2014 — début d'activité 01/06/2023 |
| Siège | 40 rue Mal Foch, 69100 Villeurbanne |
| 2ᵉ établissement | 12 B rue Louis Maynard, 69100 Villeurbanne (fermé au 01/06/2023) — **adresse volontairement non affichée sur la page** |
| Téléphone | 09 86 25 98 64 |
| E-mail | acmvitrerie@gmail.com |
| TVA | FR20808431985 |
| RGE | non (aucune qualification RGE au registre) |

**Nuance importante :** l'enseigne et les noms commerciaux ci-dessus sont enregistrés au registre sur le
**2ᵉ établissement (fermé au 01/06/2023)** ; le siège (40 rue Mal Foch) ne porte aucune enseigne propre.
Le registre ne publie **aucune zone d'intervention**, **aucun horaire**, **aucun avis client**,
**aucune certification** et **aucune garantie** : ces informations n'apparaissent donc pas sur la page
sous forme d'affirmation, seulement sous forme d'emplacement à compléter.

**Les avis clients, eux, sont publics et vérifiables :** ils proviennent de la fiche Google de l'atelier
(« ACM VITRERIE — Vitrerie · miroiterie », 40 rue Mal Foch, 69100 Villeurbanne), relevée le 24/11/2026.
Note agrégée affichée par Google : **5,0/5 · 15 avis**. Les 12 avis publiés ci-dessous sont transcrits
verbatim (auteur, note, date relative, texte), orthographe et fautes d'origine conservées ; la mention
de Google « Les avis ne sont pas vérifiés » est reproduite sur la page, ainsi que le compteur exact
(12 avis affichés sur 15). Les 3 avis restants de la fiche ne sont pas affichés.

## À remplacer avant mise en ligne

Tous les points à/personnaliser sont signalés dans le code par le mot-clé **`PLACEHOLDER`**
(28 occurrences) :

- `index.html` — horaires d'ouverture, zone d'intervention, liste des prestations, délais annoncés,
  références normatives (NF EN 12150 / 12600), visuels de la galerie, capital social,
  hébergeur, branchement du formulaire sur la messagerie ou le CRM.
- Le formulaire n'envoie rien : il affiche une confirmation. Le brancher sur le traitement
  de devis du client.
- Les visuels photographiques du bandeau, des prestations et de l'atelier sont des **illustrations
  générées par IA** (mention « Visuels d'illustration » sur la page). Les remplacer par les photos
  réelles de l'atelier et des chantiers.
- Les compositions graphiques de la galerie sont des illustrations vectorielles, pas des photos de
  chantiers — **la galerie reste volontairement sans photo**, en attente des vraies photos de
  chantiers d'ACM Vitrerie.
- La carte de la zone d'intervention est un fond de carte OpenStreetMap, à jour au moment de la
  génération (29/11/2026). Elle est statique et hors ligne : si les communes desservies changent,
  seul le SVG est à refaire. La mention « © les contributeurs d'OpenStreetMap » doit rester visible.
- **Pas de logo dans l'en-tête ni dans le pied de page** : seul le nom « ACM Vitrerie » (et les
  enseignes « Artiverre · Bativerre ») est affiché, en wordmark dans la police de marque. Le
  pictogramme de verre qui figurait auparavant dans les deux emplacements était un placeholder
  dessiné pour la démo : il a été retiré des deux côtés, et **remplacé par aucun symbole** — tout
  symbole inventé resterait un logo que le titulaire devrait remplacer. Un commentaire HTML
  clairement libellé dans le pied de page indique où insérer le vrai logo s'il est fourni.
- Les avis affichés ne sont pas des maquettes : ce sont les **12 avis réellement publiés sur la fiche
  Google** de l'atelier (5,0/5 · 15 avis), transcrits verbatim. Les 3 avis restants de la fiche
  ne sont pas affichés ; ne jamais ajouter d'avis non réel.
- Les marqueurs de confiance du bandeau d'accueil et la liste des communes sont des **emplacements** :
  les valider avec le dirigeant avant toute publication.

## Contrôle qualité (29/11/2026, Chrome headless, page chargée en `file://`)

| Contrôle | Résultat |
|---|---|
| Erreurs JavaScript (console + page) | 0 |
| Requêtes réseau échouées | 0 |
| Requêtes externes (hors `file:` / `data:`) | 0 — site 100 % hors ligne |
| Débordement horizontal (320 / 768 / 1440 px) | aucun (`scrollWidth` = `innerWidth` aux 3 largeurs) |
| Images | 13 `<img>` chargées (`naturalWidth > 0`), 0 cassée · 0 requête CSS externe |
| Attributs `width`/`height` | présents sur les 13 images (aucun saut de mise en page) |
| Chargement paresseux | 12 images `loading="lazy"` + `decoding="async"` ; le bandeau reste prioritaire (`fetchpriority="high"`, pas de lazy) |
| Polices | Archivo + Inter variables chargées (`document.fonts.status = loaded`) |
| Lisibilité du titre sur le bandeau | rapport de contraste **16,9:1** (texte blanc sur le voile sombre) |
| Filtres de la galerie | OK (vitrine 2, garde-corps 1, sur-mesure 2, douche 1, tous 6) |
| Accordéon FAQ | OK (ouverture 120 px, fermeture, `aria-expanded` à jour) |
| Formulaire de devis | OK (6 champs invalides bloquent l'envoi ; confirmation `ACMV-XXXX` ; remise à zéro) |
| Menu mobile | OK (ouverture, fermeture par lien / burger / `Échap`) |
| `<title>` / meta description | 59 / 171 caractères, + balises `og:` |
| Section « Avis clients » | 12 cartes rendues, 0 masquée, 0 texte tronqué (320 / 768 / 1440 px) |
| Note agrégée affichée | 5,0/5 · 15 avis sur Google + mention « Les avis ne sont pas vérifiés » |
| Favicon | `assets/img/favicon.svg` chargée (888 octets) |
| Mentions légales | bloc présent : ACM VITRERIE, SIREN, SIRET, NAF, TVA, dirigeant, enseignes |
| **Poids total de la page** | **626 415 octets (~612 Ko)** — dont 63 Ko de carte SVG |
| Plus grosse image | `hero-vitrine-dusk.webp` — 70 370 octets (68,7 Ko) |
| Carte d'intervention | 58 communes, 52 cours d'eau, 586 voies routières, 335 voies ferrées · 10 communes cliquables (pastille **ou** contour) · 0 erreur JS |

### Poids : ce qui a été fait

La version précédente totalisait 423 688 octets, dont **267 848 caractères de base64** pour les
polices (200 865 octets de woff2 encodés dans `styles.css`, soit 64,6 % du fichier CSS).

- **Polices sorties du CSS** : `styles.css` passe de 311 617 à 44 300 octets (−86 %), les deux
  fichiers woff2 étant servis à part (`assets/fonts/archivo-latin.woff2`,
  `assets/fonts/inter-latin.woff2`). Le CSS n'est plus bloquant au premier rendu.
- **Sous-ensembles latins seuls** : les deux `@font-face` « latin extended » (117 676 octets)
  ont été supprimés — un contrôle automatique du code page par code page confirme qu'aucun
  caractère de la page n'utilise ces plages (accents français, tirets, espaces insécables, « »).
  Les polices passent de 200 865 à 83 184 octets.
- **Images** : les 13 visuels sont ré-encodés en WebP q78 à leur taille d'affichage (800 × 600
  pour les cartes et l'atelier, 1600 × 900 pour le bandeau) — 683 Ko ramenés à 321 Ko.

Il reste deux leviers si la page doit descendre encore : un `srcset` en 400/800 px pour les
cartes (–100 Ko) et un WebP *AVIF* pour le bandeau (–25 Ko). La carte SVG peut aussi être
simplifiée davantage (–15 Ko) si l'on accepte des contours moins précis. Le site reste à 100 %
hors ligne.

## Accessibilité

- Responsive 320 / 390 / 768 / 1440 px, sans débordement horizontal.
- `prefers-reduced-motion` respecté (animations désactivées).
- Navigation clavier, `aria-expanded`, `aria-live`, lien d'évitement.
- Contrastes conformes AA sur les textes courants.

---

*Prototype de démonstration — les informations réelles proviennent du registre public des entreprises.*
