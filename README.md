Datasets

Flash Eurobarometer 579: https://doi.org/10.4232/1.14818

CyberbullyX-63K: https://doi.org/10.17632/s2t8khj9ht.1

Files--------------------------------

youth.ipynb - Youth data preparation, exploratory data analysis, Apriori, K-means clustering, regression and classification.

parents.ipynb - Parents data preparation, exploratory data analysis and comparison with youth responses.

cyber_bully.ipynb - Text cleaning, sampling, TF-IDF and cyberbullying classification.

The ZA9166_parents_v1-0-0 & ZA9166_youths_v1-0-0 SAV and CyberbullyX-63K Excel files contain the original datasets. The CSV files are used for comparing youth and parent responses.

Requirements--------------------------

Python 3

Jupyter Notebook

Required Python libraries:

pandas
numpy
matplotlib
seaborn
pyreadstat
scikit-learn
mlxtend
openpyxl

Install the required libraries using:

pip install pandas numpy matplotlib seaborn pyreadstat scikit-learn mlxtend openpyxl

Instructions to run--------------------

Download all the files and keep them in the same folder.

Open the notebooks using Jupyter Notebook or Visual Studio Code.

Run youth.ipynb first, as it generates the CSV files required for the parents comparison.

Run parents.ipynb next.

Run cyber_bully.ipynb last.

Run all cells in each notebook from top to bottom.