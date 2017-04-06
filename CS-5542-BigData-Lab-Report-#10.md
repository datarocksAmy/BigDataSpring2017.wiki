# TensorFlow PROGRAMMING - Retrain Inception Model Final Layer
## [ QUESTION ]
## Retrain Inception Model Final Layer for Image Dataset not covered in class. Report accuracy + Visualizations(Tensor Board) + Report Confusion Matrix for training and validation/testing.

## [ IMPLEMENTATION ]
> * Use pre-trained Inception Model v3 to retrain different filter size of kernel in the pooling layer.
> * Remove the final layer and train a new one based on our own datasets ( Kansas City Fountains ).
> * Calculate bottleneck values for each image. --> To perform classification before the final output layer.
> * Training ( % of images used in current training ) + Validation Accuracy ( % of correct label images ) + Cross-entropy ( how well the learning process is ) are calculated after each 10 iterations.
> * The accuracy greatly enhanced compared to using only CNN model!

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

# Web-based Application ( Tensorflow API )
## Connect Web application using Python and Tensorflow API

> * I used the `gunicorn` to activate label_image.py to connect with Tensorflow API. When clicking the predict button through the web page, predictions of the image content is run in python tensorflow. Images are the 3 fountains in Kansas City that are used in the group project. The web is giving me predictions of my fountains but somehow the images aren't displaying!.. I would need to clear what's going on with that.