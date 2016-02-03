

As metadata ETL jobs highly depend on the source systems' data models, and the difference between various models sometimes is significant, most ETL part have to be rewritten for the new source systems. In our design, we try to make the work that users need to do for integrating a new system as easy as possible.

This document will describe step by step about how user can integrate a new source systems into WhereHows. There are several build-in ETL types, which user only need to configure some connection and running environment information then they are good to go. User can also push the data through API or even create new ETL job types (reference in [Integration Guide](#Integration-Guide)) as they needed.

# Built-In Metadata ETL Types

Currently, we support metadata collections over a few widely used systems, here is an overview of built-in metadata ETL types:

|Type|System|WhereHows ETL Job Name|Comments|
|---|---|---|---|
|Dataset|Hadoop|HADOOP_DATASET_METADATA_ETL|support white list of datasets|
||Teradata|TERADATA_DATASET_METADATA_ETL|all tables|
|Execution|Azkaban|AZKABAN_EXECUTION_METADATA_ETL|multi instance|
||Oozie|OOZIE_EXECUTION_METADATA_ETL|multi instance|
|Lineage|Azkaban|AZKABAN_LINEAGE_METADATA_ETL|multi instance|

<a name="step-by-step">
# Step by Step Instruction

#### 1. Add the Application/Database

Register the application/database using the following API

- Application: [Add a new application](Backend-API#cfg-app-add)
- Database: [Add a new database](Backend-API#cfg-db-add)

#### 2. Fill in all the configurations of this job type
- Add the job configurations through [API](Backend-API#etl-job-property)  as stated in <a href="#job-config">Connection & runtime environment configurations</a>
- Add content related configurations through [API](Backend-API#filename-add) , [API](Backend-API#dataset-partition-pattern-add), [API](Backend-API#log-lineage-pattern-add) as stated in <a href="#job-config">Content related configurations</a>

#### 3. Schedule the Metadata Etl Job
Submit a scheduled metadata collection ETL job using the API:
- [Add a new etl job](Backend-API#etl-job-post)

<a name="job-config">
# Connection & Runtime Environment Configurations
## Hadoop Dataset Metadata ETL
Collect dataset metadata from hadoop.
Not in real production environment, the machine that used to run this ETL job is usally different from the machine that is gateway to hadoop. So we need to copy the runnable jar file to remote machine, execute remotely and copy back the result.

<<<<<<< HEAD
List of properties in the wh_etl_job_property table that required for Hadoop dataset ETL process:
=======
List of properties in the wh_etl_job_property table that required for the ETL process:
>>>>>>> acac7706b0a93ca45fbfe31d02ec0d7de9c6a7f9

| configuration key | description|
|---|---|
| hdfs.cluster | cluster name|
| hdfs.remote.machine | remote hadoop gateway machine name (could be localhost) |
<<<<<<< HEAD
|hdfs.private_key_location | private key used to login into remote machine |
|hdfs.remote.jar|jar file location on remote machine|
|hdfs.remote.user|user to login on remote machine|
|hdfs.remote.raw_metadata|metadata json file location on remote machine|
|hdfs.remote.sample|sample data csv file location on remote machine|
|hdfs.local.field_metadata|place to store field metadata file|
|hdfs.local.metadata|place to store metadata csv file|
|hdfs.local.raw_metadata|place to store metadata json file|
|hdfs.local.sample|place to store sample file|
|hdfs.white_list|the white list of folder to collect metadata|
|hdfs.num_of_thread|optional. number of thread you want to scrape the hdfs|
=======

- hdfs.cluster
`cluster name`    
- hdfs.remote.machine
`remote hadoop gateway machine name (could be localhost)`  
- hdfs.private_key_location
`private key used to login into remote machine`                
- hdfs.remote.jar
`jar file location on remote machine`  
- hdfs.remote.user
`user to login on remote machine`    
- hdfs.remote.raw_metadata
`metadata json file location on remote machine`                  
- hdfs.remote.sample
`sample data csv file location on remote machine`                           
- hdfs.local.field_metadata
`place to store field metadata file`                 
- hdfs.local.metadata
`place to store metadata csv file`                      
- hdfs.local.raw_metadata
`place to store metadata json file`                   
- hdfs.local.sample
`place to store sample file`                     
- hdfs.white_list
`the white list of folder to collect metadata`
- hdfs.num_of_thread
`optional. number of thread you want to scrape the hdfs`  
>>>>>>> acac7706b0a93ca45fbfe31d02ec0d7de9c6a7f9


## Teradata Dataset Metadata ETL
Collect dataset metadata from teradata

List of properties required for the ETL process:

| configuration key | description| example|
|---|---|---|
|teradata.databases|the databases that will be collected, common separated| financial,manufacturing,retail,tpch,transportation|
|teradata.db.driver|teradata database driver|com.teradata.jdbc.TeraDriver|
|teradata.db.jdbc.url|teradata database jdbc url (not including username and password)|jdbc:teradata://localhost/DBS_PORT=1025,LOGMECH=TD2,CHARSET=UTF16,TMODE=TERA|
|teradata.db.password| | |
|teradata.db.username| | |
|teradata.default_database|default database for connection| |
|teradata.field_metadata|place to store the field metadata csv file | /var/tmp/wherehows/field_metadata |
|teradata.log|place to store the log file|/var/tmp/wherehows/teradata_log |
|teradata.metadata|place to store metadata csv file| |
|teradata.sample.skip.list| the tables you want to skip for sample data collecting (e.g. for security reason| |
|teradata.sample_output|place to store sample data file| |
|teradata.schema_output|place to store schema data file| |

## Azkaban Execution Metadata ETL
Collect Azkaban flows/jobs definitions, dags, executions, owners and schedules.

List of properties required for the ETL process:
- az.db.driver
`
azkaban database driver, i.e. com.mysql.jdbc.Driver
`
- az.db.jdbc.url
`
azkaban database jdbc url (not including username and password), e.g. jdbc:mysql://localhost:3306/azkaban
`                           
- az.db.password
`
azkaban database password
`
- az.db.username
`
azkaban database username
`                             
- az.exec_etl.lookback_period.in.minutes
`
lookback period in minutes for executions
`

## Oozie Execution Metadta ETL
Collect Oozie workflow/coordinate jobs/actions dags, executions, owners and schedules.

List of properties required for the ETL process:
- oz.db.driver
`
oozie database driver, i.e. com.mysql.jdbc.Driver
`                              
- oz.db.jdbc.url
`
oozie database jdbc url (not including username and password), e.g. jdbc:mysql://localhost:3306/oozie
`                                
- oz.db.password
`
oozie database password
`                                  
- oz.db.username
`
oozie database username
`                              
- oz.exec_etl.lookback_period.in.minutes
`
lookback period in minutes for executions
`

## Azkaban Lineage Metadata ETL
Collect azkaban lineage metadata

List of properties required for the ETL process:
- az.db.driver
`azkaban database driver, i.e. com.mysql.jdbc.Driver`
- az.db.jdbc.url
`azkaban database jdbc url (not including username and password), e.g. jdbc:mysql://localhost:3306/azkaban`                           
- az.db.password
`azkaban database password`                            
- az.db.username
`azkaban database username`                   
- az.default.hadoop.database.id
`default hadoop cluster correspond to this azkaban instance`           
- az.hadoop.jobhistory.server.url
` job history server that used to get the job configure file. e.g.: http://localhost:19888/ws/v1/history/mapreduce/jobs`
- az.lineage.actor.timeout
` time out for each thread`                
- az.lineage_etl.lookback_period.in.minutes
` lookback period in minutes for the jobs that will process for lineage mining`
- az.server.password
` optional. azkaban server password to get azkaban log. (default get from azkaban db)`
- az.server.url
` optional. azkaban server url to get azkaban log. (default get from azkaban db)`
- az.server.username
` optional. azkaban server username to get azkaban log. (default get from azkaban db)`
- krb5.kdc
`optional. used for login to hadoop namenode service (if you use kerberos)`
- krb5.realm
`optional. used for login to hadoop namenode service (if you use kerberos)`  


<a name="content-config">
# Content Related Configuration
The ETL jobs will not only depends on the source system’s data model, but sometimes also depends on the source system’s data content. For example, Linkedin heavily use hour glass framework : [https://engineering.linkedin.com/datafu/datafus-hourglass-incremental-data-processing-hadoop](https://engineering.linkedin.com/datafu/datafus-hourglass-incremental-data-processing-hadoop)

to do incremental processing in Hadoop. As we are mining some lineage and operation information from logs, we need to specify the log format in our system to capture those information.

In the AZKABAN_LINEAGE_METADATA_ETL job type, we need to use the following APIs to add configuration for the patterns we want to extract.
* Add filename pattern
  - Example: *(.)/part-m-\d+.avro*
  - Usage: file name’s pattern to abstract from file level to directory level
  - API: [Add a filename pattern](Backend-API#filename-add)

* Add dataset partition layout pattern
  - Example: *(.)\/daily\/(\d{4}\/\d{2}\/\d{2}).*
  - Usage: partitions pattern to abstract from partition level to dataset level
  - API: [Add a dataset partition pattern](Backend-API#dataset-partition-pattern-add)

* Add log lineage pattern
  - Example:  *Moving \S to (\/(?!tmp)[\S])*
  - Usage: log lineage pattern to extract lineage from logs
  - API: [Add a lineage log pattern](Backend-API#log-lineage-pattern-add)

* Add log reference job id pattern
  - Example : *INFO - Starting Job = (job\d+\d+)*
  - Usage: patterns used to discover the Hadoop map-reduce job id inside log
  - API: [Add a job id log pattern](Backend-API#log-job-id-pattern-add)


For some other parts, either because their pattern is not general enough or there is too much and too trivial to be customized, we didn’t abstract them out to table configuration. Instead, user will need to change jython scripts to fit in their requirement. For example, the rules to decide the parent group (a cluster of dataset) of a specific dataset.
