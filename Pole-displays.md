Update 10/31/2023: We haven't used these in quite some time. Research Star Micronics printer add-on SCD222U customer display.
<br>
Requires the Bar Code addon package.

Install the COM port driver provided with the pole display. Set to COM1, COM2, COM3 or COM4.

Create a port above 100 on the ABC server. Point it to the correct COM port on the client.

Configure a printer driver in the `'P` screen. Set the correct port number.

### Logic Controls pole display fields
|Field|Value       |
|----:|-----------:|
|02   |017020016000|
|03   |017020016020|
|18   |020         |
|20   |031         |

### CD5220 pole display fields

|Field|Value    |
|----:|--------:|
|02   |027081065|
|03   |027081066|
|05   |027081068|
|18   |020      |
|20   |012      |
|24   |027061049|
|25   |027061050|

Set the pole display device number in the `'T` screen.

Restart the ABC server.
