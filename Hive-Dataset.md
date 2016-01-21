Collect dataset metadata from hive.


## Extract
Major related file: [HiveExtract.py](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/resources/jython/HiveExtract.py)

Connect to Hive Metastore to get the Hive table/view information,
store them in local json file.
Major source tables: COLUMNS_V2, SERDE_PARAMS

## Transform
Major related file: [HiveTransform.py](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/resources/jython/HiveTransform.py)

Transform the json output into csv format for easy of load.

## Load
Major related file: [HiveLoad.py](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/resources/jython/HiveLoad.py)

Load into mysql database.
related tables : dict_dataset
