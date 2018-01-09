![](https://github.com/pkosta/Documents/blob/master/error_handling_diagram.png)

Normally in software development, we need to handle two type of errors:

1. **Unexpected Errors**
* Server is Offline
* Network is down
* Unhandled Exception
  We can create ErrorHandler (or use the built-in for Angular application) for unexpected errors.

2. **Expected Errors**
* Not Found Error (404)
* Bad Request error (400)
* Not Authenticated (401)
* Forbidden - (one of the cases is un-authorized) (403)
* Internal Server Error (500)
* Service Un-Available (503)

** Status codes fall into classes: informational (1xx), success (2xx), redirection (3xx), client errors (4xx), server errors (5xx). 

[Link might help you.](https://www.globo.tech/learning-center/5-most-common-http-error-codes-explained/)

#bestpractice:
1. Create the separate error class which contains the app specific errors AppError...For the specific error, we can create different error classes. Like NotFoundError extending from AppError
	At the time of checking, we can use **instanceOf** operator to check if it is an object of derived NotFoundError or AppError
2. Create ErrorHandler - especially for unexpected errors --- **Global Error Handler** --- built-in class angular. Error propagates automatically to this class when the error occurs.