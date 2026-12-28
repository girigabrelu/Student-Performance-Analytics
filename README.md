# Student Performance Analytics

A Jupyter notebook exploring student marks, attendance, and grade distributions with a generated dataset of 100 synthetic records.

> **Important:** This is a practice project using synthetic data, not real student records. Marks are generated from attendance plus a random offset, so the resulting attendance/marks relationship is built into the data-generation formula. The notebook also uses unseeded randomness, so results can vary between runs. Its correlation should not be interpreted as evidence about real students.

## What the notebook does

- Generates student IDs, attendance, and marks with NumPy.
- Builds and analyzes a Pandas DataFrame.
- Calculates grade counts, attendance categories, summary statistics, and attendance/marks correlation.
- Visualizes the generated data with Matplotlib.

## Technology

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn (imported by the notebook)

## Repository contents

- `Student_Performance_Analytics_V1.ipynb` — analysis notebook, including code and saved outputs.
- `requirements.txt` — NumPy, Pandas, and Matplotlib requirements.

## Setup and use

1. Clone the repository and enter its directory.
2. Install the listed requirements and Seaborn, which the notebook imports but the current requirements file does not yet list:

   ```bash
   python -m pip install -r requirements.txt seaborn
   ```

3. Open `Student_Performance_Analytics_V1.ipynb` in Jupyter Notebook or Google Colab.
4. Run the cells from top to bottom to regenerate the synthetic data and analysis.

## Potential next steps

- Fix a random seed when reproducible example output is useful.
- Separate data generation from analysis so alternative datasets can be explored.
- Add tests for the grade and attendance-category rules.

## Author

Giri Gabrelu · [GitHub](https://github.com/girigabrelu) · [LinkedIn](https://www.linkedin.com/in/giri-gabrelu-850917380/)
