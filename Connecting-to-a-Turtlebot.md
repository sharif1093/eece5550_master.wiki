1. Make sure your computer is connected to the same network as the Turtlebot, whether it's NUwave or connected by ethernet over the same local network.

2. Open two new terminals. One will be used for the Turtlebot and one for the host. More will be opened for the Turtlebot to run multiple processes.

3. Run `ifconfig` on host computer to find your IP address (or `ipconfig` if running from a Windows terminal). 

4. On the host computer, run `export ROS_HOSTNAME=<HOST_PC_IP>`, substituting with the IP address found in step 3.