# Code formatting
Use standard LinkedIn code style in Eclipse/Idea to format the code.

# Code component

* backend-service
`Backend Service. Include the Akka scheduler and all backend APIs`
* data-model
`DDL for data model. This module contains all table-created statements you should run in your MySQL service`
* hadoop-dataset-extractor-standalone
`HDFS crawler that runs on the (remote) Hadoop gateway.`
* metadata-etl
`All other backend ETL processes. This module contains Java and Jython code. Jython files are in the resource folder.`
* web
`Web UI. A standalone Play service`
* wherehows-common
`Utility functions and constant values`

# Code component dependency
[[media/code-components.png]]

# Testing
In the metadata-etl model for local testing, it might have too many steps to set up a database and make all the configurations. So we provide a way to read all configurations from a local file. There is already a template of the configuration file in metadata-etl/src/main/resources/application.properties. For the EtlJob interface, we provide a constructer that loads the configurations from this file and starts the job. Note: This is only used for local testing, so we marked it as deprecated.



