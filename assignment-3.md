### LAB ID-1
1. Sai krishna - 7
2. Kranthi kiran vanga- 41
3. Gowtham varma vegesna - 42


### Question 1: Implement the LinearRegressionwith anydata set of your choiceexcept the datasets being discussed in the classor source code :
1. Show the graph in TensorBoard
2. Plot the loss and then change the below parameter and report your view how the resultchangesin each case.
2.1. Learning rate
2.2.Batch size
2.3.Optimizer
2.4.Activation function
### Solution:
Loading the Tensorboard Extension
![1](https://github.com/gowtham304/python/blob/master/assignment2/1/1.PNG)

Loading the Data and Analyzing
![2](https://github.com/gowtham304/python/blob/master/assignment2/1/2.PNG)
![3](https://github.com/gowtham304/python/blob/master/assignment2/1/3.PNG)
 
Split the Dataset into train and test set
![4](https://github.com/gowtham304/python/blob/master/assignment2/1/4.PNG)
![4](https://github.com/gowtham304/python/blob/master/assignment2/1/5.PNG)

Build the model
![6](https://github.com/gowtham304/python/blob/master/assignment2/1/6.PNG)
![7](https://github.com/gowtham304/python/blob/master/assignment2/1/7.PNG)
![8](https://github.com/gowtham304/python/blob/master/assignment2/1/8.PNG)

Plotting the Data

![9](https://github.com/gowtham304/python/blob/master/assignment2/1/9.PNG)
![10](https://github.com/gowtham304/python/blob/master/assignment2/1/10.PNG)
![11](https://github.com/gowtham304/python/blob/master/assignment2/1/11.PNG)
![12](https://github.com/gowtham304/python/blob/master/assignment2/1/12.PNG)
![13](https://github.com/gowtham304/python/blob/master/assignment2/1/13.PNG)
![14](https://github.com/gowtham304/python/blob/master/assignment2/1/14.PNG)
![15](https://github.com/gowtham304/python/blob/master/assignment2/1/15.PNG)
![16](https://github.com/gowtham304/python/blob/master/assignment2/1/16.PNG)
![17](https://github.com/gowtham304/python/blob/master/assignment2/1/17.PNG)
![18](https://github.com/gowtham304/python/blob/master/assignment2/1/18.PNG)
![19](https://github.com/gowtham304/python/blob/master/assignment2/1/19.PNG)

### Result:
Changes in accuracy and loss when there is slight change in tuning parameters. The Learning rate changes gives how the gradient decreases or increases and different optimizers differs slight change in accuracies and loses. In all activation functions ReLu activation works better for better performances.


### Question 2: Implement *Logistic Regressionwithany data set of your choice:
1. Show the graphin TensorBoard
2. Show the Loss in TensorBoard
3. use score=model.evaluate(x_text,y_test)and then print(‘test accuracy’, score[1])to print the accuracy
4. Change three hyperparameter and report how the accuracy changes

### Solution-2:
Importing the required libraries
![1](https://github.com/gowtham304/python/blob/master/assignment2/2/1.PNG)

