**Objectives**
* Use scikit-learn to implement simple linear regression
* Create, train, and test a linear regression model on real data

Using a fuel consumption dataset, FuelConsumption.csv, which contains model-specific fuel consumption ratings and estimated carbon dioxide emissions for new light-duty vehicles for retail sale in Canada.

Dataset source: https://open.canada.ca/data/en/dataset/98f1a129-f628-4ce4-b24d-6f16bf24dd64


**The task**

To create a simple linear regression model from one of these features to predict CO2 emissions of unobserved cars based on that feature.

**Steps to accomplish**

1. Importing packages & loading the data
2. Exploring the data
3. Selecting features
4. Visualizing features
5. Creating train and test datasets
6. Building a simple linear regression model
7. Visualizing model outputs
8. Plotting the regression model result over the test data instead of the training data
9. Selecting the fuel consumption feature from the dataframe and split the data 80%/20% into training and testing sets
10. Training a linear regression model using the training data
11. Using the model to make test predictions on the fuel consumption testing data
12. Calculating and printing the Mean Squared Error of the test predictions
