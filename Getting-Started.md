
1. [External Systems](#external-systems)
2. [Preparation](#preparation)
3. [Set up database](#set-up-your-database)
4. [Set up backend](#set-up-backend)
5. [Set up UI](#set-up-ui)

# External Systems
WhereHows runs in an complete data ecosystem. Before you run the WhereHows application, ensure that the corresponding external systems are running. For information about how to run those systems, refer to the specific system guide.
* [Hadoop](#https://hadoop.apache.org/)
* [Teradata](#http://www.teradata.com/)
* [Azkaban](#https://azkaban.github.io/)
* [Oozie](#http://oozie.apache.org/)

# Preparation
### Dependencies
* [Gradle][gradle] >= 2.4
* [Play][play] = 2.2.4
* [Java](#https://www.java.com/en/download/) = 1.8
* [MySQL](#https://www.mysql.com/) >= 5.6

### Pull Gradle and Play
```bash
wget http://downloads.typesafe.com/play/2.2.4/play-2.2.4.zip
wget http://services.gradle.org/distributions/gradle-2.4-bin.zip
```

### Unzip and set GRADLE_HOME and PLAY_HOME
```bash
# Unzip, Remove zipped folder, move gradle/play folder to $HOME
unzip gradle-2.4-bin.zip && rm gradle-2.4-bin.zip && mv gradle-2.4 $HOME/
unzip play-2.2.4.zip && rm play-2.2.4.zip && mv play-2.2.4 $HOME/

# Add PLAY_HOME, GRADLE_HOME. Update Path to include new gradle, alias to counteract issues
echo 'export PLAY_HOME="$HOME/play-2.2.4"' >> ~/.bashrc
echo 'export GRADLE_HOME="$HOME/gradle-2.4"' >> ~/.bashrc
echo 'export PATH=$PATH:$GRADLE_HOME/bin' >> ~/.bashrc
echo 'alias gradle=$GRADLE_HOME/bin/gradle' >> ~/.bashrc
source ~/.bashrc
```

### Update Play build option

In the next build step, you might see 'StackOverflowError'. That's because the JVM stack size is too small for the Play application compiling. You need to update the file `$PLAY_HOME/framework/build` to increase the JVM stack size to 2M or more.

Change the line

```bash
"$JAVA" ${DEBUG_PARAM} -Xms512M -Xmx1536M -Xss1M -XX:ReservedCodeCacheSize=192m -XX:+CMSClassUnloadingEnabled -XX:MaxPermSize=512M ${JAVA_OPTS} -Dfile.encoding=UTF-8 -Dplay.version="${PLAY_VERSION}" -Dplay.home=`dirname $0` -Dsbt.boot.properties=`dirname $0`/sbt/sbt.boot.properties -Dsbt.scala.version=${SBT_SCALA_VERSION} ${PLAY_OPTS} -jar `dirname $0`/sbt/sbt-launch.jar "$@"
```
to

```bash
"$JAVA" ${DEBUG_PARAM} -Xms512M -Xmx1536M -Xss2M -XX:ReservedCodeCacheSize=192m -XX:+CMSClassUnloadingEnabled -XX:MaxPermSize=512M ${JAVA_OPTS} -Dfile.encoding=UTF-8 -Dplay.version="${PLAY_VERSION}" -Dplay.home=`dirname $0` -Dsbt.boot.properties=`dirname $0`/sbt/sbt.boot.properties -Dsbt.scala.version=${SBT_SCALA_VERSION} ${PLAY_OPTS} -jar `dirname $0`/sbt/sbt-launch.jar "$@"
```

You may also see the following warning in the compile log, but it can be ignored.

```Java HotSpot(TM) 64-Bit Server VM warning: ignoring option MaxPermSize=512M; support was removed in 8.0```

### Download source code

Clone the [WhereHows][wherehows] source code
```
git clone https://github.com/linkedin/WhereHows.git
```

### Download Third-party JAR files
To connect to certain data sources to fetch metadata, you might need to download the corresponding JDBC drivers that are not included in WhereHows source code repository. You then need to copy these JARs into the **extralibs** directory under the **metadata-etl** folder.
* Teradata JDBC
<br>Download from https://downloads.teradata.com/download/connectivity/jdbc-driver and put tdgssconfig.jar and terajdbc4.jar into the **extralibs** directory
* MySQL JDBC
<br>Download from http://dev.mysql.com/downloads/connector/j/ and put mysql-connector-XXX.jar into the **extralibs** directory
* Oracle JDBC
<br>(Not used yet.) Download from http://download.oracle.com/otn/utilities_drivers/jdbc/121010/ojdbc7.jar and put it into the **extralibs** directory
* Jython Standalone Interpreter
<br>If you cannot find Jython in your Maven repository, download the standalone JAR from http://www.jython.org/downloads.html for embedding Jython in Java application, and put jython-standalone-XXX.jar into the **extralibs** directory

Reference the following third-party JAR files in the dependencies section inside **build.gradle**

### Build the source code
```bash
gradle build
```
>\* Some tests are disabled as they need extra configurations, such as connection information. Refer to [Coding Guidelines](#Coding-Guidelines) for details about how to set up a local unit test.

#### Edit the source code in your IDE
* For IntelliJ
  * run ```gradle idea```
  * in IntelliJ "File -> Open" : WhereHows/build.gradle
  * "File -> Project Structure -> Project -> Project language level" : 8 
* For Eclipse: 
  * run ```gradle eclipse```
  * in Eclipse "File -> Import -> Gradle -> Gradle Project" 

# Set up your database
Set up your MySQL service. Create all tables in the DDL folder.
* Create database "wherehows"

In a MySQL command shell:
```bash
CREATE DATABASE wherehows
  DEFAULT CHARACTER SET utf8
  DEFAULT COLLATE utf8_general_ci;
```

* Create a new database user "wherehows" with the password set as "wherehows". Grant all privileges for the "wherehows" database to this user.
```bash
CREATE USER 'wherehows';
SET PASSWORD FOR 'wherehows' = PASSWORD('wherehows');
GRANT ALL ON wherehows.* TO 'wherehows'
```
* Run the [sql files][wherehows DDL] to create the required database tables.


# Set up backend
### Set up database

Change the configuration file :
backend-service/conf/application.conf
backend-service/conf/database.conf

Or set up these environment variables:
* WHZ_DB_URL
* WHZ_DB_USERNAME
* WHZ_DB_PASSWORD
* WHZ_DB_HOST

Check your environment variables:
```env | grep WHZ```

### Start the backend server
```bash
cd backend-service
$PLAY_HOME/play run
```

### Deploy
```bash
gradle build;
gradle dist;
```

Copy the target/universal/backend-service-1.0-SNAPSHOT.zip to your target machine and unzip it.
Then run the shell script in
target/universal/stage/bin/backend-service -Dhttp.port=19001

### Add jobs
All backend jobs need to set up the connection/security configurations. Refer to [Set Up A New Job](#Set-Up-New-Jobs).

# Set up UI
UI and backend services are independent services, so you can start each of them separately.
### Start the web application server
```bash
cd web
$PLAY_HOME/play run
```

Open http://localhost:9000 in your browser

You can change the default port by using:
```bash
$PLAY_HOME/play "run $PORT"
```

You can use the alternative configuration file by using:
```bash
$PLAY_HOME/play -Dconfig.file=$YOUR_CONFIG_FILE run
```

### Deploying the web application server
```bash
cd web
$PLAY_HOME/play clean stage
$PLAY_HOME/play dist
```
The zip file is generated in target/universal.


[Set-Up-A-New-Job]: Set-Up-A-New-Job
[contributing_guide]: Contributing
[gradle]: https://gradle.org/gradle-download/
[play]: https://playframework.com/download#older-versions
[wherehows]: https://gitli.corp.linkedin.com/wherehows/wherehows-open-source/source/74c0029acd2a6c6b84c1cefbc0da1315a1bf2369:

[wherehows DDL]: https://gitli.corp.linkedin.com/wherehows/wherehows-open-source/source/e38be5f98149921fdfab86458f41367184a459b2:data-model/DDL