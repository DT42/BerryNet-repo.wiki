# Build binary packages from source package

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
    $ sudo apt-get build-dep opencv
    $ sudo apt install doxygen libavresample-dev libgdal-dev libgdcm2-dev libgoogle-glog-dev libgphoto2-dev libgtk-3-dev libleptonica-dev libprotobuf-dev libtesseract-dev libvtk6-dev maven-repo-helper protobuf-compiler python3-numpy
    $ # edit d/control and change debhelper requirement to >= 9
    ```

1. Build Debian binary packages

    ```
    $ dpkg-buildpackage -b
    ```

# Build on Nvidia TX1 & TX2

TX1: CUDA_ARCH_BIN="5.3"
TX2: CUDA_ARCH_BIN="6.2"