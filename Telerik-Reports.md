##  Default parameters 
  Most reports are pre-programmed with default date, item, customer, etc parameters. But you also have the ability to set the default for your own use. 
  Here are the steps to add your own default parameters.
1. Go to the configuration page in webserver
2. Click on the company where you want to work. 
3. Select reports
4. Find the report you want to edit and click on it. 
5. This will bring up a box with a field in it called default parameters.

 Reports with date parameters have either 1 or 2 date ranges. 

 The parameters for 1 date range are: _startDateA_ and _endDateA_

 For the 2nd date range it is: _startDateB_ and _endDateB_

Following is a list of parameters the programmed is designed to decode and set the correct date. 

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
        

 An up to date list for developers can be found here: [Report Resolver](https://github.com/abcsoftware/abc_server.core/blob/8cb7d3f3f2b6728a157762231b60ab7cfcfb3b0d/Core/Modules/Reports/Services/ABCReportResolver.cs#L121)

Here is how you would enter a default parameter to use the previous month:

 &startDateA=startoflastmonth&endDateA=endoflastmonth

Other common parameter names

startItemId, startCustomerId, startVendorId, endItemId, endCustomerId, endVendorId

These can also be set in the same manner as the date default. 

If you want to see what parameters are in a report you can run the report from client 4 and will find the parameters in the URL box of the report.
