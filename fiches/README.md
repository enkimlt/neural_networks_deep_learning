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

| Chapitre | Slides dans `lectures/` | Fiche |
|---|---|---|
| 1. Intro to Deep Learning | `CH1_Intro_to_Deep_Learning.pdf` (103 pages, sans numéro imprimé) | C1 |
| 2. Backpropagation | `CH2_Backpropagation.pdf` (65 pages, sans numéro imprimé) | C2 |
| 3. Regularization and optimization | `CH3_Regularization_and_Optimization.pdf` (71 slides numérotées) | C3 |
| 4. CNN | `CH4_CNN.pdf` (81 pages : slides de CS231n, Lecture 7, 2016) | C4 |

Les slides CH1, CH2 et CH4 sont citées par leur page dans le PDF (« slides CH2, p. 56 »), les slides CH3 par leur numéro
imprimé. C1, C2 et C4 avaient d'abord été rédigées sans leurs slides ; elles ont été réalignées dessus (notation du cours
en correspondance, exemples des slides, citations).

TP : énoncés des Lab 1 à 4 dans `exercices/` (le Lab 1 est un notebook à trous). **Aucune correction officielle n'est dans
le dossier** : les corrigés des TP sont établis à partir des énoncés et des fiches de cours, et leur code a été exécuté.
Manquent aussi `BostonHousing.csv` (Lab 1, reconstitué depuis `keras.datasets`) et `seeds_dataset.csv` (Lab 2).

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
  Les annales écrivent `X` pour l'activation, `Δ` pour `δ`, `g` pour `σ`, `w0` ou « intercept » pour le biais. Chaque fiche
  de cours donne un tableau de correspondance avec la notation des slides de son chapitre (C1.4, C2.3, tête de C4).
- **Deux conventions de signe pour le delta** (C2.8). Convention « gradient » : `δ = ∂L/∂z`, mise à jour `w ← w − η δ_j a_i`
  (slides CH3 p. 7, théorie de CH2, examen 2025–2026). Convention « erreur » : `δ = −∂L/∂z`, soit `δ = y − a` en sortie,
  mise à jour `w ← w + α a_i δ_j` (« Example 2 » des slides CH2, Lab 2). Mêmes poids à l'arrivée, signes des deltas
  opposés : suivre la définition de l'énoncé.
- **Convolution** : notation des slides CH4 (p. 35), `K` filtres de taille `F×F`, stride `S`, padding `P`. Le Lab 4 écrit
  `m×n` pour le filtre, `C_i` et `C_o` pour les profondeurs.
