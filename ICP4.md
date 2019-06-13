> **Authors**
> ***
Nikita Goyal Class Id-9

> **Introduction**
> ***
In this class, we learnt about HiveQL commands, Architecture etc. We worked upon two datasets and implemented DDL,DML commands.

> **Datasets:**
> ***
We used two datasets:

1) Petrol.txt: https://drive.google.com/open?id=0B1QaXx7tpw3SMTBqLUQwX0lOWnM
2) Olympic.csv: 
https://drive.google.com/file/d/0B1QaXx7tpw3SaEE3bEFTQTMzNzg/view?usp=sharing



> **Features**
> ***
1) HiveQL
2) Cloudera Terminal

> **Questions:**

> ***

1.Create Hive Tables and Perform Queries for Use Case based on Petrol Data.

Solution: 

**Starting Hive terminal**

![hive1](https://user-images.githubusercontent.com/47010164/59400424-fba65380-8d5c-11e9-8f8f-2eab188fcb97.PNG)

**Q1)In real life what is the total amount of petrol in volume sold by every distributor?**

SELECT distributer_name,SUM(vol_OUT) FROM petrol GROUP BY distributer_name;

![hive2](https://user-images.githubusercontent.com/47010164/59400427-fd701700-8d5c-11e9-89e7-f12b8b8e0033.PNG)

**Q2)Which are the top 10 distributors ID’s for selling petrol and also display the amount of petrol sold in volume by them individually?**

SELECT distributer_id,vol_OUT FROM petrol order by vol_OUT desc limit 10;

![hive3](https://user-images.githubusercontent.com/47010164/59400433-006b0780-8d5d-11e9-852c-6c557c3c9c05.PNG)

**Q3)Find real life 10 distributor name who sold petrol in the least amount.**

SELECT distributer_id,vol_OUT FROM petrol order by vol_OUT limit 10;
![hive4](https://user-images.githubusercontent.com/47010164/59400438-052fbb80-8d5d-11e9-8237-d59aa6add40f.PNG)

**Q4)List all distributors who have this difference, along with the year and the difference which they have in that year.**

Hint: (vol_IN-vol_OUT)>500

![hive5](https://user-images.githubusercontent.com/47010164/59402432-df59e500-8d63-11e9-8b90-06159565cd52.PNG)

> **Use Case-2 for Olympic Data**

> ***

**Creating Table Olympics**

create table olympic (athelete STRING,age INT,country STRING,year STRING,closing STRING,sport STRING,gold INT,silver INT,bronze INT,total INT) row format delimited fields terminated by ‘\t’ stored as textfile;

![hive6](https://user-images.githubusercontent.com/47010164/59400442-0b259c80-8d5d-11e9-997b-2b2c80c871c9.PNG)

**Q1) Using the dataset list the total number of medals won by each country in swimming.**

select country,SUM(total) from olympic where sport = “Swimming” GROUP BY country;

![hive7](https://user-images.githubusercontent.com/47010164/59400443-0e208d00-8d5d-11e9-9a4d-fcb5d9621769.PNG)
![hive8](https://user-images.githubusercontent.com/47010164/59400448-14166e00-8d5d-11e9-9f09-157d3f4bde55.PNG)

**Q2)Display real life number of medals India won year wise.**

select year,SUM(total) from olympic where country = “India” GROUP BY year


![hive9](https://user-images.githubusercontent.com/47010164/59400455-18428b80-8d5d-11e9-9dae-31d4e9ebb8c8.PNG)

**Q3)Find the total number of medals each country won display the name along with total medals.**

select country,SUM(total) from olympic GROUP BY country;

![hive10](https://user-images.githubusercontent.com/47010164/59400461-1e386c80-8d5d-11e9-9dc6-2e1b1c00b11c.PNG)

![hive11](https://user-images.githubusercontent.com/47010164/59400480-298b9800-8d5d-11e9-9d0c-39ba3a1a887a.PNG)
![hive12](https://user-images.githubusercontent.com/47010164/59400487-31e3d300-8d5d-11e9-82bc-f4e356992a72.PNG)

**Q4)Find the real life number of gold medals each country won.**

select country,SUM(gold) from olympic GROUP BY country;


![hive13](https://user-images.githubusercontent.com/47010164/59400517-4758fd00-8d5d-11e9-8229-089082a8e2c9.PNG)
![hive14](https://user-images.githubusercontent.com/47010164/59400534-53dd5580-8d5d-11e9-857e-daf2670f313b.PNG)
![hive15](https://user-images.githubusercontent.com/47010164/59400541-58a20980-8d5d-11e9-9462-3b1c51098e50.PNG)

**Q5) Which country got medals for Shooting, year wise classification?**

![hive16](https://user-images.githubusercontent.com/47010164/59400546-5d66bd80-8d5d-11e9-874d-bc1409ffc884.PNG)
![hive17](https://user-images.githubusercontent.com/47010164/59400552-6192db00-8d5d-11e9-8679-95e99c5f0a38.PNG)

> Bonus:
> ***

1.Split the Petrol or Olympics Data and perform a meaningful Join Operation on the Data.

Create table petrol1 row format delimited fields terminated by '|' as select distribution_id,distribution_name from petrol;

Create table petrol2 row format delimited fields terminated by '|' as select distribution_id, amt_IN,amy_OUT from petrol;

Join Operation:

![join](https://user-images.githubusercontent.com/47010164/59400557-66578f00-8d5d-11e9-95b0-f886d5eee6f6.PNG)


> **Limitation**
1) It was difficult to figure out how to split the data into two tables. We thought its partition. Later on we realized it we can use simple command to split the data. This thing took a lot of time.

> **Conclusion**
> ***
Implemented HiveQL commands.

> **References**
> ***
[1] Hadoop 2009:
http://www.slideshare.net/cloudera/hw09-hadoop-development-at-facebook-hive-and-hdfs

[2] Facebook Data Team:
http://www.slideshare.net/zshao/hive-data-warehousing-analytics-on-hadoop-presentation

[3] Cloudera:
http://www.cloudera.com/videos/introduction_to_hive

https://acadgild.com/blog/hive-real-life-use-cases

