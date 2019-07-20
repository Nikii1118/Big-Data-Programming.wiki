> **Author**
> ***
**LAB ID-8**

1. Maseerah Muradabadi Class ID-26

2. Nikita Goyal Class ID-9

3. Eric Chadwick Class Id-2

> **Introduction**
> ***
This assignment introduced us to programming in Apache spark, Spark SQL Data frames, spark streaming ,Spark using in Graphs.This assignment gives us the overall overview of the entire Apache spark.

> **Objective**

> ***
To accomplish successfully the task mentioned in the assignment and to learn the practical concepts of scala language using the Apache spark engine and get familiar with the programming concepts in Apache Spark.

> **Features**

> ***

We have used the following features:

1) Intellij(IDE)

2) Scala

3) Apache spark Engine

> **Questions:**
> ***

**Spark MapReduce Algorithm**

1)Implement MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Spark. 

b)Use the following dataset to run your program: https://umkc.box.com/s/w3kjvikyxm7nerkp75sdnqfvnj7rhs50c)

Write a report including your algorithm and result screenshots.

Finding  Facebook  common  friends: Facebook  has  a  list  of  friends  (note  that  friends  are  a  bi-directional thing on Facebook. If I'm your friend, you're mine). They also have lots of disk space and  they  serve  hundreds  of  millions  of  requests every  day.  Theyhavedecided  to  pre-compute calculations  when  they  can  to  reduce  the  processing  time  of  requests.  One  common  processing request  is  the  "You  and  Joe  have  230  friends  in  common"  feature.  When  you  visit  someone's profile, you see a list of friends that you have in common. We're going to use MapReduce so that we can calculate everyone's common friends once a day and store those results. Later on,it's just a quick lookup. We've got lots of disk, it's cheap.

Example (What is the Key/Value Pair?) Assume  the  friends  are  stored  as 

 Person -> [List of Friends], our friends list is then:

A -> B C D
B -> A C D E
C -> A B D 
ED -> A B C 
EE -> B C D

When D visits B's profile, we can quickly look up (B D) and see that they have three friends in common, (A C E).

Ref: https://snap.stanford.edu/data/egonets-Facebook.html

![commonfinput](https://user-images.githubusercontent.com/47010164/61574024-0ea7f400-aa7e-11e9-8aa4-7e89cf2b063e.PNG)


**Code:**

![FbCommon Friend](https://user-images.githubusercontent.com/47010164/61573941-a0166680-aa7c-11e9-9e3e-300041dade69.PNG)

**Output**

![CommonOutput](https://user-images.githubusercontent.com/47010164/61573946-b15f7300-aa7c-11e9-929f-099f1422d798.PNG)


2.Spark Data Frames Datasets:

1.FIFA World Cup:

https://www.kaggle.com/abecklas/fifa-world-cup#WorldCupMatches.csv2.Kickstarter 
Projects https://www.kaggle.com/kemical/kickstarter-projects3.Google-Landmarks 
Dataset 
https://www.kaggle.com/google/google-landmarks-dataset

a.Create  a  Spark  DataFrame  using  one  of  datasets and try  to  use  all  different StructType.

b.Perform   10   intuitive   questions   in   Dataset   (e.g.:   pattern   recognition,   topic discussion, most important terms, etc.). Use your innovation to think out of box. 

c.Perform any 5 queries in Spark RDD’s and Spark Data Frames. Compare the results

3.Spark StreamingTaskPerform Word-Count on Twitter Streaming Data using Spark. 
https://www.linkedin.com/pulse/apache-spark-streaming-twitter-python-laurent-weichberger/https://github.com/stefanobaghino/spark-twitter-stream-example




4.Spark GraphxTask (Optional)

Use one of the following datasets

Nashville-meetup Datasethttps://www.kaggle.com/stkbailey/nashville-meetup
Word Game Datasethttps://www.kaggle.com/anneloes/wordgame
Cyber Crime Motivehttps://www.kaggle.com/sunilkumarsv/indiacybercrimestats2013Perform the following tasks

a.Perform Page Rank

![pageRankCode](https://user-images.githubusercontent.com/47010164/61574030-1f586a00-aa7e-11e9-889e-7089bff185c4.png)

![page_rank_output](https://user-images.githubusercontent.com/47010164/61574028-19fb1f80-aa7e-11e9-9e22-4f662ab970db.png)

b.State importance of using graphx on the chosen dataset.

> **Limitations**

> ***

1) 

> **Conclusions**
> ***
Learnt about Advanced programming concepts in Apache spark using scala.

> **References**
> ***

> **Contributions**
> ***
40% of map-reduce- Nikita goyal

30% of map-reduce- Maeerah and Eric

40% of spark dataframes- Maseerah

30% of spark dataframes- Eric and Nikita

40% of Twitter streaming- Eric Chadwick

30% of Twitter streaming- Nikita and Maseerah

40% of Graph- Eric Chadwick and Nikita Goyal

30% of Graph- Maseerah Muradabadi

Masserah and Eric send me the screenshots and write up and nikita made the wiki 