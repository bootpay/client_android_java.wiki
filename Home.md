# Configuration

## Android Studio
### build.gradle (Project: project name)
```gradle
allprojects {
    repositories {
        jcenter()
        maven { url "https://jitpack.io" }
    }
}
```

### build.gradle (Module: module name)
```gradle
dependencies {
    compile 'com.github.bootpay:client_android_java:1.0.2'
}
```

### manifests.xml
```xml
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
```