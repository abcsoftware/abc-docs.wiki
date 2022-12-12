##  Default parameters 
  Most reports are pre-programmed with default date, item, customer, etc parameters. But you also have the ability to set the default for your own use. 
  To configure default parameters go to the webserver configuration page. Click on the company you want to work in. Select reports. Find the report you want to edit and click on it. This will bring up a box with a field in it called default parameters. Reports where you can select dates have either 2 or 4 date parameters. If it is just looking at one date range the 2 parameters are startDateA and endDateA. If there is an additional column to compare 2 date ranges there will also be startDateB and endDateB. Other common parameters are start(end)ItemId, start(end)CustomerId, start(end)VendorId, etc. To see the parameter names you can run the report from Client 4 and look in the URL field to see what names are used. Following is a list of parameters the programmed is designed to decode and set the correct date. 

                startofmonth
                startoflastmonth 
                startoflastweek 
                startoflastyear 
                startofweek  
                startofyear  
                endofmonth 
                endoflastmonth 
                endoflastweek  
                endoflastyear  
                endofweek 
                endofyear  
                today  
                yesterday
                tomorrow
Here is how you would enter a default parameter to use the previous month: &startDateA=startoflastmonth&endDateA=endoflastmonth
