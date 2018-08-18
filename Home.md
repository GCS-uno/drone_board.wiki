gcs-uno-scheme-1.png


# Installation

This guide is for setting up Navio 2 autopilot with Raspberry Pi to be controlled remotely over 4G networks using
web-based ground control station GCS.uno.

![navio_2_rpi](https://github.com/GCS-uno/drone_board/wiki/static/images/Navio2_RPI.jpg "Navio 2 and Raspberry Pi")


## Autopilot installation

Use original guides to set up your Navio autopilot board with Raspberry Pi computer

1. [Hardware setup](https://docs.emlid.com/navio2/ardupilot/hardware-setup/)
2. [Configuring Raspberry Pi](https://docs.emlid.com/navio2/common/ardupilot/configuring-raspberry-pi/)
3. [Ardupilot installation and running](https://docs.emlid.com/navio2/ardupilot/typical-setup-schemes/)


## Connecting to GCS.uno

After you set up your drone and can connect with it using regular ground control software 
(such as [QGroundControl](http://qgroundcontrol.com/) or [MissionPlanner](http://ardupilot.org/planner/docs/common-install-mission-planner.html)), there are few steps left to control a drone remotely 
over 4G networks.


### How it works

Ardupilot is configured to stream its MAVLink telemetry messages to local (onboard) UDP port. 
A small script (written in JavaScript) listens to this UDP port and transmits messages to 
GCS.uno server using websockets with secure connection. 
When you open GCS.uno in a web-browser, this telemetry is got from server and rendered to a screen almost in realtime. 
In opposite direction, you press an action button on a web-page, this magically tranforms to a MAVLink message 
and reaches onboard autopilot to be executed.

To continue, SSH to your Raspberry Pi and follow next steps on its console.


### Configure Ardupilot

Depending on what frame you have configured using emlid-tool, the configuration file will be accordingly 
`arducopter`, `arduplane` or `ardurover`. Not **ardupilot**! Asuming you have *arducopter*, open config file:

    sudo nano /etc/default/arducopter 
    
Make sure these lines are present or make copy-paste from here:

    TELEM1="-A udp:127.0.0.1:14550"
    ARDUPILOT_OPTS="$TELEM1"

Save it with `Ctrl+X`, `y` and restart Ardupilot:

    sudo systemctl daemon-reload
    sudo systemctl restart arducopter

Check status:

    sudo systemctl status arducopter
    
It should be active and running.
![arducopter running](https://github.com/GCS-uno/drone_board/wiki/static/images/arducopter_running.png "Arducopter running")




### Check MAVProxy

[MAVProxy](http://ardupilot.github.io/MAVProxy/html/getting_started/download_and_installation.html) is used to be able to simultaneously connect to autopilot both desktop GCS (over on-board or local WiFi) 
and our web-based GCS. It is already installed in Emlid Raspbian image, just check it by running this command:

    mavproxy.py --master=udp:127.0.0.1:14550 --out=tcpin:0.0.0.0:5762
    
After executing this command you'll see your autopilot messages. 
![mavproxy running](https://github.com/GCS-uno/drone_board/wiki/static/images/mavproxy_running.png "MAVProxy running")

Ctrl+C to exit.




### Video streaming

GCS.uno has a video server which can be used to stream realtime RTSP video to your web-based dashboard. 
Next steps describe how to configure on-board Raspicam camera module.

    sudo apt-get update
    sudo apt-get install autoconf automake libtool pkg-config libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev libraspberrypi-dev gstreamer1.0-tools gstreamer1.0-plugins-good gstreamer1.0-plugins-bad

If you have dependency warnings, try to solve them using these commands:

    sudo apt-get install --fix-broken --assume-yes
    sudo apt-get autoremove
    sudo apt-get install -f && sudo dpkg --configure -a

CD to your home dir and clone gst-rpicamsrc 
(this is a GStreamer wrapper around the raspivid/raspistill functionality of the RaspberryPi):

    cd
    git clone https://github.com/GCS-uno/gst-rpicamsrc.git

Compile it:

    cd rpicamsrc
    chmod +x autogen.sh
    ./autogen.sh --prefix=/usr --libdir=/usr/lib/arm-linux-gnueabihf/
    make
    sudo make install

Test it with Raspicam camera connected to PI:

    gst-launch-1.0 rpicamsrc bitrate=1000000 ! filesink location=test.h264

Ctrl+C after 10 seconds and check if a video file `test.h264` exists and readable.




### Install Node JS

    curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -
    sudo apt-get install -y nodejs build-essential




### Install PM2 process manager

    sudo npm install pm2 -g




### Install board scripts

    cd
    git clone https://github.com/GCS-uno/drone_board.git
    cd drone_board
    npm install

There you can find two shell scripts `mavproxy.sh` and `video.sh` which help running MAVProxy and video streaming.
If you are sure not to use them, just skip to the next step, otherwise make them executable:

    chmod +x mavproxy.sh
    chmod +x video.sh




### Get your drone keys

Sign in to [GCS.uno Pilot dashboard](https://pilot.gcs.uno), add new drone and get its MAVLink and Video keys.

![get_drone_keys](https://github.com/GCS-uno/drone_board/wiki/static/images/get_drone_keys.png "Get drone keys")


Then put them in following commands to be readable by scripts.
For MAVLink key (replace `abcd1234` with one copied from dashboard):

    DRONE_MAVLINK_KEY=abcd1234; echo "export DRONE_MAVLINK_KEY=$DRONE_MAVLINK_KEY" >>~/.bash_profile && source ~/.bash_profile

The same for Video key (replace `abcd1234`):

    DRONE_VIDEO_KEY=abcd1234; echo "export DRONE_VIDEO_KEY=$DRONE_VIDEO_KEY" >>~/.bash_profile && source ~/.bash_profile
    



### Start board scripts

Check MAVProxy script:
    
    ./mavproxy.sh

If it looks good `Ctrl+C` to exit and run it in background with PM2 process manager:

    pm2 start mavproxy.sh --name mavproxy

Now run `drone.js` to check connection with GCS.uno server:

    node drone    
    
If it reports that connection is established, `Ctrl+C` to stop and run it again with PM2:

    pm2 start drone.js --name drone

And finally start script for video streaming:

    pm2 start video.sh --name video




### Enable scripts to start on system boot

Enable PM2 to start on boot:
    
    pm2 startup
    
This will prompt a sudo command which must be copied and executed to enable autostart.
Then save list of active processes:

    pm2 save
    
And check it:
    
    pm2 list

You'll see `mavproxy` and `drone` scripts running.

Now check your GCS.uno dashboard, you can see you drone's telemetry streaming.


## Connect USB 4G modem

![4g_usb_modem](https://github.com/GCS-uno/drone_board/wiki/static/images/4g_usb_modem.jpg "4G LTE USB modem")

Almost all 4G modems work fine with Raspberry Pi computers without any additional configuration. 
Just check if you have SIM-card with enabled 4G internet option. 
Otherwise look into modem's manual to find out how to use it with Linux-based systems.



