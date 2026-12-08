---
name: FactorySense — diaporama de soutenance
description: Grille suisse, blanc pur, encre noire, un seul outremer.
colors:
  paper: "#ffffff"
  ink: "#111111"
  ink-2: "#4a4a4a"
  ink-3: "#6b6b6b"
  rule: "#d6d6d6"
  accent: "#1f36c7"
  desk: "#e9e9e9"
typography:
  numeral:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "96px"
    fontWeight: 800
    lineHeight: 0.78
    letterSpacing: "-0.04em"
  title:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "44px"
    fontWeight: 800
    lineHeight: 1
    letterSpacing: "-0.025em"
  cover-title:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "96px"
    fontWeight: 800
    lineHeight: 0.9
    letterSpacing: "-0.04em"
  lead:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "30px"
    fontWeight: 600
    lineHeight: 1.18
    letterSpacing: "-0.015em"
  heading:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "19px"
    fontWeight: 800
    lineHeight: 1.2
  body:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.4
  table:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.3
  table-head:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "15px"
    fontWeight: 800
  caption:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "12px"
    fontWeight: 400
  code:
    fontFamily: "JetBrains Mono, ui-monospace, monospace"
    fontSize: "0.86em"
    fontWeight: 400
rounded:
  none: "0"
spacing:
  page-top: "52px"
  page-side: "64px"
  page-bottom: "36px"
  gutter: "24px"
  rule-gap: "10px"
components:
  section-heading:
    textColor: "{colors.ink}"
    typography: "{typography.heading}"
  section-heading-graded:
    textColor: "{colors.accent}"
    typography: "{typography.heading}"
  data-store:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.paper}"
    rounded: "{rounded.none}"
---

# Design System: FactorySense — diaporama de soutenance

Portée : ce document décrit uniquement le monde du diaporama (`presentation/slides.html`). Le tableau de bord web (`frontend/`) est une autre surface, avec son propre style, non couverte ici.

## Overview

Un diaporama composé comme une affiche du style typographique international. Une grille stricte de 12 colonnes porte tout ; le contenu est rangé, pas décoré. Aucune boîte, aucune ombre, aucun arrondi : on groupe par la grille, l'espace et des filets. Le contraste d'échelle entre les numéros de diapositive (96 px) et le texte courant (17–18 px) donne à chaque diapo son point d'entrée.

Toutes les dimensions sont exprimées en pixels d'une maquette 1280 × 720 et converties par l'unité `--u` (`100cqw / 1280`), ce qui garde les proportions exactes à l'écran comme à l'impression.

## Colors

### Primary
- **Outremer** `#1f36c7` : la seule couleur. Elle marque ce qui compte pour le jury : les numéros de diapositive, un titre de colonne « évalué » par diapo (bénéfices, données à sécuriser, déploiement, « dans le prototype »), et les composants avec état dans les schémas.

### Neutral
- **Papier** `#ffffff` : le fond de chaque diapositive, blanc pur.
- **Encre** `#111111` : texte, filets forts, contours de schéma.
- **Encre 2** `#4a4a4a` : texte secondaire (8,9:1 sur blanc).
- **Encre 3** `#6b6b6b` : pieds de page et zones pointillées (5,3:1).
- **Filet** `#d6d6d6` : séparateurs entre lignes de liste et de tableau.
- **Bureau** `#e9e9e9` : le fond d'écran autour des diapositives, écran seulement ; il disparaît à l'impression.

### Named Rules
- **Une seule encre de couleur.** Jamais de seconde teinte, ni de couleur de statut. La gravité s'exprime par les mots et la graisse.
- **L'accent se mérite.** Au plus un titre de colonne en outremer par diapositive, en plus du numéro.

## Typography

Archivo (Google Fonts) en 400, 500, 600 et 800, avec chiffres tabulaires activés partout. JetBrains Mono est réservé aux identifiants réels : commandes, noms de fichiers, `LISTEN/NOTIFY`.

### Hierarchy
- **Numéro** 96 px / 800 / −0,04em, outremer.
- **Titre de diapo** 44 px / 800 / −0,025em, aligné sur la ligne de base du numéro.
- **Titre de couverture** 96 px / 800.
- **Chapeau** 30 px / 600 (22–24 px pour une conclusion sous un tableau).
- **Titre de colonne** 19 px / 800, souligné d'un filet 1 px.
- **Texte** 18 px / 400 / 1,4 ; **tableaux** 17 px ; **en-têtes de tableau** 15 px / 800.
- **Pied de page** 12 px, encre 3.

### Named Rules
- **Pas de surtitre.** Un titre porte son propre poids ; aucune étiquette au-dessus.
- **Rien sous 15 px** dans le contenu projeté, hors pied de page.

## Layout

- Page 1280 × 720 ; marges 52 / 64 / 36 px ; 12 colonnes, gouttière 24 px.
- En-tête en sous-grille : numéro sur les colonnes 1–2, titre à partir de la colonne 3, filet de 4 px dessous.
- Le corps démarre 28 px sous le filet ; le pied de page est séparé par un filet 1 px.
- Deux colonnes égales (1–6 / 7–12) pour opposer deux listes ; trois colonnes (1–4 / 5–8 / 9–12) pour trois publics ; 7 + 5 colonnes pour un schéma avec son commentaire.
- Impression : `@page { size: 1280px 720px; margin: 0 }`, une diapositive par page.

## Elevation & Depth

Aucune. Pas d'ombres, pas de flou. La profondeur n'existe que dans les schémas, sous forme de contours empilés (voir Components).

## Shapes

Angles droits partout. Filets de 1 px (structure) et de 4 px (en-tête, couverture).

## Components

### Tableau à filets
Filet noir 1 px sous l'en-tête et sous la dernière ligne, filets gris entre les lignes, aucune bordure verticale, première colonne en 600.

### Liste à filets
Éléments séparés par des filets gris, ouverture en gras : « **Sujet** : explication ».

### Schéma d'architecture (SVG)
- Service sans état : contour noir 1,5 px ; répliqué, il est dessiné avec deux contours empilés décalés de 4 px (symbole ×N, expliqué en légende).
- Service avec état : aplat outremer, texte blanc.
- Zone d'infrastructure existante : pointillé gris ; cible hors prototype : tirets noirs.
- Flèches noires 1,5 px, libellés 15 px encre 2 ; noms 18 px / 800.

## Do's and Don'ts

### Do:
- Écrire uniquement ce que le prototype fait réellement ; marquer « cible, hors prototype » ce qui relève de la production.
- Garder chaque diapositive dans sa page : raccourcir le texte plutôt que réduire la taille.

### Don't:
- Ajouter cartes, icônes, dégradés ou une seconde couleur.
- Utiliser la chasse fixe pour « faire technique » en dehors d'identifiants réels.
- Inventer des chiffres (économies, taux de disponibilité).
