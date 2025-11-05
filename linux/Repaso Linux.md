# Repaso Linux

[TOC]

####  ¿En qué directorio se encuentran los ficheros de configuración del sistema?  

En linux las configuraciones de sistema se encuentran en /etc.

#### Para entrar en un sistema Linux hace falta a) nombre de usuario, contraseña y dirección IP, b) nombre de usuario y contraseña o c) únicamente una contraseña..

Para entrar al sistema es la B.

#### Muestra el contenido del directorio actual. 

```bash
$ ls
```

![image-20250926110359418](./Repaso Linux.assets/image-20250926110359418.png)

####  ¿En qué día de la semana naciste?, utiliza la instrucción cal para averiguarlo

```bash
$cal -1 7 2004
```

Nací el Jueves 22 de Julio.

![image-20250926120325427](./Repaso Linux.assets/image-20250926120325427.png)

#### Muestra los archivos del directorio /bin

```bash
$ ls /bin
```

<img src="./Repaso Linux.assets/image-20250926120541304.png" alt="image-20250926120541304" style="zoom:50%;" />

#### Suponiendo que te encuentras en tu directorio personal (/home/nombre), muestra un listado del contenido de /usr/bin a) con una sola línea de comando, b) moviéndote paso a paso por los directorios y c) con dos líneas de comandos.

```bash
$ ls /usr/bin 
```

a)

<img src="./Repaso Linux.assets/image-20250926121733359.png" alt="image-20250926121733359" style="zoom: 50%;" />

b)

```bash
$ cd /usr	
```

![image-20250926121846470](./Repaso Linux.assets/image-20250926121846470.png)

#### Muestra todos los archivos que hay en /etc y todos los que hay dentro de cada subdirectorio, de forma recursiva (con un solo comando).

```bash
$ ls -lr /etc
```

b<img src="./Repaso Linux.assets/image-20250926122800075.png" alt="image-20250926122800075" style="zoom:67%;" />

#### Muestra todos los archivos del directorio /usr/X11R6/bin ordenados por tamaño (de mayor a menor). Sólo debe aparecer el nombre de cada fichero, sin ninguna otra información adicional.



