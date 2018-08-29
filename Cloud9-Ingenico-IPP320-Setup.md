* During boot, on the copyright page, check the RBA (Retail Base App) version, should be 20 or higher.
* On August 28, 2018, we had 21.0.2.
* After this page, the 'Connected' banner should appear for a few seconds.
* Then 'This Lane Closed' appears on the screen.

* At the copyright page, 2634 <Enter>, then F for menu. This is the advanced menu.
* Press F four times for the simplified menu.
* We are using Client mode. Static ip address on the device is not required.
* SSL must be on.
* Host addresses:
* 034.213.177.219 (testlink.c9pg.com)
* 072.013.008.001 (link.c9pg.com) (different SSL certificate required)
* Both use port 12000
* The device must be registered with the gateway account's GMID. Register is not yet supported in ABC, we use Postman to register new devices.
* Use the Retail Base Application Testing Tool to write the certificate file SERVER.PGZ to the device.
* Connect by entering your workstation's ip address into the device host address and run the Tool in server mode.
