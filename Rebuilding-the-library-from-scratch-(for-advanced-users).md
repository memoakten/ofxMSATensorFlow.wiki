1. Install tensorflow from source
Follow instructions at https://www.tensorflow.org/install/install_sources
Do everything until the build command (i.e. clone tensorflow repo, install dependencies and Bazel, configure).
You do not need to build or install the pip package (unless you want to for some reason).
Instead, build the libtensorflow_cc target

    # for CPU only optimised (release) lib
    bazel build -c opt //tensorflow:libtensorflow_cc.so

    # for GPU optimised (release) lib
    # Make sure you've followed the CUDA + cuDNN setup instructions and run ./configure accordingly
    bazel build -c opt --config=cuda //tensorflow:libtensorflow_cc.so

    # for debug lib
    bazel build //tensorflow:libtensorflow_cc.so
