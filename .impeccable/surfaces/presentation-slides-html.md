---
version: 1
slug: "presentation-slides-html"
primary_target: "presentation/slides.html"
related_targets: []
---

# Surface: diaporama de soutenance (presentation/slides.html)

Mode: Read. Public : jury académique Télécom Paris, projeté puis rendu en PDF 16:9. 6 diapositives imposées (0 membres, 1 besoins métier, 2 besoins techniques, 3 architecture, 4 risques). Contraintes : éditable à la main (HTML + CSS, un seul fichier), export PDF via Chrome, aucun chiffre inventé, membres en emplacements [Prénom Nom].

## Direction contract

THESIS: Un diaporama composé comme une affiche du style typographique international : une grille stricte à 12 colonnes porte tout, et le contenu est rangé, pas décoré. Refuse le diaporama par défaut (titre + liste à puces centrée, cartes à ombre, icônes décoratives, dégradés).

OWN-WORLD: Blanc pur, encre quasi noire, un seul ton d'accent bleu outremer à engagement total (raise, donor: Art Paul magazine program — une seule couleur d'encre, utilisée partout où une chose compte). Grotesque Archivo en graisses 400/600/800, chiffres tabulaires, JetBrains Mono pour les identifiants techniques. Filets de 1 px et de 4 px, aucune boîte, aucune ombre, aucun arrondi : on groupe par la grille et l'espace (raise, donor: cathode numeral stack — aucun encadré, le regroupement vient de la densité). Contraste d'échelle d'affiche : numéro de section géant contre texte courant (raise, donor: Emigre specimen — la même forme répétée à plusieurs échelles).

STORY: Le jury comprend en 5 diapos quoi, pour qui, comment, et ce qui peut mal tourner ; il distingue sans effort métier et technique ; le schéma d'architecture se lit sans l'orateur.

FIRST VIEWPORT: Diapo 0, 1280×720 : numéro « 00 » en outremer, 96 px, colonnes 1–4 en haut à gauche ; titre FactorySense 96 px graisse 800, colonnes 1–9 ; sous-titre colonnes 1–7 ; filet de 4 px pleine largeur au-dessus des membres, ancré en bas comme un bloc signature (amendé après revue : le titre garde tout le blanc central) ; sous le filet, membres en 4 colonnes égales, cours et date à droite.

FORM: Grille suisse, candidat 1 de ma liste ordonnée (choix utilisateur, pick) ; seed 5f9e863d.

FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance
