# template-slides

Thème LaTeX Beamer « Atelier » (v0.3) et skills Claude associés.

Thème LaTeX Beamer 16:9 qui sert d'identité visuelle pour les slides : formations, conférences et présentations scientifiques. La rigueur vient de la référence BIFOLD/TU Berlin (police, structure). Le style vient des slides Keynote d'Anne Josiane : titres qui mélangent une graisse fine et une graisse grasse, cartes arrondies, sous-titres colorés et filets verticaux.

## Deux styles

| | `style=lilas` (défaut) | `style=rouge` |
|---|---|---|
| Couleurs | violet profond, lilas, accent orange | rouge Inria, anthracite, ambre |
| Motif | « constellation » (réseau de nœuds, évoque l'IA) | « ondes » (faisceau de courbes, rappel du trait du logo) |
| Logo par défaut | Inria noir | Inria rouge |
| Titres | centrés, souligné dégradé | à gauche, barre rouge |

Aperçus : `template/exemple-lilas.pdf`, `template/exemple-rouge.pdf`.

## Démarrer une nouvelle présentation

1. Copier le dossier `template/` (ou le téléverser sur Overleaf).
2. Renommer `exemple.tex`, choisir `style=lilas` ou `style=rouge`, écrire.
3. Compiler avec XeLaTeX (Overleaf : Menu → Compiler → XeLaTeX).

## Skills Claude

`skills/slides-atelier-lilas/SKILL.md` et `skills/slides-atelier-rouge/SKILL.md` disent à Claude comment utiliser ce thème. Ils pointent vers ce dépôt pour récupérer les fichiers. Pour les (ré)installer : claude.ai → Paramètres → Capacités → Skills → importer le dossier ; ou, pour Claude Code, copier le dossier dans `~/.claude/skills/`.

Les logos Inria sont réservés à un usage dans un cadre Inria.

## Fichiers (dossier `template/`)

- `beamerthemeAtelier.sty` : le thème.
- `exemple.tex` : exemple complet. Pour le compiler en rouge, remplacer `\atlstyle` par `rouge`, ou lancer `xelatex -jobname=exemple-rouge "\def\atlstyle{rouge}\input{exemple}"`.
- `logos/` : `inria-noir.png`, `inria-rouge.png`, `inria-blanc.png`.

## Compilation

XeLaTeX ou LuaLaTeX, deux passes : `latexmk -xelatex exemple.tex`

## Options

```latex
\documentclass[aspectratio=169,xcolor=table,12pt]{beamer}
\usepackage[french]{babel}
\usetheme[style=lilas, logo=inria]{Atelier}
```

- `style` : `lilas` | `rouge`
- `logo` : `inria` (noir ou rouge selon le style) | `inria-noir` | `inria-rouge` | `inria-blanc` | `none` | chemin de fichier
- `footlogo` : `true` | `false` (petit logo en bas à gauche)
- `titles` : `center` | `left`
- `font` : `auto` (Syntax LT Std si installée, sinon Source Sans) | `sourcesans` | `inria` | `fira`

## Commandes

| Commande | Effet |
|---|---|
| `\maketitle` | page de titre |
| `\sectionslide[Module 2]{Titre}` | slide de début de module |
| `\begin{frame}{\light{Partie fine} partie grasse}` | titre fin + gras |
| `\heading{Texte}` | sous-titre coloré dans une slide |
| `\keypoint{..}` | message clé avec flèche |
| `\takeaway{..}` | à retenir, filet coloré |
| `\card[largeur]{..}` | carte arrondie (résumés) |
| `\outlinebox[largeur]{..}` | encadré à bordure colorée |
| `\metric{78 \%}{libellé}` | chiffre clé |
| `\workflow{A, B, C}` / `\workflow[step 2/.style=wfhl]{..}` | chaîne d'étapes avec flèches, étape mise en avant |
| styles TikZ `wf`, `wfhl`, `wfacc`, `wfdim`, `wfarrow`, `wfnote` | workflows sur mesure |
| `\atelierTables` + `\headrow` + `\hd{..}` | tableaux légers (en-tête teinté, lignes alternées) |
| `\setlogo{..}`, `\nologo`, `\setfooterlogo{..}`, `\addtitlelogo{..}` | logos |
| `\event{..}` | événement sur la page de titre |
| `\source{..}` | références de la slide, en petit, en bas à gauche |
| `\footerwavesfalse` / `\footerwavestrue` | masquer ou afficher les ondes du pied de page (lilas) |
| `\setsourceheight{0.068\paperheight}` | remonter les références (par exemple au-dessus d'une frise) |

Pied de page (v0.3) : ni titre ni auteur. Les références de la slide à gauche, et à droite « n / total » ; en lilas, sur quelques ondes. Le filet dégradé est collé sous le titre pour laisser plus de place au contenu.

Couleurs : `atlDark`, `atlMain`, `atlLight`, `atlAccent`, `atlSecond`, `atlCard`, `atlGrey`.
