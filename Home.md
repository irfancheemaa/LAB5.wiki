Welcome to the LAB5 wiki!
a. Description 
- The goal of this ICP was to better understand Liner Regression and Multiple Linear Regression 

b. objective 
- For the first question housing dataset was used. The goal was to delete all the outlier data for the GarageArea field. For the second question Restaurant Revenue Prediction dataset was used to create a Multiple Regression and evaluate the model using RMSE and R2 score. For the third question, the goal was to find the five most correlated features to the target label (revenue). Then a model was developed based on the top 5 features and evaluated using RMSE and R2 score. 

c. Design/ implementation(include screenshots with explanations)

1. The required libraries/packages are loaded. After doing that the data is read and target and feature columns are assigned to variables. Then the data is passing into train_test_split function. 
![](https://github.com/irfancheemaa/LAB5/blob/main/screenshots/1.PNG) 

2. Once the data is split the model is trained using linear model regression. 
![](https://github.com/irfancheemaa/LAB5/blob/main/screenshots/2.PNG)

3. Box plot is used to look at the outliers in the dataset for GarageArea and SalePrice.
![](https://github.com/irfancheemaa/LAB5/blob/main/screenshots/3.PNG)

4. A scatter plot is also created to observe the outliers in the dataset for GarageArea and SalePrice.
![](https://github.com/irfancheemaa/LAB5/blob/main/screenshots/4.PNG)

5. A list of outliers is created after calculating the z score and threshold of 3 is used. 
![](https://github.com/irfancheemaa/LAB5/blob/main/screenshots/5.PNG)

6. Instead of just using the Z score method the quantile function was used to to remove the outliers from the dataset. 
![](https://github.com/irfancheemaa/LAB5/blob/main/screenshots/6.PNG)

7. For question 2 the data dataset is loaded into google colab. Also checked for null values and described method used. 
![](https://github.com/irfancheemaa/LAB5/blob/main/screenshots/7.PNG)

8. First the label encoder is used to convert categorical value to numerical data. Then target and feature variable are created and passed into the train_test_split function. Linear model is created and the scores generated. 
![](https://github.com/irfancheemaa/LAB5/blob/main/screenshots/8.PNG)

9. For question 3 . The correlated values were generated using the correlation function. 
![](https://github.com/irfancheemaa/LAB5/blob/main/screenshots/9.PNG)

10. Linear model is created and the 5 correlated columns used to determine the score. 
![](https://github.com/irfancheemaa/LAB5/blob/main/screenshots/10.PNG)

11. short explanation
![](https://github.com/irfancheemaa/LAB5/blob/main/screenshots/11.PNG)

d. Video link 

https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=36b190a6-b313-4245-a235-acd5000b3670

e. Conclusion 

   i. What you have learned from the ICP
- One of the main things I learned in this ICP was how to check for outlier and eliminate them from the dataset. Also, creating Multi linear regression model. 

   ii. What the challenge you have faced
- Had hard time how to eliminate the outliers from the data. But with little bit of research I think I was able to figure it out. 