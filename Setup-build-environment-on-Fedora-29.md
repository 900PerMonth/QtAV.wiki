# Installing required packages
mesa-libGL-devel
qt-creator
qt5-qtbase-examples
ffmpeg
ffmpeg-devel
ffmpeg-libs
openal-soft
openal-soft-devel
pulseaudio
pulseaudio-libs-devel
libva
libva-devel
libXv
libXv-devel
libass
libass-devel
mesa-libEGL
mesa-libEGL-devel
ninja-build
compat-ffmpeg28
compat-ffmpeg28-devel
qt5-qtdeclarative-devel
qt5-qtquickcontrols2-devel

## Installing rpmfusion repo
wget http://download1.rpmfusion.org/free/fedora/rpmfusion-free-release-stable.noarch.rpm<br/>
wget http://download1.rpmfusion.org/free/fedora/rpmfusion-free-release-28.noarch.rpm<br/>

rpm -i rpmfusion-free-release-stable.noarch.rpm<br/>
rpm -i rpmfusion-free-release-28.noarch.rpm<br/>
## Reference
[How to Write a Minimal Qt QML application with CMake](https://www.apriorit.com/dev-blog/475-qt-qml-with-cmake)

# Build
cmake -GNinja -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++ -DCMAKE_BUILD_TYPE=RelWithDebInfo -DEXTRA_INCLUDE=/usr/include/compat-ffmpeg28 -DQTDIR=/usr/lib64/qt5 .<br/>
ninja