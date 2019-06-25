> ### Author
> ***
  **LAB ID-8**
1) Nikita Goyal Class ID -9 
2) Maseerah Muradabadi Class ID- 20
3) Eric Chadwick Class ID - 2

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

![lab1 1](https://user-images.githubusercontent.com/47010164/60067553-b5dc7a00-96d0-11e9-82ff-18edc8a75b95.PNG)


### Reduce Algorithm

![reducer1](https://user-images.githubusercontent.com/47010164/60067531-9ba29c00-96d0-11e9-8fdc-6507bd7f3132.PNG)

### Running the Program
![lab1Q1](https://user-images.githubusercontent.com/47010164/59979081-892d4300-95a8-11e9-95a4-04bcbb6e528f.PNG)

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

### Mapper and Reducer Algorithm

![mapper-reducer2](https://user-images.githubusercontent.com/47010164/60067538-a3fad700-96d0-11e9-8985-4d3273b8b051.PNG)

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

** HIVE USECASE**

a.	Create a Hive Table including Complex Data Types

b.	Use built-in functions in your queries

c.	Perform 10 intuitive questions in Dataset (e.g.: pattern recognition, topic discussion, most important terms, etc.). Use your innovation to think out of box

> ### Solution-3
> ***
**We have used a zomato restaurant data**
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

### Query-8.1 Join operation
<img width="960" alt="Query 8 2 - Join Operation output" src="https://user-images.githubusercontent.com/47010164/60020781-52ae0180-9656-11e9-877d-5456bdeb41fd.PNG">


### Query-9 Show restaurant name in city Boise
<img width="366" alt="Query 10 - Show restautant names in city Boise" src="https://user-images.githubusercontent.com/47010164/59978445-cb9f5180-95a1-11e9-873e-c8fd9fba49ac.PNG">

### Query-10 Display records where average cost for 2 is more than 25 and limit the output to 2
<img width="960" alt="Query 9 - Display records where average cost for 2 is more than 25 and limit the output to 2 records" src="https://user-images.githubusercontent.com/47010164/59978442-c3dfad00-95a1-11e9-8c81-b3e864a1a56d.PNG">

**Q4 SOLR USECASE**

a.	Create a Solr Collection including our own Field Types

b.	Perform 10 intuitive questions in Dataset (e.g.: pattern recognition, topic discussion, most important terms, 
        etc.). Use your innovation to think out of box. Implement at least 5 nested queries among the 10. 

c.	Record the time execution for the queries.

Write a report including your algorithm and result screenshots.

> ### Solution-4
> ***

### Configs:

Modify films schema:
1. gedit /tmp/films/conf/schema.xml

2.  add these lines:

   <field name="Gender" type="string" indexed="true" stored="true" />

   <field name="Eye color" type="string" indexed="true" stored="true" />

   <field name="Race" type="string" indexed="true" stored="true" />

   <field name="Hair color" type="string" indexed="true" stored="true" />

   <field name="Height" type="double" indexed="true" stored="true" />

   <field name="Publisher" type="string" indexed="true" stored="true" />

   <field name="Skin color" type="string" indexed="true" stored="true" />

   <field name="Alignment" type="string" indexed="true" stored="true" />

   <field name="Weight" type="double" indexed="true" stored="true" />

3. Delete any fields which duplicate these names

4. Create instancedir:

    solr instancedir --create superheros /tmp/films

5. Create collection:
    solr collection --create superheros

6. Copy/Paste CSV in Solr UI

7. Query away
 
**We have used superhero dataset**
**Non-nested Queries**
### Solr1 - returns name, Gender, Race and BMI (Body Mass Index) for each character.  BMI is calculated as weight/height2 for metric.  The 4th param of fl computes that function.

![Solr1](https://user-images.githubusercontent.com/47010164/59978623-fab6c280-95a3-11e9-9c4f-a5994a33c132.png)

### Solr2 - returns name, Height and Weight for all Female characters filtered by 0<weight<200  (there are some negative heights and weights in the data). Could be thought of as making a Basketball team.

![Solr2](https://user-images.githubusercontent.com/47010164/59978624-fc808600-95a3-11e9-86e3-54ecc8640333.png)

### Solr3 - returns name, Gender, Height, Weight and Alignment for all characters of unknown race. A list of species for research.

![Solr3](https://user-images.githubusercontent.com/47010164/59978627-01453a00-95a4-11e9-8d1e-ddc53aa7aa35.png)

### Solr4 - return all fields for all characters whose Eye color is not blue, green or brown.  Basically a list of all characters with abnormal Eye color.

![Solr4](https://user-images.githubusercontent.com/47010164/59978630-04402a80-95a4-11e9-98a9-3468181e35e5.png)

### Solr5 - return all fields for all characters whose Publisher is not Marvel or DC, sorted by publisher and then sorted by name.  So basically a list of characters from the small studios.

![Solr5](https://user-images.githubusercontent.com/47010164/59978632-073b1b00-95a4-11e9-8fed-b9e1a00bf5ce.png)

**Nested Queries**
*NOTE -  the <AND _query_:"someField:someValue"> syntax denotes the nested query.

### Solr6 - return all fields for all characters whose name contains "man" (outer) from all characters whose Gender is Male (inner).  So it's a list of characters with uncreative names.

![Solr6](https://user-images.githubusercontent.com/47010164/59978634-0c986580-95a4-11e9-9476-d6a839c5bc5a.png)

### Solr7 - return name, Gender, Race, Height and Weight of all characters who are approximately my size (yes, I fall in those ranges).  Weight is inner query and Height is outer.

![Solr7](https://user-images.githubusercontent.com/47010164/59978635-0f935600-95a4-11e9-852b-65394968a12c.png)

### Solr8 - return all fields for all characters whose Race is Human (outer) and whose Weight is less than 0 (inner) in descending order by Height.  So essentially a list of humans with unknown weight.

![Solr8](https://user-images.githubusercontent.com/47010164/59978636-11f5b000-95a4-11e9-9314-f588069f2281.png)

### Solr9 - return all fields for all characters whose publisher is Marvel (inner) and whose Alignment is bad (outer) sorted by Race descending and then sorted by name ascending.  Basically a list of all the Marvel bad guys.
![Solr9](https://user-images.githubusercontent.com/47010164/59978638-14f0a080-95a4-11e9-84eb-b26c187280b3.png)

### Solr10 - return all fields for all characters whose Publisher is DC (inner) and whose Hair color is Blond (outer) filtered by Height and Weight in the range of classical attractiveness.  So it's a list of the Blond DC heartthrobs.

![Solr10](https://user-images.githubusercontent.com/47010164/59978640-17eb9100-95a4-11e9-8fec-4e098af2eb12.png)
  
> ###  Limitation

> ***

1) We were not able to run MapReduce on Intellij. There were a lot of errors. We shifted to the Eclipse and we perform the logic for the MapReduce Problems.
2) Eclipse configuration also took some time to understand.

> ### Conclusion
> ***
 We have learnt some advanced concepts of Mapreduce, Hive and Apache Solr.
> ### References
> ***

http://stevekrenzel.com/finding-friends-with-mapreduce

https://acadgild.com/blog/hive-complex-data-types-with-examples

https://lucene.apache.org/solr/guide/6_6/introduction-to-solr-indexing.html


> ### Contribution
> ***
**Mapreduce Problem:**
**Usecase-1**
1) Mapper algorithm: Eric chadwick
2) Reducer Algorithm: Maseerah Muradabadi, Nikita Goyal

**Usecase-2**

1) Mapper and Input: Nikita Goyal
2) Reducer: Eric Chadwick and Maseerah Muradabadi

**Hive Usecase:**

1) 4 queries -Maseeerah Muradabadi
2) 3 queries -Nikita Goyal
2) 3 Queries- Eric chadwick

**Solr Usecase:**

1) 4 Nested queries: Eric Chadwick
2) 3 Queries: Nikita Goyal
3) 3 queries : Maseerah Muradabadi

### Percentage of contribution:
70% of map-reduce- Nikita goyal

30% of map-reduce- Maeerah and Eric

70% of hive - Maseerah

30% of hive- Eric and Nikita

70% of solar- Eric Chadwick

30% of solar- Nikita and Maseerah

Masserah and Eric send me the screenshots and write up about solar and Hive and nikita made the wiki 