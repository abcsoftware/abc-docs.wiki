Recommended model (10/31/2023) Star Micronics TSP143III.<br>
https://starmicronics.com/product/tsp143iii-thermal-receipt-printer-usb-bluetooth-wireless/
<br>
You can configure this with simply M10 or M12 in the POS PrtrDev field on the `'T` screen. Select the Windows printer driver in the appropriate Settings | Printer Settings menu in Client4.
<br>
We have also used the Star Micronics SP-300 and TSP-600 series.

Receipt printers can also be configured as direct printers. Set up a port in the `` `I`` screen, and a driver in the `'P` screen.

[Star TSP-600 series ABC driver](http://www.abcsoftware.us/downloads/tsp600.742)

###STAR MCP30 as set up at Clay Book Store
A common fix for mC-Print3 (MCP30) print jobs that do not close automatically is to disable the "Monitor Job End" setting in the printer's driver properties
. This issue often occurs when the printer's status monitoring gets stuck, which keeps the job active in the queue. 
Solution for Windows computers
Open Printer Properties: On your computer, go to "Printers & scanners" via the Start Menu. Find and select your Star mC-Print3 printer, then click Manage > Printer Properties.
Access the Star/Help tab: Navigate to the Star/Help tab in the properties window.
Configure the port: Click the Configure Port button.
Set "Monitor Job End" to "Not Monitor": In the port settings, change the "Monitor Job End" state to "Not Monitor".
Save your changes: Click OK to apply the new setting. This should prevent jobs from getting stuck in the print queue. 