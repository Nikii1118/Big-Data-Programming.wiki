 > **Author**
> ***
Nikita Goyal Class-ID-9

> **Introduction**
> ***
In this ICP, we discussed about the Graph dataframes in spark scala.

> **Features**
> ***
To complete this ICP we have used the following features:

1) Intellij

2) spark graph dataframes

> **Configs**

> ***

1) Download the graph jar file for your spark version

2) put it in the Bin folder of your spark version
 
3) Go to command prompt and run this command
Spark-shell –packages graphframes:graphframes:0.5.0-spark2.3-s_2.11 
It will make sure the working of graph data frames.

4) Load the project in intellij

go to file--> Project structure--> Modules

5) Add the jar file of graph dataframe

> **Questions**
> ***

Part –1:

1.Import the dataset as a csv file and create data framesdirectly on import than create graph out of the data frame created.

2.Concatenate chunks into list & convert to DataFrame 


3.Remove duplicates

4.Name Columns

5.Output DataFrame

6.Create vertices

7.Show some vertices

8.Show some edges

9.Vertex in-Degree
10.Vertex out-Degree

11.Apply the motif findings.

**CODE:**

![code1](https://user-images.githubusercontent.com/47010164/61264793-6c250380-a753-11e9-8a5f-3f4b55eaf00d.PNG)

![code-part2](https://user-images.githubusercontent.com/47010164/61264797-6deec700-a753-11e9-9ba7-1b4c1df829d1.PNG)

**Concatenate chunks into list & convert to DataFrame **

![concat_time](https://user-images.githubusercontent.com/47010164/61264801-70512100-a753-11e9-80c1-f7592f1d1aad.PNG)

**Remove duplicates**

![distinct_edges](https://user-images.githubusercontent.com/47010164/61264802-721ae480-a753-11e9-9652-c0d08a012f90.PNG)

![distinct_vertices](https://user-images.githubusercontent.com/47010164/61264806-73e4a800-a753-11e9-8b4d-b6eb63d443da.PNG)

**Name Columns**

![Renaming columns](https://user-images.githubusercontent.com/47010164/61264830-7fd06a00-a753-11e9-9b3d-d80c6fcb37d4.PNG)

**Output DataFrame**

![output Dataframe](https://user-images.githubusercontent.com/47010164/61264822-7e06a680-a753-11e9-8d48-2093dac2a9f3.PNG)

**vertices and edges graph output**

![edges graph output](https://user-images.githubusercontent.com/47010164/61264814-76470200-a753-11e9-90ce-4046b1c5bfd5.PNG)

![vertics graph output](https://user-images.githubusercontent.com/47010164/61264831-819a2d80-a753-11e9-805f-34f59ccefed4.PNG)

**In-degree and out-degree**

![in-degree](https://user-images.githubusercontent.com/47010164/61264818-7810c580-a753-11e9-884b-7b662e09f675.PNG)

![outdegree](https://user-images.githubusercontent.com/47010164/61264821-7ba44c80-a753-11e9-8fb3-cb9745faf643.PNG)

**mortif finder**

![mortif function output](https://user-images.githubusercontent.com/47010164/61264820-7a731f80-a753-11e9-8242-cff1942a45cb.PNG)

> **Limitations:**
> ***


1) We were not able to figure out duplicates much.

> **Conclusion:**
> ***

We learnt about graph dataframes what type of operations and functions we can perform on graphs.

> **References:**


> ***
https://docs.databricks.com/spark/latest/graph-analysis/graphframes/user-guide-scala.html