# Connect with your GCS app

You can connect to your drone with your favorite desktop or mobile Control Station software using GCS.uno MAVLink proxy server.


## Get links

Log in to your dashboard and add your drone to list.
![add_new_drone](https://github.com/GCS-uno/drone_board/wiki/static/images/add_new_drone.png "Add new drone")


Name it somehow and click `Create`. After new drone is added, check if your drone's `MAVLink System ID` and `MAVLink Component ID`
are correct. The default value for both of them is `1`.
![save_new_drone](https://github.com/GCS-uno/drone_board/wiki/static/images/save_new_drone.png "Save new drone")


Click on the name and choose GCS link in popup menu:
![drone_gcs_link](https://github.com/GCS-uno/drone_board/wiki/static/images/drone_gcs_link.png "Link drone to GCS")


You can use these credentials to connect almost any MAVLink-compatible GCS software to your drone:
![gcs_connect_data](https://github.com/GCS-uno/drone_board/wiki/static/images/gcs_connect_data.png "Link drone to GCS")

***
Due to security reasons this TCP-MAVLink bridge is locked to your IP address and will be destroyed after one hour.
Each time you click `GCS link` in the menu, a new bridge is created and the previous one is destroyed.
***




## Connecting QGroundControl

OS: Windows, MacOS, Linux, iOS, Android

QGroundControl website: http://qgroundcontrol.com


If you configured video streaming to GCS.uno media server, then copy the RTSP URL above 
and put it to General settings in QGroundControl
![qgcs_video_set](https://github.com/GCS-uno/drone_board/wiki/static/images/qgcs_video_set.png "Connecting QGroundControl")


Then move to `Comm Links` and click `ADD` button:
![qgcs_mavlink_1](https://github.com/GCS-uno/drone_board/wiki/static/images/qgcs_mavlink_1.png "Connecting QGroundControl to GCS.uno")


Choose connection type as TCP, name it, copy & paste host address and TCP port number and click `OK`:
![gcs_mavlink_2](https://github.com/GCS-uno/drone_board/wiki/static/images/gcs_mavlink_2.png "Connecting QGroundControl to GCS.uno")


Click on the comm link button just created and then click Connect:
![gcs_mavlink_3](https://github.com/GCS-uno/drone_board/wiki/static/images/gcs_mavlink_3.png "Connecting QGroundControl to GCS.uno")


After connecting use QGroundControl as usual:
![gcs_mavlink_4](https://github.com/GCS-uno/drone_board/wiki/static/images/gcs_mavlink_4.png "Connecting QGroundControl to GCS.uno")











