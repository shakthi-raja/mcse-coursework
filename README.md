# Mathematics for Computer Science Engineering Coursework

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Jupyter Notebook](https://img.shields.io/badge/jupyter-%23FA0F00.svg?style=for-the-badge&logo=jupyter&logoColor=white)
![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black)

Welcome to the **Mathematics for Computer Science Engineering (MCSE)** repository. This project contains a comprehensive collection of data analysis, statistical modeling, and web scraping implementations.

## Repository Structure

The coursework is organized logically by topic, with each module containing a `notebooks/` folder for implementation and a `datasets/` folder for raw data.

| Module | Topic | Key Implementation |
| :--- | :--- | :--- |
| **01_web_scraping** | **Data Acquisition** | Amazon & Flipkart product scraping using BeautifulSoup. |
| **02_data_cleaning_and_stats** | **Preprocessing** | Missing value imputation and descriptive statistics. |
| **03_data_visualization** | **EDA** | Statistical plotting using Matplotlib and Seaborn. |
| **04_sampling_and_distributions** | **Statistical Inference** | Central Limit Theorem simulation using Traffic Data. |
| **05_hypothesis_testing** | **Hypothesis Testing** | Z-tests and statistical significance validation. |
| **06_regression_analysis** | **Predictive Modeling** | Simple Linear Regression and Pearson Correlation. |

## Internal Module Layout

Each directory follows a consistent hierarchy:
```text
module_name/
├── notebooks/    # Jupyter implementation files (.ipynb)
└── datasets/     # Raw data files (.csv, .xlsx)
```

## Technologies Used

- **Language:** Python 3
- **Environment:** Jupyter Notebook / Google Colab
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, SciPy, BeautifulSoup

## Setup & Usage

1.  **Install dependencies:**
    It is recommended to use a virtual environment. Install all required libraries using:
    ```bash
    pip install -r requirements.txt
    ```

2.  **Launch Jupyter Notebook:**
    Run the following command in the root directory:
    ```bash
    jupyter notebook
    ```
    This will open the Jupyter dashboard in your browser. You can then navigate into any module's `notebooks/` folder to run the individual labs.

## License

This repository is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
