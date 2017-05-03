## Definitions
**Idempotent:** Always has the same result, no matter how many times the request is made.

**Safe:** Does not change the resource

## Verbs

### GET

* Idempotent: Yes  
* Safe: Yes  

  Retrieve the resource. Does not modify the resource or kick off any processes.

####Common Response Codes
* 200 - Successful, returning the resource  
* 404 - Resource doesn't exist


### POST
* Idempotent: No  
* Safe: No  

 Create a new resource. The server should return the resource, and a link to where to GET that new resource.

####Common Response Codes
* 201 - Resource created, returning the new resource  
* 400 - Request was bad, returning description of error

### ~~PUT~~ 
**_Not used in the JSON-API Specification, use PATCH instead_**

* Idempotent: Yes  
* Safe: No

 Update a resource by providing all the data to _replace_ the entire resource. Could also create a new resource if that resource does not exist (and if the client is allowed to specify the necessary IDs).

####Common Response Codes
* 200 - Resource was updated, returning the updated resource  
* 201 - New resource created, returning the new resource  
* 400 - Request was bad, returning description of error  
* 404 - The resource being updated could not be found

### PATCH
* Idempotent: No  
* Safe: No

  Updates a <u>resource</u> by providing _some_ of the data. Only data provided will be updated. Data not provided in the PATCH request will not be affected.

####Common Response Codes
* 200 - Resource was updated, returning the updated resource  
* 400 - Request was bad, returning description of error  
* 404 - The resource being updated could not be found

### DELETE
* Idempotent: Yes  
* Safe: No

  Deletes a resource.  Deleting a collection (like `users/{user_id}/pets`) would delete the whole collection (all pets, in this example), so the API author may want to disallow that. If two duplicate DELETE calls happen at the "same time", the first one processed will return a 200, and the second will return a 404 or 410.

####Common Response Codes
* 200 - Resource deleted, returning a link to a parent resource  
* 204 - Resource deleted  
* 404 - The resource being deleted could not be found  
* 410 - The resource being deleted is already deleted (if known)

### HEAD 
* Idempotent: Yes  
* Safe: Yes

  Should not return a response body. Should return the `Content-Type` and `Content-Length` that a GET to the same resource would return.

####Common Response Codes
* 200 - Resource exists  
* 404 - The resource does not exist

### OPTIONS
* Idempotent: Yes  
* Safe: Yes

  Should not return a response body. Returns the valid HTTP verbs for that resource in the `Allow` header.

####Common Response Codes
* 200 - Resource exists  
* 404 - The resource does not exist