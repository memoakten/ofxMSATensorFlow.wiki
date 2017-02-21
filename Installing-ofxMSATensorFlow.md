## 1. Download ofxMSATensorFlow source
* clone the repo from https://github.com/memo/ofxMSATensorFlow
* or download as zip from https://github.com/memo/ofxMSATensorFlow/archive/master.zip

Like most openframeworks addons, ideally place the source in *[your_openframeworks_folder] / addons / ofxMSATensorFlow*


##2. Download binaries for the examples
The source that you just downloaded above doesn't include any binaries (they're too big for a github repo). So for any examples that you'd like to try, download the associated example-XXX-data.tar.gz files from https://github.com/memo/ofxMSATensorFlow/releases

Extract the zips and copy the files to their corresponding folders.

e.g. from *example-mnist-data.tar.gz / data* to *ofxMSATensorFlow / example-mnist / bin / data*


##3. Download pre-compiled tensorflow library
Download the pre-compiled ofxMSATensorFlow_lib_XXX library for your system/platform from https://github.com/memo/ofxMSATensorFlow/releases

Extract this zip and copy the *libtensorflow_cc.so* file to *ofxMSATensorFlow / libs / tensorflow / [linux64 or osx] / libtensorflow_cc.so*

Note, to use the GPU, you need the relevant library (with GPU in its name) and make sure to have the appropriate versions of CUDA and cuDNN installed. 


##4. Set library search path
Note that the *libtensorflow_cc.so* file is a *shared* library, not a *static* library (as is the convention with openframeworks addons). So when running an application that uses ofxMSATensorFlow, the operating system will need access to the *libtensorflow_cc.so* file, and will need to know where to find it. So you have two options:

* If you already have a library folder that you use for common shared libraries (and is in your library search path), copy the *libtensorflow_cc.so* file in there. (Remember to reload the list. E.g. with *sudo ldconfig*)
* Otherwise add *ofxMSATensorFlow / libs / tensorflow / [linux64 or osx]* to your library search path. Instructions to do this on linux can be found at http://blog.andrewbeacock.com/2007/10/how-to-add-shared-libraries-to-linuxs.html , instructions for osx at https://developer.apple.com/library/content/documentation/DeveloperTools/Conceptual/DynamicLibraries/100-Articles/UsingDynamicLibraries.html#//apple_ref/doc/uid/TP40002182-SW10 )



Note that if you are distributing your ofxMSATensorFlow application to another computer, you will also need to distribute the *libtensorflow_cc.so* file, and repeat this step on that computer.