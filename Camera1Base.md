# Camera1Base

With [Camera1Base](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java) ([RtmpCamera1](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/rtmp/RtmpCamera1.java) and [RtspCamera1](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/rtsp/RtspCamera1.java)) you can use the following methods:

## Commons (with RtmpCamera1 and RtspCamera1):

### setCustomAudioEffect
Set an audio effect modifying microphone's PCM buffer

**Methods:**
- [CustomAudioEffect customAudioEffect](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L117)

### setFpsListener

Callback to get fps while record or stream. Set null to disable.

**Methods:**
- [FpsListener.Callback callback](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L124)

### enableFaceDetection

Experimental. Enable face detection returning faces detected in the callback.

**Methods:**
- [Camera1ApiManager.FaceDetectorCallback faceDetectorCallback](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L131)

### disableFaceDetection

Experimental. Disable face detection

**Methods:**
- [No params](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L138)

### isFrontCamera

Check if you are using front camera. True if front camera, false if back camera.

**Methods:**
- [No Params](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L149)

### enableLantern

Enable lantern.

**Methods:**
- [No params](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L153)

### disableLantern

Disable lantern

**Methods:**
- [No params](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L157)

### isLanternEnabled

Check if you are using front camera. True if front camera, false if back camera.

**Methods:**
- [No params](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L161)

### setAuthorization
Authentication with server. Call this methods before startStream.
**Methods:**
[String user, String password](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L171)

### prepareVideo

Call this method before use startStream. Configure your video  parameters. NOTE: Rotation with encoder is silence ignored in some devices.

**Methods:**
- [int width, int height, int fps, int bitrate, boolean hardwareRotation,
      int iFrameInterval, int rotation, int avcProfile, int avcProfileLevel](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L190)
- [int width, int height, int fps, int bitrate, boolean hardwareRotation,                               int iFrameInterval, int rotation](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L205)
- [int width, int height, int fps, int bitrate, boolean hardwareRotation,       int rotation](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L211)
- [No params](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L245)
### prepareAudio

Call this method before use startStream. Configure your audio parameters

**Methods:**
- [int bitrate, int sampleRate, boolean isStereo, boolean echoCanceler,
      boolean noiseSuppressor](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L230)
- [No params](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L256)

### setForce

Force use audio and video software, hardware or first compatible found encoder

**Methods:**
- [CodecUtil.Force forceVideo, CodecUtil.Force forceAudio](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L264)

### startRecord

Start record a video. Should be called after prepareVideo and prepareAudio

**Methods:**
- [final String path, RecordController.Listener listener](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L276)
- [final String path](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L287)
### stopRecord

Stop record MP4 video started with startRecord. If you don't call it file will be unreadable

**Methods:**
- [No params](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L295)

### replaceView

Replace glInterface used on fly. Ignored if you use SurfaceView or TextureView

**Methods:**
- [Context context](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L301)
- [OpenGlView openGlView](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L308)
- [LightOpenGlView lightOpenGlView](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L313)

### startPreview
Start camera preview. Ignored, if stream or preview is started. 

**Methods:**
- [CameraHelper.Facing cameraFacing, int width, int height, int rotation](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L360)
- [CameraHelper.Facing cameraFacing, int width, int height](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L383)
- [CameraHelper.Facing cameraFacing](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L387)
- [int width, int height](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L391)
- [No params](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L395)

### stopPreview

Stop camera preview. Ignored if streaming or already stopped. You need call it after stopStream to release camera properly if you will close activity.

**Methods:**
- [No params](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L404)

### setPreviewOrientation

Change preview orientation can be called while stream. Could be 90, 180, 270 or 0.

**Methods:**
- [int orientation](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L426)

### setZoom

Set zoomIn or zoomOut to camera. Expected to get event.getPointerCount() > 1

**Methods:**
- [MotionEvent event](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L435)

### startStream

Need be called after prepareVideo or/and prepareAudio. This method override resolution of startPreview to resolution seated in prepareVideo. If you never startPreview this method startPreview for you to resolution seated in prepareVideo

**Methods:**
- [String url](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L451)

### stopStream

Stop stream started with startStream

**Methods:**
- [No params](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L514)

### reTry

Try reconnect to server as many times as indicated in setReTries method.

**Methods:**
- [long delay, String reason](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L534)

### setReTries

Set number of reTry to do.

**Methods:**
- [int reTries](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L557)

### getResolutionsBack

Return valid camera back resolutions.

**Methods:**
- [No params](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L587)

### getResolutionsFront

Return valid camera back resolutions.

**Methods:**
- [No params](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L596)

### disableAudio

Mute microphone, can be called before, while and after stream

**Methods:**
- [No params](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L603)

### enableAudio

Enable a muted microphone, can be called before, while and after stream

**Methods:**
- [No params](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L610)

### isAudioMuted

Get mute state of microphone

**Methods:**
- [No params](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L619)

### getBitrate

Get video bitrate setted

**Methods:**
- [No params](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L632)

### getResolutionValue

Get resolution value (width x height)

**Methods:**
- [No params](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L636)

### getStreamWidth

Get stream width resolution

**Methods:**
- [No params](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L640)

### getStreamHeight

Get stream height resolution

**Methods:**
- [No params](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L644)

### switchCamera

Switch camera used. Can be called on preview or while stream, ignored with preview off. CameraOpenException If the other camera doesn't support same resolution.

**Methods:**
- [No params](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L653)

### getGlInterface

Get GlInterface if you are using OpenGlVIew or LightOpenGlView

**Methods:**
- [No params](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L659)

### setVideoBitrateOnFly

Set video bitrate in kb while stream

**Methods:**
- [int bitrate](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L673)

### setLimitFPSOnFly

Set limit FPS while stream. This will be override when you call to prepareVideo method. This could produce a change in iFrameInterval

**Methods:**
- [int fps](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L683)

### isStreaming

Check if streaming

**Methods:**
- [No params](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L692)

### isOnPreview

Check if preview is enabled

**Methods:**
- [No params](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L701)

### isRecording

Check if recording

**Methods:**
- [No params](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L710)

### pauseRecord

Pause video record

**Methods:**
- [No params](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L714)

### resumeRecord

Resume a paused video record

**Methods:**
- [No params](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L718)

### getRecordStatus

Get record status. STARTED, STOPPED, RECORDING, PAUSED, RESUMED

**Methods:**
- [No params](https://github.com/pedroSG94/rtmp-rtsp-stream-client-java/blob/master/rtplibrary/src/main/java/com/pedro/rtplibrary/base/Camera1Base.java#L722)