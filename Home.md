# Welcome to the rtmp-rtsp-stream-client-java wiki!


## What is rtmp-rtsp-stream-client-java?

rtmp-rtsp-stream-client-java is a Android library for stream audio and video to a media server in RTMP or RTSP protocols.

## How does this work?

This library get audio and video data, encode it in AAC and H264 respectively and send it to rtsp or rtmp module to stream.

In rtsp module create a RTP packets of video and audio and send to server. In rtmp module create a RTP packets of video and audio, encapsulate it in flv packets and send to server.

This library use [MediaCodec](https://developer.android.com/reference/android/media/MediaCodec.html) Android class to do hardware encoding.

### What is the different in the 3 builders base?

The different of this builders is the form that you get audio and video data to encode.

**Stable:**
* BuilderBase (API 16+): Get audio data from microphone in PCM buffer and from [camera API1](https://developer.android.com/guide/topics/media/camera.html) in NV21 frames. 

* BuilderFromFileBase (API 18+): Get audio data from a file decoding it in PCM data and render video decoded data in a MediaCodec inputsurface. Only video is working.

* BuilderSurfaceModeBase (API 21+): Get audio data from microphone in PCM buffer and from [camera API2](https://developer.android.com/reference/android/hardware/camera2/package-summary.html) rendering a MediaCodec inputsurface. This builder can be executed in background mode if you use a context in the constructor instead of a surfaceview.

* BuilderDisplatBase (API 21+): Get audio data from microphone in PCM buffer and video data from device display with [MediaProjection](https://developer.android.com/reference/android/media/projection/MediaProjection.html) android class rendering a mediacodec inputsurface. This builder can be executed in background.