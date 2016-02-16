Collect dataset metadata from Hive.


## Extract
Major related file: [HiveExtract.py](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/resources/jython/HiveExtract.py)

Connect to Hive Metastore to get the Hive table/view information, and store it in a local JSON file.

Major source tables: COLUMNS_V2, SERDE_PARAMS

## Transform
Major related file: [HiveTransform.py](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/resources/jython/HiveTransform.py)

Transform the JSON output into CSV format for easy loading.

## Load
Major related file: [HiveLoad.py](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/resources/jython/HiveLoad.py)

Load into MySQL database.

Related tables: dict_dataset
