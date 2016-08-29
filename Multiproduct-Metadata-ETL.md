Source Control Management (SCM) systems such as git and svn contain useful information about projects, repos and owners. And these information can be used to determine and track the lineage and ownership of datasets and jobs. Here is the Multiproduct Metadata ETL job, we fetch the information about the products and repos and crawl for the owner information in git acl files. 

## Extract
Major related files: [MultiproductExtract.java](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/java/metadata/etl/git/MultiproductExtract.java)

The extract process first finds all repositories under a Gitorious project and then clones the project to a local directory. Later, it extracts the commit information, including the repo urn, commit ID, file path, filename, commit time, committer name, committer email, author name, author email, and commit message from the local repository. JGit is used for Git-related operations.

## Transform
No transform needed.

## Load
Major related files: [MultiproductLoad.py](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/resources/jython/MultiproductLoad.py)

Load from CSV files into staging table and merge the repo owners with dataset owners.

