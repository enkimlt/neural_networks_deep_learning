# Fiches de révision : Neural Networks and Deep Learning (ESILV A4 DIA, semestre 1)

Fiches en LaTeX, en français. Les termes techniques du cours restent en anglais (*forward pass*, *dropout*, *stride*…).

- `preambule.tex` : préambule commun (environnements `definition`, `theoreme`, `proposition`, `lemme`, `remarque`,
  `horscours`, encadrés `piege`, `liens`, `methode`, `alerte`, code Keras en `lstlisting`, macro `\renvoi`).
- `cours/` : 4 fiches de cours, une par thème de l'examen.
- `methodes/` : 3 fiches méthode, une par type d'exercice d'annale (« comment traiter tel type de question »).
- `formulaires/` : un formulaire (activations, pertes, rétropropagation, couches Keras, régularisation, optimiseurs).
- `td/` : fiches de rappels des TP, à lire **avant** de refaire le TP.
- `corriges/` : corrigés des annales et des TP, à lire **après** avoir cherché.

L'examen final porte sur quatre thèmes (fondamentaux, rétropropagation, régularisation, CNN) et sur les TP corrigés. Il a
le format des deux annales de `exercices/`, **sans QCM**.

## État des sources

| Chapitre | Slides dans `lectures/` | Conséquence |
|---|---|---|
| 1. Neural network fundamentals | absents | C1 rédigée à partir du rappel des slides CH3, des annales et du contenu standard |
| 2. Backpropagation | absents | C2 rédigée à partir de la slide de rappel CH3 p. 7, des annales et du contenu standard |
| 3. Regularization and optimization | `CH3_Regularization_and_Optimization.pdf` (71 slides) | C3 fidèle aux slides |
| 4. CNN | absents | C4 rédigée à partir du rattrapage de mai 2025 et du contenu standard |

TP : seul l'énoncé du Lab 3 est dans `exercices/` ; sa correction officielle n'y est pas. Les TP 1, 2 et 4 manquent.
Quand un document arrive : le déposer dans `lectures/` ou `exercices/`, réaligner la fiche concernée sur sa notation, et
mettre ce tableau à jour.

## Compilation

```sh
cd fiches/cours        && latexmk -pdf *.tex
cd ../methodes         && latexmk -pdf *.tex
cd ../formulaires      && latexmk -pdf *.tex
cd ../td               && latexmk -pdf *.tex
cd ../corriges         && latexmk -pdf *.tex
latexmk -c             # nettoie les fichiers auxiliaires (garde les PDF)
```

Paquets nécessaires : `tcolorbox`, `pgf`/`tikz`, `pgfplots`, `listings`, `enumitem`, `mathtools`, `fancyhdr`,
`babel-french`, `booktabs`.

## Conventions

- **Numérotation** : un seul compteur par fiche, préfixé par la fiche. « C2.6 » désigne l'énoncé n°6 de la fiche C2 (le
  théorème des quatre équations de la rétropropagation). Les fiches méthode, les fiches de TP et les corrigés renvoient
  aux fiches de cours par ces numéros, écrits `\renvoi{C2.6}{C2:bp}` dans le source : le second argument est le `\label`
  visé, ce qui a permis de vérifier automatiquement tous les renvois.
- **Notation** : celle des slides CH3. `θ` paramètres, `h_θ(x)` sortie, `W^(ℓ)`, `b^(ℓ)`, pré-activation `z^(ℓ)`, activation
  `a^(ℓ)`, fonction d'activation `σ`, `δ^(ℓ) = ∂L/∂z^(ℓ)`, learning rate `η`, coefficient de régularisation `λ`.
  Les annales écrivent `X` pour l'activation, `Δ` pour `δ`, `g` pour `σ`, `w0` ou « intercept » pour le biais.
