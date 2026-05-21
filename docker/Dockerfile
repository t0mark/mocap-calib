FROM osrf/ros:noetic-desktop-full

ARG DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
        build-essential \
        cmake \
        git \
        sudo \
        vim \
        nano \
        wget \
        curl \
        python3-pip \
        python3-tk \
        python3-catkin-tools \
        python3-rosdep \
        python3-osrf-pycommon \
        ros-noetic-camera-calibration \
        ros-noetic-image-pipeline \
        ros-noetic-image-transport \
        ros-noetic-image-transport-plugins \
        ros-noetic-cv-bridge \
        ros-noetic-vision-opencv \
        ros-noetic-tf \
        ros-noetic-tf2 \
        ros-noetic-tf2-ros \
        ros-noetic-tf2-geometry-msgs \
        ros-noetic-eigen-conversions \
        ros-noetic-usb-cam \
        ros-noetic-cv-camera \
        ros-noetic-realsense2-camera \
        ros-noetic-realsense2-description \
        ros-noetic-librealsense2 \
        ros-noetic-ddynamic-reconfigure \
        ros-noetic-vrpn-client-ros \
        ros-noetic-rviz \
        libeigen3-dev \
        libopencv-dev \
        ros-noetic-ecl-eigen \
        libboost-all-dev \
        libuvc-dev \
        v4l-utils \
        udev \
        python3-matplotlib \
        python3-numpy \
        python3-scipy \
    && rm -rf /var/lib/apt/lists/*

RUN echo "source /opt/ros/noetic/setup.bash" >> /root/.bashrc \
    && echo "[ -f /workspace/catkin_ws/devel/setup.bash ] && source /workspace/catkin_ws/devel/setup.bash" >> /root/.bashrc

WORKDIR /workspace/catkin_ws

CMD ["bash"]
