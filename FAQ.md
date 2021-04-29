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
                ORGANIZATION,
                APP_ID,
                SECRET
        );
    }
}
```
It should work according to all the laws of the universe.   
</details>

### App doesn't compile when using Okhttp v4
<details>
  <summary>Use OkHttp version strictly 3.12.13</summary>

```Groovy
implementation("com.squareup.okhttp3:okhttp") {
    version {
        strictly '3.12.13'
    }
}
implementation("com.squareup.okhttp3:logging-interceptor") {
    version {
        strictly '3.12.13'
    }
}
```
</details>

### Files and images are not loading
<details>
  <summary>You need to add our CDN service to your `network-security-config` file</summary>

```XML
<domain-config cleartextTrafficPermitted="true">
    <domain includeSubdomains="true">ucarecdn.com</domain>
</domain-config>
```
</details>