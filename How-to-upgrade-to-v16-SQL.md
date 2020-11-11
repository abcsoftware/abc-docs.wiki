# Installing Version 16
### Prerequisites
There are three server processes required for version 16 and they should be installed in this order.
  - **[ABCPostgreSQL11.2](https://www.abcsoftware.us/downloads/abc_pgsql/ABCPostgreSQL11.2_Setup.exe)** - A custom install of PostgreSQL that will not interfere with other PostgreSQL installations. You may also use a standard PostgreSQL installation but that will require manual changes to the configuration files of the following servers.
  - **[ABCSoftware.Server.Core](https://www.abcsoftware.us/tools/installers/servers/version16)** - The server which provides:
    - Connections to the PostgreSQL database cluster for the Legacy Server.
    - Bi-directional communication between Client5 and the Legacy Server.
    - New reports in the interactive report viewer.
    - UI for managing the replacement for Master Directories in the legacy data files.
  - **Legacy ABC Server** - This process will load the ABC Server DLLs and the FMT.  Client4 connects to this server.
***
**WARNING** - DO NOT start the Legacy ABC Server service until ___after___ all CRAM data has been exported from the old server and imported into the new Server.Core.
***
# Moving the Data to Server.Core
### Prepare for Export
1. Stop the ABC Server (or service) if running.
2. Make a backup copy of the current server folder.
3. Start the customer's server using:
    - The latest version 15 FMT (at least 15.17).  If a customer has **custom file structures**, you must upgrade their custom to at least version 15.17 to make sure there are no conflicts that can't be resolved.
    - The latest version 16 DLLs (at least 16.2.0.5).
4. Run `GoTo40` on the `*` screen to bring the data up to version 15.
5. Convert any old passwords to the Username/Password combination used in version 15.
### Import Data into Server.Core
1. Open a browser to http://localhost:5016 and register a new user on the Server.Core.  The first user is automatically granted Administrator privileges.
2. Using Client4, Run 7-10 using default options and choose B)rowser output (other output methods DO NOT WORK).
3. Click `Settings` in the top right corner of the Server.Core App in your browser.
4. Click `Companies`.
5. Click `Add Company` and all of the fields should auto populate correctly. If you are not using ABCPostgreSQL11.2, you may need to change some of the fields.
6. Review the fields and click `Save`.
7. You will now be on the `Migrations` page and the database will have been upgraded to the latest version.  `Revert` the database back to the initial Version 15.17.
8. Review and resolve all `Export Errors` (if any are listed)
9. Click `Import`. The page should reload with a success message.

Delete the contents of C:\ABC Software\Database Export and repeat steps 2 through 9 for each additional company. 

### Troubleshooting
If server core does not auto start when Windows starts, follow the instructions on [this stackoverflow.com post](https://stackoverflow.com/a/37886881/934912)