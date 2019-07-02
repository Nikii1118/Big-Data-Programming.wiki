> **Author**
> ***
Nikita Goyal Class Id -9

**Link of Video for Question-2:**
https://drive.google.com/file/d/1kLB5k4RLwr-JekxeUSgECN-L6vziyLem/view?usp=sharing

> **Introduction**
> ***
In this lecture, we discussed about the apache spark installation, programming in scala, using mapreduce we learnt wordcount problems.

> **Features**
> ***
The features we have used in this module are:
1) Intelllij
2) scala
3) Command prompt

> **Configs**
> ***
On windows 10:
1) Download Intellij

2) Download Apache spark.

3) Download winUtils.exec

4) Keep winutils.exec in C/winutils/bin folder.

5) Set environment variables:

                set Hadoop_Home: C/Hadoop

                set Spark_home: C/spark

6) Set path in users as apache spark as %apark_home%/bin

7) Open command prompt and type spark-shell.

> **Questions**
> ***
Q1.Spark Programming: Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions. Present your use case in map reduce paradigm as shown below (for word count).

> **Solution**
> ***
**Input**

![sparkinput](https://user-images.githubusercontent.com/47010164/60552306-dff6f300-9cf3-11e9-90c7-5aaf95c72394.PNG)
 
**Code:**
**We used Map and reduce functions in scala to implement word count**

Two Actions used: 

1) count

2) foreach

Two Transformation:

1) groupByKey

2) sortByKey

![spak1](https://user-images.githubusercontent.com/47010164/60552298-d7062180-9cf3-11e9-860e-545ee8eb8685.PNG)

**Output:**

![spark2](https://user-images.githubusercontent.com/47010164/60552302-db323f00-9cf3-11e9-9cb2-4b64f793068b.PNG)
![spark3](https://user-images.githubusercontent.com/47010164/60552304-dc636c00-9cf3-11e9-8941-61349a98e55e.PNG)



**Q2 Secondary Sorting in Map Reduce**
![snip1](https://user-images.githubusercontent.com/47010164/60552297-d5d4f480-9cf3-11e9-82a0-5dfc20e1d260.PNG)

> **Solution:**
> ***
**Input**

![input2](https://user-images.githubusercontent.com/47010164/60552323-f2712c80-9cf3-11e9-8e41-cf005a3d8d06.PNG)

 **Code:**
**I have used Map ,Range partitioner and groupByKey as Reducer function in this code**

![spark4](https://user-images.githubusercontent.com/47010164/60552305-de2d2f80-9cf3-11e9-9bf6-68822f133048.PNG)

**Output of Mapping phase**

![sparkout1](https://user-images.githubusercontent.com/47010164/60552318-ea18f180-9cf3-11e9-8252-1c9c12da4af9.PNG)

**Output of partition phase**

![sparkou5](https://user-images.githubusercontent.com/47010164/60552313-e5ecd400-9cf3-11e9-8c4f-4c996997921e.PNG)
![sparkou6](https://user-images.githubusercontent.com/47010164/60552315-e84f2e00-9cf3-11e9-9b19-cfe8d1873939.PNG)

**Output of reduce phase**

![sparkout2](https://user-images.githubusercontent.com/47010164/60552319-ebe2b500-9cf3-11e9-8f4b-585b75d6c169.PNG)

> **Limitations**
> ***
1) We were new to scala programming so how mapping and reducing functions work little hard to analyze.

> **Conclusion:**

> ***

We learnt how to code in scala language.

> **References**

> ***

https://www.oreilly.com/library/view/data-algorithms/9781491906170/ch01.html

