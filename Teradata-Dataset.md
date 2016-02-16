Collect dataset metadata from Teradata.
## Extract
Major related file: [TeradataExtract.py](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/resources/jython/TeradataExtract.py)

Get metadata from Teradata DBC databases and store it in a local JSON file.

Major source tables: DBC.Tables, DBC.Columns, DBC.ColumnStatsV, DBC.TableSize, DBC.Indieces, DBC.IndexConstraints

'Select top 10' to get sample data.

## Transform
Major related file: [TeradataTransform.py](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/resources/jython/TeradataTransform.py)

Transform the JSON output into CSV format for easy loading.

## Load
Major related file: [TeradataLoad.py](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/resources/jython/TeradataLoad.py)

Load into MySQL database.

Related tables: dict_dataset, dict_field_detail, dict_dataset_sample
