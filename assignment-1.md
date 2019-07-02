# Assignment 1
## TASK 1 -To create a dictionary with keys as names and values as list of (subjects, marks)in sorted order.
### We have created two methods the first method creates a dictionary and the second method gives the desired output by sorting the values base on marks.
![int](https://github.com/gowtham304/python/blob/master/assignment%201/1%20task/1.input.png)
### Output is sorted by the marks.
![out](https://github.com/gowtham304/python/blob/master/assignment%201/1%20task/1.output.png)
### This task gives insights into using dictionary,tuples and formatting them.


## TASK 2- Given a string  "pwwkew", find the longest sub strings without repeating characters along with the length as a tuple.
## In this task we have created two different lists one for the sake of comparision.The second array is used to store all the non repeating substring.Then we have created an new array subset which just stores the values of largest length.
### It is then formatted to give the output in desired way.
![int](https://github.com/gowtham304/python/blob/master/assignment%201/2%20task/2.input.png)
### output:
![out ](https://github.com/gowtham304/python/blob/master/assignment%201/2%20task/2.output.png)


## TASK 3- To create a Airline Booking Reservation System (e.g. classes Flight, Person, Employee, Passenger etc.)
### Creating a class called flight.
![1](https://github.com/gowtham304/python/blob/master/assignment%201/3%20task/3.flight%20object.png)
### Creating a class called person.
![2](https://github.com/gowtham304/python/blob/master/assignment%201/3%20task/3.person%20object.png)
###  Inheritance the properties of person in employee class.
![3](https://github.com/gowtham304/python/blob/master/assignment%201/3%20task/3.employee(person).png)
### Inheritance the properties of person in passenger class.
![5](https://github.com/gowtham304/python/blob/master/assignment%201/3%20task/3.passenger(person).png)
### Creating class called pilot and inheritance the properties of person and flight.
![6](https://github.com/gowtham304/python/blob/master/assignment%201/3%20task/3.pilot(person%2Cflight).png)
### Properties of class.
![4](https://github.com/gowtham304/python/blob/master/assignment%201/3%20task/properties.png)
### Output:
![4](https://github.com/gowtham304/python/blob/master/assignment%201/3%20task/3.output.png)
## Summary:
* We have created different classes and some of the classes inherit the super class which may be multiple.
* Th constructur of the child class can always call parent class to get its attribute.Through the above Implementations we have used  inheritence properties.

## TASK 4- Create Multiple Regression and Evaluate the model using RMSE and R2.
### importing packages
![1](https://github.com/gowtham304/python/blob/master/assignment%201/task%204/1.png)
### Reading the csv file into data.
![33](https://github.com/gowtham304/python/blob/master/assignment%201/task%204/33.png)
### print sample data
![3](https://github.com/gowtham304/python/blob/master/assignment%201/task%204/3.png)
### check for missing values
![34](https://github.com/gowtham304/python/blob/master/assignment%201/task%204/34.png)
### Table of Missing values
![5](https://github.com/gowtham304/python/blob/master/assignment%201/task%204/5.png)
### Geting all the categorical variables
![51](https://github.com/gowtham304/python/blob/master/assignment%201/task%204/51.png)
### Boxplot of Profit and Marketing spend
![51](https://github.com/gowtham304/python/blob/master/assignment%201/task%204/9.png)
### Outlier detection.
![10](https://github.com/gowtham304/python/blob/master/assignment%201/task%204/10.png)
### Remove outlier.
![11](https://github.com/gowtham304/python/blob/master/assignment%201/task%204/11.png)
### Here State is a categorical varible which we need to convert to numeric
![12](https://github.com/gowtham304/python/blob/master/assignment%201/task%204/12.png)
### Split the data into training and test set
![13](https://github.com/gowtham304/python/blob/master/assignment%201/task%204/13.png)
### Pairplot of numeric variables
![16](https://github.com/gowtham304/python/blob/master/assignment%201/task%204/16.png)
![16out](https://github.com/gowtham304/python/blob/master/assignment%201/task%204/16%20out.png)
### Split data into training and testing set
![17](https://github.com/gowtham304/python/blob/master/assignment%201/task%204/17.png)
### RMSE on train set.
![19](https://github.com/gowtham304/python/blob/master/assignment%201/task%204/19.png)
### Scatter plot
![20](https://github.com/gowtham304/python/blob/master/assignment%201/task%204/020.png)
### After Applying OneHotEncoding there is change in the scores
![21](https://github.com/gowtham304/python/blob/master/assignment%201/task%204/21.png)
### Encoding categorical data
![50](https://github.com/gowtham304/python/blob/master/assignment%201/task%204/50.png)
### RMSE on train set
![25](https://github.com/gowtham304/python/blob/master/assignment%201/task%204/25.png)
![26](https://github.com/gowtham304/python/blob/master/assignment%201/task%204/026.png)
* # Summary:
* Through various examples we have shown various was of EDA data.
* By using label encoder and one hot encoding(in a lament way it has one hot bit and remaining as normal bits for a given feature or class based on context) 


## TASK 5- Perform exploratory data analysis on the data set and apply the three classification algorithms Naïve Baye’s, SVM and KNN .
### importing packages
![1](https://github.com/gowtham304/python/blob/master/assignment%201/task5/1.png)
### Loading csv file data to cardataset.
![2](https://github.com/gowtham304/python/blob/master/assignment%201/task5/2.png)
### Analyzing the data
![25](https://github.com/gowtham304/python/blob/master/assignment%201/task5/24.png)
![5](https://github.com/gowtham304/python/blob/master/assignment%201/task5/5.png)
![6](https://github.com/gowtham304/python/blob/master/assignment%201/task5/6.png)
![7](https://github.com/gowtham304/python/blob/master/assignment%201/task5/7.png)
### checking data is null false means not null
![8](https://github.com/gowtham304/python/blob/master/assignment%201/task5/08.png)
![09](https://github.com/gowtham304/python/blob/master/assignment%201/task5/09.png)
![12](https://github.com/gowtham304/python/blob/master/assignment%201/task5/12.png)
### Spliting the data into Testing and Training.
![13](https://github.com/gowtham304/python/blob/master/assignment%201/task5/13.png)
![14](https://github.com/gowtham304/python/blob/master/assignment%201/task5/14.png)
### SVM ALGORITHM
![015](https://github.com/gowtham304/python/blob/master/assignment%201/task5/015.png)
### KNN ALGORITHM
![19](https://github.com/gowtham304/python/blob/master/assignment%201/task5/19.png)
### Naive Bayes
![21](https://github.com/gowtham304/python/blob/master/assignment%201/task5/21.png)
### Analyzing the score The accuracy of KNN algorithm is the best.


## TASK 6- Apply K-means on the dataset and visualize the clusters using matplotlib or seaborn and Report which K is the best using the elbow method and Evaluate with silhouette score .
### Import packages required for clustering.
![1](https://github.com/gowtham304/python/blob/master/assignment%201/task%206/1.png)
### Read the data
![2](https://github.com/gowtham304/python/blob/master/assignment%201/task%206/2.png)
### Data information
![0](https://github.com/gowtham304/python/blob/master/assignment%201/task%206/4.png)
### Data description
![5](https://github.com/gowtham304/python/blob/master/assignment%201/task%206/5.png)
![7](https://github.com/gowtham304/python/blob/master/assignment%201/task%206/7.png)
![7out](https://github.com/gowtham304/python/blob/master/assignment%201/task%206/7%20out.png)
### Drop the column which is not useful
![8](https://github.com/gowtham304/python/blob/master/assignment%201/task%206/8.png)
### Drawing the heatmap using seaborn.
![9](https://github.com/gowtham304/python/blob/master/assignment%201/task%206/9.png)
### Preprocess the data and apply mean normalizaion for every column
![10](https://github.com/gowtham304/python/blob/master/assignment%201/task%206/10.png)
### Apply kmeans clustering algorithm.
![11](https://github.com/gowtham304/python/blob/master/assignment%201/task%206/11.png)
### Finding the no of clusters and using elbow method to know the number of clusters
![12](https://github.com/gowtham304/python/blob/master/assignment%201/task%206/12.png)
### OUTPUTS:
![1](https://github.com/gowtham304/python/blob/master/assignment%201/task%206/12%20out1.png)
![2](https://github.com/gowtham304/python/blob/master/assignment%201/task%206/12%20out2.png)
![3](https://github.com/gowtham304/python/blob/master/assignment%201/task%206/12%20out3.png)
### Ploting the data for elbow method.
![13](https://github.com/gowtham304/python/blob/master/assignment%201/task%206/13.png)