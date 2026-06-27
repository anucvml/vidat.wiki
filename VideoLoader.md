The `VideoLoader` component obtains the video (either by `input[type="file"]` or given in URL parameter) and it's meta information (height, width, duration, etc.), extracts all frames from the video at specified `fps` and then stores all the cached frames to Pinia.

## V1

### Background

This follows the traditional way of extracting frames from video in Browser.

- [Stack Overflow](https://stackoverflow.com/revisions/32708998/5)

### Steps:

1. Create a `video` element and set the `src` attribute.
2. Handle `onloadeddata` event to get meta information and set `video.currentTime = 0.0` to trigger `seeked`.
3. Handle `onseeked` event
   1. Create or use an existing `canvas` element and draw the current frame from the `video` element onto the `canvas`.
   2. Save the frame to `cachedFrameList` by `canvas.toBlob` method.

### Issues

#### Slow 

This process is REALLY slow, here are some assumptions,

1. Setting `video.currentTime` arbitrarily can be time-consuming. We are using the native `video` element to decode the video, changing the time of the video may trigger re-allocating inside the decoder.
2. The video frame itself is passed through multiple elements. Especially from video to canvas and then store to memory. It well be much better from video directly to memory.

However, at the time when developing the first version of Vidat, there are just no others option for us to choose. To make the user interface a little bit more responsive when change the frame index, we introduce priority queues.

![Priority queue](https://raw.githubusercontent.com/anucvml/vidat/main/doc/img/cache-frames-with-priority-queue.png)

As shown in the figure above, we have a priority queue for instant cache and a backend queue for normal cache.

## V2

### Background

This is inspired by [JavaScript: Extract video frames reliably](https://stackoverflow.com/questions/32699721/javascript-extract-video-frames-reliably).

### Steps

1. Demultiplex the video using MP4Box.js.
2. Decode the video chunks by `WebCodecs.VideoDecoder`.
3. Save decoded frame at given `fps`.

### Issues

#### It slows down the user interface 

Move everthing to a `WebWorker`.

#### The `moov` box is **not** always located at the start of the file

The mp4 file is only a container, it consists of several different boxes. The `moov` box contains all the meta information, tracks, etc. The demultiplexer won't work until the `moov` box is detected. Unfortunately, the `moov` box is normally located at the end of the file, therefore, the caching process needs to wait for a long time (depending on the size of the video) before start. This is extremely wasting time especially when the video server has low bandwidth. 

Inspired by the [implementation of the native `video` element](https://stackoverflow.com/questions/16330575/how-html5-video-handle-video-with-moov-atom-at-the-end), we try to probe the `moov` box from both two sides.

![Probe Moov](https://raw.githubusercontent.com/anucvml/vidat/main/doc/img/probe-moov.svg)

This mechanism is illustrated in the figure above. To obtain a part of the video, the video server needs to support `HTTP Range`. And once the `moov` box is detected, the loader will download all the rest parts. The `probeUnit` is obviously an empirical value, which is `512 * 1024` in our implementation.

#### Unused frames

During frame decoding, all the frames are obtained, but we only save some of them according to the user-specified `fps`. This might lead to some efficiency issue; however, it is fast enough for me to ignore it. Besides that, seeking to noncontinuous time might lead to other performance issues.

#### Compatibility

Some of the features used in Version 2 did not come up until recent years, therefore not all browsers can be benefited from it.

- [Web Worker](https://caniuse.com/webworkers)
- [VideoDecoder](https://caniuse.com/mdn-api_videodecoder)
- [EncodedVideoChunk](https://caniuse.com/mdn-api_encodedvideochunk)
- [OffscreenCanvas](https://caniuse.com/offscreencanvas)

Apart from that, due to `MP4Box.js` is used to demux the video, V2 only supports what `MP4Box.js` supports (i.e. mp4 files **only**, with h264/h265/vp8/vp9/etc. codecs). You may need to refer their [repo](https://github.com/gpac/mp4box.js) for more details.

## V3

### Background

V3 keeps the same idea as V2 — demux with a library, decode with `WebCodecs` — but replaces `MP4Box.js` with [`Mediabunny`](https://github.com/Vanilagy/mediabunny), a modern, actively maintained, zero-dependency media toolkit built specifically around the WebCodecs API. It also changes the caching model: instead of pre-extracting *every* frame up front, V3 decodes frames **on demand by timestamp** and keeps a bounded cache. This removes the two biggest pain points of V1/V2 — slow/blocking full extraction and unbounded memory — while supporting far more container formats.

Everything runs inside a `WebWorker`, and decoded frames are transferred back to the main thread as zero-copy `ImageBitmap`s.

### Steps

1. Open the video with Mediabunny's `Input`:
   - local files (`input[type="file"]`) are read with `BlobSource`;
   - remote URLs are read with `UrlSource`, which uses ranged / on-demand requests when the server supports `HTTP Range`.
2. Get the primary video track and its meta information (`getDisplayWidth`/`getDisplayHeight`, `computeDuration`, `getFirstTimestamp`, and `computePacketStats` for the average frame rate).
3. Probe `track.canDecode()`. If the current browser cannot decode the codec, fail fast with a clear message (instead of silently hanging).
4. Create a `VideoSampleSink`. To get the frame at index `i`, request the sample at timestamp `firstTimestamp + i / fps`; the sink internally seeks to the nearest keyframe and decodes forward. The decoded `VideoSample` is turned into an `ImageBitmap` and stored in `cachedFrameList`.

### Notes

#### On-demand decoding & bounded cache

Frames are only decoded when they are needed (the two on-screen frames, and keyframes during export). Decoded frames are kept in a small **LRU** cache rather than the whole video, so memory stays bounded and long videos no longer block on a full up-front extraction. There is no separate priority/backend queue anymore — "request the frame you need" replaces it.

#### Variable frame rate (VFR)

Because frames are retrieved **by timestamp** on a fixed `fps` resampling grid (`time = firstTimestamp + index / fps`) rather than by counting decoded frames, V3 maps frame indices to the correct moments even for variable-frame-rate videos. The `firstTimestamp` offset also handles streams whose first presentation timestamp is not zero.

#### No `moov` probing needed

The two-sided `moov` probing hack from V2 is gone. `UrlSource` performs ranged reads through Mediabunny directly, so a `moov` box at the end of the file no longer forces a long wait (as long as the server supports `HTTP Range`; otherwise the browser simply fetches more of the file).

#### Container support

V3 can demux many more containers than V2 — MP4/`ISOBMFF`, MOV, MKV/Matroska, WebM and MPEG-TS, among others. See the Mediabunny [supported formats](https://mediabunny.dev/guide/supported-formats-and-codecs) for the full list.

#### Compatibility

V3 relies on the same modern APIs as V2 (`WebWorker`, `VideoDecoder`, `EncodedVideoChunk`, `OffscreenCanvas`) and, just like V2, the **codec** must be decodable by the current browser's WebCodecs implementation. For example, AV1 on Safari requires a hardware decoder, and HEVC support is limited outside Apple platforms. When a codec is not decodable, `auto` falls back to the next loader and, if all fail, reports a clear error.