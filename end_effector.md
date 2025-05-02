
see [link](https://automaticaddison.com/how-to-create-a-urdf-file-of-the-ur3e-robotic-arm-ros-2/)

Se crean tres paquetes, uno con la descripcion del efector final (`vacuum_gripper_description`) que se quiere agregar al robot; otro en el que se une el robot al efector creado en el primer paquete (`ur3_vacuum_gripper_description`). Y el último como un metapackage.

```
sudo apt-get install ros-${ROS_DISTRO}-ur-description
```

```
ros2 launch ur_description view_ur.launch.py ur_type:=ur3
```


``` bash
ros2 launch urdf_launch display.launch.py urdf_package:=vacuum_gripper_description urdf_package_path:=urdf/vacuum_gripper.urdf
```

---

# vacuum gripper description XACRO 


A partir del xacro generar el archivo urdf, para ver si esta bien construido

```
ros2 run xacro xacro src/vacuum_gripper_description/urdf/vacuum_gripper.xacro -o model_vacuum_gripper.urdf
```


lanzar el xacro desde un launch, el archivo launch_gripper.py, publica el urdf para ser visualizado el gripper solo.


```
ros2 launch vacuum_gripper_description launch_gripper.py
```


[] Incluir en el llamado el parámetro para solo mostrar el gripper o para generarlo con otro xacro puesto en un robot (el UR3)

```
ros2 launch vacuum_gripper_description launch_gripper.py gripper_only:=false
```