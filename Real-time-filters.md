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

### 2.0.9+

In this version, the filters was refactored to remove or add filters dinamically without limitations. This produce a better performance in most of cases respect of previous versions.

**You must set numFilters value to 0 or less if you want enable this feature, by default default numFilters is 0.**

Actually, it is working like if you are using a java ArrayList class with the following options:
```java
  /**
   * Replaces the filter at the specified position with the specified filter.
   * You can modify filter's parameters after set it to stream.
   *
   * @param filterPosition filter position
   * @param baseFilterRender filter to set
   */
  void setFilter(int filterPosition, BaseFilterRender baseFilterRender);

  /**
   * Appends the specified filter to the end.
   * You can modify filter's parameters after set it to stream.
   *
   * @param baseFilterRender filter to add
   */
  void addFilter(BaseFilterRender baseFilterRender);

  /**
   * Inserts the specified filter at the specified position.
   * You can modify filter's parameters after set it to stream.
   *
   * @param filterPosition filter position
   * @param baseFilterRender filter to set
   */
  void addFilter(int filterPosition, BaseFilterRender baseFilterRender);

  /**
   * Remove all filters
   */
  void clearFilters();

  /**
   * Remove the filter at the specified position.
   *
   * @param filterPosition position of filter to remove
   */
  void removeFilter(int filterPosition);

  /**
   * @return number of filters
   */
  int filtersCount();

  /**
   * Replace the filter in position 0 or add the filter if list is empty.
   * You can modify filter's parameters after set it to stream.
   *
   * @param baseFilterRender filter to set.
   */
  void setFilter(BaseFilterRender baseFilterRender);
```

### 2.0.8 or less

You can set multiple filters by position:

```java
//Greyscale + basic deformation
rtmpCamera1.getGlInterface().setFilter(0, new GreyScaleFilterRender());
rtmpCamera1.getGlInterface().setFilter(1, new BasicDeformationFilterRender());
```

### Set max number of filters (Required in 2.0.8 or less and Optional in 2.0.9+)

You can select max number of filters in OpenGlView attrs:
```xml
app:numFilters="2"
```
Or modify it by code before create stream object:
```java
ManagerRender.numFilters = 2;
rtmpFromFile = new RtmpFromFile(context, connectChecker, videoDecoderInterface, audioDecoderInterface);
```

## Create your own filter

You can do your own filter if you extend from [BaseFilterRender](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/encoder/src/main/java/com/pedro/encoder/input/gl/render/filters/BaseFilterRender.java) class. I recommend you see [GreyScaleFilterRender](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/encoder/src/main/java/com/pedro/encoder/input/gl/render/filters/GreyScaleFilterRender.java) class that is the most easy filter in the library to know how to work it and create your own filter.
