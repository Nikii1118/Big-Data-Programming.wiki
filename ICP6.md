> **Auhor**
> ***
Nikita goyal class id -9
> **Introduction**
> ***
We learnt about how to use Apache solr and Apache lucene. How to do the configurations of the apache solar.

> **Features**
> ***
1) Apache solr
2) Cloudera Terminal

> **Questions**

> ***
Q1. Film DatasetDataset: https://github.com/apache/lucene-solr/blob/master/solr/example/films/films.csv

ICP question: 
Execute any 5 queries on the given dataset 
Ans:
### 1) Select * from films;
![films1](https://user-images.githubusercontent.com/47010164/59816054-3cafe200-92e0-11e9-821c-371954f909eb.PNG)

### 2) Select directed_by from films;
![films3](https://user-images.githubusercontent.com/47010164/59816057-3e79a580-92e0-11e9-9b13-88e55a7a46b2.PNG)

### 3) Select * from films order by genre asc;
![films5](https://user-images.githubusercontent.com/47010164/59816058-41749600-92e0-11e9-88ba-e63a695f8ed7.PNG)

### 4) Select directed_by from films where directed_by="GARY";
![films2](https://user-images.githubusercontent.com/47010164/59816060-45081d00-92e0-11e9-8290-cf062ab1db4e.PNG)

### 5) Select * form films directed_by desc;
![film6](https://user-images.githubusercontent.com/47010164/59816119-7ed92380-92e0-11e9-9110-6c97fd40e9ab.PNG)




Q2
Books DatasetDataset: https://github.com/apache/lucene-solr/blob/master/solr/example/exampledocs/books.csv

ICP question: Execute any 5 queries on the given dataset 
### q1-Select all records
![Books-1](https://user-images.githubusercontent.com/47010164/59816003-0eca9d80-92e0-11e9-8b4d-7b5e16fe843d.png)

### q2 - Select all which are in stock
![Books-2](https://user-images.githubusercontent.com/47010164/59816006-0ffbca80-92e0-11e9-84dd-0888ecf046f5.png)

### q3 - Select all where author include the word George
![Books-3](https://user-images.githubusercontent.com/47010164/59816046-33267a00-92e0-11e9-8a07-ac5483933e33.png)

### q4 - Select all where author includes George inStock is false
![Books-4](https://user-images.githubusercontent.com/47010164/59816048-34f03d80-92e0-11e9-8f8a-d5d43213b639.png)

### q5 - Select all where name includes "of"
![Books-5](https://user-images.githubusercontent.com/47010164/59816047-3457a700-92e0-11e9-9455-876a9533f5ab.png)







> **Limitation**
> ***
1) In the second question, while editing schema it creates a lot of problem. we were not able to figure out why the configurations are not getting changed in schema.xml. Most importantly, what to change in schema.xml.

> **Conclusion**

> ***
Learnt about apache solr queries.

> **Reference**
> ***

Lecture 6 ppt
