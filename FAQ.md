### We are having an issue when we first boot the app (i.e, once a user has just started the app). On the next boots, it starts correctly.
<details>
  <summary>An error occurred because the SDK was not initialized in the Application class</summary>

It seems that the initialization takes place in the activity, and the activity cannot receive the application object.
<p>Try to initialize the SDK in the Application class. 

``` java
  
public class App extends MultiDexApplication {
    private static final String ORGANIZATION = //your secret;
    private static final int APP_ID = //your id;
    private static final String SECRET = //your secret;

    @Override
    public void onCreate() {
        super.onCreate();

        HelpCrunch.initialize(
                this,
                ORGANIZATION,
                APP_ID,
                SECRET
        );
    }
}
```
It should work according to all the laws of the universe.   
</details>

### The size of the SDK is too large. I noticed that the emoji font file takes up a lot. How can I remove it?
<details>
  <summary>Just exclude this library from dependencies</summary>

```Groovy
implementation ('com.helpcrunch:chat-sdk:3.x.x'){
    exclude group: "androidx.emoji", module: "emoji-bundled"
}
```
</details>