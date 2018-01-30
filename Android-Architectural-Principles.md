30-Oct-2017

1. **Separation of concerns**: The most important thing you should focus on is the **separation of concerns** in your app. It is a common mistake to write all your code in an Activity or a Fragment. Any code that does not handle a UI or operating system interaction should not be in these classes. Keeping them as lean as possible will allow you to avoid many lifecycle related problems. Don't forget that you don't own those classes, they are just glue classes that embody the contract between the OS and your app. The Android OS may destroy them at any time based on user interactions or other factors like low memory. It is best to minimize your dependency on them to provide a solid user experience.

2. **Drive your UI from a Model**: The second important principle is that you should drive your UI from a model, preferably a persistent model. Persistence is ideal for two reasons: your users won't lose data if OS destroys your app to free up resources and your app will continue to work even when a network connection is flaky or not connected.

3. Data models are different than the POJO object...Data Model is responsible to drive the UI. and POJO is holding the data. 

4. **Data models = User ID + User POJO Object**. User Id is the identifier for the user. It is best to pass this information into the fragment using the fragment arguments. If the Android OS destroys your process, this information will be preserved so the id is available the next time your app is restarted.

5. **Single Source of Truth**: It is common for different REST API endpoints to return the same data. For instance, if our backend had another endpoint that returns a list of friends, the same user object could come from two different API endpoints, maybe in different granularity. If the UserRepository were to return the response from the Webservice request as-is, our UIs could potentially show inconsistent data since the data might change on the server side between these requests. This is why in the UserRepository implementation, the web service callback just saves the data into the database. Then, changes to the database will trigger callbacks on active LiveData objects.

In this model, the database serves as the single source of truth, and other parts of the app access it via the repository. Regardless of whether you use a disk cache, we recommend that your repository designate a data source as the single source of truth to the rest of your app.

6. **DRY - Dont Repeat Yourself** - This is the principle that must be implemented while writing the code. It states - please do not repeat the code instead of writing it in the commonplace and use from the multiple places.

7. **Treat Errors as the first class citizen** - Don't postpone handling errors...handle them straight away,