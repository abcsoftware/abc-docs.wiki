### Installation

[Install the Creditline server](http://www.911software.com/License.htm) and use the Creditline option on the ABC Client installer. To configure the user interface, use the ABC version of [`CLCUI.ini`](./creditline#downloads). Save it to `\911\BIN\` after installing Creditline server.
[Newer installer](https://c9pg.com/files/?dir=creditline/SETUP/LATEST)

### Test system

You can set up and configure a complete working system without purchasing a Creditline license. Use Creditline Manager to enter settings in the Configuration menu. Do the Business Configuration first, followed by Connection Configuration. Then use the Authorization Configuration to set which cards are accepted, but skip the Merchant Setup in this menu. Next, do the Settlement Configuration and check the box `Apply to Auth(s)`. If any cards have a different processor, change them last.

See [Creditline Processor Setup](http://911software.com/credit_card_processing_software/index.php?title=CreditLine_Processor_Setup) for processor-specific configuration details.

### Licensing

To enable batch settlement you will need to have a licensed copy of `CCV_INFO.DAT`. The license is tied to the merchant account info. If you change the merchant account you will need to [purchase a "switch" license](http://license.911software.com/) for half-price. You can also [reset a password](http://license.911software.com/).

### Configuration

Share the `\911` folder on the server with read/write access for the workstations. Configure the CardProcessing record in the zero screen. Import [`cardprocess.742`](./creditline#downloads)file if you need the file structure. Set the server name as needed, referencing the shared location of the `911` folder.

On the client, configure `Settings > Advanced Setup Options > Credit Card Processing` on each client. Be sure to select a company.

Crashing problem `in CLCUI.EXE`, the card processing module on the client, may be related to a firewall. Enable `CLCUI.EXE` in the firewall on the workstation.

### [Set up auto-settle](http://911software.com/credit_card_processing_software/index.php?title=CreditLine_Schedule)

### Test URLs (404s are OK)

* [Elavon](https://ssl.viaconex.com/)
* [Worldpay](https://tf.lynk-systems.com/index.htm)
* [FDC North](https://vxn.datawire.net/index.htm)

### March 1, 2018 update, enabling TLS 1.2
1. On Windows 7 or Server 2008 R2 [enable TLS 1.2](http://911software.com/credit_card_processing_software/index.php?title=TLS_1.2_SHA-2_Compliance). Here is an easy [fix from Microsoft](https://support.microsoft.com/en-us/help/3140245/update-to-enable-tls-1-1-and-tls-1-2-as-a-default-secure-protocols-in) to auto enable newer versions of TLS in Windows 7.
2. Upgrade to the latest version of CreditLine server (minimum version to support TLS 1.2 is [2017-04-28 4.1.3 Build 1186.24 SP3](http://911software.com/files/ReleaseNotes.htm).
3. Edit the `\911\Data\911_CCV.ini` uncommenting `MaskAccountNumberStyle` and set it to 3. This is necessary because CreditLine Version 2017-08-31 4.1.3 Build 1186.27 SP3 and later default to masking all but the last 4 numbers making it impossible for ABC to detect card type.
```
;============================================
; MASK ACCOUNTNUMBER STYLE SETTINGS
;--------------------------------------------
;Mask the account number of all cards
;values: 1=Mask all except the last 4 digits, 2=Mask the digits between the beginning 6 and last 4,
;3=Mask the digits between the beginning 2 and last 4.
;default: 1
MaskAccountNumberStyle =3
;--------------------------------------------
; END MASK ACCOUNT NUMBER STYLE SETTINGS
;============================================
```
4. Reload the configuration CreditLine Manager > Configuration > Reload Configuration.

### November 24, 2014 update, how to install 4.1.3 for MC mandate

1. Settle current batch
2. Download and install server from: https://www.911software.com/downloads/
3. Download [`CLCUI.ini`](./creditline#downloads) to `\911\BIN` on server. This installs our user interface settings.
4. Close ABC Client. Copy [`clc.dll`](./creditline#downloads) and [`CLCAPIW2.dll`](./creditline#downloads) from `\911\BIN` on server to `\ABC Software\Client4` on all ABC users. Or download from links below.
5. Run a test transaction through ABC card processing.

### Downloads

* [cardprocess.742](http://www.abcsoftware.us/downloads/cardpro.742)
* [CLCUI.ini](http://www.abcsoftware.us/downloads/CLCUI.ini)
* [clc.dll](http://www.abcsoftware.us/downloads/clc.dll)
* [CLCAPIW2.dll](http://www.abcsoftware.us/downloads/CLCAPIW2.dll)
