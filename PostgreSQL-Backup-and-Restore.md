You can backup and restore PostgreSQL databases with command line and pgadmin functions.
Here's a suggested backup procedure that provides a file that allows flexibility in restoring.

How to backup.
With pgadmin4:
1. Right-click the database in the explorer window.
2. Choose the Backup option.
3. Under Filename, browse to a folder. Enter a filename with .sql extension. For example noltbackup.sql
4. Under Format, choose plain. This creates a script file that can be executed on "any" Postgres server.
5. Under Dump Options, change the Include CREATE DATABASE statement option to Yes.
6. Click Backup. Wait for Successfully Completed.

Since the plain text backups can be very large, you may not be able to execute the script from ABC Toolbox or pgadmin.
You can execute the script via command line.
How to restore.
1. If the database name already exists on the server, drop it, or rename it in pgadmin.
2. Open a command prompt in the Postgres/x.x/bin folder. It may be in your Program Files.
3. Use command line: `psql -h <server name> -p <port> -U <username> -f <filename>`
For example: `psql -h localhost -p 5432 -U posgres -f \abcfile\noltbackup.sql`
4. Enter the password if prompted.