## CrashHandler
```kotlin
// Call this in your application's onCreate
CrashHandler.getInstance().install(context)
```
Once your app crashed, it will save crash info at /Android/data/<_your application id_>/cache/crash/yyyy-MM-dd HH:mm:ss.crash

## Intents
Some of quick system actions. [See detail](https://github.com/boybeak/Starter/blob/master/starter/src/main/java/com/github/boybeak/starter/Intents.java)

## SafeHandler
A memory safety Handler class. 

## Router
```kotlin
Router.with(view)
      .withBoolean("key", value)
      .goTo(PermissionActivity::class.java)
```
Quick for start activity.

## Memory
Get Memory usage info helper class.