Lab titles, folder names, specifications files, and data files.
To get any single specifications file, click on the link for the file, then select **Save Page As...** (or similar) from the browser menu.
Note that Jupyter Notebooks (`.ipynb` extension) will not render correctly until opened with a local `jupyter` kernel.
```bash
$ cd /path/to/folder            # Navigate to the folder that contains the notebook.
$ ls *.ipynb                    # Check for Jupyter Notebooks in the current folder.
data_visualization.ipynb        # The file is here, so start Jupyter.
$ jupyter notebook
```

## Labs by Volume

[Python Essentials](https://github.com/Foundations-of-Applied-Mathematics/Labs/raw/master/docs/PythonEssentials.pdf)

| Title                            | Folder/Specifications File | Data Files |
|:---------------------------------|:---------------------------|:-----------|
| Introduction to Python           | [PythonIntro/python_intro.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/PythonIntro/python_intro.py) | |
| The Standard Library             | [StandardLibrary/standard_library.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/StandardLibrary/standard_library.py) | |
| Object-oriented Programming      | [ObjectOriented/object_oriented.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/ObjectOriented/object_oriented.py) | |
| Introduction to NumPy            | [NumpyIntro/numpy_intro.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/NumpyIntro/numpy_intro.py) | [grid.npy](https://github.com/Foundations-of-Applied-Mathematics/Data/raw/master/NumpyIntro/grid.npy) |
| Introduction to Matplotlib       | [MatplotlibIntro/matplotlib_intro.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/MatplotlibIntro/matplotlib_intro.py) | [FARS.npy](https://github.com/Foundations-of-Applied-Mathematics/Data/raw/master/MatplotlibIntro/FARS.npy) |
| Exceptions and File Input/Output | [Exceptions_FileIO/exceptions_fileIO.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/Exceptions_FileIO/exceptions_fileIO.py) | [cf_example1.txt](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Data/master/Exceptions_FileIO/cf_example1.txt), [cf_example2.txt](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Data/master/Exceptions_FileIO/cf_example2.txt), [hello_world.txt](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Data/master/Exceptions_FileIO/hello_world.txt) |
| Unit Testing                     | [UnitTesting/specs.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/UnitTesting/specs.py), [test_specs.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/UnitTesting/test_specs.py) | |
| Profiling                        | [Profiling/profiling.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/Profiling/profiling.py) | [names.txt](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Data/master/Profiling/names.txt), [triangle.txt](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Data/master/Profiling/triangle.txt), [triangle_large.txt](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Data/master/Profiling/triangle_large.txt) |
| Introduction to SymPy            | [SympyIntro/sympy_intro.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/SympyIntro/sympy_intro.py) |            |
| Data Visualization               | [DataVisualization/data_visualization.ipynb](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/DataVisualization/data_visualization.ipynb) | [MLB.npy](https://github.com/Foundations-of-Applied-Mathematics/Data/raw/master/DataVisualization/MLB.npy), [anscombe.npy](https://github.com/Foundations-of-Applied-Mathematics/Data/raw/master/DataVisualization/anscombe.npy), [countries.npy](https://github.com/Foundations-of-Applied-Mathematics/Data/raw/master/DataVisualization/countries.npy), [earthquakes.npy](https://github.com/Foundations-of-Applied-Mathematics/Data/raw/master/DataVisualization/earthquakes.npy) |

[Data Science Essentials](https://github.com/Foundations-of-Applied-Mathematics/Labs/raw/master/docs/DataScienceEssentials.pdf)

| Title                            | Folder/Specifications File | Data Files |
|:---------------------------------|:---------------------------|:-----------|
| SQL 1: Introduction              | SQL1/sql1.py | |
| SQL 2 (The Sequel)               | SQL2/sql2.py | |
| Regular Expressions              | RegularExpressions/regular_expressions.py | |
| Web Technologies                 | WebTechnologies/web_technologies.py | |
| Introduction to Beautiful Soup   | WebScraping1/web_scraping1.py | |
| Advanced Web Scraping Techniques | WebScraping2/web_scraping2.py | |
| Pandas 1: Introduction           | Pandas1/pandas1.ipynb | |
| Pandas 2: Plotting               | Pandas2/pandas2.ipynb | |
| Pandas 3: Grouping               | Pandas3/pandas3.ipynb | |
| Pandas 4: Time Series            | Pandas4/pandas4.ipynb | |

[Volume 1: Mathematical Analysis](https://github.com/Foundations-of-Applied-Mathematics/Labs/raw/master/docs/Volume1.pdf)

| Title                                   | Folder/Specifications File | Data Files |
|:----------------------------------------|:---------------------------|:-----------|
| Linear Transformations                  | [LinearTransformations/linear_transformations.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/LinearTransformations/linear_transformations.py) | |
| Linear Systems                          | [LinearSystems/linear_systems.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/LinearSystems/linear_systems.py) | |
| The QR Decomposition                    | [QR_Decomposition/qr_decomposition.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/QR_Decomposition/qr_decomposition.py) | |
| Least Squares and Computing Eigenvalues | [LeastSquares_Eigenvalues/lstsq_eigs.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/LeastSquares_Eigenvalues/lstsq_eigs.py) | |
| Image Segmentation                      | [ImageSegmentation/image_segmentation.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/ImageSegmentation/image_segmentation.py) | |
| The SVD and Image Compression           | [SVD_ImageCompression/svd_image_compression.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/SVD_ImageCompression/svd_image_compression.py) | |
| Facial Recognition                      | [FacialRecognition/facial_recognition.ipynb](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/FacialRecognition/facial_recognition.ipynb) | |
| Differentiation                         | [Differentiation/differentiation.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/Differentiation/differentiation.py) | |
| Newton’s Method                         | [NewtonsMethod/newtons_method.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/NewtonsMethod/newtons_method.py) | |
| Conditioning and Stability              | [Conditioning_Stability/conditioning_stability.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/Conditioning_Stability/conditioning_stability.py) | |
| Monte Carlo Integration                 | [MonteCarloIntegration/montecarlo_integration.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/MonteCarloIntegration/montecarlo_integration.py) | |
| Importance Sampling                     | [ImportanceSampling/importance_sampling.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/ImportanceSampling/importance_sampling.py) | |
| Visualizing Complex-valued Functions    | [ComplexFunctions/complex_functions.ipynb](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/ComplexFunctions/complex_functions.ipynb) | |
| The PageRank Algorithm                  | [PageRank/pagerank.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/PageRank/pagerank.py) | |
| The Drazin Inverse                      | [DrazinInverse/drazin.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/DrazinInverse/drazin.py) | |
| Iterative Solvers                       | [IterativeSolvers/iterative_solvers.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/IterativeSolvers/iterative_solvers.py) | |
| The Arnoldi Iteration                   | [Arnoldi/arnoldi.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/Arnoldi/arnoldi.py) | |

[Volume 2: Algorithms, Approximation, and Optimization](https://github.com/Foundations-of-Applied-Mathematics/Labs/raw/master/docs/Volume2.pdf)

| Title                            | Folder/Specifications File | Data Files |
|:---------------------------------|:---------------------------|:-----------|
| Linked Lists | [LinkedLists/linked_lists.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/LinkedLists/linked_lists.py) | |
| Binary Search Trees | [BinaryTrees/binary_trees.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/BinaryTrees/binary_trees.py) | |
| Nearest Neighbor Search | [NearestNeighbor/nearest_neighbor.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/NearestNeighbor/nearest_neighbor.py) | |
| Breadth-first Search | [BreadthFirstSearch/breadth_first_search.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/BreadthFirstSearch/breadth_first_search.py) | |
| Markov Chains | [MarkovChains/markov_chains.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/MarkovChains/markov_chains.py) | |
| The Discrete Fourier Transform | [FourierTransform/fourier_transform.ipynb](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/FourierTransform/fourier_transform.ipynb) | |
| Convolution and Filtering | [FourierTransform/fourier_transform.ipynb](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/FourierTransform/fourier_transform.ipynb) | |
| Introduction to Wavelets | [Wavelets/wavelets.ipynb](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/Wavelets/wavelets.ipynb) | |
| Polynomial Interpolation | [PolynomialInterpolation/polynomial_interpolation.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/PolynomialInterpolation/polynomial_interpolation.py) | |
| Gaussian Quadrature | [GaussianQuadrature/gaussian_quadrature.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/GaussianQuadrature/gaussian_quadrature.py) | |
| One-dimensional Optimization | [OneD_Optimization/oneD_optimization.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/OneD_Optimization/oneD_optimization.py) | |
| Newton and Quasi-Newton Methods | [QuasiNewtonMethods/quasi_newton.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/QuasiNewtonMethods/quasi_newton.py) | |
| Gradient Descent Methods | [GradientMethods/gradient_methods.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/GradientMethods/gradient_methods.py) | |
| CVXOPT | [CVXOPT_Intro/cvxopt_intro.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/CVXOPT_Intro/cvxopt_intro.py) | |
| Interior Point 1: Linear Programs | [InteriorPoint_Linear/interior_point_linear.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/InteriorPoint_Linear/interior_point_linear.py) | |
| Interior Point 2: Quadratic Programs | [InteriorPoint_Quadratic/interior_point_quadratic.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/InteriorPoint_Quadratic/interior_point_quadratic.py) | |
| Dynamic Programming | [DynamicProgramming/dynamic_programming.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/DynamicProgramming/dynamic_programming.py) | |
| Policy Function Iteration | [PolicyFunctionIteration/policy_iteration.py](https://raw.githubusercontent.com/Foundations-of-Applied-Mathematics/Student-Materials/master/PolicyFunctionIteration/policy_iteration.py) | |

<!-- TODO: ## Labs by Folder Name -->
<!-- TODO: GMRES, Simplex, other DSE -->
