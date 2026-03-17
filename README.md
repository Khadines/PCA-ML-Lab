# PCA (ACP) sur des données 2D

Implémentation de **la PCA (Analyse en Composantes Principales)** “à la main” (avec `numpy`) sur un jeu de données **2D** (`data_pca.txt`) et illustre :
- le **centrage** des données,
- le calcul de la **matrice de covariance**,
- la **décomposition en valeurs/vecteurs propres**,
- la **projection** sur les \(P\) premières composantes,
- la **reconstruction** dans l’espace d’origine,
- un **test** sur de nouvelles données.

## Contenu du dossier
- `pca.ipynb` : notebook principal (implémentation + figures).
- `data_pca.txt` : données 2D utilisées pour l’entraînement.

## Prérequis
- Python 3 (le notebook a été exécuté avec Python 3.12.x)
- Packages :
  - `numpy`
  - `matplotlib`
  - `jupyter` (ou JupyterLab)

Installation (exemple) :

```bash
python -m pip install numpy matplotlib jupyter
```

## Exécution
Depuis ce dossier :

```bash
jupyter notebook
```

Puis ouvrir `pca.ipynb` et exécuter les cellules.

## Ce que fait le notebook
Le notebook suit les étapes (a → g) :

- **a)** Charge les données :
  - `X = np.loadtxt("data_pca.txt")`
- **b)** Implémente la PCA :
  - moyenne \(\mu\)
  - centrage \( \tilde{X} = X - \mu \)
  - covariance \( \Sigma = \frac{1}{I}\tilde{X}^\top \tilde{X} \)
  - valeurs/vecteurs propres (`np.linalg.eigh`), tri décroissant
  - choix de \(P\) (dans le notebook : `P = 1`)
  - projection \( \tilde{Y} = \tilde{X}U \)
  - reconstruction \( \hat{Y} = \tilde{Y}U^\top + \mu \)
- **c)** Trace les données centrées + composante(s) principale(s) + projection dans l’espace centré.
- **d)** Trace, dans la même figure, la reconstruction \( \hat{Y} \) dans l’espace d’origine.
- **e)** Trace les données originales + composantes principales “autour” de \(\mu\) + \( \hat{Y} \).
- **f)** Teste la projection/reconstruction sur `X_new`.
- **g)** Compare visuellement les résultats du test dans l’espace **centré** et dans l’espace **original**.

## Notes
- Le notebook fixe `P = 1` (réduction 2D → 1D). Pour garder 2 composantes, mettre `P = 2`.
- Les figures utilisent `plt.axis('equal')` pour conserver les proportions.

## Auteur

Projet réalisé dans le cadre du cours Advanced Machine Learning en ING4.