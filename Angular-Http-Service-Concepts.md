1. HttpModule import in app.module
2. http.get() for fetch the data and it returns the observable.
3. response.json() method to convert the response to the JSON format.
4. How to perform some event when user hit enter button in the textbox --> event binding --> (keyup.enter)
5. 
	GET ==> get()
	CREATE ==> create()
	UPDATE  ==> put() and UPDATE SPECIFIC PROPERTIES ==> patch
	DELETE ==> delete()

6. All methods return observable

7. [JS] ==> Adding element at the end --> push()
	Adding element at the begining --> splice()

8. patch vs put ==> patch is used to update the specific properties of the object...not all the properties of the object. Put --> need to send the complete object to update.

Best Practises: #bestpractice

9. do not call HTTP services in the constructor of the component. Use the **ngOnInit** method to do so.
10. Create service for HTTP call maintaining the **"separation of concern principle"**
11. Create all services inside the service folder

Handle Errors:

12. We need to handle two types of error:
* Un-Expected Error: 
			1. Server is offline
			2. network is down
			3. Unhandled exception.
	You can create ErrorHandler to handle the unexpected error.	

* Expected Erros:
			1. "Not Found" error (404)
			2. "Bad Request" errors (400)	

13. Create the separate error class which contains the app specific errors AppError...For the specific error, we can create different error classes. Like NotFoundError extending from AppError
	At the time of checking we can use instanceOf operator to check if it is an object of derived NotFoundError or AppError

14. return Observable.throw(new AppError(error));

15. ErrorHandler --- Global Error Handler --- built-in class angular. Error propagates automatically to this class when the error occurs.

16. in the providers array of app.module.ts ==> { provide: ErrorHandler, useClass: AppErrorHandler }

17. Create the data service with common methods and make specific services containing URL and extending data service.

18. use map operator to convert the objects from one thing to another.

19. Service should handle all the HTTP logic and only domain objects should be passed to the components

20. Updates --- **optimistic vs pesimistic** -- 
	Optimistic ==> first update the local and if error from the server then rollback.
	Pessimistic ==> first call the server and check if success or failure. If success then updates the local otherwise no change.
	Optimistic is good for user experience but comparatively harder to implement. And pessimistic is easy.

21. **Observable vs Promise**: 	Observable are lazy. [Nothing happens until you subscribe to them]
				Promises are eager. [Even if you call then or not...it will execute]

22. We have one operator of Rx/js "**toPromise**" which converts the observable to promise.

23. With Observables, we have very powerful operators --- like a map, catch, throw, or retry(3) etc that we do not get with Promises. And these operators only come into effect when we subscribe to the observable.

24. Take Away:
	1. You can always convert observables to promises...
	2. Prefer Observables
	3. They allow reactive programming
	4. They provide a bunch of useful operators
	5. Observables are lazy. 