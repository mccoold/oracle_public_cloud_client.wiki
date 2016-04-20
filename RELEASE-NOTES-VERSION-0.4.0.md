**New Features:**

* Storing common values: You can now store some basic values in a configuration file in your home directory to make using the command line tool easier.  _See Command line usage for details_
* Instance snapshot: The compute client now allows you to take an instance snapshot of an instance with ephemeral disk. That snapshot is stored in the object storage cloud and can be used to create a new image.
* Application Container Cloud:  There is now command line functionality to allow you to create, manage, and delete application containers.
* Increasing storage volumes:  You can resize storage volumes using the opccompute client _See Command line usage for details_

**Improvements**

* There is now a common error handling framework that passes more information back to the user.
* There is now a full networkclient that allows full network functionality
* The JCS Backup functionality has now been merged into the jcsclient command _See Command line usage for details_
* The blockstorage functionality has now been merged into the opcompute command _See Command line usage for details_

**Sunsets / Mergers**
* Networklist command has been sunset (functionality is now in the opcnetwork command
* Blockstorage command is sunset (functionality now in the opccompute command)
* Jcsbackup command is sunset (functionality now in the jcsmanage command)
 