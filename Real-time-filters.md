This library support OpenGL real time filters. By default you can choose between 30 different filters:

https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/tree/master/encoder/src/main/java/com/pedro/encoder/input/gl/render/filters

If you want use this feature you need use [OpenGlView](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/view/OpenGlView.java) in your stream constructor.

If you want add a filter to stream you only need use setFilter method available in [Camera1Base](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L589) and [Camera2Base](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera2Base.java#L551). Example set gray scale filter:

```java
rtmpCamera1.getGlInterface().setFilter(new GreyScaleFilterRender());
```

Also you can do your own filter if you extend of [BaseFilterRender](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/encoder/src/main/java/com/pedro/encoder/input/gl/render/filters/BaseFilterRender.java) class. I recommend you see [GreyScaleFilterRender](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/encoder/src/main/java/com/pedro/encoder/input/gl/render/filters/GreyScaleFilterRender.java) class that is the most easy filter in the library to know how to work it and create your own filter.
