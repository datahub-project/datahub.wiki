
1. <a href="#introduction">Introduction</a>
2. <a href="#push">Push data through API</a>
3. <a href="#newETLtypes">New ETL job types</a>

<a name="introduction">
# Introduction

WhereHows's most valuable part is ingesting information from different systems, integrating together to mining the insights. So the more source systems it can collect, the higher value it brings.

There are several build-in ETL types, which user only need to configure some connection and running environment information then they are good to go, details in [Set Up A New Job](Set-Up-A-New-Job). User can also push the data through API or even create new ETL job types as they needed.

<a name="push">
# Push data through API

As the ETL process can be highly customized, user can do their own ETL process totally out of box, and only push the result into WhereHows repository by using post API. The benefit of using API to integrate new data source is our system will reflect the data in real time. The common use case is there is an external service that executes the ETL process, and will post the metadata once the ETL job is done or a milestone/checkpoint is reached.

We provide Post APIs for Dataset, Lineage:

- Dataset: [Add a dataset record](Backend-API#dataset-post)
- Lineage: [Add a lineage record](Backend-API##lineage-post)


# Add a New Metadata ETL Type

  Besides customized build-in ETL types, user can also implement their own types.
  For the ease of integration, we define some *data interfaces* for every ETL step. They are basically some schemas that mapping to our data models. So we recommend using the data interfaces to write to a file, then do batch loading into database.

  Here is the coarse-grained steps of add a new Job types

  1. Extend the EtlJob abstract class with customized extract(), transform(), load() function

  2. Create a new EtlJobName in backend-service.

  3. Add the new EtlJob subclass option into EtlJobFactory in backend-service

 We are on the way to integrate more and more source systems, and definitely welcome pull request for integration of new source systems. Below is a list of other systems that we plan to integrated.

### Future Plan

|Type|System|
|---|---|
|Dataset|Oracle|
||MySQL|
||Pinot*|
|Execution|Appworx*|
||Informatica*|
|Lineage|Oozie|
||Appworx*|
||Informatica*|

>\* We already support this function in LinkedIn's internal version, but not yet in the open source version due to some library license limitation.
