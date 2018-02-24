The rendering process currently takes the following steps:

1. Recreate the state of the game as indicated in the raw replay data on a canvas.
2. Extract the canvas content as a webp image.
3. Use [Whammy](https://github.com/antimatter15/whammy) to create webm files from the webp images for each frame.

The current implementation:

1. renders several frames
2. reports progress
3. very small delay
4. repeat until replay is rendered

# Problems

1. Rendering is very slow (it can take a few minutes for even a 30s replay at 1280x800 resolution and 60FPS)
2. While replays are being rendered the whole extension is locked up. If the menu is refreshed then the current rendered replay needs to be finished before the background page responds.
3. The finished webm file is huge.

# Causes

1. Profiling shows that the majority of the time rendering is spent in the extraction of the canvas data to webp.
2. To prevent locking up the menu the rendering process is delegated to the background page. The canvas extraction takes place in the main thread of the background page which is also responsible for responding to replay info requests.
3. The webp extraction and Whammy compilation treats every frame as a key frame. We have no inter-frame compression. The resolution of replays is also usually very large compared to what I've seen mentioned elsewhere.

# Solutions

## Rendering performance

1. Parallelize the generation of frames.
2. Generate individual frames faster.

The current rendering process is extremely parallelizable. The generation of each frame (both the rendering to the canvas and the extraction only depend on the current frame). Web Workers currently [do not have access to Canvas](http://www.2ality.com/2012/11/canvas-in-workers.html) so the frames can't be generated in the workers directly. It may be possible to use a non-DOM canvas implementation like [node-canvas](https://github.com/Automattic/node-canvas) within a web worker or [OffScreenCanvas](https://developer.mozilla.org/en-US/docs/Web/API/OffscreenCanvas) when it is available (see [here](https://www.chromestatus.com/feature/5424182347169792) for support updates and link to launch bug).

Individual frames can be generated faster by targeting something other than webp. Extracting the raw image data from the canvas seems promising when compared with webp extraction [here](https://jsperf.com/canvas-todataurl-imagetype-performance/37). 50x faster. These could be shuffled to a web worker, converted to webp, and shuffled back. On the web worker side, it may be possible to initialize the passed data as [ImageData](https://developer.mozilla.org/en-US/docs/Web/API/ImageData/ImageData) which seems to be the format used within Chrome itself for the image conversion, but only the canvas seems to implement a native ImageData -> webp conversion. A project like [webpjs](http://webpjs.appspot.com/) could be used to do the conversion solely in JS. Alternatively a module in asm or WebAssembly could be used to the same effect. NPAPI has been deprecated/removed, but [Native Client](https://developer.chrome.com/native-client/overview) is one possible place to explore options for doing conversion. The discussion [here](https://groups.google.com/forum/#!topic/native-client-discuss/jYL5klUoNUw) looks at the possibility of using FFmpeg within NaCl. There are [several](http://blogs.msdn.com/b/eternalcoding/archive/2012/09/20/using-web-workers-to-improve-performance-of-image-manipulation.aspx) [examples](http://www.smartjava.org/content/partial-image-manipulation-canvas-and-webworkers) online of doing image manipulation in web workers.

[Here](http://stackoverflow.com/questions/8776751/web-worker-dealing-with-imagedata-working-with-firefox-but-not-chrome) is some information on passing ImageData to web workers.

No matter what, it can be helpful when passing large amounts of data between the main page and a web worker to [transfer ownership](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Using_web_workers#Passing_data_by_transferring_ownership_(transferable_objects)) of the object. This removes the need to make a [structured clone](https://developer.mozilla.org/en-US/docs/Web/Guide/API/DOM/The_structured_clone_algorithm) of the data every time something is passed back and forth. We can see an example [here](http://updates.html5rocks.com/2011/12/Transferable-Objects-Lightning-Fast) showing some performance possibilities.

The other issue is compilation of the image. If we want to stick with webm format then that still needs to be constructed from webp.

[videoconverter.js](http://bgrins.github.io/videoconverter.js/demo/) (FFmpeg ported to JS) may be helpful, at least it has the ability to convert between several file types.

Another possibility is the [MediaRecorder API](https://developer.mozilla.org/en-US/docs/Web/API/MediaRecorder) which can generate a webm/mp4 directly from canvas. Current difficulties include:

1. MediaRecorder does not work on canvas on a non-visible page. (source?)
2. MediaRecorder/track does not seem to be able to take a specific time per frame if we already know it (which we do), so the output is going to be dependent on either the input fps or the live rendering of the replay to canvas. Maybe the solution [here](https://stackoverflow.com/questions/44156528/canvas-doesnt-repaint-when-tab-inactive-backgrounded-for-recording-webgl/44172801#44172801) can be adapted to provide the frames at the correct times.
3. When recording the in-page-previewer with MediaRecorder, playback was slowed and the rendered file was also slow.

There are also a few issues with MediaRecorder in Chrome: [can't capture on hidden elements](https://bugs.chromium.org/p/chromium/issues/detail?id=653548#) and [can't capture on backgrounded tabs](https://bugs.chromium.org/p/chromium/issues/detail?id=639105). Some testing is needed to see if the second case also applies to background pages associated with extensions.