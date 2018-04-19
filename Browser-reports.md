Reports from the report generator can be directed to the default browser. Many reports have hyper-links embedded for easy access to related ABC data. The default browser is determined by creating a file name `dummy.html` in the user profile folder, and then using the Windows `FindExecutable` API call.

Starting in version 4.1500.24 it is possible to set the browser executable by going to "Advanced Setup Options" under the "Settings" menu.

Starting in version 4.1500.16 it is possible to manually set the browser executable by adding a line to the `abctwin.par` file.

Example:
> "Brow","C:\Program Files (x86)\Google\Chrome\Application\chrome.exe"
