## Intel NUC

### Software installed

* XUbuntu 16.04.1
* Credentials
  * username: yumimobile
  * password: yumimobile
* ROS Kinetic Kame Desktop Full
* Partitions: 
  * / 
  * /home
  * /swap
* Network settings:
  * WiFi: connects to eduroam. DHCP enabled.
  * Ethernet: static IP 192.168.125.6. Goes into the TP-LINK router.
* Utilities: 
  * htop
  * [Sublime text 3](http://www.omgubuntu.co.uk/2017/05/how-to-install-sublime-text-ubuntu-linux)
  * openssh-server 
* Libraries: OpenCV 2.4, libfreenect2, iai_kinect2

### Install utilities

```
sudo apt-get install htop \
                     openssh-server \
                     python-pip
```


## Kinect One

### Dependencies

```
sudo apt-get install beignet \
                     beignet-dev \
                     build-essential \
                     cmake \
                     libopencv-dev \
                     libturbojpeg \
                     libusb-1.0-0-dev \
                     libjpeg-turbo8-dev \
                     opencl-headers \
                     pkg-config \
                     python-opencv
```



### Create the KinectOne ROS Workspace

```
mkdir -p kinectOne_depends_ws/src
cd kinectOne_depends_ws/src
catkin_init_workspace
cd ..
catkin_make
echo "export KINECTONE_WS='$(pwd)'" >> ~/.bashrc
echo "source $(pwd)/devel/setup.bash" >> ~/.bashrc
bash
```



### Clone, set udev rules and build libfreenect2

```
bash
cd $KINECTONE_WS/src
git clone https://github.com/OpenKinect/libfreenect2.git
cd libfreenect2
```

Before plugging in the Kinect, set up the udev rules for device access: 

```
sudo cp ../platform/linux/udev/90-kinect2.rules /etc/udev/rules.d/
```

Then build:

```
mkdir build && cd build
cmake .. -DCMAKE_INSTALL_PREFIX=$KINECTONE_WS/src/freenect2 -DENABLE_CXX11=ON
make -j4
sudo make install
```



### Clone and build iai_kinect2

Run these commands to clone the iai_kinect2 package:

```
bash
cd $KINECTONE_WS/src
git clone https://github.com/code-iai/iai_kinect2.git
sed -i '28 i add_definitions( -fexceptions )' iai_kinect2/kinect2_registration/CMakeLists.txt
```

Then, open the file iai_kinect/kinect2_bridge/CMakeLists.txt with a text editor, and replace line 22, ```find_package(freenect2 REQUIRED HINTS "$ENV{HOME}freenect2")```, with```find_package(freenect2 REQUIRED HINTS "$ENV{KINECTONE_WS}/src/freenect2")```


Finally, run the following commands:

```
cd $KINECTONE_WS/src
catkin_make -DCMAKE_BUILD_TYPE=Release
```
