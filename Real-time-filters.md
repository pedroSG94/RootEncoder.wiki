This library support OpenGL real time filters. By default you can choose between 36 different filters:

https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/tree/master/encoder/src/main/java/com/pedro/encoder/input/gl/render/filters

If you want use this feature you need use the following constructors:
- Camera1Base: [OpenglView](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L88), [Context](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L111).
- Camera2Base: [OpenglView](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera2Base.java#L87), [Context (useOpengl = true)](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera2Base.java#L107).
- DisplayBase: [Context (useOpengl = true)](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/DisplayBase.java#L61).
- FromFileBase: [Context](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/FromFileBase.java#L78).

If you want add a filter to stream you only need use setFilter method. Example set gray scale filter:

```java
rtmpCamera1.getGlInterface().setFilter(new GreyScaleFilterRender());
```
## Multiple filters

You can use multiple filters at time. In this case you should select max number of filters in OpenGlView attrs:

```xml
app:numFilters="2"
```
Or modify it by code before create stream object:
```java
ManagerRender.numFilters = 2;
rtmpFromFile = new RtmpFromFile(context, connectChecker, videoDecoderInterface, audioDecoderInterface);
```

Now, you can set multiple filters by position:

```java
//Greyscale + basic deformation
rtmpCamera1.getGlInterface().setFilter(0, new GreyScaleFilterRender());
rtmpCamera1.getGlInterface().setFilter(1, new BasicDeformationFilterRender());
```

## Create your filter

You can do your own filter if you extend from [BaseFilterRender](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/encoder/src/main/java/com/pedro/encoder/input/gl/render/filters/BaseFilterRender.java) class. I recommend you see [GreyScaleFilterRender](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/encoder/src/main/java/com/pedro/encoder/input/gl/render/filters/GreyScaleFilterRender.java) class that is the most easy filter in the library to know how to work it and create your own filter.
