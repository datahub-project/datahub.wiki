Collect dataset metadata from Teradata.


## Extract
Major related file: [TeradataExtract.py](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/resources/jython/TeradataExtract.py)

Get metadata from Teradata DBC databases,store them in local json file.
Major source tables:
DBC.Tables, DBC.Columns, DBC.ColumnStatsV, DBC.TableSize, DBC.Indieces, DBC.IndexConstraints

'Select top 10' to get sample data.

## Transform
Major related file: TeradataTransform.py
Transform the json output into csv format for easy of load.

## Load
Major related file: TeradataLoad.py
Load into mysql database.
related tables : dict_dataset
