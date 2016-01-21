Collect dataset metadata from hdfs.


## Extract
The standalone module 'hadoop-dataset-extractor-standalone' is responsible for this process.
In compile time, this module will package into a standalone jar file.
At run time, jython script will copy it to the hadoop gateway,
run it on hadoop gateway, and copy the result back.

Inside the module, we use a white list (configure through parameter) as starting point
to scan through the folders and files. We will extract schema, sample data from
files based on file format. Then store into two result file: metadata file and
sample data file.

## Transform
Transform the json output into csv format for easy of load.

## Load
Load into mysql database.
related tables : dict_dataset, dict_dataset_sample, dict_field_detail
