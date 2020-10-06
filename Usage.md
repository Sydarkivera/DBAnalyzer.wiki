## How to add a database

When the application is started the first time on a new computer the list will be empty. That is the list of your added databases.

Add a new database by pressing the "New Database Connection" button in the top right corner.

<img src="https://github.com/Sydarkivera/DBAnalyzer/blob/master/images/1.JPG" width="200px">

<img src="https://github.com/Sydarkivera/DBAnalyzer/blob/master/images/2.JPG" width="300px" align="right">

The application will ask you to specify:

* **Server Label**: This is the name you choose for the connection.
* **Server Address**: The IP or domain name for the server containing the database.
* **Database**: The exact name of the database inside the server. A single server may contain multiple databases, but the application will only accept one database at a time.
* **Username**: The username of a user on the SQL server that has access to the specified database.
* **Password**: The password for the specified user.
* **DBMS**: The type of database being added. It is important that the correct DBMS is defined for the queries to work properly!

**Make sure to test your connection before saving!**
The application will attempt a connection to the specified database and verify that you have entered the correct details.
Please refer to the error messages to correct incorrect details if the connection fails.

If the connection succeeds, press Save to finish adding the database.
When you have added a database connection you can click it to navigate to the overview of the contents of the database.

## Database overview

In the top section you can see a summary of the database contents by expanding "Database info".

Below is a list describing all the tables in the database. They are sorted by number of rows with the largest table on top.
If you want more information about a specific table you can click on it to navigate to the table view.

In the table view you can see all the columns that are present in the table. You can also browse the contents of the table. Initially only the first 30 rows are visible. More rows can be viewed by pressing "Next rows" or "Previous rows" at the top of the view.

The search field above the list of tables can be used to search for a specific table or a column. Simply search for a term and the results will be shown instantly.

## Analysis
<img src="https://github.com/Sydarkivera/DBAnalyzer/blob/master/images/5.JPG">

Analysis consists of three steps.

The first step is the most time consuming and is required for the next steps. It is recommended to run this ahead of time since it can easily take a day to complete on a large database. The reason for this is that the analysis fetches a lot of different information from the database. First it fetches all information on all the columns in every table. Then it checks if any of these columns are empty (meaning they only contain null or 0 or an empty string). Following that, it identifies all the possible candidate keys in the database. This requires a lot of time consuming queries. The result is then used in the final fetching step, identifying all the possible foreign keys. If you want to know more about the algorithms for finding candidate and foreign keys, please refer to [This master thesis](https://github.com/Sydarkivera/DBAnalyzer/blob/master/master_thesis.pdf).

When the first analysis is complete, the second step is unlocked which is relatively fast. This step uses the now available data to draw conclusions about what tables the user should be able to discard and what ones should be saved. The results are presented under "Verify tables". 

## Verifying tables
<img src="https://github.com/Sydarkivera/DBAnalyzer/blob/master/images/7.JPG">

The Verify tables page contains three sections. The first section highlights tables that are recommended for removal, based on their size. The application attempts to explain why you should remove each specific table.

The next sections highlights tables that don't have any relation to any other table. These tables usually don't contain any information worth saving, but due to uncertainty you are still required to verify the applications assumptions.

The last step suggests tables that have relations but only relate to each other. In a well structured database the important information is linked together. At times, smaller groups of tables exist that relate to each other, but not to the larger group. These groups are usually part of an unused part of the application and usually don't contain any important information.

## Selecting tables worth saving
<img src="https://github.com/Sydarkivera/DBAnalyzer/blob/master/images/9.JPG">

To the left of every table name there is a small checkbox. This checkbox allows you to mark a table as worth saving or if it should be discarded. By default it is checked and yellow, meaning it is assumed to be worth saving but you haven't specified to do so. If you click the yellow checkbox it turns green, meaning you manually decided to save the table. Clicking a green checkmark marks the table to be removed, signified by a red. The application will set the checkbox as red automatically **only** if the table doesn't have any rows.

On the overview of the database there is a row named "Tables that are marked to be saved" containing a list of all tables currently marked shown as a comma separated list. This list can be copied and pasted into other applications to archive only the relevant tables.