This is an optional feature.

Almost every enterprise has a ldap server. Those information are essential for any metadata that contains a ldap id. For example, if we have the owner id of a dataset, we also would like to know more about the owner: email address, phone number, manager, department, etc. All those information are coming from the ldap server.

## Extract
Major related files: [LdapExtract.py](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/resources/jython/LdapExtract.py)

There are two major parts at this stage: individual information and group/user mapping.

1. For individual user, extract the following standardized attributes from the ldap server:

'user_id', 'distinct_name', 'name', 'display_name', 'title', 'employee_number', 'manager', 'mail', 'department_number', 'department', 'start_date', 'mobile'

User could specify the actual ldap return attributes in the job properties. 

2. For group account, find all the users in the group. Since a group could contains a subgroup, two mapping file will be stored, one raw mapping file, and one flatten mapping file which will find all users in the subgroup.

## Transform
Major related files: [LdapTransform.py](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/resources/jython/LdapTransform.py)

Additional derived information will be added during the transform stage: hierarchy. The path from the top management to the specified user will be generated, by recursively looking for manager until meets the ceo.

## Load
Major related files: [LdapLoad.py](https://github.com/linkedin/WhereHows/blob/master/metadata-etl/src/main/resources/jython/LdapLoad.py)
Loading from staging table into final table.
