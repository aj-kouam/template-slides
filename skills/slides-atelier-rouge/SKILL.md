---
name: slides-atelier-rouge
description: Créer des slides LaTeX Beamer dans le style Atelier rouge d'Anne Josiane (rouge Inria, anthracite, motif ondes, logo Inria rouge).
---

# Slides Atelier, style rouge

Rouge Inria (#E53516) + anthracite, dégradés rouge→ambre, motif « ondes » (rappel du trait du logo), titres à gauche avec barre rouge, logo Inria rouge. Langue des slides : français sauf demande contraire.

## Où est le thème

Source de référence : le dépôt GitHub privé **aj-kouam/template-slides**, dossier `template/` (`beamerthemeAtelier.sty`, `logos/`, `exemple.tex`, aperçus PDF). Le `README.md` du dépôt liste toutes les options et commandes.

1. Récupérer le thème :
   - Claude Code / session avec GitHub : attacher le dépôt `aj-kouam/template-slides` (add_repo) puis `git clone`, ou `gh api repos/aj-kouam/template-slides/contents/template/...`.
   - Sans accès GitHub : chercher `beamerthemeAtelier.sty` dans les fichiers du projet ou du dossier courant ; sinon demander à Anne Josiane de l'envoyer (ou le zip du dossier `template/`).
2. Lire le README et le `.sty` actuels avant d'écrire : ils font foi si ce skill diverge.
3. Copier `template/` (sty + logos) dans le dossier de la nouvelle présentation.

## Préambule

```latex
\documentclass[aspectratio=169,xcolor=table,12pt]{beamer}
\usepackage[french]{babel}
\usetheme[style=rouge, logo=inria]{Atelier}
\title{...}\subtitle{...}
\author[Nom court]{Nom complet}\institute{Inria}
\event{...}\date{...}
```

Logo : `logo=inria` (rouge) dans un cadre Inria/professionnel ; `logo=inria-noir` si le rouge gêne ; `logo=none` pour un cadre personnel ou non lié à Inria. Partenaires : `\addtitlelogo{fichier}`. Demander si le cadre n'est pas clair.

## Éléments

- `\maketitle`, `\sectionslide[Module N]{Titre}` au début de chaque module.
- Titres fin + gras : `\begin{frame}{\light{Partie fine} partie grasse}`.
- `\heading{..}` sous-titre coloré ; `\keypoint{..}` message clé ; `\takeaway{..}` à retenir ; `\card{..}` cartes de résumé ; `\outlinebox{..}` encadré ; `\metric{valeur}{libellé}` chiffres clés.
- Workflow : `\workflow[step 3/.style=wfhl]{A, B, C, D}` ou TikZ avec les styles `wf`, `wfhl`, `wfacc`, `wfdim`, `wfarrow`, `wfnote`.
- Tableaux légers : `\atelierTables` puis `\headrow \hd{Col} & ...`.
- Filet vertical entre colonnes : `\tikz\draw[atlMain,line width=1pt](0,0)--(0,3cm);`.
- Emphase : `\textbf{}` pour les mots clés, `\alert{}` (rouge) avec parcimonie : le rouge est déjà la couleur principale.

## Rédaction

- Une idée par slide, 3 à 5 puces courtes, conclusion en `\keypoint`.
- Références réelles et vérifiées uniquement (auteur, titre, venue, année) ; ne jamais inventer un chiffre ou une source.

## Compiler et vérifier

1. `latexmk -xelatex fichier.tex` (XeLaTeX ou LuaLaTeX, deux passes). Sans TeX : `apt-get install texlive-xetex texlive-latex-extra texlive-fonts-extra texlive-lang-french`. Overleaf : Menu → Compiler → XeLaTeX.
2. `grep '^!' fichier.log` doit être vide.
3. Rendre en PNG (`pdftoppm -r 60 -png`) et regarder : débordements, texte sur le pied de page, « logo manquant ».
4. Livrer `.tex` + `.pdf`.
