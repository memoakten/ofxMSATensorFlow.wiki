**Random crashes when running the application**

The precompiled library I'm including is compiled in optimised (Release) mode. If you mismatch the library build mode with the app build mode (i.e. building your app in debug while the library is release) *sometimes* this causes a crash (segmentation fault). The same application might work when you match debug lib to debug app and release lib to release app. This doesn't happen with all operations, just some (I think it's the cc ops, needs more debugging). So if your app is constantly crashing and you're not sure why, check the debug/release settings vs the lib.

If you need a debug lib, follow the [here](https://github.com/memo/ofxMSATensorFlow/wiki/Rebuilding-library-from-scratch-(for-advanced-users)) to build Debug version. Currently I'm not sure how to manage both release and debug libraries simultaneously in the project with the custom of.qbs template we're using. Usually you'd put -ltensorflow under release configuration options and -ltensorflowd under debug configuration options. But I couldn't find that in the way the openframeworks qbs template is setup. Needs investigation.


**X.h #defines**

This isn't really a question but a note. I had to #undef a bunch of special names that were #defined in X.h, such as Success, Status, None, Complex, BadColor etc. They were all #defined as ints and was preventing tensorflow from compiling. I don't know if this has any side effects. 