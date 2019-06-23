> ### Author
> ***
Nikita Goyal Class ID -9 LAB ID-8

> ### Introduction
> ***
This assignment teaches us some practical problem which include the concept of MapReduce, Hive queries and Apache solr.

> ### Objective

> ***
To learn and implement the problems provided in the assignment which improves our logical thinking and get familiar with the Big Data Programming Concepts.

> ### Features
> ***
We have used the following features:

1) Eclipse

2) cloudera Terminal

3) Apache solr 

> ### Datasets used
> ***

1) Zomato Dataset
2) SuperHero Dataset

> ### Questions
> ***

### 1. Hadoop MapReduce Algorithm

Implement MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Hadoop. Show your implementation through map-reduce diagram as shown in Lesson Plan 2: 

https://umkc.box.com/s/jhpgd8yeerlkurqwjtgp5ej5izpt47lk 

Write a report including your algorithm and result screenshots.

> ### Solution-1
> ***

### Workflow diagram
![q1lab1photo](https://user-images.githubusercontent.com/47010164/59977922-b7a52100-959c-11e9-95d0-300c25413b8f.PNG)

### Input
![lab1q1input](https://user-images.githubusercontent.com/47010164/59977947-f20ebe00-959c-11e9-81de-7d3d8d5bc3f4.PNG)

### Map Algorithm
![savealgo1](https://user-images.githubusercontent.com/47010164/59977928-c68bd380-959c-11e9-972a-5b70cf2dc53a.PNG)

### Reduce Algorithm

![mapredalgo2](https://user-images.githubusercontent.com/47010164/59977937-d86d7680-959c-11e9-9be0-3ba57db46d77.PNG)

### Output
![labq1ouput](https://user-images.githubusercontent.com/47010164/59977938-dacfd080-959c-11e9-8204-a2ef446dec5b.PNG)

### 2.Use Case: Counting and Summing
There is a number of documents where each document is a set of terms. It is required to calculate a total number of occurrences of each term in all documents. Alternatively, it can be an arbitrary function of the terms. For instance, there is a log file where each record contains a response time and it is required to calculate an average response time. 
 
For reference, use the image above and show your implementation through map-reduce diagram as shown in Lesson Plan 2: https://umkc.box.com/s/jhpgd8yeerlkurqwjtgp5ej5izpt47lk 

![save1](https://user-images.githubusercontent.com/47010164/59978136-e02e1a80-959e-11e9-8177-de06d5c71647.PNG)

> ### Solution-2
> ***
### Workflow Diagram
![savesnip1](https://user-images.githubusercontent.com/47010164/59978226-e1137c00-959f-11e9-992c-df9db248770d.PNG)
### Input File-1
![lab1q2input1](https://user-images.githubusercontent.com/47010164/59978141-e7552880-959e-11e9-8fe9-7692e589cdbc.PNG)
### Input File-2
![lab1Q2input2](https://user-images.githubusercontent.com/47010164/59978142-e8865580-959e-11e9-8ffa-29f54a117a28.PNG)

### Input File -3 
![lab1q3input3](https://user-images.githubusercontent.com/47010164/59978143-eb814600-959e-11e9-8494-184012a23389.PNG)

### Mapper Algorithm

![save2](https://user-images.githubusercontent.com/47010164/59978221-da850480-959f-11e9-8d68-7aec15eff6c4.PNG)

### Reducer Algoithm
![save3](https://user-images.githubusercontent.com/47010164/59978223-dbb63180-959f-11e9-852c-ad315fb0370a.PNG)
![save4](https://user-images.githubusercontent.com/47010164/59978224-dd7ff500-959f-11e9-9dc9-098e61838c16.PNG)

### Running the Program
![lab1Q2](https://user-images.githubusercontent.com/47010164/59978219-d2c56000-959f-11e9-8f99-a5925de88585.PNG)

### Ouptut Files
![labq2output1](https://user-images.githubusercontent.com/47010164/59978146-f5a34480-959e-11e9-8d39-2691c155f884.PNG)
![lab1q2output2](https://user-images.githubusercontent.com/47010164/59978147-f76d0800-959e-11e9-8993-a11fa85b31b5.PNG)
![lab1q2output3](https://user-images.githubusercontent.com/47010164/59978149-fe941600-959e-11e9-9db4-a9a94bc2bd4a.PNG)

> ### Hive Queries
> ***
Q3	Consider one of the following use cases, 

A.	Zomato Restaurants Data 

https://www.kaggle.com/shrutimehta/zomato-restaurants-data

B.	Super Heros Dataset 

https://www.kaggle.com/claudiodavi/superhero-set/data

C.	Google Job Skills Dataset
 
https://www.kaggle.com/niyamatalmass/google-job-skills/data

D.	Seinfeld Chronicles Dataset 

https://www.kaggle.com/thec03u5/seinfeld-chronicles/data

 HIVE USECASE

a.	Create a Hive Table including Complex Data Types

b.	Use built-in functions in your queries

c.	Perform 10 intuitive questions in Dataset (e.g.: pattern recognition, topic discussion, most important terms, etc.). Use your innovation to think out of box

> ### Solution-3
> ***
### Query -1 Display 6 recorde for online booking with resturant id and address
<img width="802" alt="Query 1 - Display 6 records for has online booking with restaurant id and address" src="https://user-images.githubusercontent.com/47010164/59978425-b0344680-95a1-11e9-8ef6-0195f669ead0.PNG">

### Query-2 Display country code 14 resturant id and name sort it by ascending order
<img width="504" alt="Query 2 - for country code 14 display restaurant id and name n order by restaurant id" src="https://user-images.githubusercontent.com/47010164/59978426-b1657380-95a1-11e9-93a9-02de4f0ead20.PNG">

### Query-3 Display Country code for value Davenport
<img width="393" alt="Query 3-For Davenport show country code" src="https://user-images.githubusercontent.com/47010164/59978429-b4606400-95a1-11e9-90c6-fb4004d7a887.PNG">

### Query-4 To display the address for city Des moines
<img width="508" alt="Query 4- Addresses for city Des moines" src="https://user-images.githubusercontent.com/47010164/59978432-b75b5480-95a1-11e9-9680-5f9166addd3c.PNG">

### Query -5 Display table information for country code 14
<img width="957" alt="Query 5 updated- Display table info for country code 14" src="https://user-images.githubusercontent.com/47010164/59978433-b9251800-95a1-11e9-9ea1-039fb77f689a.PNG">

### Query-6 Display all records for restaurant Shirley Display  
<img width="928" alt="Query 6 - for restaurant Shirley Display all records" src="https://user-images.githubusercontent.com/47010164/59978436-bb877200-95a1-11e9-90ca-69c2013c1665.PNG">

### Query-7 Show 5 records for price range greater than 3.
<img width="953" alt="Query 7 - Show 5 records for price range greater than 3" src="https://user-images.githubusercontent.com/47010164/59978437-bde9cc00-95a1-11e9-80ad-f307be781c12.PNG">

### Query-8 New table
<img width="612" alt="Query 8 1 - New table" src="https://user-images.githubusercontent.com/47010164/59978438-bfb38f80-95a1-11e9-9775-d8d2b81d7f95.PNG">

### Query-8.2 Join operation
<img width="960" alt="Query 8 2 - Join Operation 

### Query-9 Show restaurant name in city Boise
<img width="366" alt="Query 10 - Show restautant names in city Boise" src="https://user-images.githubusercontent.com/47010164/59978445-cb9f5180-95a1-11e9-873e-c8fd9fba49ac.PNG">

### Query-10 Display records where average cost for 2 is more than 25 and limit the output to 2
<img width="960" alt="Query 9 - Display records where average cost for 2 is more than 25 and limit the output to 2 records" src="https://user-images.githubusercontent.com/47010164/59978442-c3dfad00-95a1-11e9-8c81-b3e864a1a56d.PNG">

Q4 SOLR USECASE

a.	Create a Solr Collection including our own Field Types
b.	Perform 10 intuitive questions in Dataset (e.g.: pattern recognition, topic discussion, most important terms, 
        etc.). Use your innovation to think out of box. Implement at least 5 nested queries among the 10. 
c.	Record the time execution for the queries.

Write a report including your algorithm and result screenshots.

Solution-4  
Limitation
Conclusion
References
contributions