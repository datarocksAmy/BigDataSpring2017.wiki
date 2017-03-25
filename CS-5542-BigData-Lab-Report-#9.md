# TensorFlow PROGRAMMING - CNN
## [ QUESTION ]
## Implement a CNN model for image classification for the datasets relevant to the project. Report accuracy. Visualizations(Tensor Board): Training and Testing.

##[ IMPLEMENTATION ]
> * Import CIFAR-10 data using data_helpers.py to unpack.
> * Connect tensorflow and python.
> * Input Place Holders for labels and bias.
> * Set weights and bias.
> * Run Softmax function.
> * Create different layers to add them together.
> * Cross Entropy calculating.
> * Train using gradient descent.
> * Save summaries for visualization.
> * Merge all summaries into one op.
> * FileWriter to graph in tensorboard.
> * Train data for 1000 steps.
> * Save the snapshot of the trained model for testing.
> * Restore the trained model for testing.
> * Calculate the accuracy of the model & plot the graph on tensor board.

> ###< DATASET >
> [3 Kansas City Fountains](https://www.dropbox.com/sh/tsxmoym5hiwy8t4/AACv5m80d5OiKLx4HM3V0vkTa?dl=0)


##[ RESULTS ]
> * Tensorflow CNN Net
> <br>
![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%239/Tensorflow/Documentation/tensorflowgraph.png)<br><br>
> ***

> ###Final Accuracy for 400 Steps : 33%  
> * Accuracy
> <br>
![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%239/Tensorflow/Documentation/Accuracy_Scalars.png)<br><br>
> <br>
![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%239/Tensorflow/Documentation/Accuracy_Hist.png)<br><br>

> ***

> * Convolution Net 1 
> <br>
![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%239/Tensorflow/Documentation/Cov1_Scalars.png)<br><br>
> <br>
![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%239/Tensorflow/Documentation/Conv1_Hist.png)<br><br>
> ***

> * Convolution Net 2
> <br>
![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%239/Tensorflow/Documentation/Cov2_Scalars.png)<br><br>
> <br>
![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%239/Tensorflow/Documentation/Conv2_Hist.png)<br><br>
>***

> * Convolution Net Weight
> <br>
![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%239/Tensorflow/Documentation/CovWeight_Scalars.png)<br><br>
> <br>
![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%239/Tensorflow/Documentation/CovWeight_Hist.png)<br><br>
> ***

> * Cross Entropy
> <br>
![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%239/Tensorflow/Documentation/CrossEntropy_Scalars.png)<br><br>
> <br>
![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%239/Tensorflow/Documentation/CrossEntropy_Hist.png)<br><br>
>***

> * Dropout ReLU
> <br>
![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%239/Tensorflow/Documentation/Dropout_ReLU_Scalars.png)<br><br>

>***

> * OnConvolution
> <br>
![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%239/Tensorflow/Documentation/onvolution_Scalars.png)<br><br>
> <br>
![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%239/Tensorflow/Documentation/oncolution_Hist.png)<br><br>

>***

# Visual Question Answering
## [ QUESTION ]
## 

