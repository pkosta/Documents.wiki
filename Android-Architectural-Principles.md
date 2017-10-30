30-Oct-2017

1. **Separation of concerns**: The most important thing you should focus on is the **separation of concerns** in your app. It is a common mistake to write all your code in an Activity or a Fragment. Any code that does not handle a UI or operating system interaction should not be in these classes. Keeping them as lean as possible will allow you to avoid many lifecycle related problems. Don't forget that you don't own those classes, they are just glue classes that embody the contract between the OS and your app. The Android OS may destroy them at any time based on user interactions or other factors like low memory. It is best to minimize your dependency on them to provide a solid user experience.

2. **Drive your UI from a Model**: The second important principle is that you should drive your UI from a model, preferably a persistent model. Persistence is ideal for two reasons: your users won't lose data if OS destroys your app to free up resources and your app will continue to work even when a network connection is flaky or not connected.

3. Data models are different than the POJO object...Data Model is responsible to drive the UI. and POJO is holding the data. 

4. **Data models = User ID + User POJO Object**. User Id is the identifier for the user. It is best to pass this information into the fragment using the fragment arguments. If the Android OS destroys your process, this information will be preserved so the id is available the next time your app is restarted.

5. In new architecture component, the data model is nothing but the new **ViewModel**. A **ViewModel **provides the data for a specific UI component, such as a fragment or activity, and handles the communication with the business part of data handling, such as calling other components to load the data or forwarding user modifications. The ViewModel does not know about the View and is not affected by configuration changes such as recreating an activity due to rotation.

public class UserProfileViewModel extends ViewModel {

    private String userId;
    private User user;

    public void init(String userId) {
        this.userId = userId;
    }
    public User getUser() {
        return user;
    }
}

6. Now, we have these three code modules (activity/fragment + view model + layout), how do we connect them? After all, when the ViewModel's user field is set, we need a way to inform the UI. This is where the LiveData class comes in.

**LiveData is Lifecycle Aware** and therefore we dont need to explicitly stop observing the data.

public class UserProfileViewModel extends ViewModel {
    ...
    private User user;
    private LiveData<User> user;
    public LiveData<User> getUser() {
        return user;
    }
}

7. We also didn't do anything special to handle configuration changes (for example, user rotating the screen). The ViewModel is automatically restored when the configuration changes, so as soon as the new fragment comes to life, it will receive the same instance of ViewModel and the callback will be called instantly with the current data. This is the reason why ViewModels should not reference Views directly; they can outlive the View's lifecycle.