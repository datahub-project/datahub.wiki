Collect dataset metadata from HDFS.
## Extract
Major related file: [hadoop-dataset-extractor-standalone](https://github.com/linkedin/WhereHows/tree/master/hadoop-dataset-extractor-standalone)

The standalone module 'hadoop-dataset-extractor-standalone' is responsible for this process.
At compile time, this module packages into a standalone JAR file.
At runtime, a Jython script copies it to the Hadoop gateway, remotely runs it on the Hadoop gateway, and copies the result back.

Inside the module, we use a whitelist of folders (configured through parameters) as the starting point
to scan through the folders and files. After abstract at the dataset level, we then extract schema, sample data,
and related metadata from them. The final step is to store this into two result files: metadata file and
sample data file.

## Transform
Major related file: [HdfsTransform.py](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/resources/jython/HdfsTransform.py)

Transform the JSON output into CSV format for easy loading.

## Load
Major related file: [HdfsLoad.py](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/resources/jython/HdfsLoad.py)

Load into MySQL database.
related tables : dict_dataset, dict_dataset_sample, dict_field_detail
