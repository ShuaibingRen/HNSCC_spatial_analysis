## Cursor Cloud specific instructions

### Overview

This is a pure Python scientific image analysis pipeline for multiplexed tissue imaging (HNSCC). There are no web services, databases, or containers. The codebase has 4 sequential parts:

| Part | Files | Purpose |
|------|-------|---------|
| 1 | `Part1_functions.py`, `Part1_processing.py` | Illumination correction (PyBaSiC) |
| 2 | `Part2_functions.py`, `Part2_processing.py` | Alignment, segmentation (DeepCell/Mesmer), data extraction |
| 3 | `Part3_functions.py`, `Part3_processing.py` | Cell phenotyping (interactive Tkinter GUI) |
| 4 | `Part4_functions.py`, `Part4_processing.py` | Spatial metric extraction |

### Development environment

- Python 3.12 virtual environment at `/workspace/.venv`. Activate with `source /workspace/.venv/bin/activate`.
- Dependencies listed in `requirements.txt`. Install with `pip install -r requirements.txt`.
- System package `python3-tk` is required for Part 3's Tkinter GUI classes.

### Key gotchas

1. **`_functions.py` files have no import statements.** They rely on `_processing.py` to execute imports. When testing functions in isolation, you must inject required modules (e.g., `numpy`, `scipy`) into the module namespace manually.

2. **`Part4_functions.py` uses a module-level constant `um_to_pixel = 3.0769`** defined in `Part4_processing.py`. This must be present before importing Part4_functions.

3. **`Part3_functions.py` defines GUI classes (`GUI_FWHM`, `GUI_exp`) at module level** that inherit from `tkinter.Tk`. Tkinter names must be available when importing the module.

4. **`pybasic` (original PyBaSiC illumination correction)** requires Python < 3.12. On Python 3.12+, `basicpy` (BaSiCPy) is installed as a modern alternative, but the import name differs (`basicpy` vs `pybasic`). Part 1 processing code uses `import pybasic`.

5. **`deepcell` (Mesmer cell segmentation)** requires Python < 3.11. Not installable on Python 3.12+. Only Part 2 uses it.

6. **No automated test suite exists.** The pipeline is designed to run on proprietary microscopy `.TIF` data not included in the repo. Validation is done by calling individual functions with synthetic data.

7. **No lint/build configuration exists.** There is no `pyproject.toml`, `setup.py`, or linter config. Use standard `python3 -c "import ..."` to verify imports or `flake8`/`ruff` if desired.
