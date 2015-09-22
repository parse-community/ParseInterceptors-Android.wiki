[Stetho](https://github.com/facebook/stetho)  is an open source library which allows you to debug your app through Chrome Developer tool. With the help of `ParseStethoInterceptor`, it is supper easy to integrate Parse with Stetho. You can follow this tutorial to add `ParseStethoInterceptor` and Stetho to your app.

#### Configure Parse SDK in your app

Check [the website][parse.com] and [getting started][guide] about how to setup Parse.

#### Add ParseInterceotprs dependency to your app

In your app's `build.gradle`, add dependency from maven.

```groovy
dependencies {
    compile 'com.parse:parse-android:1.10.2'
    debugCompile 'com.facebook.stetho:stetho:1.2.0'
    // Check when we publish to maven
    debugCompile 'com.parse:parseinterceptors:0.0.1'
    // If you are using okhttp in your app, make sure you use 2.5.0 or above
    // compile com.squareup.okhttp:okhttp:2.5.0
}
```

#### Initialize Stetho and add ParseStethoInterceptor to Parse

In you app's `Application#oncreate()`, first initialze Stetho, then initialize a `ParseStethoInterceptor` instance and add it to `Parse`. Make sure you add `ParseStethoInterceptor` before you initialize `Parse`.

```java
// The stetho initialization may change if you use different Stetho version
Stetho.initialize(
    Stetho.newInitializerBuilder(this)
        .enableWebKitInspector(Stetho.defaultInspectorModulesProvider(this))
        .build());
Parse.addParseNetworkInterceptor(new ParseStethoInterceptor());
// Interceptor should be added before your initialize Parse
Parse.initialize(this);
```

#### Check results through Chrome debug tool

After Parse SDK sends http requests to Parse server, you can check the http requests and responses information in Chrome debug tool.
In your Chrome browser, browse to 

```
chrome://inspect
```
Click the inspect button under your app, you will see

[[images/ParseStethoInterceptor_ScreenShot.png]]

[parse.com]: https://www.parse.com/products/android
[guide]: https://www.parse.com/docs/android/guide