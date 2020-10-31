### How to  Set ROS MASTER ON OTHER MACHINE 

Below changes are needed on slave device which is generally Raspberry pi
For permanent change, add the following commands to `.bashrc`

- Raspberry PI (SLAVE), Below modification is done on SLAVE !!

```bash
hostname -I  # check your pi(SLAVE)'s ip address
```

- ADD desktop URI(ROS_MASTER)
```bash
export ROS_MASTER_URI=http://192.168.1.185:11311
```

- ADD this raspberry pi(SLAVE) ip
```bash
export ROS_IP=192.168.0.34
```

- ADD YOUR DESKTOP(MASTER)'S ip to pi(SLAVE)'s hosts file
```bash
pi@raspberrypi $ cat /etc/hosts
```
-To list current host
` cat /etc/hosts`

- Make a change in hosts file
```bash
127.0.0.1  localhost
127.0.1.1   raspberrypi
```

- Add MASTER IP and MASTER COMPUTER NAME
```bash
192.168.0.2 brian-900X3G
```


