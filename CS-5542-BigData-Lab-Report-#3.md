# SPARK PROGRAMMING - Machine Learning Tasks : Chimpanzee's Daily Activities
***
##[ QUESTION ]
## Q1. Build a Linear Regression Model for selected 2 parameters for chimpanzee's daily movement, activities & interactions. Define your own data sets.
***

##[ IMPLEMENTATION ]
* Import needed library & how to access Spark-> `import org.apache.spark.{SparkConf, SparkContext}`
* Create an object called "LinearRegressionwithSGD" and define main as String Array.
* Initialize Spark -> setMaster and AppName.
* Turn off Info Logger for Consolexxx -> Reduce Spark's runtime output. 
* Read in data from the user defined data set "Chimpanzee_data.data. -> set this dataset for only 6 chimpanzees (Chimpanzee Label, Activity Level, Location X-Axis, Location Y-Axis)
* Parse the Chimpanzee data.
* Split data randomly into 95% Training & 5% Testing data.
* Start building the model by using training data, number of iterations and step size.
-> `val model = LinearRegressionWithSGD.train(training, numIterations, stepSize)`
* Evaluate the model based on the training samples/testing samples and calculate the training mean squared error.
* Save the Linear Regression Model. -> `model.save(sc, "data\\LinearRegressionChimpanzees")`
* Load the model. -> `val sameModel = LinearRegressionModel.load(sc, "data\\LinearRegressionChimpanzees")`

> I also include another way of doing Linear Regression in Scala Class.
> Person represents chimpanzees for a total of 6. Data sets is the same in the above approach.
> `Person("Chimpanzee Label", Activity Level, Location X-Axis, Location Y-Axis)`

***
## Q2. Implement K-Mean Clustering for the clusters of the chimpanzee's activities. Define your own data sets.


##[ IMPLEMENTATION ]
* Import needed library & how to access Spark-> `import org.apache.spark.{SparkConf, SparkContext}`
* Create an object called "TextDataProcess" and define main as String Array.
* Initialize Spark -> setMaster and AppName
* Read in text data from an external file  by using sc.**textFile**("textdata.txt")
* Split and map the texts by words. Using cache to support pulling data sets into a cluster-wide in-memory cache. -> textdata.**flatMap**(line => {line.**split**(" ")}).**map**(word => (word, 1)).**cache**()
* Shuffling and reducing -> wc.**reduceByKey**(_ + _)
* Output the result as a text file format and balance the data by repartitioning -> output.**repartition**(1).**saveAsTextFile**("output.txt")
* Print out the formatted result in the IntelliJ shell -> var s: String = "----------------\n Words : Count \n---------------- \n" result.**foreach** { case (word, count) => { s += word + " : " + count + "\n" }}
**println**(s)

> << Words in **BOLD** are Actions, Transformations, Shuffle Operations Commands. >>

***
# Clarifai API - Video Annotation

##[ QUESTION ]
Build a simple application to give the summary of a video by using Clarifai API.
Use OpenImg Library to the key-frame images from the Clarifai API.



***

##[ IMPLEMENTATION ]
* Import needed library & how to access Spark-> `import org.apache.spark.{SparkConf, SparkContext}`
* Create an object called "TextDataProcess" and define main as String Array.
* Initialize Spark -> setMaster and AppName
* Read in text data from an external file  by using sc.**textFile**("textdata.txt")
* Split and map the texts by words. Using cache to support pulling data sets into a cluster-wide in-memory cache. -> textdata.**flatMap**(line => {line.**split**(" ")}).**map**(word => (word, 1)).**cache**()
* Shuffling and reducing -> wc.**reduceByKey**(_ + _)
* Output the result as a text file format and balance the data by repartitioning -> output.**repartition**(1).**saveAsTextFile**("output.txt")
* Print out the formatted result in the IntelliJ shell -> var s: String = "----------------\n Words : Count \n---------------- \n" result.**foreach** { case (word, count) => { s += word + " : " + count + "\n" }}
**println**(s)


> << Words in **BOLD** are Actions, Transformations, Shuffle Operations Commands. >>