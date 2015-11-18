
# Data Ecosystem
WhereHows is a data management system that lived in a enterprise data ecosystems.
A typical data ecosystems will contain at least three parts:

1. storage systems.
2. execution engines.
3. workflow management systems.

The original data can be ingested from online databases, external data sources,
some streaming systems such like kafka/storm. Inside the enterprise, people will do
a lot of massage on the data to mining the value out of it. This data will be persist on either
online data storage systems such as RDBMS, document databases, or store in offline storage systems such as HDFS.
As the workflows scale up, most companies will use some workflow management system such as Azkaban, Oozie.

[[media/data-ecosystem.png]]

As this project start from linkedin, we start from supporting the systems that Linkedin are using now.
* Analytics Storage system : HDFS, Teradata
* Execution : mapreduce, pig, hive, teradata sql.
* workflow management : Azkaban, Appworx, Oozie

In enterprise data ecosystems, data will store spread across storage systems, jobs will execute spread across different execution engines and schedule by different systems. We need a system to integrate all information together to make better use of our data.

# Use Cases
* Use case 1: On boarding new people. WhereHows category of dataset actually is a good place to let new people get a complete view of how data is organized in the company.
* Use case 2: Find datasets. Most of time you came up with an idea, you know you need to use some datasets, but doesn't know the exactly information of the dataset. Using WhereHows, you can search from murky semantics for data and columns, and you'll find the locations, schemas, columns information, partitions, sample data of the dataset. You can also find how other people are using them.
* Use case 3: Find the impacted Jobs/Data. For example, you are changing a dataset that you owned, maybe change to a new places, or remove some columns, you need to know who is consuming this datasets. Now you can use WhereHows lineage tracing function to find all jobs that is reading from this datasets. Then you can notify them about your change.
