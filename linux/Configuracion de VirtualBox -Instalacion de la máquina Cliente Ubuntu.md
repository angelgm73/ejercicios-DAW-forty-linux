# Configuración de VirtualBox -Instalación de la máquina Cliente Ubuntu

[TOC]

## 1- Configuración de VirtualBox

Lo primero escogemos el modo *Expert* en virtualbox

<img src="./Configuracion de VirtualBox -Instalacion de la máquina Cliente Ubuntu.assets/image-20250919104810648.png" alt="image-20250919104810648" style="zoom:67%;" />

Añadiremos tipo de red nat, para poder conectar varias maquinas virtuales.

<img src="./Configuracion de VirtualBox -Instalacion de la máquina Cliente Ubuntu.assets/image-20250919104946989.png" alt="image-20250919104946989" style="zoom: 67%;" />

## 2- Creación de la máquina Cliente Ubuntu

Establecemos los parámetros de la nueva máquina y marcamos la opción de usar la instalación desatendida.:

 ![image-20250919110210232](./Configuracion de VirtualBox -Instalacion de la máquina Cliente Ubuntu.assets/image-20250919110210232.png)

![image-20250919110619600](./Configuracion de VirtualBox -Instalacion de la máquina Cliente Ubuntu.assets/image-20250919110619600.png)

![image-20250919110653159](./Configuracion de VirtualBox -Instalacion de la máquina Cliente Ubuntu.assets/image-20250919110653159.png)

Podemos ver la nueva MV

<img src="./Configuracion de VirtualBox -Instalacion de la máquina Cliente Ubuntu.assets/image-20250919110733520-1758272854065-5.png" alt="image-20250919110733520" style="zoom: 67%;" />

Ha sido todo un éxito!

- En la **descripción** guardamos la contraseña y el usuario.
- Retiramos el audio de la maquina virtual por futuros problemas.
- Activamos la red nat creada anteriormente.



> Configuración completa HONOR!



## 3- Instalación de la máquina

Nos van apareciendo varios ajustes predeterminados y los seleccionamos para posterior instalación

<img src="./Configuracion de VirtualBox -Instalacion de la máquina Cliente Ubuntu.assets/image-20250919122617411.png" alt="image-20250919122617411" style="zoom:50%;" />





Nuevamente un éxito.

Falta una configuración más que es Instalar los **Guest additions**.

<img src="./Configuracion de VirtualBox -Instalacion de la máquina Cliente Ubuntu.assets/image-20250919123634142.png" alt="image-20250919123634142"  />

Clickamos en insertar imagen de CD

![image-20250919123727774](./Configuracion de VirtualBox -Instalacion de la máquina Cliente Ubuntu.assets/image-20250919123727774.png)

Nos sale un CD en la barra lateral le damos a ejecutar programa.

![image-20250919123835883](./Configuracion de VirtualBox -Instalacion de la máquina Cliente Ubuntu.assets/image-20250919123835883.png)

Nos  sale este error porque nos falta el paquete *bzip2*

Vamos a la terminal y escribimos

```bash
sudo apt install bzip2 tar
```



![image-20250919124226288](./Configuracion de VirtualBox -Instalacion de la máquina Cliente Ubuntu.assets/image-20250919124226288.png)

Ejecutamos de nuevo y ya nos deja

<img src="./Configuracion de VirtualBox -Instalacion de la máquina Cliente Ubuntu.assets/image-20250919124316472.png" alt="image-20250919124316472" style="zoom:50%;" />

Falta algún paquete mas pero lo instalamos

```bash
sudo apt install gcc make per 1
```

![image-20250919124725479](./Configuracion de VirtualBox -Instalacion de la máquina Cliente Ubuntu.assets/image-20250919124725479.png)

## Para utilizar carpetas compartidas:

Instalamos las utilidades virtualbox-guest-utils

```bash
$ sudo apt install virtualbox-guest-utils
```

<img src="./Configuracion de VirtualBox -Instalacion de la máquina Cliente Ubuntu.assets/image-20250919125050865.png" alt="image-20250919125050865" style="zoom:67%;" />

tambien usaremos este comando

```bash
$ sudo usermod -aG vboxsf cliente
```



bas