# Fiches de révision : Neural Networks and Deep Learning (ESILV A4 DIA, semestre 1)

Projet de fiches de révision en LaTeX, **en français**, construites à partir des documents du cours.
Les termes techniques restent en anglais quand le cours et les annales les emploient ainsi (*forward pass*, *dropout*,
*weight decay*, *padding*, *stride*…), avec le terme français entre parenthèses à la première occurrence quand il existe
(« rétropropagation (*backpropagation*) »).

L'examen final porte sur quatre thèmes : fondamentaux des réseaux de neurones, rétropropagation, régularisation, CNN,
plus des questions sur les TP. Deux annales servent de modèle (`exercices/EXAM_2025-2026_NNDL.pdf`,
`exercices/RATTRAPAGE_2025-05_DL.pdf`) ; l'examen de cette année a le même format, **sans QCM**.

## Arborescence

```
lectures/        # slides du cours (sources, lecture seule)
exercices/       # énoncés des TP (labs) et annales en PDF (sources, lecture seule)
fiches/
  preambule.tex  # préambule commun à toutes les fiches
  README.md      # index des fiches, conventions, points signalés
  cours/         # Cn_<theme>.tex : une fiche par thème de l'examen
  td/            # Labn_<theme>.tex : une fiche de rappels par TP
  methodes/      # Mn_<theme>.tex : fiches méthode (« comment traiter tel type de question »)
  formulaires/   # F_<theme>.tex : formulaires (activations, pertes, couches Keras)
  corriges/      # corrigés rédigés des TP et des annales
```

Ne jamais modifier `lectures/` ni `exercices/`. Les PDF compilés sont versionnés à côté des `.tex`.

## Règles générales

- **Fidélité aux sources.** Tout énoncé vient des slides, d'un énoncé de TP ou d'une annale. On cite la source en tête de
  fiche (« Sources : slides CH3, p. 24–26 ; annale 2025–2026, ex. 3 »).
- **Hors cours.** Tout résultat standard absent des documents du dossier est signalé : environnement `horscours`, ou
  mention « hors cours » / « standard » dans le texte. Ne jamais faire passer un résultat extérieur pour du cours.
  Si les slides d'un chapitre manquent dans `lectures/`, sa fiche est rédigée à partir des annales et du contenu standard
  et le dit dans sa ligne de sources ; on la réaligne sur les slides dès qu'ils sont ajoutés. Les slides CH1, CH2 et CH4
  n'ont pas de numéro utilisable : les citer par page du PDF ; CH3 par son numéro imprimé.
- **Sources douteuses.** Si une slide ou un énoncé paraît faux, ambigu ou incohérent : on le reproduit ou on choisit une
  lecture raisonnable, on l'explique dans un encadré `alerte` (« Attention à l'énoncé ») ou une courte « Remarque sur
  l'énoncé », on laisse un commentaire `% À VÉRIFIER : <raison>` dans le source, et on l'ajoute à la section
  « Points signalés dans les sources » du README. Vérifier sur le PDF avant d'affirmer qu'il y a une erreur.
- **Numérotation.** Un seul compteur par fiche, préfixé par l'identifiant de la fiche : « C2.5 » = énoncé n°5 de la
  fiche C2. Les fiches de TP, les fiches méthode et les corrigés renvoient aux fiches de cours par ces numéros (« par la
  récurrence des deltas (C2.6) »). Vérifier chaque renvoi dans le PDF compilé : un renvoi faux est pire que pas de renvoi.
  Un renvoi vers une autre fiche s'écrit `\renvoi{C2.6}{C2:recurrence}` : le premier argument est le numéro affiché, le
  second le `\label` de l'énoncé visé (non affiché), ce qui permet de contrôler les numéros en comparant aux `.aux`.
