# Project 8 – NumPy Analyzer

A menu-driven data analysis toolkit built with **NumPy** and **Object-Oriented Programming**, packaged as a Jupyter notebook (`Project 8.ipynb`).

## Objective

Build a reusable NumPy Analyzer that creates and manipulates arrays, performs mathematical and statistical operations, and demonstrates core object-oriented programming concepts in Python.

## Features

The notebook walks through NumPy fundamentals before assembling them into a complete interactive application:

1. **Array creation** – 1D, 2D and 3D arrays with `np.array()`, including `shape` and `ndim`.
2. **Indexing** – zero-based element access, row/column selection.
3. **Slicing** – extracting sub-ranges with `array[start:stop]`.
4. **Combining arrays** – `np.vstack()` and `np.hstack()`.
5. **Splitting arrays** – `np.split()` into equal sections.
6. **Element-wise math** – addition, subtraction, multiplication, division.
7. **Dot product & matrix multiplication** – `np.dot()`, `np.matmul()` / `@`.
8. **Searching** – `np.where()` and `np.isin()`.
9. **Sorting** – `np.sort()`, ascending/descending, row-wise/column-wise.
10. **Filtering** – boolean masks and multi-condition filters (including a row-filtering example on a student marks dataset).
11. **Aggregation** – `sum`, `mean`, `min`, `max`, `median` (overall and per-axis).
12. **Statistics** – standard deviation, variance, and correlation via `np.corrcoef()`.
13. **Object-Oriented Design** – a `DataAnalytics` class demonstrating:
    - Encapsulation (`_validate_same_shape` helper)
    - Instance methods (`add`, `subtract`, `multiply`, `divide`, `summary`)
    - A class method (`from_list`)
    - A static method (`is_numeric_array`)
14. **Visualization** – an optional bar chart of sample subject marks using Matplotlib.
15. **Complete menu-driven console application** – a `run_numpy_analyzer()` function (wrapped in a `NumPyAnalyzerApp` class) offering:
    1. Create a NumPy Array (1D/2D/3D)
    2. Perform Mathematical Operations
    3. Combine or Split Arrays
    4. Search, Sort, or Filter Arrays
    5. Compute Aggregates and Statistics
    6. Exit

## Requirements

- Python 3.8+
- [NumPy](https://numpy.org/)
- [Matplotlib](https://matplotlib.org/) (optional, only needed for the chart section)

Install dependencies:

```bash
pip install numpy matplotlib
```

## How to Run

1. Open `Project 8.ipynb` in Jupyter Notebook, JupyterLab, or VS Code.
2. Run each cell from top to bottom using **Shift + Enter**, reading the explanation above each cell.
3. Compare your output with the expected-output cells provided for illustrative sample data.
4. To try the full interactive application:
   - Run the cell defining `DataAnalytics`, `run_numpy_analyzer()`, and `NumPyAnalyzerApp`.
   - In a new cell, create and run the app:
     ```python
     app = NumPyAnalyzerApp()
     app.run()
     ```
   - Follow the on-screen menu prompts (enter numbers separated by spaces when asked for array elements).

A sample console transcript (array creation, slicing, addition, vertical stacking, sorting, and median calculation) is included near the end of the notebook for reference.

## Project Structure

```
Project 8.ipynb   # Main notebook containing all explanations, code cells, and the final application
README.md         # This file
```

## Notes

- NumPy's default standard deviation/variance use population statistics (`ddof=0`).
- The leading underscore in `_validate_same_shape` signals an internal/helper method by convention; Python does not enforce strict privacy.
- If Matplotlib is not installed, run `!pip install matplotlib` in a notebook cell and re-run the import before the visualization section.

## Conclusion

The NumPy Analyzer combines core NumPy operations with a class-based design and a menu-driven console interface, demonstrating array creation, indexing, slicing, combining, splitting, arithmetic, searching, sorting, filtering, aggregation, and statistics in one cohesive project.
