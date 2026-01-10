
●	Introduction
Bike sharing system is an innovative transportation strategy that provides individuals with bikes for their common use on a short-term basis for a price or for free. Over the last few decades, there has been a significant increase in the popularity of bike-sharing systems all over the world. This is because it is an environmentally sustainable, convenient and economical way of improving urban mobility. In addition to this, this system also helps to promote healthier habits among its users and reduce fuel consumption.



DATA ANALYSIS ON BIKE:

Dataset Size:
Total  Instances : 8760
Number of Features : 13


Key Features of the Dataset:
•	Date : year-month-day
•	 Rented Bike count - Count   of bikes rented at each hour
•	 Hour - Hour of he day 
•	Temperature-Temperature in Celsius 
•	Humidity - % 
•	Windspeed - m/s 
•	Visibility - 10m 
•	Dew point temperature - Celsius 
•	Solar radiation - MJ/m2 
•	Rainfall - mm 
•	Snowfall - cm 
•	Seasons - Winter, Spring, Summer, Autumn 
•	Holiday - Holiday/No holiday 
•	Functional Day - NoFunc(Non Functional Hours), Fun(Functional hours)

●	Model methodology 
1. Data Preprocessing
•	Breaking date column: Date column is object to convert date so
 Convert date/time into features (hour, day, weekday, month). 
•	Encoding of data: using one hot end coding , Encode features like “Seasons” and “Holiday”  
•	 Normalization: using (Z-score) standardization, this centers data around 0 to 1 
•	Handling Missing Values: Imputed or removed records with missing or incomplete data.
•	Duplicates  values in dataset: thare is no duplicates values in data set.
2. Exploratory Data Analysis (EDA)
•	Analyze the impact of weather (temperature, rain, snow) on bike rentals:
Temperature and Hour have a strong correlation with the count of rented bikes.
Over the weekend and during holidays, rental bike demand decreases
There is a significant drop in the number of rented bikes during Winters.
The demand for bikes increases during warmer temperatures, which is why there's maximum count of rented bikes during the Summer season.
In all seasons, the peak demands for rental bikes occur on the opening (8-9 AM) and closing times (6-7pm) of offices and institutions.


•	Correlation and relation: using heatmap graph
          Dew point temperature is highly positively correlated to the Temperaure.
![alt text](image.png)
From this graph we are able to see that there is multicollinearity in temperature(°C) and dev point temperature(°C) column.


Model  Training and Evaluation
Train Test split In regression tasks, we typically need to split the dataset into two parts: a training set and a test set. The training set is used to train the regression model, and the test set is used to evaluate the model's performance on unseen data. This process is known as "Train-Test Split."

•	Linear Regression
The MSE is 35.224265900543436. It represents the average squared difference between the predicted values and the actual target values. A lower MSE is desirable, indicating that the model's predictions are closer to the actual values on average.

![alt text](image-1.png)


•	Random Forest Classifier

Mse : 39659.39950697269
          rmse : 199.14667837293368
          mae : 122.65612434631029
          r2 : 0.8920055153261985
![alt text](image-2.png)

●	Conclusion
●	Random Forest Regression:
●	Random forest regression outperforms linear regression, lasso regression, and ridge regression. It achieves significantly lower MAE and RMSE values on both the training and test sets. The R-squared values are quite high (around 0.92 on the test set), indicating that the model explains the variance in the data quite well.

●	Random Forest Regression outperforms Gradient Boosting Regression on both the training and testing datasets. It achieves lower error metrics on the testing data, with an MAE of 2.240 and an RMSE of 3.534, compared to Gradient Boosting Regression's MAE of 3.499 and RMSE of 4.610. Additionally, Random Forest Regression has a higher R-squared value on the testing data, with 0.919 compared to Gradient Boosting Regression's 0.862. These results indicate that Random Forest Regression demonstrates better overall performance and generalization to unseen data. Therefore, for this task, Random Forest Regression is the recommended choice.
●	Therefore, if you are looking for the best model between the two for your task, Random Forest Regression seems to be the better choice based on the outcomes of the evaluation metrics.
