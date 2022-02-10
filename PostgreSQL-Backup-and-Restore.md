The ABC Server Core Installer includes a Powershell script for backing up the Postgresql database cluster. You can create a Windows Scheduled Task to run the script automatically each night.

To enable running without user interaction you'll need to enter the password in the file `C:\Users\<user name>\AppData\Roaming\postgresql\pgpass.conf` like this:

`localhost:4012:*:postgres:<password>`

You may need to enable Powershell script execution in Windows. See Google or here: 

https://windowsloop.com/enable-powershell-scripts-execution-windows-10/

Note: The compress-archive part of the script has a 2GB limit. The Syncback SE method does not have this limitation.

Test the command line to ensure scripts are enabled and the password is working:

`C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe -File "C:\ABC Software\ABC Postgresql 12\psql_backup.ps1"`

**In Task Scheduler:**

1. Create Basic Task
2. Enter Backup ABC SQL in Name. Click Next.
3. Select Daily and click Next.
4. Set start date and time and click Next.
5. Select Start a program and click Next.
6. Enter `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe` for the program.
7. Enter `-File "C:\ABC Software\ABC Postgresql 12\psql_backup.ps1"` for Add arguments.
8. Click Next and Finish.
9. Test by running the task.
10. Monitor daily backups.

**Using Syncback SE:**

You can add the cluster dump command as a command to complete before a Syncback profile is run. This is a good way to push all of the legacy data files and the SQL backup file to a backup server.
The command to Run before profile is:
`"C:\ABC Software\ABC Postgresql 12\PostgreSQL\bin\pg_dumpall.exe" --clean --if-exists -U postgres -h localhost -p 4012 -f "C:\ABC Software\ABC Postgresql 12\Backups\abc_for_backup_server.sql"`

**How to restore:**

Since the plain text backups can be very large, you may not be able to execute the script from ABC Toolbox or pgadmin.
You can execute the script via command line.
How to restore.
1. If the database name already exists on the server, drop it, or rename it in pgadmin.
2. Open a command prompt in the Postgres/x.x/bin folder. It may be in your Program Files.
3. Use command line: `psql -h <server name> -p <port> -U <username> -f <filename>`
4. Example: `psql -h localhost -p 4012 -U posgres -f \abcfile\abc_postgresql_backup.sql`
5. Enter the password if prompted.

**Earlier info:**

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

## Using SyncBack
Put the following command in the "Run Program before option" in the profile:
`C:\ABC Software\ABC Postgresql 12\PostgreSQL\bin\pg_dumpall.exe" --clean --if-exists -U postgres -h localhost -p 4012 -f "C:\ABC Software\Server\SQL Backups\abc_for_backup_server.sql`
