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
          Or check the file here to see if there are any updates: [C:\abccode\abc_server-core\Core\Modules\Reports\Services\ABCReportResolver.cs](https://github.com/abcsoftware/abc_server.core/commit/b9eba5298ef88fc7752c6257e8207b2b3bcca8dc#diff-bd61c5ac7679fc7c54570aaca22e91ec08a6a4ef53a747062305a220c9c83c27)

Here is how you would enter a default parameter to use the previous month:

 &startDateA=startoflastmonth&endDateA=endoflastmonth

Other common parameter names

startItemId, startCustomerId, startVendorId, endItemId, endCustomerId, endVendorId

These can also be set in the same manner as the date default. 

If you want to see what parameters are in a report you can run the report from client 4 and will find the parameters in the URL box of the report.
