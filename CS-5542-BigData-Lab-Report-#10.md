# TensorFlow PROGRAMMING - Retrain Inception Model Final Layer
## [ QUESTION ]
## Retrain Inception Model Final Layer for Image Dataset not covered in class. Report accuracy + Visualizations(Tensor Board) + Report Confusion Matrix for training and validation/testing.

## [ IMPLEMENTATION ]
> Re-scale raw images into same pixel sizes, label and build vectors based on datasets. ( 100 X 100 pixel in this project )
> Split data into Test and Training. 70% Training and 30% for Testing.
> Since we have a small datasets for three of Kansas City Fountains, I set the 10 Testing Images for each group.
> The rest of the image goes to training.
> Run 200 iterations to retrain the inception model final layer.


> ### < DATASET >
> [3 Kansas City Fountains](https://www.dropbox.com/sh/tsxmoym5hiwy8t4/AACv5m80d5OiKLx4HM3V0vkTa?dl=0)


## [ RESULTS ]
> [Tensorflow Main Graph](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%2310/Tensorflow/Documentation/Main%20Graph.png)
> 
> ### Final Accuracy for 200 Steps : 92.3% !!!
>![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%2310/Tensorflow/Documentation/Confusion%20Matrix.png)<br><br>

> ### Legends for the following graph
>![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%2310/Tensorflow/Documentation/t%2Bv.png)<br><br>

> * Accuracy
>![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%2310/Tensorflow/Documentation/Accuracy_Scalars.png)<br><br>

> ***

> * Retrain Accuracy
> ![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%2310/Tensorflow/Documentation/REtrain%20Accuracy.png)<br><br>

> ***

> * Activation
> ![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%2310/Tensorflow/Documentation/Activations_Dist.png)<br><br>
![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%2310/Tensorflow/Documentation/Activations_Hist.png)<br><br>

> ***

> * Cross-Entropy
> ![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%2310/Tensorflow/Documentation/Cross_Entropy_Scalars.png)<br><br>

> ***

> * Final Training Ops
> ![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%2310/Tensorflow/Documentation/Final_training_ops_Dist.png)<br><br>
![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%2310/Tensorflow/Documentation/Final_training_ops_Hist.png)<br><br>
![](https://github.com/datarocksAmy/BigDataSpring2017/blob/master/BigData-Lab%20Assignment%20%2310/Tensorflow/Documentation/Final_training_ops_Scalars.png)<br><br>

>