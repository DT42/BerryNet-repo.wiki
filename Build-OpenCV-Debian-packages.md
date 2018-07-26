# Build binary packages from source package

Verified tag: `debian/3.2.0+dfsg-4`

1. Download source code w/ Debianization: https://packages.debian.org/source/sid/opencv

    ```
    $ git clone https://salsa.debian.org/science-team/opencv.git
    ```

1. Update default `CMAKE_FLAGS` in `debian/rules` as you want
1. Bump Debian changelog

    ```
    $ dch -i
    ```

1. (optional) Prepare building environment

    ```
    $ sudo apt install dh-autoreconf=<matched-version>
    $ sudo apt install debhelper=<matched-version>
    $ sudo apt-get build-dep opencv
    $ sudo apt install \
        doxygen \
        libavresample-dev \
        libgdal-dev \
        libgdcm2-dev \
        libgoogle-glog-dev \
        libgphoto2-dev \
        libgtk-3-dev \
        libleptonica-dev \
        libprotobuf-dev \
        libtesseract-dev \
        libvtk6-dev \
        maven-repo-helper \
        protobuf-compiler
    ```

1. Build Debian binary packages

    ```
    $ dpkg-buildpackage -b [-us -uc]
    ```

# Build on Nvidia TX1 & TX2

If you are using JetPack 3.2 and Python 3.5, you might need to build from source because:

* Default OpenCV 3.3.1 in JetPack only supports Python 2.
* `opencv-python-aarch64` on PyPI only supports Python 3.4.

JetPack 3.2 includes CUDA 9. Follow the [discussion](https://stackoverflow.com/questions/46584000/cmake-error-variables-are-set-to-notfound) to resolve building issue.

* TX1: CUDA_ARCH_BIN="5.3"
* TX2: CUDA_ARCH_BIN="6.2"

# Debug

cmake building logs

* `<opencv>/obj-x86_64-linux-gnu/CMakeFiles/CMakeError.log`
* `<opencv>/obj-x86_64-linux-gnu/CMakeFiles/CMakeOutput.log`

# Benchmark

```
$ cd <opencv>/samples/gpu/performance
$ g++ *cpp -o performance `pkg-config --cflags --libs opencv` -I /usr/local/cuda/include/
$ ./performance
```