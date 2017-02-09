# SPARK PROGRAMMING - Machine Learning Tasks : Chimpanzee's Daily Activities
***
##[ QUESTION ]
## Q1. Build a Linear Regression Model for selected 2 parameters for chimpanzee's daily movement, activities & interactions.
Define your own data sets.

## Q2. Implement K-Mean Clustering for the clusters of the chimpanzee's activities. 
Define your own data sets.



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

# Clarifai API - Video Annotation
***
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