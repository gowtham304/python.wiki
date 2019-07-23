### LAB ID-
1. Sai krishna Chilukuri - 7
2. Kranthi Kiran Reddy Vanga- 41
3. Gowtham varma vegesna - 42


### Question 1: Implement the Linear Regression with anydata set of your choiceexcept the datasets being discussed in the classor source code :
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

Importing the Database
![2](https://github.com/gowtham304/python/blob/master/assignment2/2/2.PNG)
![3](https://github.com/gowtham304/python/blob/master/assignment2/2/3.PNG)

Analyzing the Database
![4](https://github.com/gowtham304/python/blob/master/assignment2/2/4.PNG)
![5](https://github.com/gowtham304/python/blob/master/assignment2/2/5.PNG)
![6](https://github.com/gowtham304/python/blob/master/assignment2/2/6.PNG)
![7](https://github.com/gowtham304/python/blob/master/assignment2/2/7.PNG)
![8](https://github.com/gowtham304/python/blob/master/assignment2/2/8.PNG)
![9](https://github.com/gowtham304/python/blob/master/assignment2/2/9.PNG)
![10](https://github.com/gowtham304/python/blob/master/assignment2/2/10.PNG)

Splitting the database into train and test set
![11](https://github.com/gowtham304/python/blob/master/assignment2/2/11.PNG)
![](https://github.com/gowtham304/python/blob/master/assignment2/2/12.PNG)

Visualizing the Graphs on Tensorboard

![](https://github.com/gowtham304/python/blob/master/assignment2/2/13.PNG)
![14](https://github.com/gowtham304/python/blob/master/assignment2/2/14.PNG)

![15](https://github.com/gowtham304/python/blob/master/assignment2/2/15.PNG)
![16](https://github.com/gowtham304/python/blob/master/assignment2/2/16.PNG)

### Results:
There is large difference in accuracy and also performance of a model when we normalize the given data, Tuning the hyper parameters provides better results, i.e ReLu activation function works better in all cases and sgd optimizer gave better results than other optimizers in this model.

### Question 3: Implement the text classification with CNN modelon Spam text classification dataset or Reuters dataset.
### Solution-3:

Here we are importing the required libraries
![1](https://github.com/gowtham304/python/blob/master/assignment2/3/1.PNG)

Here we are importing the spam data set by using Latin-1 as encoder and we are taking the required columns. Next we cleaned the data set and we tokenize the required columns 

Then using sequential API we build a neural network and and we are adding some neural layers using activation function as relu and then softmax and we predicted the accuracy and loss

Then we plotted the graph in the tensor board. And we used label encoder to we encoded the spam and ham in column category as '1' or '0' and then we used 7 epochs and predicted the score and we get the accuracy as 98.15%

![2](https://github.com/gowtham304/python/blob/master/assignment2/3/2.PNG)

![3](https://github.com/gowtham304/python/blob/master/assignment2/3/3.PNG)
![3](https://github.com/gowtham304/python/blob/master/assignment2/3/4.PNG)

Visualizing the Graphs on Tensorboard

![3](https://github.com/gowtham304/python/blob/master/assignment2/3/5.PNG)
![3](https://github.com/gowtham304/python/blob/master/assignment2/3/6.PNG)
![3](https://github.com/gowtham304/python/blob/master/assignment2/3/7.PNG)
![3](https://github.com/gowtham304/python/blob/master/assignment2/3/8.PNG)

### Question 4: Implement the text classification with LSTM modelon Spam text classification dataset or Reuters dataset.
### Solution:
Import the required libraries
![1](https://github.com/gowtham304/python/blob/master/assignment2/4/1.PNG)

Importing the Database

![2](https://github.com/gowtham304/python/blob/master/assignment2/4/2.PNG)
![2](https://github.com/gowtham304/python/blob/master/assignment2/4/3.PNG)
![2](https://github.com/gowtham304/python/blob/master/assignment2/4/4.PNG)
![2](https://github.com/gowtham304/python/blob/master/assignment2/4/5.PNG)
![2](https://github.com/gowtham304/python/blob/master/assignment2/4/6.PNG)

### Question 5: Compare the results of CNN and LSTM models, for the text classification and describe, which model is best for the text classification based on your results.

The CNN LSTM architecture involves using Convolutional Neural Network (CNN) layers for feature extraction on input data combined with LSTMs to support sequence prediction.

When CNN is used with LSTM on text data it has knowledge on the given window. so, it could predict better than CNN.

So, CNN with LSTM has more accuracy than CNN.


### Question 6: Implement the image classification with CNN model.
### Solution:

Import the required libraries

![1](https://github.com/gowtham304/python/blob/master/assignment2/6/1.PNG)

Loading the Data and Analyzing

![1](https://github.com/gowtham304/python/blob/master/assignment2/6/2.PNG)
![1](https://github.com/gowtham304/python/blob/master/assignment2/6/3.PNG)
![1](https://github.com/gowtham304/python/blob/master/assignment2/6/4.PNG)

Build the model

![1](https://github.com/gowtham304/python/blob/master/assignment2/6/5.PNG)

Analyzing the Model

![1](https://github.com/gowtham304/python/blob/master/assignment2/6/6.PNG)
![1](https://github.com/gowtham304/python/blob/master/assignment2/6/7.PNG)
![1](https://github.com/gowtham304/python/blob/master/assignment2/6/8.PNG)