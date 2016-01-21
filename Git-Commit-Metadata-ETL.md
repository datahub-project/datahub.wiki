This is an optional feature.

Source file revision history is quite useful for tracking and determining ownership for jobs/datasets. We will fetch the commit information at file level for specified projects/repositories for Git.

## Extract
Major related files: [GitMetadataEtl.java](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/java/metadata/etl/git/GitMetadataEtl.java)

The extract process will first find all repositories under a Gitorious project and then clone the project to local directory. Later, extract the commit information including the repo urn, commit id, file path, file name, commit time, committer name, committer email, author name, author email, commit message from the local repository. JGit is used for git related operations.

## Transform
Major related files: [GitTransform.py](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/resources/jython/GitTransform.py)

Read file into staging table.

## Load
Major related files: [GitLoad.py](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/resources/jython/GitLoad.py)

Load from staging table to final table