- **Notation.** Celle des slides CH3 : `θ` (tous les paramètres), `h_θ(x)` (sortie), `W^(ℓ)`, `b^(ℓ)`, pré-activation
  `z^(ℓ)`, activation `a^(ℓ)`, fonction d'activation `σ`, `δ^(ℓ) = ∂L/∂z^(ℓ)`, learning rate `η`, coefficient de
  régularisation `λ`, perte d'un exemple `ℓ(·,·)`, perte moyenne `L`. Les annales écrivent `X` pour l'activation, `Δ`
  pour `δ`, `g` pour `σ` et `w0` pour le biais : donner la correspondance quand on traite une annale. Le cours emploie deux
  conventions de signe pour le delta (`δ = ∂L/∂z` avec `w ← w − η δ a`, ou `δ = −∂L/∂z` avec `w ← w + α a δ` dans
  l'« Example 2 » de CH2 et le Lab 2) : dire laquelle on suit (C2.8). Convolution : `K` filtres de taille `F` (slides CH4).
- **Valeurs numériques.** Virgule décimale, 3 ou 4 chiffres significatifs, calculs intermédiaires gardés avec plus de
  précision que le résultat affiché (l'examen autorise la calculatrice).

## Préambule (`fiches/preambule.tex`)

Chaque fiche commence par :

```latex
\documentclass[11pt,a4paper]{article}
\input{../preambule.tex}
\begin{document}
\fiche{C2}{Titre français}{Titre anglais du cours}
```

Environnements disponibles (tous sur le même compteur) : `definition`, `theoreme`, `proposition`, `lemme`,
`corollaire`, `exemple`, `remarque`, `horscours` ; `idee` (idée de preuve, petit texte) ; encadrés `piege`
(« Pièges classiques »), `liens` (« Liens entre notions »), `methode`, `alerte` (« Attention à l'énoncé ») ;
pour les TP et annales : `exo[titre]` et les amorces `\outils`, `\meth`, `\indic`, `\rep` ; code Keras dans
`lstlisting`, et `\code{...}` dans le texte.

Utiliser les macros de notation du préambule (`\Lc`, `\lay{\ell}`, `\T`, `\had`, `\relu`, `\softmax`, `\yhat`,
`\dpart{}{}`…) plutôt que de les réécrire. Ajouter une macro au préambule si elle sert dans plusieurs fiches, en local
sinon. Schémas de réseaux et de convolutions en TikZ ; graphes de fonctions en `pgfplots` (chargé dans la fiche).

## Fiches de cours (`cours/Cn_*.tex`)

- Une fiche par thème de l'examen : C1 fondamentaux, C2 rétropropagation, C3 régularisation et optimisation, C4 CNN.
- Ligne de sources en italique, puis sections `\section*{1. ...}` suivant l'ordre du cours.
- Définitions et résultats **avec toutes leurs hypothèses**, énoncés de façon autonome. Une `idee` de preuve courte
  quand elle aide à retenir ou sert en exercice (l'annale demande de « démontrer » les formules des deltas).
- `remarque` pour les compléments du cours ; `horscours` pour les résultats extérieurs utiles.
- En fin de fiche : encadré `piege` (erreurs fréquentes) et encadré `liens` (liens avec les autres fiches, par numéro).
- Dense mais lisible : listes, formules en display pour les résultats importants, pas de longs paragraphes.

## Fiches de TP (`td/Labn_*.tex`)

À lire **avant** de refaire le TP : ce sont des rappels, **pas un corrigé**.

- En tête : « À lire avant de refaire le TP. Renvois : « C3.9 » = fiche C3, énoncé n°9. Fiches associées : … ».
- Un `exo[titre]` par partie ou groupe de questions de l'énoncé, même numérotation, contenant :
  - `\outils` : les résultats du cours utilisés, avec leurs numéros ;
  - `\meth` : la méthode ou l'astuce (fonction Keras à utiliser, piège de dimension), sans dérouler la solution ;
  - `\indic` : si besoin, un coup de pouce sur le point bloquant ;
  - `\rep` : **seulement pour les calculs** (nombre de paramètres, forme d'un tenseur), le résultat pour s'autocorriger.
- En fin de fiche : tableau « Synthèse : type de question → méthode » (`tabularx`, `booktabs`), et la liste des
  questions de cours que le TP peut inspirer à l'examen.

## Fiches méthode (`methodes/Mn_*.tex`)

Une fiche par type d'exercice d'annale. Chaque méthode est un encadré numéroté sur le compteur de la fiche (« M2.3 »)
qui donne : quand l'utiliser, la recette en étapes, un exemple court entièrement calculé, et l'exercice d'annale où elle
sert. Terminer par un tableau « type de question → méthode ».

## Corrigés (`corriges/*_corrige.tex`)

À lire **après** avoir cherché. Rédigés comme une **copie d'examen** qui aurait tous les points.

Macros locales en tête de fichier :

```latex
\newtcolorbox{resultat}{enhanced,breakable,sharp corners,boxrule=0.5pt,colback=white,colframe=black,left=4pt,right=4pt,top=2pt,bottom=2pt}
\newcommand{\question}[2]{\par\medskip\noindent\textbf{\ifx\relax#1\relax Question.\else Question~#1.\fi}~\textit{#2}\par\smallskip}
```

Fond :
- Même numérotation que l'énoncé ; rappeler brièvement la question avec `\question{n}{...}`.
- Calculs numériques : écrire la formule littérale, puis l'application numérique, puis le résultat ; garder les
  pré-activations `z` à côté des activations, elles resservent dans la passe arrière.
- Démonstrations (formules des deltas) : annoncer, poser les notations, appliquer la règle de la chaîne en nommant
  chaque facteur, conclure, puis encadrer le résultat dans `resultat`.
- Questions de cours et anciens QCM : la bonne réponse, puis une justification en une à trois phrases, rédigée comme
  une réponse à une question ouverte (l'examen de cette année n'a pas de QCM).
- Pas de variantes de solution, pas de méta-commentaires.

Forme (aération) :
- **Une transformation par ligne** dans les calculs (`align*`), avec la justification à droite quand elle n'est pas
  évidente.
- Paragraphes courts ; aucune formule importante noyée dans une phrase, la mettre en display.

## Workflow

1. Lire les sources concernées (slides, énoncé PDF, annale) **avant** d'écrire. Pour un TP ou une annale, identifier
   les fiches de cours utilisées et les lire pour avoir les bons numéros.
2. Rédiger la fiche.
3. Compiler et corriger toutes les erreurs ; regarder aussi les `Overfull \hbox` notables et les renvois `??`.
4. Pour un corrigé, une `\rep` ou un exemple chiffré : refaire chaque calcul indépendamment (script Python/NumPy dans
   un répertoire temporaire, jamais dans le dépôt). Pour les corrigés, faire relire le fond par un agent indépendant
   qui refait les calculs sans voir les miens, et signaler dans le README ce qui a été relu.
5. Mettre à jour `fiches/README.md` : tableau des fiches (fichier, contenu, source), tableau des corrigés (pages,
   points d'énoncé signalés), section « Points signalés dans les sources », ordre de révision conseillé.

## Compilation

```sh
cd fiches/cours        && latexmk -pdf *.tex
cd ../td               && latexmk -pdf *.tex
cd ../methodes         && latexmk -pdf *.tex
cd ../formulaires      && latexmk -pdf *.tex
cd ../corriges         && latexmk -pdf *.tex
latexmk -c             # nettoie les auxiliaires, garde les PDF
```

Ne pas committer les fichiers auxiliaires (`.aux`, `.log`, `.fls`, `.fdb_latexmk`, `.out`, `.synctex.gz`).
