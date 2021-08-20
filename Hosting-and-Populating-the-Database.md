Before deploying cardinal, you will need to host and populate a database for it. Below are the instructions for how to host the database on AWS's RDS service.

## Hosting the Database
1. Log into your AWS account and navigate to the RDS section. (make sure your account has full RDS permissions)
2. Click "Databases" on the lefthand menu.
3. In the top right, click "Create database".
    1. Click the "Easy create" option on top, and select "MySQL" for the engine type. 
    2. For now, we use a free tier instance size, but please change this to fit your needs.
    3. Name your database and set your username and password. 
    4. In the "Connectivity" section, click "Yes" for Public Access.
    5. For VPC security groups, select a security group that allows inbound traffic from whatever IPs need to access your database (i.e. your machine and the cardinal servers at the very least).
    6. Click "Create".
4. If you had AWS generate a password for you, please make sure to **click "View credentials details"** in the blue loading box at the top of the screen to copy your password.
5. You can now access this database via the terminal.
    1. Click the database you just created and look under the "Connectivity and security" tab to find the database endpoint and port.
    2. Run `mysql -h {endpoint} -P {port} -u {username} -p` and then enter your password in the terminal to access your database.
6. Now, you must populate the database.


## Populating the database
1. First connect to your database and run the SQL script included in the repo called `cardinal-creation-script.sql` to create the necessary schemas/tables.
2. The following are the tables that will be created:

`dataset` (available datasets, their locations, and their parties):
| id (INT)       | dataset_id (STRING)| source_key (STRING)          | source_bucket (STRING)  | pid (INT)             |
| -------------- | -------------------| ---------------------------- | ----------------------- | --------------------- |
| {unique number}| {unique string}    | {path to base storage bucket}| {path to file in bucket}| {which party's shares}|

`workflow` (available workflows, their locations, and their JIFF configurations):
|source_key (STRING)|source_bucket (STRING)|operation (STRING)|dataset_id (STRING)|big_number (BOOL)|fixed_point (BOOL)|decimal_digits (INT)| integer_digits (INT)|negative_number (BOOL)|zp (INT)|
|-|-|-|-|-|-|-|-|-|-|
|{path to file in bucket}|{path to base storage bucket}|{which operation is being run}|{ID of dataset}|{whether to use bigNumber ext}|{whether to use fixedPoint ext}|{whether to use decimalDigits}|{whether to use integerDigits}|{whether to use negativeNumber ext}|{value of prime}|

`jiff_server` (INTERNAL: all active JIFF servers - used to track running jobs):
| workflow_name (STRING)      | ip_addr (STRING)       |
|-----------------------------|------------------------|
| {name of workflow (unique)} | {IP address of server} |

`pod` (INTERNAL: all running pods):
| id (INT)        | workflow_name (STRING)| pid (INT)           | ip_addr                            |
|-----------------|-----------------------|---------------------|------------------------------------|
| {unique number} | {name of workflow}    | {which party's pod} | {IP address of associated service} |

3. For **only the `dataset` and `workflow` tables**, prepare a **separate .csv or .xlsx file** where the headers match the table's column names, that includes all the rows you would like to include in the database. The file locations should be ones you can access with the credentials that you will eventually put in your cardinal deployment.
4. Open a terminal and make sure you are in the top level directory of the cardinal repo. Make sure you have a .env file here, filled out as shown below and then run the following command on each of your .csv/.xlsx files to populate the database:

**.env file:**
```
MYSQL_HOST= "{endpoint}"
MYSQL_PORT= {port}
MYSQL_USER= "{username}"
MYSQL_PASSWORD= "{password}"
MYSQL_DB= "{database name}"
```

**Populate command:** `python csv_script.py {path_to_csv}`

5. You are now ready to make cardinal deployments.
