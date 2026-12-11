# Frequency-Based Shingling for Scalable Product Duplicate Detection

This project investigates how Locality Sensitive Hashing (LSH) can reduce the number of comparisons needed to detect duplicate products across different webshops. The aim is to reduce the computational cost while maintaining a reasonable level of detection performance.

The proposed approach uses frequency-based filtering of words and character k-grams, followed by MinHashing and LSH. Logistic regression is used to classify the candidate pairs. MinHashing and LSH are implemented in Python without an existing LSH library.

## Dataset

The dataset contains 1,624 television descriptions from four webshops, representing 1,262 unique models.

Download the dataset [here](https://personal.eur.nl/frasincar/datasets/TVs-all-merged.zip) and extract `TVs-all-merged.json`. Place the JSON file in the same directory as the notebook or in your Downloads folder.

The modelIDs are used as labels for training and evaluation, not as input features for duplicate detection.

## Code structure

The Jupyter notebook contains the following parts:

1. **Data preparation:** load the dataset and calculate the number of true duplicate pairs.
2. **Product representation:** normalize the text and construct word, character k-gram and frequency-filtered token sets.
3. **MinHashing:** construct signatures of length 120.
4. **LSH:** divide the signatures into bands and generate candidate pairs.
5. **Duplicate classification:** classify pairs using logistic regression and 14 similarity and indicator features.
6. **Bootstrap evaluation:** evaluate five bootstrap splits using out-of-bag test descriptions. Parameters are selected on the training data only.
7. **Results:** compare LSH configurations and the brute-force baseline.

## How to run the code

Install the required Python packages:

```bash
pip install jupyter numpy pandas matplotlib scikit-learn
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open `textminingassignment.ipynb` and select **Run All**. Running the full experiment may take some time, depending on the hardware.

The random seed is set to 42. Five bootstraps are used for the evaluation.

## Results

The notebook compares pair quality (PQ), pair completeness (PC), F1*, final F1 and the fraction of comparisons for different LSH configurations. The brute-force baseline applies the same classifier and classification threshold without LSH.

The following files are generated automatically:

- `final_bootstrap_results.csv`: results for each configuration and bootstrap.
- `final_mean_results.csv`: average results across bootstraps.
- `final_selected_results.csv`: results for configurations selected on training F1.
- `final_star_results.csv`: results for configurations selected on training F1*.
- `final_baseline_results.csv`: brute-force results.
- `final_efficiency_tradeoff.png`: plots of the trade-off between detection performance and the fraction of comparisons.

- `s_curve.pdf`: theoretical LSH candidate probabilities.
- `tradeoff.pdf`: trade-off figure used in the paper.

Runtime and numerical results may vary across environments.
