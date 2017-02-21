*This has been tested on Linux (Ubuntu 16.04) only, but should work on other *nix and OSX too. Apparently Bazel on Windows is currently experimental.*

# 1. Get the tensorflow source
Follow instructions at https://www.tensorflow.org/install/install_sources and do everything until the build command. i.e.:

1. install dependencies (including Bazel)
1. clone tensorflow repo
1. [OPTIONAL] checkout a specific tensorflow src branch (e.g. r1.0)
1. [OPTIONAL] setup GPU stuff (CUDA, cuDNN)
1. run configure

# 2. Build the library
You do not need to build or install the pip package (unless you want to for some reason).
Instead, build the libtensorflow_cc target:

>     # for CPU only optimised (release) lib
>     bazel build --config=opt //tensorflow:libtensorflow_cc.so

>     # for GPU optimised (release) lib (make sure you've followed CUDA/cuDNN setup instructions and run configure accordingly)
>     bazel build --config=opt --config=cuda //tensorflow:libtensorflow_cc.so

>     # for debug lib
>     bazel build //tensorflow:libtensorflow_cc.so

This will build a *libtensorflow_cc.so* file in *[your_tensorflow_src_path]/bazel-bin/tensorflow*


##3. Set library search path
Copy the *libtensorflow_cc.so* file --> *ofxMSATensorFlow / libs / tensorflow / [linux64 or osx] / libtensorflow_cc.so*

Note that the *libtensorflow_cc.so* file is a *shared* library, not a *static* library (as is the convention with openframeworks addons, making executables self-contained, and much easier to distribute). So when running an application that uses ofxMSATensorFlow, the operating system will need access to the *libtensorflow_cc.so* file, and will need to know where to find it. So you have two options:

* If you already have a library folder that you use for common shared libraries (and is in your library search path), copy the *libtensorflow_cc.so* file in there. (Remember to reload the list. E.g. *sudo ldconfig* on linux)
* Otherwise add *ofxMSATensorFlow / libs / tensorflow / [linux64 or osx]* to your library search path. Instructions to do this on linux can be found at http://blog.andrewbeacock.com/2007/10/how-to-add-shared-libraries-to-linuxs.html , instructions for osx at https://developer.apple.com/library/content/documentation/DeveloperTools/Conceptual/DynamicLibraries/100-Articles/UsingDynamicLibraries.html#//apple_ref/doc/uid/TP40002182-SW10 )

Note that if you are distributing your ofxMSATensorFlow application to another computer, you will also need to distribute the *libtensorflow_cc.so* file, and repeat this step on that computer.

#4. Headers