- **Hors cours** : tout résultat absent des documents du dossier est signalé « Hors cours » ou « standard ».
- **% À VÉRIFIER** : commentaire LaTeX laissé dans le source là où une slide ou un énoncé paraît incohérent ou ambigu
  (détail dans les encadrés « Attention à l'énoncé » et dans la dernière section de ce fichier).
- **Valeurs numériques** : virgule décimale, 4 chiffres significatifs ; chaque exemple chiffré a été recalculé par un
  script (NumPy), les gradients contrôlés par différences finies, les tableaux `model.summary()` comparés à Keras.

## Fiches de cours

| Fiche | Fichier | Pages | Contenu | Source |
|---|---|---|---|---|
| C1 | `cours/C1_fondamentaux.tex` | 5 | Neurone, couche dense, forward pass, activations et dérivées, théorème « sans activation le réseau est affine », ReLU contre sigmoid, sortie et perte selon la tâche, MSE et cross-entropy, descente de gradient, batch / mini-batch / SGD, paramètres et formes de sortie d'un MLP Keras | slides CH3 p. 3–7, 31, 59, 60, 65, 70–71 ; annales ; standard |
| C2 | `cours/C2_retropropagation.tex` | 5 | Règle de la chaîne, forward pass, δ = ∂L/∂z, les quatre équations de la rétropropagation avec démonstration, forme neurone par neurone, dérivées exprimées par l'activation, delta de sortie selon (perte, activation), algorithme, exemple chiffré 2-2-1, vanishing gradient, neurone ReLU mort | slide CH3 p. 7 ; annales (ex. 3 de 2025–2026, ex. 1 du rattrapage) ; standard |
| C3 | `cours/C3_regularisation_optimisation.tex` | 7 | Généralisation, overfitting, capacité, train / validation / test, early stopping, pénalité λR(θ), L2 et weight decay, L1 et sparsité, max-norm, dropout, data augmentation, hyperparamètres et K-fold, SGD, momentum, Adagrad, RMSProp, Adam, biais–variance, convexité, convergence | slides CH3 (toutes) ; Lab 3 |
| C4 | `cours/C4_cnn.tex` | 5 | Pourquoi un CNN, convolution sur un volume, taille de sortie, padding `valid` / `same`, paramètres d'une Conv2D, convolution à la main, ReLU, pooling, architecture type, `model.summary()` d'un petit CNN | rattrapage de mai 2025 (ex. 2 et 3) ; standard |

## Fiches méthode

| Fiche | Fichier | Pages | Contenu | Exercice d'annale visé |
|---|---|---|---|---|
| M1 | `methodes/M1_parametres_formes_keras.tex` | 4 | Formes de sortie et nombres de paramètres couche par couche (Dense, Flatten, Conv2D, pooling), se vérifier avec le total, questions inverses ; deux exemples complets (un MLP, un CNN) | 2025–2026 ex. 2 (4,5 pts) ; rattrapage ex. 2 (7,5 pts) |
| M2 | `methodes/M2_propagation_a_la_main.tex` | 5 | Lire le schéma, forward pass en tableau, calculatrice, perte et delta de sortie, delta d'un neurone caché, modèle de démonstration, gradients et mise à jour, contrôles, présentation de la copie ; exemple fil rouge 2-2-2-1 (tanh, sigmoid, sortie linéaire) et second exemple à sortie ReLU | 2025–2026 ex. 3 (7,5 pts) ; rattrapage ex. 1 (8,5 pts) |
| M3 | `methodes/M3_convolution_a_la_main.tex` | 4 | Identifier stride et padding, placer la fenêtre, calcul canal par canal, biais, contrôle sur une case connue, ReLU et pooling ; exemple fil rouge à deux filtres | rattrapage ex. 3 (4 pts) |

Chaque méthode donne : quand l'utiliser, la recette, un exemple entièrement calculé et l'exercice d'annale où elle sert.
Les exemples utilisent d'autres réseaux et d'autres nombres que les annales.

## Formulaire

| Fiche | Fichier | Pages | Contenu |
|---|---|---|---|
| F1 | `formulaires/F1_formulaire.tex` | 4 (paysage) | Cartes d'identité des activations avec graphes, valeurs repères de σ et tanh, sortie / perte / labels, équations de la rétropropagation, deltas de sortie, paramètres et tailles de sortie, L1 / L2 / dropout / early stopping, optimiseurs |

## Fiches de TP

| Fiche | Fichier | Pages | Contenu | Fiches associées |
|---|---|---|---|---|
| Lab3 | `td/Lab3_regularisation.tex` | 4 | IMDB (vectorisation, taille du modèle, L2, L1, dropout, augmentation de texte, early stopping), Boston Housing (normalisation, K-fold, MAE, lissage), comparaison des optimiseurs ; réponses de calcul (nombres de paramètres, itérations par epoch) ; 15 questions de cours que le TP peut inspirer | C3, C1 |

## Corrigés

`corriges/` : à lire **après** avoir cherché. Même numérotation que l'énoncé. Calculs numériques : formule littérale,
application numérique, résultat encadré. Les anciens QCM sont rédigés comme des questions ouvertes : la réponse, puis une
justification courte.

| Corrigé | Pages | Points d'énoncé signalés |
|---|---|---|
| `corriges/EXAM_2025-2026_corrige.tex` | 5 | ex. 3 : le texte dit x = (−2, 1) mais le schéma place X = 1 en haut et X = −2 en bas (seul le schéma redonne l'activation 0,98 imprimée) ; la sortie ReLU a z < 0, donc tous les Δ sont nuls |
| `corriges/RATTRAPAGE_2025-05_corrige.tex` | 5 | ex. 1 : perte non donnée (L = ½(ŷ − y)² retenue, variante cross-entropy indiquée), poids diagonaux lus près de leur neurone de départ ; ex. 3 : entrée déjà paddée, stride 2 déduit des tailles |
| `corriges/Lab3_corrige.tex` | 10 | correction officielle absente du dossier : corrigé établi à partir de l'énoncé, de C3 et d'un notebook exécuté, dont il reprend les valeurs (elles varient d'une exécution à l'autre) ; partie 1 : jeu de test utilisé comme validation ; partie 2 : `batch_size` différent entre K-fold et modèle final ; partie 3 : learning rates par défaut différents selon l'optimiseur. Se termine par les réponses aux 15 questions de cours de la fiche Lab3 |

Relecture : les valeurs des deux corrigés d'annales ont été recalculées par script (différences finies pour les deltas),
les deux tableaux `model.summary()` comparés à Keras, et la transcription de la convolution validée sur les 14 valeurs de
sortie déjà données par l'énoncé. Le fond a ensuite été relu par un relecteur indépendant, qui a relu lui-même les schémas
et refait tous les calculs à partir des seuls énoncés avant de comparer : aucun écart. Pour le corrigé du Lab 3, chaque
valeur a été rattachée par script à l'exécution du notebook et le code des listings a été exécuté ; les entraînements
eux-mêmes n'ont pas été relancés.

Les fiches de cours, les fiches méthode, le formulaire et les deux documents du Lab 3 ont aussi été relus sur le fond par un
relecteur indépendant (formules, conventions Keras contrôlées par exécution, exemples chiffrés refaits par sondage, fidélité
aux slides CH3) : aucune formule fausse ; les huit imprécisions relevées ont été corrigées. C1, C2 et C4 n'ont pu être
comparées qu'au contenu standard, faute de slides pour ces chapitres.

```sh
cd fiches/corriges && latexmk -pdf *.tex && latexmk -c
```

## Ordre de révision conseillé

1. **C1** : le vocabulaire, les activations et leurs dérivées, la sortie et la perte selon la tâche. Puis **M1** (partie
   MLP) et l'ex. 2 de l'examen 2025–2026.
2. **C2 → M2** : la rétropropagation, puis l'exemple fil rouge de M2 refait sans regarder. Ensuite l'ex. 1 du
   rattrapage, puis l'ex. 3 de l'examen 2025–2026 (avec les trois démonstrations).
3. **C4 → M1 (partie CNN) → M3** : convolution, tailles, paramètres. Ensuite les ex. 2 et 3 du rattrapage.
4. **C3** : régularisation et optimiseurs, à savoir expliquer en deux ou trois phrases. Puis la fiche **Lab3** et les
   questions de cours qu'elle liste.
5. **F1** : à relire jusqu'à le connaître par cœur (aucun document à l'examen).
6. Les deux annales en conditions réelles : rattrapage en 1 h, examen 2025–2026 en 1 h 30, les QCM rédigés comme des
   questions ouvertes.

Avant l'examen : relire tous les encadrés **« Pièges classiques »** et les tableaux **« type de question → méthode »**.

## Points signalés dans les sources

Annales :

- Examen 2025–2026, ex. 3 : le texte donne x = (−2, 1), le schéma X = 1 (neurone du haut) et X = −2 (neurone du bas).
  Seul le schéma est cohérent avec l'activation 0,98 imprimée (z = 4, σ(4) = 0,982) ; l'autre ordre donnerait σ(−5).
- Examen 2025–2026, ex. 3 : W_jk désigne le poids de la flèche qui va du neurone j vers le neurone k de la couche
  suivante, soit la transposée de la convention des slides (W^(ℓ) de taille n_ℓ × n_{ℓ−1}). Dans les formules des Δ, le
  facteur de dérivée est écrit après la somme sans parenthèses : il multiplie toute la somme.
- Examen 2025–2026, ex. 3 : le neurone de sortie ReLU reçoit z = −0,949, sa sortie et sa dérivée sont nulles, donc tous
  les Δ valent 0 (cohérent avec le Δ = 0 imprimé sur le schéma).
- Rattrapage mai 2025, ex. 1 : la fonction de perte n'est pas donnée ; les étiquettes des poids des flèches croisées sont
  ambiguës (lecture retenue : chaque étiquette est près du neurone de départ de sa flèche).
- Rattrapage mai 2025, ex. 3 : le stride n'est pas écrit (S = 2 se déduit de 7×7 → 3×3 avec K = 3) et le volume d'entrée
  affiché est déjà paddé. La sortie contient des valeurs négatives : c'est la convolution seule, sans ReLU.

Slides CH3 (numéros imprimés sur les slides) :

- Les numéros des titres ne se suivent pas, et les slides 66 à 69 sont absentes du PDF.
- p. 4 et p. 7 : l'exemple à deux couches de la p. 4 n'a pas d'activation en sortie, la p. 7 applique σ à toutes les
  couches. Les fiches laissent l'activation dépendre de la couche.
- p. 7 : la règle de la chaîne ∂L/∂a^(ℓ) = ∂L/∂a^(ℓ+1) · ∂a^(ℓ+1)/∂a^(ℓ) est une écriture symbolique (pour des
  vecteurs, c'est une somme) ; L y désigne la perte moyenne, alors que la rétropropagation se fait exemple par exemple.
- p. 8 : formules corrigées à la main sur le PDF (ℓ au lieu de L dans la somme, argmin) ; la version corrigée est reprise.
- p. 17 (early stopping) : la règle dit « p epochs sans amélioration », le pseudo-code teste `no_improve > p` et s'arrête
  donc après p + 1 epochs.
- p. 24 : « decayed linearly toward zero », alors que la décroissance est multiplicative (facteur 1 − ηλ, p. 64).
- p. 28 et 29 (dropout) : p. 28, p est la probabilité de **garder** un neurone ; l'illustration de la p. 29 parle de la
  probabilité de le mettre à zéro, comme l'argument `rate` de Keras. À 0,5 (Lab 3) les deux lectures coïncident.
- p. 31 et 47 : « SGD » désigne la version mini-batch, « Pure SGD » le cas |B| = 1 ; la colonne « Speed » ne dit pas ce
  qui est mesuré (lue comme le coût d'une mise à jour).
- p. 38 : λ y désigne l'ensemble des hyperparamètres, plus seulement le coefficient de régularisation.
- p. 50 (momentum) : v_t est appelée moyenne mobile exponentielle, mais la formule v_t ← βv_{t−1} + η∇L n'a pas de
  facteur (1 − β) et contient η ; les indices vont de t − 1 à t, contre t à t + 1 sur les slides 52, 54 et 56.
- p. 55–56 (Adam) : l'initialisation m_0 = v_0 = 0 n'est pas écrite ; v_t désigne ici le second moment, alors que c'est
  la vitesse p. 50.
- p. 57 : le tableau récapitulatif n'a pas de ligne Adagrad (reconstituée d'après la p. 52).
- p. 59 : la MSE porte un facteur ½, que la perte `mse` de Keras n'a pas.
- p. 60 et 65 : les titres disent « linear », le résultat démontré est affine.

TP :

- Lab 3, partie 1, Q6 : `(x_test, y_test)` sert de données de validation, puis à choisir l'epoch et la technique : il ne
  reste aucun jeu indépendant, contrairement au rôle du jeu de test (slides p. 14).
- Lab 3, partie 1, section 2 : le titre dit « one-hot encoding », il s'agit d'un encodage multi-hot.
- Lab 3, partie 1, Q23 : classer par meilleure `val_loss` désavantage L2, L1 et L1+L2, dont la `val_loss` affichée par
  Keras contient la pénalité.
- Lab 3, partie 2, Q1 et Q5 : l'énoncé demande des dollars sans dire que les cibles sont en milliers de dollars.
- Lab 3, partie 2, Q2 puis Q4 : la moyenne et l'écart-type sont calculés une fois sur les 404 exemples, puis le K-fold
  découpe ces mêmes exemples (fuite légère vers les folds de validation).
- Lab 3, partie 2, Q4 et Q10 : `batch_size=1` en K-fold puis `batch_size=16` pour le modèle final ; l'epoch optimale ne se
  transpose pas (303 mises à jour par epoch contre 26).
- Lab 3, partie 2, Q11 : le tableau range le K-fold parmi les techniques de régularisation, alors que c'est une méthode
  d'évaluation.
- Lab 3, partie 3 : les optimiseurs sont passés par leur nom, donc avec des learning rates par défaut différents (0,01
  pour SGD, 0,001 pour les trois autres) ; rien n'est prévu si un entraînement diverge ; Q9 classe sur le jeu de test.
