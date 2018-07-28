### team : 8

class id: 32

name :bhargavi siddipeta

class id : 22

name : sandeep



### based on the recent lectures we had learned different neural networks namely convolution neural network and as well as recurrent neural network,  based on these two neural networks we did this lab assignment


# objectives:

In this assignment, we have assigned to do this task

i. Implement the Text classification with CNN model with new data set which is not used in class

ii.Implement the Text classification with RNN and LSTM model with new data set which is not used in class

iii. Compare results of CNN, RNN, and LSTM for text classification (same data set for 2 models for comparison) and describe, which model is best for text classification based on your results

iv. Implement the image classification with CNN model, with a new dataset which is not used in the class


we did the assignment in the following manner :

1. extract the data from the dataset

2. variables that give weights and bias 

3. placeholders take the input values

4. build the model that is gonna make predictions on the data

5. train the model using the available data

6. optimizers are used to reduce the loss

7. and finally got the results we need


## workflow:

we have approached in a different manner to observe the  workflow of the above mentioned neural networks that is use the same dataset for the two methods then it will be easier to compare

## dataset:

the dataset is a text file and we have used a ai data for image classification model

## text classification with cnn:

![](https://github.com/nlns3444/python-dl/blob/master/labs/lab4/doc/q1.jpeg)

we have changed different parameters to see the different outcomes

trail 1: Optimizer: AdamOptimizer Learning Rate: 0.03 No of steps: 200 Loss: 6.03479 Accuracy: 0.555556

trail 2:Optimizer: AdamOptimizer Learning Rate: 0.003 No of steps: 200 Loss: 2.85718, Accuracy: 0.222222

trail 3:Optimizer: AdamOptimizer Learning Rate: 0.0003 No of steps: 200 Loss: 0.002789, Accuracy: 0.9333


## tensorflow:

![](https://github.com/nlns3444/python-dl/blob/master/labs/lab4/doc/tensorflow.png)
![](https://github.com/nlns3444/python-dl/blob/master/labs/lab4/doc/tensorbd.png)


## text classification with rnn:

trail 1:
Optimizer: AdamOptimizer learning_rate = 0.03 training_iters = 1000 Average Loss= 6.53944, Average Accuracy= 90.23%

trail 2:
Optimizer: AdamOptimizer learning_rate = 0.003 training_iters = 1000 Average Loss= 2.037253, Average Accuracy= 55.00%

trail 3:
Optimizer: AdamOptimizer learning_rate = 0.0003 training_iters = 1000 Average Loss= 0.651687, Average Accuracy= 13.00%

![](https://github.com/nlns3444/python-dl/blob/master/labs/lab4/doc/q2.png)


## compare the results of cnn and rnn/lstm

there are two different neural networks that we used are cnn rnn and lstm, we know that rnn model do well with sequence of continuous  data and is  well known for solving different kinds of problem and we also know that cnn is the best fro the image classification

in the assignment we tried to compare the cnn rnn model with same text data set, each of these networks have their own pros and cons as well, when compared between these two models rnn is the best model for predicting the sequential data ,and coming to cnn it is best when it comes to image classification, compared their accuracy and loss , one can see that given constraints the cnn neural works better as we have use the application of finding the next words from given words.

## image classification with cnn:

trail 1:
Filter size 16,36 final layer = 128 No of Steps: 300 Test accuracy 0.121

trail 2:
Filter size 32,64 final layer = 128 No of Steps: 300 Test accuracy 0.18324

trail 3:
Filter size 64,128 final layer = 128 No of Steps: 300 Test accuracy 0.0467


![](https://github.com/nlns3444/python-dl/blob/master/labs/lab4/doc/q4.jpeg)
