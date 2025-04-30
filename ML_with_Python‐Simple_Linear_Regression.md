# Objectives
* Use scikit-learn to implement simple linear regression
* Create, train, and test a linear regression model on real data

Using a fuel consumption dataset, FuelConsumption.csv, which contains model-specific fuel consumption ratings and estimated carbon dioxide emissions for new light-duty vehicles for retail sale in Canada.

Dataset source: [https://open.canada.ca/data/en/dataset/98f1a129-f628-4ce4-b24d-6f16bf24dd64](https://open.canada.ca/data/en/dataset/98f1a129-f628-4ce4-b24d-6f16bf24dd64)


# The task

To create a simple linear regression model from one of these features to predict CO2 emissions of unobserved cars based on that feature.

# Steps

🔹 **Part 1: Import Required Libraries**
Import Python libraries to use:

numpy: for numerical calculations.

matplotlib.pyplot: for plotting graphs.

pandas: for handling and analyzing data.

train_test_split: for splitting the data into training and test sets.

Include `%matplotlib` inline to display plots directly in a Jupyter Notebook.



🔹 **Part 2: Load Dataset**
Use the URL directly with the Pandas library to load the dataset.

This file contains data about light-duty vehicles for retail sale in Canada (engine size, cylinders, fuel consumption, and CO2 emissions, etc).



🔹 **Part 3: Explore Dataset**
Use:

.sample(5) to show 5 random rows, giving you a quick peek at the data.

.describe() to get a statistical summary (mean, min, max, etc.) of each column.



🔹 **Part 4: Feature Selection**
Pick the columns that seem most relevant to CO2 emissions:

ENGINESIZE, CYLINDERS, FUELCONSUMPTION_COMB, and CO2EMISSIONS.

And store them in a new variable called cdf to keep things focused and clean.



🔹 **Part 5: Data Visualization**
Create charts to understand the data visually:

Histograms of each feature to see how their values are distributed.

Scatter plots to look for patterns between:

- Fuel consumption vs CO2

- Engine size vs CO2

- Cylinders vs CO2

These help in guessing which variables might predict CO2 emissions well.



🔹 **Part 6: Prepare Data for Modeling**
Take one feature (ENGINESIZE) and the target (CO2EMISSIONS), and convert them into NumPy arrays.

Split the data into:

Training set (80%): used to train the model.

Test set (20%): used to check how well the model works.



🔹 **Part 7: Train Linear Regression Model**
Create a linear regression model using scikit-learn.

The model learns a straight-line relationship between engine size and CO2 emissions using the training data.



🔹 **Part 8: Evaluate the Model**
Use the model to predict CO2 emissions for the test set.

Measure how well the model did using metrics like:

- MAE (Mean Absolute Error)

- MSE (Mean Squared Error)

- RMSE (Root Mean Squared Error)

- R²-Score (how well the model explains the data)

Plot the predictions to see the line of best fit.



🔹 **Part 9: Train Another Model (Different Feature)**
Repeat the same process, but this time using a different input feature: FUELCONSUMPTION_COMB instead of engine size.

Again, split, train, predict, and measure performance.

The analysis shows that the MSE is lower when using FUELCONSUMPTION_COMB instead of ENGINESIZE.