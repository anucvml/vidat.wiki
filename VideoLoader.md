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
