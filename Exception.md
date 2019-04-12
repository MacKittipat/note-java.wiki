## Checked
* They are exceptions that are checked at compile time
* Exceptions under Exception but except RuntimeException classes are checked exceptions.
* If a client can reasonably be expected to recover from an exception, make it a checked exception.
## Unchecked 
* They are exceptions that are not checked at compiled time
* Exceptions under Error and RuntimeException classes are unchecked exceptions.
* If a client cannot do anything to recover from the exception, make it an unchecked exception

### Ref 
* https://www.geeksforgeeks.org/checked-vs-unchecked-exceptions-in-java/