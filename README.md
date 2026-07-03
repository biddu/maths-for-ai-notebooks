# Maths for AI — Companion Notebooks

Runnable Jupyter notebooks for the book **_Maths for AI: The Mathematics Behind Machine Learning, in Code_** by **Avishek Nag**.

Each notebook mirrors one chapter: the worked code, the key plots, and one or two **🧪 Now you try** cells to experiment with. Everything runs in your browser on Google Colab with nothing to install. Click a badge below to open a notebook.

| # | Chapter | Open in Colab |
|---|---|---|
| 1 | Vectors: Data as Geometry | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/biddu/maths-for-ai-notebooks/blob/main/notebooks/01_vectors.ipynb) |
| 2 | Matrices and Linear Transformations | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/biddu/maths-for-ai-notebooks/blob/main/notebooks/02_matrices.ipynb) |
| 3 | Systems, Rank, and Least Squares | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/biddu/maths-for-ai-notebooks/blob/main/notebooks/03_systems_rank_least_squares.ipynb) |
| 4 | Eigenvalues, SVD, and PCA | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/biddu/maths-for-ai-notebooks/blob/main/notebooks/04_eigen_svd_pca.ipynb) |
| 5 | Derivatives and Gradients | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/biddu/maths-for-ai-notebooks/blob/main/notebooks/05_derivatives_gradients.ipynb) |
| 6 | The Chain Rule and Backpropagation | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/biddu/maths-for-ai-notebooks/blob/main/notebooks/06_chain_rule_backprop.ipynb) |
| 7 | Optimization and Gradient Descent | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/biddu/maths-for-ai-notebooks/blob/main/notebooks/07_optimization_gradient_descent.ipynb) |
| 8 | Probability Foundations | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/biddu/maths-for-ai-notebooks/blob/main/notebooks/08_probability_foundations.ipynb) |
| 9 | Random Variables and Distributions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/biddu/maths-for-ai-notebooks/blob/main/notebooks/09_random_variables_distributions.ipynb) |
| 10 | Expectation, Variance, and Covariance | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/biddu/maths-for-ai-notebooks/blob/main/notebooks/10_expectation_variance_covariance.ipynb) |
| 11 | Inference: MLE, MAP, and Loss | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/biddu/maths-for-ai-notebooks/blob/main/notebooks/11_inference_mle_map.ipynb) |
| 12 | The Three Threads Together | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/biddu/maths-for-ai-notebooks/blob/main/notebooks/12_synthesis.ipynb) |
| 13 | Information Theory for ML | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/biddu/maths-for-ai-notebooks/blob/main/notebooks/13_information_theory.ipynb) |
| 14 | The Mathematics of Explainability | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/biddu/maths-for-ai-notebooks/blob/main/notebooks/14_explainability.ipynb) |
| 15 | Kolmogorov–Arnold Networks | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/biddu/maths-for-ai-notebooks/blob/main/notebooks/15_kolmogorov_arnold_networks.ipynb) |

## Running the notebooks

**On Google Colab (easiest).** Click any badge above. Colab already has every library installed. Run the cells top to bottom.

**Locally.** Clone the repo and install the requirements:

```bash
git clone https://github.com/biddu/maths-for-ai-notebooks.git
cd maths-for-ai-notebooks
pip install -r requirements.txt
jupyter lab   # or: jupyter notebook
```

The notebooks use only `numpy` and `matplotlib`, with `scikit-learn` and `scipy` in a few of the later chapters.

## About the book

*Maths for AI* rebuilds the mathematics that machine learning runs on, from a single vector to a network you can read like a formula, always grounded in code you can run. The three core parts cover linear algebra, calculus and optimization, and probability and statistics; a final part reaches the frontier with information theory, the mathematics of explainability, and Kolmogorov–Arnold networks.

## License

The code in these notebooks is released under the MIT License (see `LICENSE`). The accompanying book text is © Avishek Nag.
