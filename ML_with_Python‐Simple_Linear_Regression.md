# Welcome to the ML_with_Python-Simple_Linear_Regression wiki!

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


## Workflow


### 1. Importing packages & loading the data

Needed packages are:
 - NumPy
 - Matplotlib
 - Pandas
 - Scikit-learn

Loading a sample of 5 random records:
<img width="1437" alt="1" src="https://github.com/user-attachments/assets/599418ca-35fd-4466-aa70-b69552b02dc6" />



### 2. Exploring the data

I use the URL directly with the Pandas library to load the dataset, which contains model-specific fuel consumption ratings and estimated carbon dioxide emissions for new light-duty vehicles for retail sale in Canada:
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

Getting a statistical summary of the data:
<img width="1437" alt="2" src="https://github.com/user-attachments/assets/a7b7e3c6-743c-44ca-8cd6-386fafd594d3" />



### 3. Selecting features
<img width="1437" alt="3" src="https://github.com/user-attachments/assets/47bde4af-2d62-490e-860a-4387b9d9e220" />



### 4. Visualizing features
![4 1](https://github.com/user-attachments/assets/a36fdd13-3408-410a-87cd-ba0b09a2414d)
![4 2](https://github.com/user-attachments/assets/5206d252-a918-488f-9abb-3d9d8400da8e)


### 5. Creating train and test datasets

### 6. Building a simple linear regression model

### 7. Visualizing model outputs

### 8. Plotting the regression model result over the test data instead of the training data

### 9. Selecting the fuel consumption feature from the dataframe and split the data 80%/20% into training and testing sets

### 10. Training a linear regression model using the training data

### 11. Using the model to make test predictions on the fuel consumption testing data

### 12. Calculating and printing the Mean Squared Error of the test predictions
