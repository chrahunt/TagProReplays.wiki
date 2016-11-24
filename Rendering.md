The rendering process consists of:

1. Recreate the state of the game as indicated in the raw replay data on a canvas.
2. Extract the canvas content as a webp image.
3. Use [Whammy](https://github.com/antimatter15/whammy) to create webm files from the webp images for each frame.

The majority of the time spend rendering is spent in the extraction of the canvas data to webp.

The current implementation renders a few frames, waits, renders a few frames, waits, and continues like this until all queued replays are rendered. This gives the background page an opportunity to respond to any requests that come in. Because most requests are for IndexedDB data or action and IndexedDB queries execute asynchronously, the render manager (which manages the rendering tasks) may be paused and resumed.

# Problem

Rendering is slow, even if it is less inconvenient now that it doesn't lock the whole extension up. There are a few possible ways to improve performance.

Web Workers may be useful, but [don't have access to canvas](http://www.2ality.com/2012/11/canvas-in-workers.html) since they cannot access the DON, so the frames can't be generated in the workers directly. It may be possible to use a non-DOM canvas implementation like [node-canvas](https://github.com/Automattic/node-canvas) within a web worker. Another capability like Firefox's recent [OffScreenCanvas](https://developer.mozilla.org/en-US/docs/Web/API/OffscreenCanvas) implementation may also be helpful, but there's no Chrome support at this point (see [here](https://www.chromestatus.com/feature/5424182347169792) for support updates and link to launch bug).

No matter what, it can be helpful when passing large amounts of data between the main page and a web worker to [transfer ownership](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Using_web_workers#Passing_data_by_transferring_ownership_(transferable_objects)) of the object. This removes the need to make a [structured clone](https://developer.mozilla.org/en-US/docs/Web/Guide/API/DOM/The_structured_clone_algorithm) of the data every time something is passed back and forth. We can see an example [here](http://updates.html5rocks.com/2011/12/Transferable-Objects-Lightning-Fast) showing some performance possibilities.

Extracting the raw image data from the canvas seems promising when compared with webp extraction [here](https://jsperf.com/canvas-todataurl-imagetype-performance/37). 50x faster. These could be shuffled to a web worker, converted to webp, and shuffled back. On the web worker side, it may be possible to initialize the passed data as [ImageData](https://developer.mozilla.org/en-US/docs/Web/API/ImageData/ImageData) which seems to be the format used within Chrome itself for the image conversion, but only the canvas seems to implement a native ImageData -> webp conversion. A project like [webpjs](http://webpjs.appspot.com/) could be used to do the conversion solely in JS.

[Here](http://stackoverflow.com/questions/8776751/web-worker-dealing-with-imagedata-working-with-firefox-but-not-chrome) is some information on passing ImageData to web workers.

The other issue is compilation of the image. If we want to stick with webm format then that still needs to be constructed from webp.

[videoconverter.js](http://bgrins.github.io/videoconverter.js/demo/) (FFmpeg ported to JS) may be helpful, at least it has the ability to convert between several file types.

There are [several](http://blogs.msdn.com/b/eternalcoding/archive/2012/09/20/using-web-workers-to-improve-performance-of-image-manipulation.aspx) [examples](http://www.smartjava.org/content/partial-image-manipulation-canvas-and-webworkers) online of doing image manipulation in web workers.

NPAPI has been deprecated/removed, but [Native Client](https://developer.chrome.com/native-client/overview) is one possible place to explore options for doing conversion. The discussion [here](https://groups.google.com/forum/#!topic/native-client-discuss/jYL5klUoNUw) looks at the possibility of using FFmpeg within NaCl.