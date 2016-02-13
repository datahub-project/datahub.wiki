

As metadata ETL jobs highly depend on the source systems' data models, and the difference between various models sometimes is significant, most ETL parts have to be rewritten to use in new source systems. In our design, we try to minimize any work that needs to be done for integrating a new system.

This document provides step-by-step instructions for how you can integrate a new source system into WhereHows. There are several build-in ETL types, which only require that you configure connections and the running environment information, then you can get started. You can also push the data through the API or even create new ETL job types (refer to the [Integration Guide](#Integration-Guide)) as they needed.

# Built-In Metadata ETL Types

Currently, we support metadata collections over a few widely used systems. Here is an overview of built-in metadata ETL types:

|Type|System|WhereHows ETL Job Name|Comments|
|---|---|---|---|
|Dataset|Hadoop|HADOOP_DATASET_METADATA_ETL|support whitelist of datasets|
||Teradata|TERADATA_DATASET_METADATA_ETL|all tables|
|Execution|Azkaban|AZKABAN_EXECUTION_METADATA_ETL|multi-instance|
||Oozie|OOZIE_EXECUTION_METADATA_ETL|multi-instance|
|Lineage|Azkaban|AZKABAN_LINEAGE_METADATA_ETL|multi-instance|

<a name="step-by-step">
# Step-by-Step Instructions

#### 1. Add the Application/Database.

Register the application/database using the following APIs:

- Application: [Add a new application](Backend-API#cfg-app-add)
- Database: [Add a new database](Backend-API#cfg-db-add)

#### 2. Fill in all the configurations needed for the job type.
- Add the job configurations through the [ETL job property API](Backend-API#etl-job-property) as stated in <a href="#job-config">Connection and runtime environment configurations</a>
- Add content related configurations through additional APIs: [Filename add API](Backend-API#filename-add), [Dataset partition pattern add API](Backend-API#dataset-partition-pattern-add), and [Log lineage pattern add API](Backend-API#log-lineage-pattern-add) as stated in <a href="#job-config">Content related configurations</a>.

#### 3. Schedule the Metadata ETL Job.
Submit a scheduled metadata collection ETL job using the API:
- [Add a new ETL job](Backend-API#etl-job-post)

<a name="job-config">
# Connection & Runtime Environment Configurations
## Hadoop Dataset Metadata ETL
Collects dataset metadata from Hadoop.
Note: In a real production environment, the machine used to run this ETL job is usually different from the machine that is the gateway to Hadoop. So we need to copy the runnable JAR file to a remote machine, execute remotely, and copy back the result.


List of properties in the wh_etl_job_property table that are required for the Hadoop dataset ETL process:

| configuration key | description|
|---|---|
| hdfs.cluster | cluster name|
| hdfs.remote.machine | remote Hadoop gateway machine name (could be localhost) |
|hdfs.private_key_location | private key used to log in to the remote machine |
|hdfs.remote.jar|JAR file location on the remote machine|
|hdfs.remote.user|user login on remote machine|
|hdfs.remote.raw_metadata|metadata JSON file location on remote machine|
|hdfs.remote.sample|sample data CSV file location on remote machine|
|hdfs.local.field_metadata|place to store field metadata file|
|hdfs.local.metadata|place to store metadata CSV file|
|hdfs.local.raw_metadata|place to store metadata JSON file|
|hdfs.local.sample|place to store sample file|
|hdfs.white_list|the whitelist of folder to collect metadata|
|hdfs.num_of_thread|optional. number of threads you want to scrape the HDFS|


## Teradata Dataset Metadata ETL
Collects dataset metadata from Teradata.

List of properties required for the ETL process:

| configuration key | description   |
|---                |---            |
|teradata.databases|the databases that will be collected, comma separated, e.g., financial,manufacturing|
|teradata.db.driver|Teradata database driver, e.g., com.teradata.jdbc.TeraDriver|
|teradata.db.jdbc.url|Teradata database JDBC URL (not including username and password), e.g., jdbc:teradata://localhost/DBS_PORT=1025|
|teradata.db.username| Teradata database username |
|teradata.db.password| Teradata database password |
|teradata.default_database|default database for connection|
|teradata.field_metadata|place to store the field metadata CSV file, e.g., var/tmp/wherehows/field_metadata |
|teradata.log|place to store the log file, e.g., /var/tmp/wherehows/teradata_log |
|teradata.metadata|place to store metadata CSV file|
|teradata.sample.skip.list| the tables you want to skip for sample data collecting (e.g., for security reasons)|
|teradata.sample_output|place to store sample data file|
|teradata.schema_output|place to store schema data file|

## Azkaban Execution Metadata ETL
Collects Azkaban flows/jobs definitions, DAGs, executions, owners, and schedules.

List of properties required for the ETL process:

| configuration key | description   |
|---                |---            |
| az.db.driver      |Azkaban database driver, e.g., com.mysql.jdbc.Driver|
| az.db.jdbc.url    | Azkaban database JDBC URL (not including username and password), e.g., jdbc:mysql://localhost:3306/azkaban|
|az.db.password     | Azkaban database password|
|az.db.username     |Azkaban database username|
|az.exec_etl.lookback_period.in.minutes|lookback period in minutes for executions|

## Oozie Execution Metadta ETL
Collects Oozie workflow/coordinate jobs/actions dags, executions, owners and schedules.

List of properties required for the ETL process:

| configuration key | description   |
|---                |---            |
|oz.db.driver       |Oozie database driver, e.g., com.mysql.jdbc.Driver|                          
|oz.db.jdbc.url     |oozie database jdbc url (not including username and password), e.g., jdbc:mysql://localhost:3306/oozie|
|oz.db.password     |Oozie database password|
|oz.db.username     |Oozie database username|
|oz.exec_etl.lookback_period.in.minutes|lookback period in minutes for executions|


## Azkaban Lineage Metadata ETL
Collects Azkaban lineage metadata.

List of properties required for the ETL process:

| configuration key | description   |
|---                |---            |
|az.db.driver       |Azkaban database driver, e.g., com.mysql.jdbc.Driver|
|az.db.jdbc.url     |Azkaban database JDBC URL (not including username and password), e.g., jdbc:mysql://localhost:3306/azkaban|
|az.db.password     |Azkaban database password|
|az.db.username     |Azkaban database username|
|az.default.hadoop.database.id|default Hadoop cluster corresponding to this Azkaban instance|
|az.hadoop.jobhistory.server.url|job history server used to get the job configuration file., e.g., http://localhost:19888/ws/v1/history/mapreduce/jobs|
|az.lineage.actor.timeout|timeout for each thread, in seconds|
|az.lineage_etl.lookback_period.in.minutes|lookback period in minutes for the jobs that will process for lineage mining|
|az.server.password|optional. Azkaban server password to get Azkaban log. (default get from Azkaban db)|
|az.server.url|optional. Azkaban server url to get Azkaban log. (default get from Azkaban db)|
|az.server.username|optional. Azkaban server username to get Azkaban log. (default get from Azkaban db)|
|krb5.kdc|optional. used to log in to Hadoop namenode service (if you use Kerberos)|
|krb5.realm|optional. used to log in to Hadoop namenode service (if you use Kerberos)|


<a name="content-config">
# Content Related Configuration
ETL jobs not only depend on the source system’s data model, but sometimes also depend on the source system’s data content. For example, LinkedIn heavily uses the hour glass framework: [https://engineering.linkedin.com/datafu/datafus-hourglass-incremental-data-processing-hadoop](https://engineering.linkedin.com/datafu/datafus-hourglass-incremental-data-processing-hadoop) to do incremental processing in Hadoop. Because we are mining some lineage and operation information from logs, we need to specify the log format in our system to capture that information.

In the AZKABAN_LINEAGE_METADATA_ETL job type, we need to use the following APIs to add configurations for the patterns we want to extract.
* Add filename pattern
  - Example: *(.)/part-m-\d+.avro*
  - Usage: filename’s pattern to abstract from file level to directory level
  - API: [Add a filename pattern](Backend-API#filename-add)

* Add dataset partition layout pattern
  - Example: *(.)\/daily\/(\d{4}\/\d{2}\/\d{2}).*
  - Usage: partitions pattern to abstract from partition level to dataset level
  - API: [Add a dataset partition pattern](Backend-API#dataset-partition-pattern-add)

* Add log lineage pattern
  - Example:  *Moving \S to (\/(?!tmp)[\S])*
  - Usage: log lineage pattern to extract lineage from logs
  - API: [Add a lineage log pattern](Backend-API#log-lineage-pattern-add)

* Add log reference job ID pattern
  - Example : *INFO - Starting Job = (job\d+\d+)*
  - Usage: patterns used to discover the Hadoop map-reduce job ID inside the log
  - API: [Add a job ID log pattern](Backend-API#log-job-id-pattern-add)


For some other parts, either because their pattern is not general enough, or there is too much and it is too trivial to be customized, we didn’t abstract them out to table configuration. Instead, you need to change Jython scripts to fit their requirements. For example, the rules to decide the parent group (a cluster of dataset) of a specific dataset.
