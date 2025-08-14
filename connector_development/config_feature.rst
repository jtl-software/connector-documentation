Config JSON
============

What is the config.json?
------------------------
The config.json is used to configure and set up the connector.

Where can I find the config.json?
---------------------------------
The config.json can be found in the directory jtlconnector/config on the web server.

What are the effects of the configuration options?
--------------------------------------------------------
    developer_logging

        When enabled (true), the extended logging of the connector is active. It is used for troubleshooting. The log files are then located in the folder `jtlconnector/logs`.

    category mapping
        When enabled (true), a single category tree in JTL-Wawi is sufficient for a language subshop in Shopware, provided that the category and article data are translated.

    category push null_undefined_attributes
        When enabled (true), category attributes that exist in Shopware but not in JTL-Wawi are cleared (set to NULL) during synchronization with the shop. Otherwise, these attributes remain unchanged.

    product push null_undefined_attributes
        When enabled (true), product attributes that exist in Shopware but not in JTL-Wawi are cleared (set to NULL) during synchronization with the shop. Otherwise, these attributes remain unchanged.

    product push article_detail_preselection
        When enabled (true), a variation is always preselected that is either in stock or allows overselling.

    customer_order pull start_date
        If a date in the format "2018-12-31" is entered here, orders will only be imported into JTL-Wawi from this date onward. Useful if old completed orders are not needed in JTL-Wawi.

    customer_order pull status_processing
        When enabled (true), the order status in Shopware is automatically changed from "Open" to "In Progress" when the order is imported into JTL-Wawi.

Do I need to change anything in the config.json for subshops?
Yes, you need to set category_mapping to "false".

Feature JSON
============
What is the "feature.json"?
---------------------------
This file controls which functionalities the connector provides for JTL-Wawi. These vary depending on the JTL-Connector used.

Where can I find the "feature.json"?
------------------------------------
The "feature.json" can be found in the directory jtlconnector/config on the web server.

What is a "pull"?
-----------------
The "pull" is used in various areas of the JTL-Connector to send data from the shop to JTL-Wawi.

What is a "push"?
-----------------
The "push" is used in various areas of the JTL-Connector to save data from JTL-Wawi in the shop.

What is a "delete"?
-------------------
The "delete" is used in various areas of the JTL-Connector to delete data in the shop.

Is the "features.json" update-safe?
-----------------------------------
The file is overwritten during a connector update. If you use a customized version, please make a backup before updating the connector and restore it after the update.

Can I extend the functionality by setting required features to true?
--------------------------------------------------------------------
This is only possible if the JTL-Connector has been extended with the corresponding functions via a connector plugin.
It is mainly used to disable unnecessary features.