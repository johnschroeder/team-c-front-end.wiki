There are several pieces to the backend.

* Store Procedures
The project's backend contains a folder called "config". Config contains a folder named "StoredProcedures".  
StoredProcedures is filled with .sql files. Each file is a "store procedure" which can be loaded into the database. Store procedures can be loaded into the database. These procedures are SQL which can be called from the backend by a procedure call. 
An example of the call : 

.then(db.query("CALL EditUserByUsername(" + args + ");"))
.then(function (rows) {
           