Bước 1: Kết nối wifi của robot pass: ffffffff
Bước 2: 
Mơr terminal
``` bash
sudo nano ~/.bashrc
```
kiểm tra ip laptop bằng lệnh
``` bash
ifconfig
```
kq: 
``` bash
wlxc83a355d2f78: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.0.122  netmask 255.255.255.0  broadcast 192.168.0.255

        192.168.0.122 or 192.168.0.255
```

điền vào file vừa mở
``` bash
source /opt/ros/noetic/setup.bash
#export ROS_MASTER_URI=http://192.168.0.180:11311
#export ROS_HOSTNAME=192.168.0.122 #ipmaytinh
#export ROS_IP=192.168.0.122 #ipmaytinh 
```
tiếp
để luưu file vừa sửa
``` bash
source ~/.bashrc
```
``` bash
ssh ubuntu@192.168.0.180
```
pass : halo1234
=> truy cập vào thư viện của robot
file -> other locations -> connect to sever 
``` bash
sftp://ubuntu@192.168.0.180/
```
``` bash
roslaunch control_package robot.launch
```

Mở 1 terminal mới nhập lệnh
``` bash
rosrun teleop_twist_keyboard teleop_twist_keyboard.py _speed:=0.20 _turn:=0.20
```
