
For the ease of exploring the features of WhereHows, we prepared a VM image based on [Cloudera Quick Start VM for CDH 5.4.x](#http://www.cloudera.com/content/cloudera/en/downloads/quickstart_vms/cdh-5-4-x.html). So you can easily try WhereHows within minutes.

# Steps to exploring the WhereHows app
1. Download and install the latest version of [VMware Player][vmplayer], for example VMware Player 12.0.

2. Download image of [WhereHows]

4. Start VM, run this images.

5. Open a browser, type in http://locahhost:9008


# Steps to start the backend service
1. Start the Backend Service by
```
cd wherehows;
nohup ./runit &;
```
2. There is already some jobs set up in VM. You can also add new jobs followed the instruction of [Set Up New Jobs](Set-Up-New-Jobs)

3. If you want to start the Teradata metadata ETL job, you need to set up a Teradata VM.

  a. Download image of [Teradata]

  b. Start a VM of Teradata followed teradata instruction

  c. Add the Teradata configuration through [Backend API](Backend-API#etl-job-property)



## Enjoy!


[vmplayer]: https://www.vmware.com/products/player
[WhereHows]: https://
[Teradata]: http://
