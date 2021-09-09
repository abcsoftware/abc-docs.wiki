# Installing Version 16

Server Core 16 provides:
  - Management of one or more Legacy Server instances.
  - Connections to the PostgreSQL database cluster for the Legacy Server.
  - Bi-directional communication between Client5 and the Legacy Server.
  - New reports in the interactive report viewer.
  - UI for managing the replacement for the Master Directories which were in the legacy data files.
  - Hosting for input web applications such as the new bank statement reconciliation app and Client5.

### Procedures
1. Install [ABCSoftware.Server.Core](https://www.abcsoftware.us/tools/installers/servers/version16) - which (optionally) includes ABC PostgreSQL. For security, the master password for Server Core / PostgreSQL should be unique for the customer's system.
2. (Optional) Install pgAdmin.
3. Open a browser to http://localhost:5016 and register a new user. The first user is automatically granted System Administrator privileges. The user name should be one that the customer is not already using in their ABC database, or it will get overwritten. So avoid generic names like "admin".

# Moving the Data to Server.Core
### Prepare for Export
1. Make sure ALL posting reports have been run.
2. Stop the Legacy ABC Server (or service) if running.
3. Make a backup copy of the current server folder.
4. Start the Legacy Server using:
    - The latest version 15 FMT (at least 15.22).  If a customer has **custom file structures**, you must upgrade their custom to at least version 15.22 to make sure there are no conflicts that can't be resolved.
    - The latest version 16 DLLs (at least 16.7.6.0).
5. If upgrading from a version prior to 15, follow the recommended procedures to upgrade the data to version 15
6. Run 7-10 accepting all default options and choose B)rowser output (other output methods DO NOT WORK). Repeat this step for each company in the Legacy Server

### Import Data into Server.Core
1. Open a browser to http://localhost:5016 and register a new user.  The first user is automatically granted System Administrator privileges.
3. Click `Settings` in the top right corner of the Server.Core App in your browser.

The rest of the import process is changing...
~~4. Click `Companies`.~~
~~5. Click `Add Company` and all of the fields should auto populate correctly. If you are not using ABCPostgreSQL11.2, you may need to change some of the fields.~~
~~6. Review the fields and click `Save`.~~
~~7. You will now be on the `Migrations` page and the database will have been upgraded to the latest version.  `Revert` the database back to the initial Version 15.17.~~
~~8. Review and resolve all `Export Errors` (if any are listed)~~
~~9. Click `Import`. The page should reload with a success message.~~
10. Run General Ledger Posting and Balance Verification Report before any new transactions are entered.

### Troubleshooting
If server core does not auto start when Windows starts, or you cannot start the service manually, run the following command in the installation directory. `ABCSoftware.Server.Core.exe --Environment=Development --Console`  This will attempt to start Server.Core in development mode and will output detailed log/error messages. You can shut it down by pressing `Ctrl+C`

Legacy servers can be managed in the Server Core Settings. Be sure to enter the .fmt file name, as the server core doesn't like bad data. The server.config in each legacy server must have a "webServerUri" key pointing to the server core address and port. If the legacy server has an error obtaining a token check this setting. This address is also used to dispatch reports from Client4, so localhost:5016 will probably not work.