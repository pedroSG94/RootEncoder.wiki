# Getting started

## Permissions

This library require this permissions in your AndroidManifest.xml:

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<!--some devices need it-->
<uses-feature android:name="android.hardware.camera" />
<uses-feature android:name="android.hardware.camera2.full" />
<uses-feature android:name="android.hardware.camera2.autofocus" />
```

Remember that you need get runtime permissions in Android API 23+.

## Compile

### Gradle

Add this to your build.gradle:


```gradle
allprojects {
  repositories {
    maven { url 'https://jitpack.io' }
  }
}
dependencies {
  implementation 'com.github.pedroSG94.rtmp-rtsp-stream-client-java:rtplibrary:1.6.3'
}

```

If you want check other version you can see all versions in my [jitpack](https://jitpack.io/#pedroSG94/rtmp-rtsp-stream-client-java)

### Manual

Download the project:

`git clone https://github.com/pedroSG94/rtmp-rtsp-stream-client-java.git`

Import modules rtplibrary, encoder, rtmp and rtsp to your project (In Android Studio you can find import module option in File -> New -> Import Module...).

Delete this lines in all build.gradle module:


```gradle
apply plugin: 'com.github.dcendents.android-maven'
group='com.github.pedroSG94'
```

Add rtplibrary module to your build.gradle:

```gradle
dependencies {
  implementation project(':rtplibrary')
}
```