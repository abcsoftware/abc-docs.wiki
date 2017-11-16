Introduced in version 15.

Make sure the `server.config` file has the `system.serviceModel` section outside the `appSettings` section and inside the `configuration` section. Restart ABC Server when changing `server.config`.

Make sure the server has [.NET 4.5.2](https://www.microsoft.com/en-us/download/details.aspx?id=42642).

Selecting records is done on the 0 screen. Use `Alt+T` set the file name. Use `F8` to find a record. Use `Alt+S` to select a record.

### Setting up the hosted page

* Import cardprocessing.742.
* Select a credit card processing setup record. Enter `T` for "Transport", `Y` for "Card Processing Active" and `Y` for "Credit Cards Accepted".
* Import cayanintegration.742.
* Select a Cayan integration record for global or per user. Enter Registered Name, Site Id and Key. Remaining fields should be filled in by default record.

### Setting up Genius devices

Each Genius device is mapped to one ABC user number.

* Set up hosted page
* Get IP address for Genius device per instructions with device. A typical sequence is to type "000" on the Genius splash page, password "9416557", "Enter".
* Select a Cayan Genius Device record for the user number.
* Change the IP address in the "Device URL" field.

For an off-site server, forward port 8080 to the Genius device. Allow connection only from the off-site server's IP address.

You can test communication to the device by entering `http://<ip address>:8080/v1/pos?Action=GetSignature&RequestID=1&Title=Test&Format=JSON` into a browser on the server. It should request a signature and return data when you sign and press "Accept".
