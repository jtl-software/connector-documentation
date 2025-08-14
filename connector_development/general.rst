.. _general_development:

Generall
=========

Available Connectors and Abbreviations
--------------------------------------
    - SFC: Shopify Connector
    - SFC App: Shopify Connector App
    - WC: Woocommerce
    - SW5: Shopware 5
    - SW6/SWC: Shopware 6/ Shopware 6 Connector

Which system should take the lead?
----------------------------------
The JTL-Connector is designed so that JTL-Wawi acts as the leading system.

Does the JTL-Connector make changes to the shop database?
---------------------------------------------------------
Yes, during installation, the connector creates so-called linker tables in the shop database.

What are linking tables?
------------------------
Linker tables are required by the JTL-Connector to link data between the internal keys of the shop and JTL-Wawi.

Can the connectors be used with Redis caching?
----------------------------------------------
Currently, our connectors do not support Redis caching. This may change in the future.