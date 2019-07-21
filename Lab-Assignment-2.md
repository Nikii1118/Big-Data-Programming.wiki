> **Author**
> ***
**LAB ID-8**

1. Maseerah Muradabadi Class ID-20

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

### Spark MapReduce Problem

1)Implement MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Spark. 

2)Use the following dataset to run your program: https://umkc.box.com/s/w3kjvikyxm7nerkp75sdnqfvnj7rhs50c)

Write a report including your algorithm and result screenshots.

### Workflow diagram

![q1lab1photo](https://user-images.githubusercontent.com/47010164/59977922-b7a52100-959c-11e9-95d0-300c25413b8f.PNG)

**Input**

![commonfinput](https://user-images.githubusercontent.com/47010164/61574024-0ea7f400-aa7e-11e9-8aa4-7e89cf2b063e.PNG)


**Code:**

![FbCommon Friend](https://user-images.githubusercontent.com/47010164/61573941-a0166680-aa7c-11e9-9e3e-300041dade69.PNG)

**Output**

![CommonOutput](https://user-images.githubusercontent.com/47010164/61573946-b15f7300-aa7c-11e9-929f-099f1422d798.PNG)


**2. Spark Data Frames Datasets:**

**FIFA World Cup:**

https://www.kaggle.com/abecklas/fifa-world-cup#WorldCupMatches.csv2.Kickstarter 

**Create  a  Spark  DataFrame  using  one  of  datasets and try  to  use  all  different StructType.**

**We have used a FIFA World cup dataset to analyze the data.**

**Code:**



<img width="494" alt="Defining StructType of df" src="https://user-images.githubusercontent.com/47010164/61581216-16e54b00-aae1-11e9-8cb7-32b94bf2d9ff.PNG">



<img width="268" alt="Prining schema of df1 and df2" src="https://user-images.githubusercontent.com/47010164/61581217-18167800-aae1-11e9-82e3-e3692260860c.PNG">




<img width="291" alt="Priting schema of df" src="https://user-images.githubusercontent.com/47010164/61581219-1a78d200-aae1-11e9-9f1c-68ccf48d6500.PNG">




**Perform   10   intuitive   questions   in   Dataset  **

**Query-1**

<img width="603" alt="Query 1-code" src="https://user-images.githubusercontent.com/47010164/61581402-747a9700-aae3-11e9-90f3-4eb766cd76db.PNG">
 
**Output:**

<img width="342" alt="Query 1- half time performance of home goals and away goals (comp avg)" src="https://user-images.githubusercontent.com/47010164/61581246-9a06a100-aae1-11e9-9960-9825b432b87d.PNG">

**Query-2**



<img width="402" alt="Query 2-code" src="https://user-images.githubusercontent.com/47010164/61581403-75132d80-aae3-11e9-89a7-877a25570997.PNG">

**Output:**

<img width="237" alt="Query 2-show only those countries that won with a condition" src="https://user-images.githubusercontent.com/47010164/61581247-9bd06480-aae1-11e9-8c59-fc1dd2ed1074.PNG">

**Query-3**



<img width="663" alt="Query 3-code" src="https://user-images.githubusercontent.com/47010164/61581404-75132d80-aae3-11e9-8a2a-5b0d3a2c6c28.PNG">

**Output:**

<img width="245" alt="Query 3- when home country won display their goals scored" src="https://user-images.githubusercontent.com/47010164/61581248-9e32be80-aae1-11e9-97c8-b9ed1065b5e8.PNG">


**Query-4**


<img width="607" alt="Query 4-code" src="https://user-images.githubusercontent.com/47010164/61581395-73e20080-aae3-11e9-80ae-814c834edc5e.PNG">

**Output:**

<img width="131" alt="Query 4- winner count in desc order" src="https://user-images.githubusercontent.com/47010164/61581251-a0951880-aae1-11e9-8772-ddcd2ee6e099.PNG">

**Query-5**


<img width="608" alt="Query 5-code" src="https://user-images.githubusercontent.com/47010164/61581396-73e20080-aae3-11e9-9f65-5f249f81a0d4.PNG">

**Output:**

<img width="370" alt="Query 5 1 - joining schema of df and df1" src="https://user-images.githubusercontent.com/47010164/61581254-a5f26300-aae1-11e9-9376-32154f2145f0.PNG">





<img width="613" alt="Query 5 2 - joining on MatchID from df and df1" src="https://user-images.githubusercontent.com/47010164/61581258-aab71700-aae1-11e9-9eef-1edf4f359fa9.PNG">

**Query-6**


<img width="615" alt="Query 6-Code" src="https://user-images.githubusercontent.com/47010164/61581397-73e20080-aae3-11e9-95a9-0bbceb96caa0.PNG">

**Output:**

<img width="281" alt="Query 6-team initials and coach name only for distinct events" src="https://user-images.githubusercontent.com/47010164/61581260-aee33480-aae1-11e9-8a04-d6d97446d13d.PNG">

**Query-7**


<img width="410" alt="Query 7-Code" src="https://user-images.githubusercontent.com/47010164/61581398-747a9700-aae3-11e9-9220-19c9f95b5460.PNG">

**Output:**

<img width="207" alt="Query 7- Total attendance of world cup by year" src="https://user-images.githubusercontent.com/47010164/61581262-b1458e80-aae1-11e9-8d3a-5b5502a8420a.PNG">

**Query-8**

<img width="441" alt="Query 8-code" src="https://user-images.githubusercontent.com/47010164/61581399-747a9700-aae3-11e9-8dbe-9a1610ddaef9.PNG">


**Output:**

<img width="192" alt="Query 8- count the cities in dec order that hosted the matches" src="https://user-images.githubusercontent.com/47010164/61581264-b3a7e880-aae1-11e9-8477-d7e62f53b875.PNG">

**Query-9**

<img width="355" alt="Query 9-code" src="https://user-images.githubusercontent.com/47010164/61581400-747a9700-aae3-11e9-95a6-d9d61fac31a8.PNG">

**Output:**

<img width="881" alt="Query 9-Display final matches" src="https://user-images.githubusercontent.com/47010164/61581265-b73b6f80-aae1-11e9-8ff6-6e9bfeeec161.PNG">

**Query-10**

<img width="627" alt="Query 10-code" src="https://user-images.githubusercontent.com/47010164/61581401-747a9700-aae3-11e9-9d67-a505b3110e47.PNG">

**Output:**

<img width="140" alt="Query 10- avg matches played by germany" src="https://user-images.githubusercontent.com/47010164/61581269-b99dc980-aae1-11e9-86c6-060529da8431.PNG">


**c. Perform any 5 queries in Spark RDD’s and Spark Data Frames. Compare the results**

**We have shown the queries implementation in RDD,spark dataframe and SQL also.**

**Spark RDD AND dataframe creation**

<img width="680" alt="2 3 1 Rdd and dataframe creation" src="https://user-images.githubusercontent.com/47010164/61581433-befc1380-aae3-11e9-967b-d5f4528e2503.PNG">

**Query-1: Highest Number of goals code**

<img width="685" alt="2 3 2 Query 1 Highest no of goals code" src="https://user-images.githubusercontent.com/47010164/61581434-befc1380-aae3-11e9-9854-35caa0a473ed.PNG">

**Query-2: Winning Country**

<img width="687" alt="2 3 3 Query 2 winning country" src="https://user-images.githubusercontent.com/47010164/61581435-befc1380-aae3-11e9-8a50-104b80392f4a.PNG">

**Query-3 Years ending in zero**

<img width="640" alt="2 3 4 Query 3 Years ending in zero" src="https://user-images.githubusercontent.com/47010164/61581436-befc1380-aae3-11e9-96a3-083fd244eeea.PNG">

**Query-4 2014 statistics**

<img width="638" alt="2 3 5 Query 4 2014 stats" src="https://user-images.githubusercontent.com/47010164/61581437-bf94aa00-aae3-11e9-9900-d7d4c33a95ec.PNG">

**Query-5 Max played matches**

<img width="611" alt="2 3 6 Query 5 max played matches" src="https://user-images.githubusercontent.com/47010164/61581438-bf94aa00-aae3-11e9-9467-1b1c431f7120.PNG">


**Spark RDD Output**

**Query-1**

<img width="112" alt="2 3 2 Query 1 RDD" src="https://user-images.githubusercontent.com/47010164/61581322-8c055000-aae2-11e9-87cb-d87af8ce5666.PNG">

**Query-2**

<img width="160" alt="2 3 3 Query 2 RDD" src="https://user-images.githubusercontent.com/47010164/61581323-8d367d00-aae2-11e9-9ffd-21095ee35dcf.PNG">

**Query-3**

<img width="157" alt="2 3 4 Query 3 RDD" src="https://user-images.githubusercontent.com/47010164/61581324-8f004080-aae2-11e9-9edb-9ba586c2c0a9.PNG">

**Query-4**

<img width="165" alt="2 3 6 Query 4 RDD" src="https://user-images.githubusercontent.com/47010164/61581327-96274e80-aae2-11e9-84f7-4dac09b4714d.PNG">

**Query-5**

<img width="153" alt="2 3 6 Query 5 RDD" src="https://user-images.githubusercontent.com/47010164/61581328-97f11200-aae2-11e9-80bc-5cf3b02aa873.PNG">

**Spark Dataframe Output**

**Query-1**

<img width="174" alt="2 3 2  Query 1 Df" src="https://user-images.githubusercontent.com/47010164/61581339-de467100-aae2-11e9-80f5-d0a6de7b2eb5.PNG">

**Query-2**

<img width="155" alt="2 3 3 Query 2 Df" src="https://user-images.githubusercontent.com/47010164/61581340-e0103480-aae2-11e9-835c-ff774c29fbf6.PNG">

**Query-3**

<img width="192" alt="2 3 4 Query df" src="https://user-images.githubusercontent.com/47010164/61581344-e6061580-aae2-11e9-84e9-2120c82fea83.PNG">

**Query-4**

<img width="620" alt="2 3 6 Query 4 Df" src="https://user-images.githubusercontent.com/47010164/61581345-e9010600-aae2-11e9-862a-4e2896348039.PNG">

**Query-5**

<img width="683" alt="2 3 6 Query 5 Df" src="https://user-images.githubusercontent.com/47010164/61581346-eacac980-aae2-11e9-9b57-e42299b3d16d.PNG">

**Spark SQL Ouput**

**Query-1**

<img width="153" alt="2 3 2 Query 1 SQL" src="https://user-images.githubusercontent.com/47010164/61581347-ed2d2380-aae2-11e9-81af-2957bddd8fea.PNG">

**Query-2**

<img width="164" alt="2 3 3 Query 2 SQL" src="https://user-images.githubusercontent.com/47010164/61581351-f3230480-aae2-11e9-8058-b24f974c76f3.PNG">

**Query-3**

<img width="670" alt="2 3 4 Query 3 SQL" src="https://user-images.githubusercontent.com/47010164/61581353-fae2a900-aae2-11e9-8230-0838f145b431.PNG">

**Query-4**

<img width="589" alt="2 3 5 Query 4 SQL" src="https://user-images.githubusercontent.com/47010164/61581354-ff0ec680-aae2-11e9-9cb1-90a023db4454.PNG">

**Query-5**

<img width="670" alt="2 3 6 Query 5 SQL" src="https://user-images.githubusercontent.com/47010164/61581355-0209b700-aae3-11e9-8251-60d2f2ff4d7d.PNG">

### RDD Vs Dataframe

![Table of comparison](https://user-images.githubusercontent.com/47010164/61586779-8be86d00-ab41-11e9-842a-8ea39eb3a832.PNG)


3.Spark Streaming Task Perform Word-Count on Twitter Streaming Data using Spark. 

### Configs

* The program requires you to have a text file with oauth credentials for twitter. 

* The format should be <consumerKey,consumerSecret,accessToken,accessTokenSecret> with the "<" and ">" removed and your actual values in place of what's there. 
 
* They must be separated by commas only, that is essential.  Change the initialization of oauthConfigPath to point to your file.

* You can get the keys by registering for a twitter developer account and then registering an app

**Code**

![twitterWordCount](https://user-images.githubusercontent.com/47010164/61581119-bb668d80-aadf-11e9-8c7d-c08446966084.png)

**Output:**

![twitterWordCountOutput](https://user-images.githubusercontent.com/47010164/61584429-1c588a80-ab0d-11e9-8c6b-9992c1c660c1.png)


4.Spark GraphxTask (Optional)

Use one of the following datasets

1) Nashville-meetup Datasethttps://www.kaggle.com/stkbailey/nashville-meetup
2) Word Game Datasethttps://www.kaggle.com/anneloes/wordgame
3) Cyber Crime Motivehttps://www.kaggle.com/sunilkumarsv/indiacybercrimestats2013

### Dataset used:

**Word game**

Perform the following tasks

**a. Perform Page Rank**

**Code:**

![pageRankCode](https://user-images.githubusercontent.com/47010164/61574030-1f586a00-aa7e-11e9-889e-7089bff185c4.png)

**Output**

![page_rank_output](https://user-images.githubusercontent.com/47010164/61574028-19fb1f80-aa7e-11e9-9e22-4f662ab970db.png)

**b. State importance of using graphx on the chosen dataset.**

We have choosen the word game dataset in which there is word2 which is generated from word1 and the relationship between them is the author. Using graphx, we generated vertices and edges:

Vertices: word1,word2

edges: word1,word2,author

We created a bidirectional graph.

**Importance:**

GraphX provides the users with subgraph,Bfs,filters to perform various kind of operations. We used PageRank algorithm for the given dataset which gives relative importance of a page inside the graph dataset.
Graphx provides flexibility and in-built algorithms that functions fast on this dataset.
We can do any kind of analytics using the graph like guessing the second word from the first word by traversing the path.

> **Limitations**

> ***

1) Using scala language, I struggled a lot while creating a code for facebook common friend. Everything on the internet was available in python.

2) Figuring out what should be the edges and the vertices for the graph we struggled a lot.

3) Running all the 15 queries in one program was not possible as too many outputs executing in the terminal ,we are not able to track the older ones.



> **Conclusions**
> ***
Learnt about Advanced programming concepts in Apache spark using scala.

> **References**
> ***

1) https://www.edureka.co/community/12000/what-the-difference-between-rdd-and-dataframes-apache-spark.

2) https://www.infoq.com/articles/apache-spark-graphx/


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