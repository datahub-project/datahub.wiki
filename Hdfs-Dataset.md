Collect dataset metadata from hdfs.
## Extract
Major related file: [hadoop-dataset-extractor-standalone](https://github.com/linkedin/WhereHows/tree/master/hadoop-dataset-extractor-standalone)

The standalone module 'hadoop-dataset-extractor-standalone' is responsible for this process.
In compile time, this module will package into a standalone jar file.
At run time, jython script will copy it to the hadoop gateway,
remote run it on hadoop gateway, and copy the result back.

Inside the module, we use a white list of folders (configure through parameter) as starting point
to scan through the folders and files. After abstract on dataset level, we then extract schema, sample data
and related metadata from them. Final step is store into two result file: metadata file and
sample data file.

## Transform
Major related file: [HdfsTransform.py](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/resources/jython/HdfsTransform.py)

Transform the json output into csv format for easy of loading.

## Load
Major related file: [HdfsLoad.py](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/resources/jython/HdfsLoad.py)

Load into mysql database.
related tables : dict_dataset, dict_dataset_sample, dict_field_detail
