**Overview**

The primary focus of this release is improved error handling/messaging and bug fixes.  The previous version ended up being a lot more buggy than I would of liked, some of it my fault, some as a result of REST responses changing.  This is intended to be a very stable version with new feature coming soon in newer releases 

Functionality retested and issues resolved in this release:

* build status functionality for jcs and dbcs no longer has an argument issue
* create status takes into account the new status added to the REST service "service Provisioned"
* List now allows for details of a managed node in a cluster
* jcsmanage now allows you to scale horizontally and vertically(disk and shape) (new json in examples)
* soa is now supported(there is a issue with the REST service itself that limits some functionality currently)
* stopping and starting JCS and DBCS instances works (SOA to be certified shortly)
* Functionality to set REST end point URL for all functionality (This is for support of the Oracle Public Cloud Machine)


* If you find an issue **Please**  open an issue so I can track it
