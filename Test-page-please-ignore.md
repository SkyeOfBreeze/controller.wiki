### Currently a work in progress ###

There are currently 2 methods to connecting a Sphero RVR to Remo.TV

# Android #
Currently uses 2 apps to operate, but functionality may be added to the remo controller in the future
https://github.com/btelman96/controller-for-rvr/wiki/Connecting-Sphero-RVR-to-Remo.TV
# Python #
This page will go over how to setup the Sphero RVR for Raspberry Pi or devices running linux. This assumes that you have the latest raspbian that was installed via the initialization tutorial [here](https://github.com/remotv/controller/wiki/Initializing-the-Raspberry-Pi). This guide also integrates the initial remo.tv connection steps as this is a little different. After this section, all of the steps discuss how to setup the python controller.

# Getting Started #
First check what python version you are using
```
python --version
```
if this is python 2.7, then all commands we will use will deal with `python3`. If this is already python3, then all commands can run as just `python`

Due to the Sphero SDK using Python3, we need to setup python3 dependencies instead of the raspberry pi default.

```
sudo apt update
sudo apt upgrade -y
sudo apt install ffmpeg python3-serial python3-dev libgnutls28-dev espeak python3-smbus python3-pip git
```

## Sphero SDK setup ##

First you need to setup the environment to run the Sphero RVR. It is not recommended at this time to follow the sphero rvr installation guide, which involves `pipenv`. Instead follow the below instructions. It is okay if you have already followed the guide, but be aware that this will not use the same installation.

Clone the repo and install it. The install may take a while (make sure to use python3)
```
cd /usr/local/src && sudo git clone https://github.com/sphero-inc/sphero-sdk-raspberrypi-python
cd /usr/local/src/sphero-sdk-raspberrypi-python && sudo python3 setup.py install
cd ~
```

## Remo.TV setup ##

Clone the remo.tv repo, and install dependencies using `python3` instead of `python`
```
git clone https://github.com/remotv/controller.git ~/remotv
sudo python3 -m pip install -r ~/remotv/requirements.txt
```

Open the new `remotv` directory
   ```sh
   cd ~/remotv
   ```
Copy `controller.sample.conf` to `controller.conf`
   ```sh
   cp controller.sample.conf controller.conf
   ```

## Configuring the controller.conf ##

Please see [this section](https://github.com/remotv/controller/wiki#configure-the-controller) for setting up other variables, including setting the robot type to `sphero_rvr`. This will cover setup of sphero rvr specific settings. DO NOT setup the `start_robot` using that page. Look at the step below this for information of how to auto start on boot

Configure the `[sphero_rvr]` section

   | Variable         | Default Value      | Description                                                                                                                                                        |
   | ---------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
   | `directional_speed` | `64` | Directional speed. Any value between 0 and 255 (255 is really fast!)                                                                                                                        |
   | `turn_speed`      | `64`   | Turning speed. Any value between 0 and 255 (255 is really fast!)                                                                                                              |
   | `turn_delay`     | `0.4`              | This changes how long your bot drives for. I suggest you leave this at the default value until after your bot is moving. |
   | `straight_delay` | `0.5`              | This changes how long your bot drives for. I suggest you leave this at the default value until after your bot is moving. |

## Setting up `start_robot` ##
Setup based on (this section)[https://github.com/remotv/controller/wiki#setting-up-your-start_robot-file-on-the-raspberry-pi], but when copying the file use the below step instead when copying the file
```
cp ~/remotv/scripts/start_robot_python3 ~
```


