# Password-less ssh
```bash
cat ~/.ssh/id_rsa.pub | ssh <USERNAME>@<IP-ADDRESS> 'cat >> .ssh/authorized_keys'
```

# Create a unique hostname on your local network
## method 1: editing files

Edit this file:
```bash
sudo vi /etc/hosts
```
change the line starting with `127.0.1.1` (usually the last line) to: `127.0.1.1    YOUR_HOSTNAME`

Edit this file:
```bash
sudo vi /etc/hostname
```
change the only line to `YOUR_HOSTNAME`

Run this script:
```bash
sudo /etc/init.d/hostname.sh
```

Reboot:
```bash
sudo reboot now
```

## Method 2: Using `raspi-config`

```bash
sudo raspi-config
```
`Advanced Options` - `Hostname`

# ssh to a machine
add `.local` domain to the machine host name

```bash
ssh pi@navio2.local
```

```bash
ssh pi@rpichevy.local
```

# setup ROS master
```bash
# ROS
__ROS_MASTER_IP=`getent hosts rpichevy.local | awk '{ print $1 }'`
__ROS_IP=`getent hosts rpichevy.local | awk '{ print $1 }'`
__ROS_PORT=11311

export ROS_MASTER_URI=http://${__ROS_MASTER_IP}:${__ROS_PORT}
export ROS_IP=${__ROS_IP}
```

# setup ROS local machine
```bash
# ROS
__ROS_MASTER_IP=`getent hosts rpichevy.local | awk '{ print $1 }'`
__ROS_IP=`getent hosts Bo-Yoga.local | awk '{ print $1 }'`
__ROS_PORT=11311

export ROS_MASTER_URI=http://${__ROS_MASTER_IP}:${__ROS_PORT}/
export ROS_IP=${__ROS_IP}
```

# lauch APM
```bash
_IP=`getent hosts Bo-Yoga.local | awk '{ print $1 }'`
echo ${_IP}
sudo ArduRover -A udp:${_IP}:14550 -C /dev/ttyUSB0
```

#launch PX4 
```
sudo ./build_posix_rpi_native/src/firmware/posix/px4 ./posix-configs/rpi/px4.config
```