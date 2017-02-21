*This has been tested on Linux (Ubuntu 16.04) only, but should work on other *nix and OSX too. Apparently Bazel on Windows is currently experimental.*

##1. Get the tensorflow source
Follow instructions at https://www.tensorflow.org/install/install_sources and do everything until the build command. i.e.:

1. install dependencies (including Bazel)
1. clone tensorflow repo
1. [OPTIONAL] checkout a specific tensorflow src branch (e.g. r1.0)
1. [OPTIONAL] setup GPU stuff (CUDA, cuDNN)
1. run configure

##2. Build the *libtensorflow_cc.so* library
You do not need to build or install the pip package (unless you want to for some reason).
Instead, build the libtensorflow_cc target:

>     # for CPU only optimised (release) lib
>     bazel build --config=opt //tensorflow:libtensorflow_cc.so

>     # for GPU optimised (release) lib (make sure you've followed CUDA/cuDNN setup instructions and run configure accordingly)
>     bazel build --config=opt --config=cuda //tensorflow:libtensorflow_cc.so

>     # for debug lib
>     bazel build //tensorflow:libtensorflow_cc.so

This will build a *libtensorflow_cc.so* file in *[your_tensorflow_src_path]/bazel-bin/tensorflow*

##3. Headers

##4. Copy library and set search path
Copy the *libtensorflow.so* to the relevant folders and update library search path (same step as in [Getting Started](https://github.com/memo/ofxMSATensorFlow/wiki/Getting-started))