# VILLETTE VITRERIE — prototype de site vitrine

Démo **statique** réalisée pour **VILLETTE VITRERIE** (SIREN 832 723 217), vitrerie /
miroiterie à **Villette-d'Anthon (38280)**, gérée par Damien Rudeweiez.

## Ouvrir la démo

Double-cliquez sur `index.html` : le site fonctionne **hors ligne**, sans serveur, sans installation.
Aucune requête réseau, aucune police externe, aucune image distante.

## Structure

```
villette-vitrerie-demo/
├─ index.html                  page unique (toutes les sections, carte OSM inlinée)
├─ assets/
│  ├─ css/styles.css           design system + composants (45 Ko)
│  ├─ fonts/                   Archivo + Inter variables (woff2, sous-ensemble latin)
│  ├─ img/favicon.svg          logo (SVG)
│  ├─ img/photos/              13 visuels d'illustration (WebP · 300 Ko au total)
│  └─ js/main.js               animations, filtres, accordéon, formulaire, carte
├─ preview-email-hero.png      ← pièce jointe e-mail · 1200 × 973 px · 316 Ko
├─ preview-email-mobile.png    ← pièce jointe e-mail · 390 × 1 477 px · 132 Ko
├─ preview-email-full.png      ← pièce jointe e-mail · 1200 × 12 570 px · 508 Ko
├─ preview-desktop-fullres.png rendu plein format 1440 px (archive, 595 Ko)
├─ preview-hero-fullres.png    rendu plein format 1440 px (archive, 369 Ko)
├─ preview-mobile-fullres.png  rendu plein format 390 px (archive, 1,1 Mo)
└─ README.md
```

## Sections

1. En-tête collant + menu mobile + appel en un clic
2. Bandeau d'accueil (vitrine au crépuscule, voile sombre) + marqueurs de confiance
3. Chiffres clés (données registre)
4. Nos prestations (8 familles)
5. Réalisations (galerie de démonstration — **placeholder à remplacer**)
6. Zone d'intervention + **carte OSM réelle** + pastilles de communes
7. Notre méthode (5 étapes) + visuels d'atelier
8. Demande de devis (**formulaire inerte**)
9. Avis Google (5 avis réels transcrits verbatim)
10. Questions fréquentes
11. Bandeau d'appel à l'action
12. Pied de page + mentions légales

## Données d'entreprise (registre national des entreprises)

| Champ | Valeur |
|---|---|
| Raison sociale | VILLETTE VITRERIE |
| SIREN | 832 723 217 |
| SIRET (siège) | 832 723 217 00010 |
| Adresse du siège | 4 impasse des Perroquets, 38280 Villette-d'Anthon |
| Établissements | **1 seul établissement, actif** — aucun établissement fermé |
| Forme juridique | SARL (code 5499) |
| Dirigeant | Damien Rudeweiez — Gérant |
| Effectif | 1 à 2 salariés (tranche 01) — PME |
| Code NAF | 43.34Z (code NAF 2025 : 43.34H) — travaux de peinture et vitrerie |
| Immatriculation | 20 octobre 2017 — activité de l'établissement depuis le 1ᵉʳ septembre 2026 |
| Enseigne / nom commercial | **aucun enregistré au registre** |
| Coordonnées | 45.782254, 5.106696 |

**Contact vérifié** (source : fiche PagesJaunes / Mappy, poi `5a7d57b40351d1073a0a0f23`) :
téléphone **06 65 32 42 32** · e-mail **villettevitrerie@gmail.com**.

**Site web : aucun.** Les quatre domaines testés (`villettevitrerie.fr`, `vitrerie-villette.fr`,
`villette-vitrerie.fr`, `dv-vitrerie.fr`) ne résolvent pas (NXDOMAIN, aucun enregistrement NS),
et la fiche Google Business n'affiche **aucun bouton « Site web »** — uniquement Itinéraires,
Enregistrer, À proximité, Envoyer vers un téléphone, Partager.

## La carte (OpenStreetMap, statique)

La carte de la section « Zone d'intervention » est le **territoire réel**, construit à partir de
données OpenStreetMap vivante interrogées via l'API Overpass au moment de la construction :

- contours des communes (`admin_level=8`) autour de Villette-d'Anthon ;
- cours d'eau (Rhône,plans d'eau), grands axes routiers (A6, A7, A42, A43), voies ferrées, espaces verts ;
- projection **EPSG:3857** (Web Mercator), simplification **Douglas-Peucker**, découpe de la fenêtre
  par **Sutherland-Hodgman** ;
- SVG **inliné** dans `index.html` : aucun serveur de tuiles, aucune bibliothèque cartographique,
  **aucune requête externe** ;
- attribution « © les contributeurs d'OpenStreetMap » affichée sur la carte.

