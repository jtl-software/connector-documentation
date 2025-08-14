Connector
=========

The Connector…

            …deletes data in the connected endpoints (Delete)
            …imports data from the connected endpoints (Pull)
            …sends data to the connected endpoints (Push)

in exactly this order.
Pull and Push can each be deactivated in the Connector configuration if needed.
Deletes are always performed (if present). All communication with the endpoint takes place in the Connector class.

Synchronization
----------------
Synchronization is performed as a queue, which processes individual SyncTasks one after another.
Regardless of whether it is Pull, Push, or Delete – everything is represented as a SyncTask for each entity.
Before synchronization starts, several validations are performed, the result of which may prevent synchronization (InitCall, license check, customer groups, tax rates).
Additionally, before synchronization, the stored procedure spCleanQueuesForShop is called, which cleans up tArtikelShop, tKategorieShop, tQueue, and the image platform tables, taking into account the objects supported by the shop.
Everything is retrieved from the Wawi-DB in batches and also sent as batches.

Delete
------
For Delete, ConnectorDeleteTasks are processed for each main entity.
Unlike Push, there is only this one task for Delete, which is the same for all entities.
All objects to be deleted are listed in tQueue with nAktion = 2.
The ConnectorDeleteModelGetter provides all entities to be deleted.
Except for images, the key of the successfully deleted object is passed/returned for all deletes.
This key is used to clear tQueue. For images, the ImageRelationType is also specified in addition to the key, since the key alone cannot determine the corresponding tQueue entry.
Deletes are performed in the reverse order of Pushes.

Pull
----
For Pull, ConnectorPullTasks are processed for each main entity.
Unlike Push, there is only this one task for Pull, which is the same for all entities.
When the shop receives the Pull command for an entity, all objects not yet mapped to Wawi-IDs are sent.
All entities are pulled as lists. The Saver class saves the new objects in the Wawi-DB.
As a response, the shop receives an ACK model, which contains both the Wawi-ID and the endpoint ID.
There is a separate Saver class for each main entity (ProductSaver, CategorySaver, etc.).
The Saver class automatically handles the corresponding call. How much of which entity is pulled is determined by the statistic calls.

Image Pull
----------
Sorting of images during Pull:
The sorting is generally taken from the shop, as long as it does not conflict with the sorting in Wawi (which should not happen during the first synchronization).
If a sort number already exists, it is incremented until it is unique.

Push
----
For Push, different ConnectorPushTasks are processed for each main entity.
To retrieve objects from the database, there are different List classes that follow the naming scheme ConnectorObjectNameList (e.g., ConnectorArtikelList).
These classes mainly exist due to their own implementation of the well-known FillComplete methods of the DBOC generated classes and to separate connector-specific things from the "normal" JTL routine.
The ConnectorPushModelGetter is the central class that uses the data from the Wawi-DB to call the Load methods of the entities and then passes them to the PushTask.
To obtain the objects (or their keys) intended for Push, the ConnectorPushModelGetter uses the ConnectorPushModelGetterSQLProvider.
All SQLs necessary for Push are stored here. The actual Push of the objects is performed by the ConnectorPusher.
The keys returned by the shop as OK are collected and ultimately used to reset the Push queue (tArtikelShop, tKategorieShop, tQueue, image platform tables).
Customers are not pushed automatically; they can only be uploaded from the customer details.
How much of which entity is pushed is determined by the count methods of the ConnectorPushModelGetterSQLProvider.

Image Push
----------
For all images: If the column nInet = 1 in the corresponding image table (e.g., tArtikelbildPlattform), the image is uploaded.
The command for master deletion of article images is in tQueue and is called ConnectorImageMasterDelete.
This entry is only set during a complete image synchronization and ensures that before each push of images for an entity (e.g., an article), all related images in the shop are deleted.
This saves a separate delete call for each individual image.

Product Push
------------
The push of articles is handled entirely via the table tArtikelShop.
An upload always takes place when tArtikelShop.cInet = 'Y' and tArtikelShop.nAktion > 0.
Meaning of the column tArtikelShop.nAktion: This controls whether articles are uploaded completely to the shop or only parts of the article.
Complete article = 1
Price only = 2
Stock only = 4
The content of the column nAktion is bitwise ANDed with the numbers accordingly (e.g., if tArtikelShop.nAktion & 1 is greater than 0, the article is uploaded completely).
In addition to 1, 2, and 4, values like 3, 5, 6, or 7 can also appear.
The bitwise AND works the same way (6 means send prices and stock, 5 would be complete article and stock).
