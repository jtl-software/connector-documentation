Wawi
====

What happens to incoming orders if I disable Customer.pull in the Connector?
----------------------------------------------------------------------------
If Customer.pull is set to "false" in the feature.json:

"Customer": {
    "pull": false,
    "push": true,
    "delete": true
    }

JTL-Wawi will then search for the customer using the billing address. If this does not work, JTL-Wawi will create the customer.
If creation also fails, the synchronization will display a message that the customer could not be found.

What happens if I reset the Connector?
--------------------------------------
Resetting the Connector will clear the linker tables that were additionally created by the Connector in the shop database.
During the next synchronization, these links will be rebuilt.

Can JTL-Wawi import customers into the online shop who do not yet exist?
------------------------------------------------------------------------
No, JTL-Wawi can only update customer data that originated from the online shop.

What are log files?
-------------------
Log files allow you to see exactly what was transferred during an online synchronization.
This can be very helpful for our JTL support in finding a solution for your case.

How do I enable logging of the online shop synchronization in Wawi?
-------------------------------------------------------------------
Go to the JTL-Wawi menu at the top and select Admin. Then choose Global Settings.
Ideally, a new window will open where you can select the "Debug" tab at the top.
Here you can choose the path where the log files will be saved after each synchronization.
If you have opened a support ticket, these files are very valuable for JTL support to better identify the cause of the issue.

How do I enable logging on the web server side?
-----------------------------------------------
To access the debug logs, first delete any files that may already exist in the jtlconnector/logs folder on the web server, so that only the data from a single synchronization attempt is present in the logs.
Activate the connector debug log by going to the jtlconnector/config directory on the web server and editing the config.json file.
Set "developer_logging" to "true". When you start the synchronization, the directory should be filled with several log files.

How do I tell JTL-Wawi to resend all products to the shop?
----------------------------------------------------------
You can use the full synchronization to instruct JTL-Wawi to resend all desired items.