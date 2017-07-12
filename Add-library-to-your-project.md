# Getting started

## Permissions

This library require this permissions in your AndroidManifest.xml:

```xml
<uses-permission android:name="android.permission.INTERNET" />
<!--BuilderBase or BuilderSurfaceModeBase-->
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.CAMERA" />
<!--BuilderFromFileBase-->
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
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
  compile 'com.github.pedroSG94.rtmp-rtsp-stream-client-java:builder:1.0.6'
}

```

If you want check other version you can see all versions in my [jitpack](https://jitpack.io/#pedroSG94/rtmp-rtsp-stream-client-java)

### Manual

Download the project:

`git clone https://github.com/pedroSG94/rtmp-rtsp-stream-client-java.git`

Import modules builder, encoder, rtmp and rtsp to your project.

Delete this lines in all build.gradle module:


```gradle
apply plugin: 'com.github.dcendents.android-maven'
group='com.github.pedroSG94'
```

Add builder module to your build.gradle:

```gradle
dependencies {
  compile project(':builder')
}
```