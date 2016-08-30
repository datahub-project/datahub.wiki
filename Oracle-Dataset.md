Collect dataset metadata from Oracle DB.

## Configuration
List of properties in the wh_etl_job_property table that are required for the Oracle dataset ETL process:

| configuration key | description|
|---|---|
| oracle.db.driver | oracle database jdbc driver |
| oracle.db.name | oracle database name |
| oracle.db.username | oracle database user name |
| oracle.db.password | oracle database password |
| oracle.db.jdbc.url | oracle database jdbc url |
| oracle.metadata | local file location to store the oracle datasets metadata csv file |
| oracle.field_metadata | local file location to store the oracle dataset fields csv file |
| oracle.sample_data | local file location to store the oracle dataset sample data csv file |
| oracle.load_sample | true/false whether to get sample data |
| oracle.exclude_db | list of excluded databases in oracle |

## Extract
Major related file: [HiveExtract.py](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/resources/jython/HiveExtract.py)

Connect to Hive Metastore to get the Hive table/view information and store it in a local JSON file.

Major source tables: COLUMNS_V2, SERDE_PARAMS

## Transform
Major related file: [HiveTransform.py](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/resources/jython/HiveTransform.py)

Transform the JSON output into CSV format for easy loading.

## Load
Major related file: [HiveLoad.py](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/resources/jython/HiveLoad.py)

Load into MySQL database.

Related tables: dict_dataset
