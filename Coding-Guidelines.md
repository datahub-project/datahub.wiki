# Code formatting
Use standard LinkedIn code style in eclipse/idea to format the code.

# Code component

* backend-service
`Backend Service. Inculde the Akka scheduler and all backend APIs`
* data-model
`DDL for data model. This module contains all table created statements you should run in your mysql service`
* hadoop-dataset-extractor-standalone
`HDFS scrawler that run on (remote) hadoop gateway.`
* metadata-etl
`All other backend ETL process. This module contains java and jython code. Jython files are in the resource folder.`
* web
`Web UI. An standalone play service`
* wherehows-common
`Utility functions and constant values`

# Code component dependency
[[media/code-components.png]]

# Testing
In the metadata-etl model, for local test, it may have too much steps to set up a database and make all the configurations. So we provide a way to read all configurations from a local file. There is already a template of the configuration file in metadata-etl/src/main/resources/application.properties. For EtlJob interface, we provide a constructer which load the configurations from this file and start the job. Note this is only used for local test, so we mark it as deprecated.



