부트페이 서비스를 안드로이드에서 사용하기 위해서 반드시 구현해야 하는 기본 설정입니다. 안드로이드 스튜디오에서 개발한다는 것을 전제로 하였습니다.

## manifests.xml
```xml
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
```

## build.gradle (Project: project name)
```gradle
allprojects {
    repositories {
        maven { url "https://jitpack.io" }
    }
}
```

## build.gradle (Module: module name)
```gradle
dependencies {
    implementation 'com.github.bootpay:client_android_java:1.0.9'
}
```