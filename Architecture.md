1. [Overview](#overview)
2. [Data model](#data-model)
3. [Backend ETL](#backend-ETL)
  1. [Technology stacks](#technology-stacks)
  2. [Dataset ETL](#dataset-etl)
  3. [Operation data ETL](#operation-data-etl)
  4. [Lineage ETL](#lineage-etl)
4. [UI](#ui)
  1. [Web Framework](#web-framework)
  2. [Search](#Search/Advanced Search & Index)
  3. [Web Analytics](#Web Analytics)


# Overview


[[media/architecture.png]]


On a high level view, WhereHows system can divide into three parts: data model, backend ETL and Web Service. We have  periodical jobs fetching metadata from different systems, and then transform and store them in WhereHows repository. These jobs can be scheduled through our internal AKKA scheduler, it also can be run independently or schedule through any other schedulers. Our storage currently is a Mysql Database. And we also provide UI and API to interact with users.


# Data model

[[media/wherehows-data-model.png]]

Four data components :
* Datasets : Dataset schema, comments, sample data...
* Operational data : flow group, flow, job, job dependency, execution, id map tables are helper tables to generate unique id.
* Lineage data : input & output of jobs, dependency, partition, high watermark
* WhereHows ETL & Web UI/Service : configurations

The datasets and Operation data are just like two end point, and the lineage data is the bridge that connect this two node together. In this way, user can either start from a datasets to explore which jobs produce or consume it, or start from a job to check what datasets it read from or write to.

One key point of the design of data model is we want to keep it as general as possible, so datasets, operation data, and lineage data from different system can fit in the same schema, and query by the same strategy.


# Backend ETL

## Technology Stacks
We used Java + Jython + MySQL

When doing data analysis, most people’s first choose will be Python, because it’s easy and intuitive. But in our project, as we have a lot of directly communication with Hadoop ecosystem, and have to deal with some security issues, python is not powerful/intuitive enough in these areas. So we choose java + jython as our major language. We took the advantage of maturity and standardize of java and took the advantage of agility of python.

The other reason for choosing this combination is as this is for ETL, it highly depends on the source structure. When user want to extend for more source systems, in most situation they have to rewrite the ETL process depends on their requirement. So we use java to build the ‘framework’, define the inputs and outputs of each ETL steps. And use jython as resource files that did the ETL process. It make the structure more clear, users will be more clear about which piece the user need to customize.

And of course, as we have a lot of communication with relational database, we heavily use sql.

## Dataset ETL

We collect dataset metadata and store them into wherehows repository. Dataset metadata includes schema, path, partition, sample data, high watermark and so on.
Currently we are collecting hadoop dataset and teradata dataset.

HDFS : We have a program that scan all the folders in a white list, collecting the information on dataset level. Remote run it on hadoop gateway and copy back the result into wherehows database. Note that we need an account that have a high read permission to read all datasets.

Teradata : Query from DBC tables



## Operation data ETL
Operational data include : flow group definition, flow definition, job definition, ownership info, schedule info, flow execution info, job execution info.
Our operational data ETL is a periodic process that fetches this info from scheduler database to wherehows database. Fit in standard data model. So user have an unified way to find operation info.

* Painpoint 1:
Different scheduler system have different data model. So we need to transform them into a uniformed data model.
e.g. Azkaban is execute on a flow level, it has a unique key for flow execution, but it doesn’t have a unique key for job execution. On the other hand, Oozie have a uuid for each job execution. So we generate a smart key for Azkaban job execution by combining the execution id and the order of the job inside this execution, and generate an integer id by mapping the uuid to a integer. So they can fit in the same model. As more kind of scheduler came, just use different mapping to map the data model into WhereHows data model.

* Painpoint 2:
Many source metadata systems do not track version/revision, or track version at the less intuitive level. WhereHows use the mapping logic to tracking the changes at more human-friendly level:
e.g. WhereHows derived flow version: certain scheduler like Oozie does not keep a version of a flow, and even Azkaban lack a flow level version. In these cases, after we collect the flow metadata, we compare with the old DAG structure, keep the version number internally. Wherehows uses the derived DAG version as the general version for all operation data. 

## Lineage ETL
Lineage information refers to the dependency of jobs and datasets. Also include some operation data such as this is a read or write operation, how many record it read/write.
[[media/lineage-ETL-flow.png]]

### How

Basic strategy is collecting the lineage information from logs and configure files. For example, one pig job have a lot of hadoop job, in hadoop job configure files we can see some field like “mapreduce.input.fileinputformat.inputdir”, this refer to this specific hadoop job’s lineage. So we collect all children hadoop jobs’ input and output, aggregate them to parent level jobs, and store them into wherehows database.

### When
The lineage ETL jobs need to have an entry point. At this point, we need to have (a list of) job identify information so we can go ahead to retrieve the lineage information.

Our previous version was using totally offline mapreduce job to analyze a batch of execution logs and hadoop job configure files. This way always have significant delay because it depends on the dump of execution logs and job configure files.

Mapreduce job is totally offline solution, on the other side, we can have a strictly real time solution. Trigger from the executor/scheduler once a job is finished. But this need some installation on the executor/scheduler side.
Actually, as a knowledge based metadata repository, the latency is not critical for WhereHows. 5-10 mins latency is definitely fine for us. So we choose a “minibatch pull” solution.

We have a pull job pull from the scheduler's repository, check which jobs finished in the last 30 minutes (a configurable window). Then use this as an entry point to pull their logs and configure files to analyze their lineage.

# UI
## Web & JavaScript Framework

Play + Ember.js

Play Framework is a framework for building frontend and mid-tier services at LinkedIn. Play is an open source, lightweight, fully reactive, stateless framework that supports hot reload for Java and Scala.
Ember.js is designed to help developers build ambitiously large web applications that are competitive with native apps.

## Search/Advanced Search & Index
MySQL Full Text Index

Full-text searching is commonly performed by specialized search engines whose aim is to extract interesting and nontrivial information from freeform text. Full-text searches tend to produce better search results by the use of specialized techniques such as pattern recognition, natural language processing, and text analysis in order to provide quick retrieval of information that otherwise would remain concealed.

## Web Analytics
Google Analytics + Internal user activity tracking.
We have the table track_object_access_log to record user’s each activity.
