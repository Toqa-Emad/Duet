# Duet --- K-means Seeding Comparison

An empirical comparison of three initialization strategies for Lloyd's
K-means clustering algorithm:

1.  **Random Initialization**
2.  **K-means++**
3.  **K-means\|\|-inspired Oversampling Initialization**

The project studies how initialization affects clustering quality and
computational behavior across different datasets.

## Research Question

How do Random, K-means++, and K-means\|\|-inspired initialization
compare in terms of:

-   Final clustering objective (inertia)
-   Initialization and total runtime
-   Number of Lloyd iterations
-   Memory usage
-   Behavior as dataset size and oversampling rounds change

## Team

**Team Name:** Duet

-   Toqa Emad Zayed
-   Noreen Osama Ali

## Datasets

The experiments use three datasets:

  Dataset                     Observations   Features   Number of clusters (k) Type
  ------------------------- -------------- ---------- ------------------------ -----------
  Wine                                 178         13                        3 Real
  Breast Cancer Wisconsin              569         30                        2 Real
  Synthetic Blobs                    1,000         10                        8 Synthetic

The real datasets are loaded using `scikit-learn`. The synthetic dataset
is generated with eight centers and a fixed random state. Features are
standardized before clustering. Dataset labels are not used to fit the
clustering algorithms.

## Methods

### 1. Random Initialization

Selects `k` distinct observations uniformly at random as the initial
cluster centers.

### 2. K-means++

Selects the first center randomly. Each subsequent center is sampled
with probability proportional to its squared distance from the nearest
already-selected center.

### 3. K-means\|\|-inspired Initialization

Uses an oversampling approach to select a candidate set over multiple
rounds, then reduces the candidates to `k` centers using weighted
distance-based sampling.

**Implementation note:** The current project implementation is a
single-process, K-means\|\|-inspired variant. It should not be
interpreted as a distributed or multicore implementation of the original
K-means\|\| algorithm.

## Experimental Setup

-   A common Lloyd refinement procedure is used after initialization.
-   Maximum number of Lloyd iterations: `300`.
-   Primary experiment: `20` random seeds per method and dataset.
-   K-means\|\|-inspired oversampling factor: `2k`.
-   Primary K-means\|\|-inspired round count: `5`.
-   Additional experiments investigate dataset-size scaling and
    oversampling round counts.

The reported measurements include inertia, runtime, iteration count, and
Python-traced memory.

## Main Findings

The preliminary Python experiments indicate:

-   On **Synthetic Blobs**, K-means++ and K-means\|\|-inspired
    initialization reduce mean inertia by approximately 30% compared
    with Random Initialization.
-   On **Breast Cancer Wisconsin**, the mean inertia values are
    extremely close across all three methods.
-   On **Wine**, the methods produce different mean values, but the
    available corrected statistical analysis does not establish a
    significant quality winner.
-   No statistically significant inertia difference is established
    between K-means++ and the K-means\|\|-inspired method in the tested
    datasets.
-   The single-process K-means\|\|-inspired implementation has
    additional runtime overhead on these relatively small datasets.

These findings apply only to the datasets, parameter settings, and
implementation evaluated in this project. They should not be generalized
to all clustering workloads.

## Statistical Analysis

The analysis compares method pairs using paired statistical tests and
applies Holm correction to account for multiple comparisons.

A non-significant result does not prove that two methods are equivalent.
Pairing runs by seed also does not guarantee identical initial
conditions, since the methods consume random numbers differently.

## Repository Contents

The repository is intended to contain:

``` text
Duet-Kmeans-Seeding/
│
├── README.md
├── Duet_Kmeans_Seeding_with_CPP_Runtime.ipynb
├── Duet_Kmeans_Seeding_Project_Visualizations.ipynb
├── main.tex
├── paper/
│   └── Duet_Final_Research_Paper.docx
├── results/
│   ├── result CSV files
│   └── generated plots
└── src/
    └── benchmark source files, if validated
```

Adjust this tree to match the files actually committed to the
repository. Do not include generated files or folders that are not
present.

## Requirements

The Python experiments use:

-   Python 3
-   NumPy
-   pandas
-   Matplotlib
-   Seaborn
-   scikit-learn
-   SciPy
-   Jupyter Notebook

Install the packages with:

``` bash
python -m pip install numpy pandas matplotlib seaborn scikit-learn scipy jupyter
```

## How to Run

1.  Clone or download this repository.
2.  Install the required Python packages.
3.  Open the main notebook:

``` bash
jupyter notebook
```

4.  Open `Duet_Kmeans_Seeding_with_CPP_Runtime.ipynb`.
5.  Run the Python experiment and analysis cells in order.
6.  Review the generated tables, statistical results, and plots.

Notebook cell execution order matters because later analysis cells
depend on earlier experiment outputs.

## Reproducibility and Benchmarking Status

The Python experiments use fixed seed lists and documented dataset
configurations to support repeatability.

**Important:** The existence of C++ source code or benchmark cells does
not by itself mean that compiled benchmarks have been successfully
executed or validated. Before reporting C++ performance:

-   Verify the implementation, especially the K-means\|\|
    candidate-reduction step.
-   Test edge cases, including empty clusters and candidate sets smaller
    than `k`.
-   Compile with a documented optimization flag such as `-O2`.
-   Record compiler version, operating system, CPU, and memory.
-   Use warm-up runs and repeated, interleaved measurements.
-   Report medians and spread, and measure process-level memory where
    possible.

Until those checks and runs are completed, treat the reported
performance results as Python benchmark results only.

## Limitations

-   Only two real datasets and one synthetic dataset are included.
-   The real datasets are relatively small.
-   The K-means\|\|-inspired implementation is single-process.
-   Python timing measurements at small scales can be affected by
    interpreter overhead and system load.
-   `tracemalloc` measures Python-traced allocations, not total process
    memory.
-   Inertia alone does not establish whether clusters are meaningful for
    a real-world application.
-   A validated compiled C++ benchmark is not included in the current
    reported results.

## References

1.  J. MacQueen. *Some methods for classification and analysis of
    multivariate observations*. Proceedings of the Fifth Berkeley
    Symposium on Mathematical Statistics and Probability, 1967.
2.  S. P. Lloyd. *Least squares quantization in PCM*. IEEE Transactions
    on Information Theory, 1982.
3.  J. A. Hartigan and M. A. Wong. *Algorithm AS 136: A k-means
    clustering algorithm*. Journal of the Royal Statistical Society:
    Series C, 1979.
4.  D. Arthur and S. Vassilvitskii. *k-means++: The advantages of
    careful seeding*. SODA, 2007.
5.  B. Bahmani, B. Moseley, A. Vattani, R. Kumar, and S. Vassilvitskii.
    *Scalable k-means++*. Proceedings of the VLDB Endowment, 2012.
6.  T. Kanungo et al. *An efficient k-means clustering algorithm:
    Analysis and implementation*. IEEE Transactions on Pattern Analysis
    and Machine Intelligence, 2002.
7.  C. Elkan. *Using the triangle inequality to accelerate k-means*.
    ICML, 2003.
8.  J. Newling and F. Fleuret. *Fast k-means with accurate bounds*.
    ICML, 2016.
9.  F. Pedregosa et al. *Scikit-learn: Machine learning in Python*.
    Journal of Machine Learning Research, 2011.

## AI Use Statement

Generative AI tools were used to assist with documentation organization
and language editing. The project authors are responsible for verifying
the code, algorithms, experimental results, references, and all claims.

------------------------------------------------------------------------

**Project:** Algorithms Course --- Topic 21: K-means Seeding\
**Team:** Duet
