Welcome to the **ML_with_Python-Simple_Linear_Regression** wiki!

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
1. Import needed packages & load the data
2. Explore the data
3. Select features
4. Visualize features
5. Create train and test datasets
6. Build a simple linear regression model
7. Visualize model outputs
8. Plot the regression model result over the test data instead of the training data
9. Select the fuel consumption feature from the dataframe and split the data 80%/20% into training and testing sets
10. Train a linear regression model using the training data
11. Use the model to make test predictions on the fuel consumption testing data
12. Calculate and print the Mean Squared Error of the test predictions

Workflow:
1. Import needed packages & load the data
<img width="1437" alt="1" src="https://github.com/user-attachments/assets/599418ca-35fd-4466-aa70-b69552b02dc6" />

2. Explore the data