**Contrôles numériques effectués** (et non à l'œil) :

| Contrôle | Résultat |
|---|---|
| Marqueur du siège sur le polygone de sa commune | 6,0 px du centroïde réel de la commune |
| Adresse du siège dans le polygone de Villette-d'Anthon | **true** |
| Rivière : abscisse à 45,745 / à 45,835 | 4,8143° → 4,8361° (Δ 0,0218°, cohérent) |
| Ordre nord→sud des communes sur l'axe | Bressolles (443,9) > Balan (357,1) > **Villette-d'Anthon (242,9)** > Janneyrias (160,9) > Colombier-Saugnieu (78,8) > Satolas-et-Bonce (26,7) — **y décroissant = ordre respecté** |

Les communes mises en avant sont les **communes limitrophes réelles** de Villette-d'Anthon,
calculées par partage de frontière : **Balan, Jons, Anthon, Saint-Maurice-de-Gourdans, Pusignan,
Janneyrias** — plus les communes voisines **Meyzieu, Jonage, Loyettes**.

Les pastilles de la zone d'intervention et les communes cliquables de la carte sont liés :
cliquer une pastille surligne la commune correspondante sur la carte (et inversement), et met à jour
le libellé sous la carte. Le sélecteur utilise bien `querySelectorAll` (pas de `querySelector`
là où une liste est attendue).

## MODE TEST INTERNE

**Ce dossier est une démonstration interne de l'agence. Aucun message ne doit être envoyé au
prospect depuis ce dossier sans l'accord explicite du responsable de l'agence.**

- Le formulaire de devis est **volontairement inerte** : aucun attribut `action`, aucun point de
 'envoi, aucun `fetch` / `XMLHttpRequest` / `sendBeacon`, aucun `mailto:`. La soumission affiche
  uniquement un message de confirmation local. Rien n'est transmis.
- L'adresse e-mail du client est affichée **en texte simple** : elle n'apparaît dans aucun
  `action`, aucun champ caché, aucun attribut `data-*`.
- Le pied de page le rappelle : « formulaire non connecté, aucune donnée n'est transmise ».
- L'adresse du prospect ne doit être placée dans aucun mécanisme d'envoi.
- La démo est publiée sur une URL publique : tout ce qui est connecté pourrait être
  exploité par un visiteur, d'où l'inertie du formulaire.

## Ce que le propriétaire doit changer

### 1. Les placeholders

Tous les points à valider sont signalés par un commentaire HTML `<!-- PLACEHOLDER : … -->`
et, pour les horaires, par un astérisque visible. Les principaux :

| Où | Ce qu'il faut mettre |
|---|---|
| Horaires (pied de page) | lundi–vendredi 7h30–17h repris de l'annuaire public — **à confirmer** ; samedi et dimanche « À confirmer » |
| Catalogue des prestations | les 8 familles proposées sont cohérentes avec le code NAF 43.34Z, mais le registre ne publie pas le détail : **faire valider la liste réelle** |
| Nombre « Familles de prestations » | recaler le chiffre (8) sur le catalogue validé |
| Zone d'intervention | les communes listées sont les limitrophes réelles de la commune ; **faire confirmer** les communes réellement desservies |
| Promesse « posé par nos soins » | confirmer que la pose est faite par l'équipe ou par un poseur extérieur |
| Mention « devis gratuit » | confirmer la gratuité et l'absence d'engagement |
| Capital social | compléter le montant dans les mentions légales |
| Hébergeur | nom, adresse et téléphone de l'hébergeur |
| Enseigne | aucune enseigne n'est enregistrée : si une enseigne est utilisée, **la faire enregistrer** au registre, puis la reprendre dans le pied de page |
| Différenciants | remplacer le bloc « Ce qui nous distingue » par des éléments réels (ancienneté, garanties, moyens) |

### 2. Les photos

Les visuels actuels sont des **illustrations génériques** issues de la bibliothèque interne
(`images/vitrerie/`) — ce n'est **pas** du travail de Villette Vitrerie.

- **Section « Réalisations »** : c'est un appel à contributions. Les vignettes vectorielles doivent
  être remplacées par les **photos réelles des chantiers** (avant / après, lieu, type de vitrage).
- **Bandeau d'accueil, cartes de prestations, bande « En atelier »** : à remplacer par de vraies
  photos de l'atelier et des chantiers.
- Une ligne discrète le rappelle déjà sur la page : « Visuels d'illustration — ils seront remplacés
  par les photos de vos chantiers. »

### 3. Le domaine

Le client n'a aujourd'hui **aucun site web**. À faire :

1. choisir un nom de domaine (par exemple `villettevitrerie.fr` — à vérifier, les variantes testées
   ne sont pas enregistrées) ;
2. faire pointer le DNS vers l'hébergeur, installer un certificat TLS ;
3. vérifier que le siège est **le seul établissement** à mentionner : le registre n'enregistre aucun
   établissement fermé, donc aucun ancien site à rediriger.

### 4. Le téléphone et l'e-mail

Les coordonnées affichées (06 65 32 42 32, villettevitrerie@gmail.com) proviennent de la fiche
PagesJaunes / Mappy : **les faire confirmer** par le client, puis les remplacer partout dans
`index.html` (en-tête, pied de page, section contact, questions fréquentes).

### 5. La carte

Si la zone d'intervention évolue, la carte doit être reconstruite : les contours viennent d'OSM et
ne se mettent pas à jour tout seuls. Les communes cliquables et les pastilles sont pilotés par le
bloc `TOWNS` de `assets/js/main.js` (une entrée par commune : titre, texte, note) et par les
attributs `data-town` des pastilles (`#pills`) et des communes (`data-town` sur les `<path>`).
