Welcome to the ML_with_Python-Simple_Linear_Regression wiki!

Objectives
* Use scikit-learn to implement simple linear regression
* Create, train, and test a linear regression model on real data

Using a fuel consumption dataset, FuelConsumption.csv, which contains model-specific fuel consumption ratings and estimated carbon dioxide emissions for new light-duty vehicles for retail sale in Canada.

Dataset source: https://open.canada.ca/data/en/dataset/98f1a129-f628-4ce4-b24d-6f16bf24dd64
* MODEL YEAR e.g. 2014
* MAKE e.g. VOLVO
* MODEL e.g. S60 AWD
* VEHICLE CLASS e.g. COMPACT
* ENGINE SIZE e.g. 3.0
* CYLINDERS e.g 6
* TRANSMISSION e.g. AS6
* FUEL TYPE e.g. Z
* FUEL CONSUMPTION in CITY(L/100 km) e.g. 13.2
* FUEL CONSUMPTION in HWY (L/100 km) e.g. 9.5
* FUEL CONSUMPTION COMBINED (L/100 km) e.g. 11.5
* FUEL CONSUMPTION COMBINED MPG (MPG) e.g. 25
* CO2 EMISSIONS (g/km) e.g. 182

The task: to create a simple linear regression model from one of these features to predict CO2 emissions of unobserved cars based on that feature.

Steps to accomplish:
* Import needed packages
* Load the data
* Explore the data
* Select features
* Visualize features
* Create train and test datasets
* Build a simple linear regression model
* Visualize model outputs
* Plot the regression model result over the test data instead of the training data
* Select the fuel consumption feature from the dataframe and split the data 80%/20% into training and testing sets
* Train a linear regression model using the training data
* Use the model to make test predictions on the fuel consumption testing data
* Calculate and print the Mean Squared Error of the test predictions

Workflow:
* Importing needed packages & loading the data

