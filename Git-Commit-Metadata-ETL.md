# Git Commit Metadata ETL

Source file revision history is quite useful for tracking and determining ownership for jobs/datasets. We will fetch the commit information at file level for specified projects/repositories for Git.

## Extract
The extract process will first find all repositories under a Gitorious project and then clone the project to local directory. Later, extract the commit information including the repo urn, commit id, file path, file name, commit time, committer name, committer email, author name, author email, commit message from the local repository. JGit is used for git related operations.

## Transform

Read file into staging table.

## Load

Load from staging table to final table