- **Hors cours** : tout résultat absent des documents du dossier est signalé « Hors cours » ou « standard ».
- **% À VÉRIFIER** : commentaire LaTeX laissé dans le source là où une slide ou un énoncé paraît incohérent ou ambigu
  (détail dans les encadrés « Attention à l'énoncé » et dans la dernière section de ce fichier).
- **Valeurs numériques** : virgule décimale, 4 chiffres significatifs ; chaque exemple chiffré a été recalculé par un
  script (NumPy), les gradients contrôlés par différences finies, les tableaux `model.summary()` comparés à Keras.

## Fiches de cours

| Fiche | Fichier | Pages | Contenu | Source |
|---|---|---|---|---|
| C1 | `cours/C1_fondamentaux.tex` | 6 | Perceptron, activations et dérivées, couche dense, forward pass, théorème « sans activation le réseau est affine », ReLU contre sigmoid, perte d'un exemple et perte empirique, MSE et cross-entropy, sortie et perte selon la tâche, descente de gradient, batch / mini-batch / SGD, ce que CH1 annonce (rétropropagation, learning rate, régularisation), paramètres et formes de sortie d'un MLP Keras ; exemples des slides (perceptron p. 17–21, « Will I pass this class? ») | slides CH1 ; rappels de CH3 ; annales |
| C2 | `cours/C2_retropropagation.tex` | 6 | Perte, descente de gradient, règle de la chaîne, forward pass, δ = ∂L/∂z, les quatre équations de la rétropropagation avec démonstration, forme neurone par neurone, **les deux conventions de signe**, dérivées exprimées par l'activation, delta de sortie selon (perte, activation), « 1D example » et « Example 2 » des slides (ce dernier est le réseau du rattrapage 2025, ex. 1), vanishing gradient, neurone ReLU éteint ou mort | slides CH2 ; slide CH3 p. 7 ; annales ; Lab 2 |
| C3 | `cours/C3_regularisation_optimisation.tex` | 7 | Généralisation, overfitting, capacité, train / validation / test, early stopping, pénalité λR(θ), L2 et weight decay, L1 et sparsité, max-norm, dropout, data augmentation, hyperparamètres et K-fold, SGD, momentum, Adagrad, RMSProp, Adam, biais–variance, convexité, convergence | slides CH3 (toutes) ; Lab 3 |
| C4 | `cours/C4_cnn.tex` | 6 | Pourquoi un CNN, convolution sur un volume, carte d'activation, taille de sortie, zero padding, paramètres d'une couche CONV et ses quatre hyperparamètres, convolution à la main, pooling, couche FC et architecture type, CNN CIFAR-10 des slides, études de cas (LeNet-5, AlexNet, ZFNet, VGG, GoogLeNet, ResNet), connexion résiduelle, batch normalization, global average pooling et transfer learning (Lab 4) | slides CH4 ; Lab 4 ; rattrapage de mai 2025 |

## Fiches méthode

| Fiche | Fichier | Pages | Contenu | Exercice d'annale visé |
|---|---|---|---|---|
| M1 | `methodes/M1_parametres_formes_keras.tex` | 4 | Formes de sortie et nombres de paramètres couche par couche (Dense, Flatten, Conv2D, pooling), se vérifier avec le total, questions inverses ; deux exemples complets (un MLP, un CNN) | 2025–2026 ex. 2 (4,5 pts) ; rattrapage ex. 2 (7,5 pts) |
| M2 | `methodes/M2_propagation_a_la_main.tex` | 5 | Lire le schéma, forward pass en tableau, calculatrice, perte et delta de sortie, delta d'un neurone caché, modèle de démonstration, gradients et mise à jour, contrôles, présentation de la copie ; exemple fil rouge 2-2-2-1 (tanh, sigmoid, sortie linéaire) et second exemple à sortie ReLU | 2025–2026 ex. 3 (7,5 pts) ; rattrapage ex. 1 (8,5 pts) |
| M3 | `methodes/M3_convolution_a_la_main.tex` | 4 | Identifier stride et padding, placer la fenêtre, calcul canal par canal, biais, contrôle sur une case connue, ReLU et pooling ; exemple fil rouge à deux filtres | rattrapage ex. 3 (4 pts) ; Lab 4 |

Chaque méthode donne : quand l'utiliser, la recette, un exemple entièrement calculé et l'exercice d'annale où elle sert.
Les exemples utilisent d'autres réseaux et d'autres nombres que les annales.

## Formulaire

| Fiche | Fichier | Pages | Contenu |
|---|---|---|---|
| F1 | `formulaires/F1_formulaire.tex` | 4 (paysage) | Cartes d'identité des activations avec graphes, valeurs repères de σ et tanh, sortie / perte / labels, équations de la rétropropagation, deltas de sortie, paramètres et tailles de sortie, L1 / L2 / dropout / early stopping, optimiseurs |

## Fiches de TP

À lire **avant** de refaire le TP : outils du cours, méthode, indication, réponses de calcul seulement. Chaque fiche se
termine par un tableau « type de question → méthode » et par une liste de questions de cours que le TP peut inspirer à
l'examen (les réponses sont dans le corrigé).

| Fiche | Fichier | Pages | Contenu | Fiches associées |
|---|---|---|---|---|
| Lab1 | `td/Lab1_dnn_keras.tex` | 4 | Régression sur Boston Housing (normalisation, modèle 13–64–64–1, `compile` / `fit` / `evaluate` / `predict`, historique, early stopping et `ModelCheckpoint`), classification sur CIFAR-10 avec un réseau dense, devoir Fashion-MNIST | C1, C3 |
| Lab2 | `td/Lab2_backpropagation.tex` | 4 | Réseau et rétropropagation en Python pur : structure de données, `activate`, `transfer`, forward, deltas, mise à jour, entraînement, prédiction ; généralisations (activations, softmax, cross-entropy, plusieurs couches) ; les conventions du TP | C2, C1 |
| Lab3 | `td/Lab3_regularisation.tex` | 4 | IMDB (vectorisation, taille du modèle, L2, L1, dropout, augmentation de texte, early stopping), Boston Housing (normalisation, K-fold, MAE, lissage), comparaison des optimiseurs | C3, C1 |
| Lab4 | `td/Lab4_cnn.tex` | 4 | CIFAR-10 : réseau dense de référence, régularisation (ElasticNet, BatchNorm, dropout, augmentation, alternance Adam / SGD), CNN avec calcul à la main des paramètres et des tailles, ResNet, transfer learning avec DenseNet121 | C4, C3, C1 |

## Corrigés

`corriges/` : à lire **après** avoir cherché. Même numérotation que l'énoncé. Calculs numériques : formule littérale,
application numérique, résultat encadré. Les anciens QCM sont rédigés comme des questions ouvertes : la réponse, puis une
justification courte.

| Corrigé | Pages | Points d'énoncé signalés |
|---|---|---|
| `corriges/EXAM_2025-2026_corrige.tex` | 5 | ex. 3 : le texte dit x = (−2, 1) mais le schéma place X = 1 en haut et X = −2 en bas (seul le schéma redonne l'activation 0,98 imprimée) ; la sortie ReLU a z < 0, donc tous les Δ sont nuls |
| `corriges/RATTRAPAGE_2025-05_corrige.tex` | 5 | ex. 1 : c'est l'« Example 2 » des slides CH2 (p. 49–64) ; le corrigé suit sa convention (cross-entropy, δ₇ = y − a₇ = 0,352) et donne l'autre convention en remarque ; ex. 2 : CNN du Lab 4 avec `padding='same'` ; ex. 3 : entrée déjà paddée, stride 2 déduit des tailles, figure absente des slides CH4 |
| `corriges/Lab1_corrige.tex` | 8 | pas d'« Exe 3 » dans le notebook ; un seul jeu sert de validation et de test ; `BostonHousing.csv` absent (reconstitué) ; « 1024 pixels » annoncé pour une image aplatie de 3 072 valeurs |
| `corriges/Lab2_corrige.tex` | 10 | l'énoncé appelle « activation » la pré-activation ; Q19 écrit δ = ŷ − y, de signe opposé à la convention du TP ; `seeds_dataset.csv` absent (code testé sur un fichier synthétique, aucun résultat donné) |
| `corriges/Lab3_corrige.tex` | 10 | corrigé établi à partir de l'énoncé, de C3 et d'un notebook exécuté, dont il reprend les valeurs ; partie 1 : jeu de test utilisé comme validation ; partie 2 : `batch_size` différent entre K-fold et modèle final ; partie 3 : learning rates par défaut différents selon l'optimiseur |
| `corriges/Lab4_corrige.tex` | 11 | padding non précisé pour le CNN (`valid` retenu : 315 722 paramètres ; `same` : 545 098) ; « 512 then 300, actually 512 then 128 » ; patience de 50 pour des phases de 20 epochs ; aucun résultat d'entraînement n'est donné (modèles construits et comptés avec Keras, entraînements non relancés) |

Les corrigés de TP se terminent par les réponses aux questions de cours de la fiche de rappels correspondante.

Relecture : les valeurs des deux corrigés d'annales ont été recalculées par script (différences finies pour les deltas),
les deux tableaux `model.summary()` comparés à Keras, et la transcription de la convolution validée sur les 14 valeurs de
sortie déjà données par l'énoncé. Le fond a ensuite été relu par un relecteur indépendant, qui a relu lui-même les schémas
et refait tous les calculs à partir des seuls énoncés avant de comparer : aucun écart. L'exercice 1 du rattrapage a ensuite été réécrit selon la
convention des slides CH2, dont il reproduit les valeurs (aux arrondis près). Pour le corrigé du Lab 3, chaque valeur a
été rattachée par script à l'exécution du notebook. Pour les Lab 1, 2 et 4, tout le code imprimé a été exécuté tel quel
(Lab 1 : entraînements réels, valeurs citées « dans notre exécution » ; Lab 2 : Python pur, sorties comparées
automatiquement ; Lab 4 : modèles construits et comptés, une epoch sur un échantillon). Le corrigé du Lab 2 a été relu par
un relecteur indépendant ; ceux des Lab 1 et 4 ne l'ont pas été.

Les fiches de cours, les fiches méthode, le formulaire et les deux documents du Lab 3 ont aussi été relus sur le fond par un
relecteur indépendant (formules, conventions Keras contrôlées par exécution, exemples chiffrés refaits par sondage, fidélité
aux slides CH3) : aucune formule fausse ; les huit imprécisions relevées ont été corrigées. Cette relecture a eu lieu
avant l'arrivée des slides CH1, CH2 et CH4 : le réalignement de C1, C2 et C4 qui a suivi n'a été contrôlé que par ses
auteurs, par script et, pour les tableaux de paramètres, avec Keras.

```sh
cd fiches/corriges && latexmk -pdf *.tex && latexmk -c
```

## Ordre de révision conseillé

1. **C1 → fiche Lab1** : le vocabulaire, les activations et leurs dérivées, la sortie et la perte selon la tâche. Puis
   **M1** (partie MLP) et l'ex. 2 de l'examen 2025–2026.
2. **C2 → fiche Lab2 → M2** : la rétropropagation et ses deux conventions de signe ; refaire l'« Example 2 » des slides
   (C2.13) sans regarder, puis le fil rouge de M2. Ensuite l'ex. 1 du rattrapage, puis l'ex. 3 de l'examen 2025–2026
   (avec les trois démonstrations).
3. **C4 → fiche Lab4 → M1 (partie CNN) → M3** : convolution, tailles, paramètres ; la partie 4 du Lab 4 (calcul à la main
   puis `model.summary()`). Ensuite les ex. 2 et 3 du rattrapage.
4. **C3 → fiche Lab3** : régularisation et optimiseurs, à savoir expliquer en deux ou trois phrases.
5. Les **questions de cours** listées à la fin des quatre fiches de TP, puis leurs réponses dans les corrigés.
6. **F1** : à relire jusqu'à le connaître par cœur (aucun document à l'examen).
7. Les deux annales en conditions réelles : rattrapage en 1 h, examen 2025–2026 en 1 h 30, les QCM rédigés comme des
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
- Rattrapage mai 2025, ex. 1 : ni la perte ni la définition du delta ne sont données. C'est le réseau de l'« Example 2 »
  des slides CH2 (p. 49–64), qui fixe la lecture : cross-entropy, δ₇ = y − a₇. Les poids des flèches croisées se lisent
  près du neurone de départ ; les slides, elles, les empilent au croisement (p. 50), et confirment l'attribution.
- Rattrapage mai 2025, ex. 3 : le stride n'est pas écrit (S = 2 se déduit de 7×7 → 3×3 avec un filtre 3×3) et le volume
  d'entrée affiché est déjà paddé. La sortie contient des valeurs négatives : c'est la convolution seule, sans ReLU. La
  figure (démonstration de CS231n) n'est pas dans les slides CH4, qui donnent le même cas de tailles sans valeurs
  (p. 21–23).

Slides CH1 (pages du PDF) :

- p. 13 : « all activation functions are non-linear », alors que la sortie d'une régression est linéaire (Lab 1).
- p. 20 : g(−6) ≈ 0,002 ; la valeur est 0,00247.
- p. 28–30 : « single layer neural network » désigne un réseau à une couche cachée, donc deux couches de poids.
- p. 39–40 : 𝓛 est la perte d'un exemple, J(W) la perte empirique ; les poids sont indexés « départ, arrivée ».
- p. 41 : sous la formule de la binary cross-entropy, le code affiché est `softmax_cross_entropy_with_logits`.
- p. 42 et 62 : MSE sans facteur ½ p. 42, avec 1/(2m) p. 62.
- p. 67 et 71 : un petit learning rate « gets stuck in false local minima », un bon « avoids local minima », sans réserve.
- p. 77 et 92 : `tf.keras.optimizer.SGD()` et `Dropout(p=0.5)` ne s'exécutent pas tels quels avec Keras 3 ; ce `p` est la
  fraction désactivée, alors que `p` est la probabilité de garder dans CH3 p. 28.
- p. 95–101 : la courbe qui décide de l'early stopping est légendée « Testing ».

Slides CH2 (pages du PDF) :

- Deux conventions de signe dans le même chapitre : la théorie et le « 1D example » (p. 8–48) écrivent ∂L/∂z et
  w ← w − α ∂L/∂w ; l'« Example 2 » (p. 56–64) pose δ₇ = y − a₇ et w ← w + α a_i δ_j.
- p. 8–26 : indices décalés (z^(k+1) = W^(k) x^(k)) : le W^(k) des slides est le W^(k+1) des fiches ; pas de biais.
- Le learning rate est noté η p. 6, α ensuite.
- Example 2 : les slides arrondissent à chaque étape (δ₇ = 0,352, δ₅ = 0,041, δ₄ = 0,113, w₁,₄ → −0,977) ; le calcul sans
  arrondi intermédiaire donne 0,3515, 0,0404, 0,1123, −0,9775.

Slides CH4 (pages du PDF) :

- La lettre K désigne le nombre de filtres p. 35–36 et le nombre de couches FC p. 51.
- p. 25–26 : stride 3 sur une entrée 7×7 avec un filtre 3×3, « doesn't fit » (2,33) ; Keras, lui, renvoie 2.
- p. 40 : « requires three hyperparameters » pour le pooling, deux seulement sont listés (F et S).
- p. 44 : entrée d'AlexNet 227×227×3 alors que la figure indique 224 (avec 224 on obtient 54,25).
- LeNet-5 est daté de 1980 p. 1 et de 1998 p. 43 ; les numéros imprimés sautent de 45 à 54 (slides manquantes).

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
- Lab 1 : numérotation des exercices irrégulière (pas d'Exe 3, « Exe » et « Exo ») ; le même jeu de 30 % sert de
  validation et de test ; `test_loss, test_acc` désigne une MAE dans l'Exe 10.
- Lab 2 : poids initialisés dans [0, 1[ et arrondis à une décimale ; aucun jeu de test ; Q19 donne δ_j = ŷ_j − y_j, de
  signe opposé à la convention du TP (codé tel quel avec w ← w + ηδx, la perte monterait).
- Lab 4 : la formule O_n = (N − F)/S + 1 n'a ni padding ni partie entière (elle donne 6,5 au second pooling) ; partie 3,
  HeNormal en Q3 et « he_uniform » en Q4 ; partie 6, l'énoncé ne dit pas s'il faut geler la base DenseNet121.
