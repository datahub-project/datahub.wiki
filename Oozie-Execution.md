Collect Oozie execution information.

## Extract
Major related file: [OozieExtract.py](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/resources/jython/OozieExtract.py)

Connect to Oozie MySQL database, collect metadata, and store in local file.

Major source tables from Oozie database: WF_JOBS, WF_ACTIONS, COORD_JOBS, COORD_ACTIONS

## Transform
Major related file: [OozieTransform.py](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/resources/jython/OozieTransform.py), [SchedulerTransform.py](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/resources/jython/SchedulerTransform.py)

Transform the JSON output into CSV format.

## Load
Major related file: [OozieLoad.py](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/resources/jython/OozieLoad.py), [SchedulerLoad.py](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/resources/jython/SchedulerLoad.py)

Load into MySQL database.
Major related tables: flow, flow_job, flow_dag, flow_schedule, flow_owner_permission, flow_execution, job_execution
