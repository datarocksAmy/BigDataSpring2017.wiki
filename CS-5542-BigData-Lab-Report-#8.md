# TensorFlow PROGRAMMING - Softmax + Gradient Descent Algorithm
##[ QUESTION ]
## Implement SoftMax Classification for Image Dataset that is not covered in class. Report Accuracy. 
## Visulizations(Tensor Board): Training and Testing.

##[ IMPLEMENTATION ]
> * Set up training datasets x & y.
> * Create symbolic variables ( Inputs for tf Graph ).
> * Create a shared variable for the weight matrix ( Set Model Weights & Bias ).
> * Prediction function ( Build a Linear Model ).
> * Cost & Optimizer - Reduce error to improve accuracy.
> * Calculate Mean Squared Error.
> * Gradient Descent Optimizer - Build an optimizer to min cost and fit line into to data.
> * Initialize the session & local variables.
> * Launch the graph in a session.
> * Initialize the variables.
> * Start training data by using the feed dictionary in python.
> * Plot the Training Cost graph.
> * Input test data to do the Mean Square Loss Comparison.
> * Calculate Testing cost and Absolute Mean Square Loss Difference.

> ###< DATASET >
> [The CIFAR-10 DATASET](https://www.cs.toronto.edu/~kriz/cifar.html)

> ###< APPROACH >
> I split the datasets into 85% training and 15% testing and ran the linear regression, optimization using tensorflow in python.
> There is still a lot of noise in the data so the Absolute Mean Square Difference between training and testing is still high. Some ways to improve is to retrain the data and adjust based on the testing result so the accuracy can be improved. From training and testing plot, we can see that the data is improving (Error is less than the raw data) but still not good enough. There is definitely more training to be done!


##[ RESULTS ]
> * Cross Entropy Scalars
> <br>
![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%237/Documentation/Training%20Cost.png)<br><br>

> ***

> * Bias Distribution
> <br>
![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%237/Documentation/Training%20Cost.png)<br><br>

> ***

> * Bias Histogram
> <br>
![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%237/Documentation/Testing%20Result.png)<br><br>

>***

> * Cross Distribution
> <br>
![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%237/Documentation/Training%20Cost.png)<br><br>

> ***

> * Cross Histogram
> <br>
![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%237/Documentation/Testing%20Result.png)<br><br>

>***

> * Weight Distribution
> <br>
![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%237/Documentation/Training%20Result.png)<br><br>

>***

> * Wieght Histogram
> <br>
![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%237/Documentation/Testing%20Result.png)<br><br>

>***

> * Max Weight Distribution
> <br>
![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%237/Documentation/Training%20Result.png)<br><br>

>***

> * SoftMax Graph
> <br>
![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%237/Documentation/Testing%20Result.png)<br><br>

>***

> * SoftMax Accuracy

> <br>
![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%237/Documentation/TensorFlow%20Result.png)<br><br>

# Google Cardboard
##[ QUESTION ]
## Develop a Cardboard App that is relevant to your own project.
## User input even handling.