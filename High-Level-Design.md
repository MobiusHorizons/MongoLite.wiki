#Theory

###This database should be to MongoDB what SQLite is to standard SQL databases. 
For this reason, the following constraints should be met:

* The API for accessing the database should be as close as possible to the native Mongo Driver in any language.

* The files accessed should be as close as possible (if not identical) to those created by `mongodump`. This may require making the database a *Single Folder DataBase* instead of a *Single File Database*. 

* The database should be accessible by any number of processes at once safely. Furthermore, the accessing processes could be written in any language (ie, use os concurrency primatives for IPC). 


#Design ideas.

*Note:* Please feel free to edit/discuss this.

###Naive approach 

*(ie, please tell me how to do this better)*

* for each collection, load the file if it exists, else create it.
* memory map the file, and load the Bson document array using `bson_new_from_buffer`.
    **concerns:** 
    * this will not allow a collection to grow larger than the process available memory.
* **writes** will use exclusive locks. 
* **reads** will use Shared Locks.

(see [flock(2)](http://linux.die.net/man/2/flock) or [fcntl(2)](http://linux.die.net/man/2/fcntl) ) 

