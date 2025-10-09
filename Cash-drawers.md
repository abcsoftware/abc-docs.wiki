We recommend using a cash drawer in conjunction with a receipt printer.<br>
Recommended model (10/31/2023) Star Micronics CD-4<br>
https://starmicronics.com/product/choice-cash-drawer-cd4/
<br>
## Configuration
### With a Direct Printer for Receipts
Enter the cash drawer setup info on the Terminal Setup screen. Access the Terminal Setup screen with `F10` `'T`. In the User Number or Code field enter `!` followed by the 2-digit user number. Enter the cash drawer device number in the `CashDrwrDev` field. This will be a 2-digit "printer number," usually the same as the POS printer number. Enter the `OpenCashDr` code as `007027080068`. Remember to save with `F9`. You will need to restart the ABC Server (or use `8-25` to restart the user) to apply the new settings.
### With a WIN2 Printer for Receipts
You can use an M8 or M10 printer for the receipt printer. To run a cash drawer on this printer you need to also setup a direct printer just for the cash drawer. You can use a Generic Text printer on the same Windows printer port as the receipt printer. If you use a Star printer driver on the direct printer port you must be sure to disable print job monitoring in the port configuration page of the Star printer driver.