This is an optional feature.

The way to store dataset ownership varies by companies. This dataset ownership metadata etl process gives an example of extracting owner information from a hive table.

## Extract
Major related file : [DatasetOwnerEtl.java](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/java/metadata/etl/ownership/DatasetOwnerEtl.java)

By defining the hive query in the job property, which extract the following information dataset_urn, owner_id, sort_id, namespace, db_name, source_time, the extract() function will ssh to the hadoop gateway using private key and run the hive query. The query results will be stored into a csv file which will then be copied to wherehows application folder for the transform/load process.

## Transform
Major related file : [OwnerTransform.py](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/resources/jython/OwnerTransform.py)

If the file that contains owner information is generated in the specified format (dataset_urn, owner_id, sort_id, namespace, db_name, source_time), the following process should be quite similar.

At this stage, all the dataset_urn will be matched to the dict_dataset table to get a dataset id, and owner type information will be fetched from the ldap information.

## Load
Major related file : [OwnerLoad.py](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/resources/jython/OwnerLoad.py)

Loading the staging table into final table. Do not overwrite the information that modified from the UI including sort_id, owner_type, owner_sub_type.

Also, the datasets those do not have a id (can not find in the dict_dataset table), will be inserted into a over flow table for future reference.
