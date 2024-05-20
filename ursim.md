# URSIM install

1. instalar [docker](https://github.com/2b-t/docker-for-robotics/blob/main/doc/Introduction.md)

```
$ sudo mkdir -m 0755 -p /etc/apt/keyrings
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
$ echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
$ sudo apt-get update
$ sudo apt-get install docker-ce docker-ce-cli containerd.io
```

```
$ sudo groupadd docker
$ sudo usermod -aG docker $USER
```

2.  bajar imagen docker, ver [doc oficial de ur](https://docs.ros.org/en/ros2_packages/humble/api/ur_robot_driver/installation/ursim_docker.html)

```
docker pull jcorredorc/ursim_cb3:external_control
```

3. Empaquetar imagen para evitar descarga, y llevar en usb archivo del contenedor

```
docker save jcorredorc/ursim_cb3:external_control ursim.tar # Save Docker to file
```

cargar el contenedor desde el archivo

```
docker load --input <file.tar> # Load Docker on other computer without internet access
```

4. Crear directorio para almacenar programas en el host

```
mkdir -p ~/docker/ursim/programs
```

5. Launch the app

```
docker run --rm -it -p 5900:5900 -p 6080:6080 --name ursim -e ROBOT_MODEL=UR3 -v "${HOME}/docker/ursim/programs:/ursim/programs" ursim_cb3:external_control
```

6. Install VNC client

```
sudo apt install remmina
```

Ver en la dirección la GUI

172.17.0.2:5900

o via the web browser

http://172.17.0.2:6080/vnc.html?host=172.17.0.2&port=6080


7. ejecutar el driver de ur

ver doc del [driver](https://docs.ros.org/en/ros2_packages/humble/api/ur_robot_driver/overview.html)


```
ros2 launch ur_robot_driver ur_control.launch.py ur_type:=ur3 robot_ip:=172.17.0.2
# ros2 launch ur_robot_driver <ur_type>.launch.py

```

8. Usar con Moveit

```
ros2 launch ur_moveit_config ur_moveit.launch.py ur_type:=ur3 launch_rviz:=true
```

9. Extra: Hay un script en el paquete del driver para ejecutar el contenedor de ursim

```
ros2 run ur_client_library start_ursim.sh
# ros2 run ur_client_library start_ursim.sh -m <ur_type>
```

This will start a URSim docker container running on 192.168.56.101 with the external_control URCap preinstalled. Created programs and installation changes will be stored persistently inside ${HOME}/.ursim/programs.

With this, you can run

```
ros2 launch ur_robot_driver ur_control.launch.py ur_type:=ur3 robot_ip:=192.168.56.101
# ---
#ros2 launch ur_robot_driver ur_control.launch.py ur_type:=<ur_type> robot_ip:=192.168.56.101 launch_rviz:=true
```
