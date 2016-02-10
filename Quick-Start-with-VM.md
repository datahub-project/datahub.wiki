
For the ease of exploring the features of WhereHows, we prepared a VM image based on [Cloudera Quick Start VM for CDH 5.4.x](#http://www.cloudera.com/content/cloudera/en/downloads/quickstart_vms/cdh-5-4-x.html).

In this VM, we prepared some sample data on hdfs, and set up Azkaban and Oozie to run several sample jobs.
And we run the WhereHows Service to collect metadata from these systems.
So you can easily try WhereHows within minutes.


# Steps to exploring the WhereHows app
1. Download and install the latest version of [VMware Player][vmplayer], for example VMware Player 12.0.

2. Download image of [WhereHows][WhereHows]

4. Start VM, run this images.

5. Start WhereHows frontend service:
```
  cd ~/wherehows;
  ./runfrontend;
```

6. Open a browser, type in http://localhost:9008


# Steps to start the backend service
1. Start the WhereHows as Backend Service by
```
cd wherehows;
nohup ./runbackend &;
```
2. There is already some jobs set up in VM. You can also add new jobs followed the instruction of [Set Up New Jobs](Set-Up-New-Jobs)

3. If you want to start the Teradata metadata ETL job, you need to set up a Teradata VM.

  a. Download image of [Teradata][Teradata]. (TDExpress15.00.02_Sles11_40GB is a good choice as it contains some sample data)

  b. Start a VM of Teradata followed teradata instruction

  c. Add the Teradata configuration through [Backend API](Backend-API#etl-job-property)

4. To make sure all the Hadoop services are running, please refer to /root/bin/enable-all-hadoop-service.sh
```
chkconfig mysqld on

chkconfig hadoop-hdfs-namenode on
chkconfig hadoop-yarn-resourcemanager on
chkconfig hadoop-hdfs-secondarynamenode on
chkconfig hadoop-yarn-nodemanager on
chkconfig hadoop-hdfs-datanode on
chkconfig hadoop-mapreduce-historyserver on

chkconfig hue on
chkconfig oozie on
chkconfig hive-metastore  on
chkconfig hive-server2 on
chkconfig zookeeper-server on
chkconfig azkaban on

chkconfig cloudera-scm-agent off
chkconfig cloudera-scm-server off
```

## Enjoy!


[vmplayer]: https://www.vmware.com/products/player
[WhereHows]: https://linkedin.box.com/wherehows-demo-in-cloudera-vm
[Teradata]: https://downloads.teradata.com/download/database/teradata-express-for-vmware-player
