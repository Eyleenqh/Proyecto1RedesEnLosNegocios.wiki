## Manual de Usuario
Software Requerido

* Python 3.8
* PyCharm (Es un editor para archivos de Python y otros, pero se podría utilizar otro editor)
* MySql Server 8.0
* En caso de desear interfaz gráfica para utilizar Mysql -> MySQL Workbench 8.0 CE

### Como Servidor:

La vista cuenta con una sección donde se mostrarán datos y dos botones.

![Imagen ventana inicial servidor](https://github.com/Eyleenqh/Proyecto1RedesEnLosNegocios/blob/main/Img/InicioServidor.PNG)


En caso de seleccionar el botón "Ver Clientes", en la ventana se mostrará la información (ID e IP) de los clientes que se han conectado para utilizar el servicio, como se muestra a continuación.

![Imagen ver clientes servidor](https://github.com/Eyleenqh/Proyecto1RedesEnLosNegocios/blob/main/Img/ServidorVerClientes.PNG)


Por otra parte, si se selecciona el botón "Ver Archivos", la misma ventana mostrará los datos de las detecciones realizadas por cada cliente (IP del cliente que las detectó, cantidad de ocurrencias y el nombre del archivo)

![Imagen ver archivos servidor](https://github.com/Eyleenqh/Proyecto1RedesEnLosNegocios/blob/main/Img/ServidosVerArchivos.PNG)


### Como Cliente:

La ventana del cliente cuenta con los siguientes elementos:

![Imagen ventana inicial cliente](https://github.com/Eyleenqh/Proyecto1RedesEnLosNegocios/blob/main/Img/InicioCliente.PNG)


En la parte superior se encuentran las opciones que permiten programar un escaneo de acuerdo con la frecuencia, hora y tipo seleccionados por el usuario. Para ello, si el usuario selecciona el botón de "Escoger Carpeta" se mostrará una ventana nueva que le permitirá seleccionar la carpeta que se desea analizar.

![Imagen seleccionar carpeta cliente](https://github.com/Eyleenqh/Proyecto1RedesEnLosNegocios/blob/main/Img/ClienteEscogerCarpeta.PNG)

Una vez que se selecciona la carpeta en esta ventana, el programa habrá programado un escaneo para dicha carpeta que se repetirá cada vez que se cumpla la hora y frecuencia seleccionadas, por lo que se mostrará parte de la información de los datos seleccionados en los campos de texto. Si la hora en la que se programa el escaneo es menor a la hora actual entonces se realizará inmediatamente y se actualizará la fecha del próximo escaneo.

![Imagen datos programa escaneo cliente](https://github.com/Eyleenqh/Proyecto1RedesEnLosNegocios/blob/main/Img/DatosCuandoPrograma.PNG)


En caso de haber seleccionado la opción de "Completo", el sistema programará un escaneo para la raíz del sistema de archivos en el que se encuentra almacenado el proyecto, por lo que la ruta que se muestra en la parte de "Ruta de carpeta para escaneo programado" se mostraría el nombre o la letra de identificación del dispositivo de almacenamiento (Ej: "C:/"). Si la hora en la que se programa el escaneo es menor a la hora actual entonces se realizará inmediatamente y se actualizará la fecha del próximo escaneo.


En la parte inferior de la ventana se presenta la opción para ejecutar un escaneo de manera inmediata.
La opción "Seleccionar Carpeta" mostrará la misma ventana que se utiliza para seleccionar la carpeta deseada para el escaneo.

![Imagen seleccionar carpeta cliente](https://github.com/Eyleenqh/Proyecto1RedesEnLosNegocios/blob/main/Img/ClienteEscogerCarpeta.PNG)

Una vez seleccionada, el escaneo se realizará y se mostrará en el campo de texto inferior la ruta de la carpeta a escanear.

![Imagen datos escanear ahora cliente](https://github.com/Eyleenqh/Proyecto1RedesEnLosNegocios/blob/main/Img/DatosEscanearAhora.PNG)


El escaneo completo funciona igual que el programado con la diferencia de que se ejecuta de manera inmediata.


Una vez finalizado el escaneo, pueden ocurrir 2 cosas:

* Que no se encuentren amenazas.

![Imagen no amenazas cliente](https://github.com/Eyleenqh/Proyecto1RedesEnLosNegocios/blob/main/Img/ReporteNegativoEscaneo.PNG)

* Que haya encontrado amenazas.

![Imagen si amenazas cliente](https://github.com/Eyleenqh/Proyecto1RedesEnLosNegocios/blob/main/Img/ReportePositivoEscaneo.PNG)


## Manual Técnico
Software Requerido

* Python 3.8
* PyCharm (Es un editor para archivos de Python y otros, pero se podría utilizar otro editor)
* MySql Server 8.0
* En caso de desear interfaz gráfica para utilizar Mysql -> MySQL Workbench 8.0 CE

### Para instalar y modificar el proyecto

Primeramente se debe clonar este repositorio (si el clona es por HTTPS se utiliza la Url https://github.com/Eyleenqh/Proyecto1RedesEnLosNegocios.git ) o bien, descargar el código comprimido.

Una vez descargado o clonado, para poder realizar cambios al proyecto es necesario utilizar un editor que permita modificar los archivos de extensión .py, para lo cual se utilizó PyCharm por las funcionalidades que provee para ejecutar Python. Lo siguiente que se debe hacer es:

* Abrir el proyecto que desea ejecutar (SevidorProyectoRedes o ClienteProyectoRedes) 
* Dentro de PyCharm, se debe verificar que se tenga un intérprete configurado tanto para el proyecto de servidor como para el de cliente. Para ello se debe proceder a la pestaña File -> Settings -> nombreDelProyecto -> Python Interpreter y, en caso de no tener uno, seleccionar un interprete de Python para el proyecto. 

![Paquetes que instalados](https://github.com/Eyleenqh/Proyecto1RedesEnLosNegocios/blob/main/Img/paketesServidor.PNG)

* Seguidamente y en la misma ventana que se nos mostró para agregar el intérprete, a la extrema derecha se tiene un símbolo de "+" en el cual se pueden descargar e instalar librerías al proyecto. 

![Instalar un paquete](https://github.com/Eyleenqh/Proyecto1RedesEnLosNegocios/blob/main/Img/instalarPaquete.PNG)

Para el servidor se requiere tener las siguientes librerías:

* EasyTkinter
* future
* mysql-connector-python
* pip
* protobuf
* setuptools
* six

Para el cliente se requieren las siguientes librerías:

* EasyTkinter
* future
* pip
* protobuf
* setuptools
* six

El siguiente paso consiste en la creación de la base de datos que utiliza el servidor. Para ello se debe ejecutar MySQL Workbench o simplemente el shell de MySQL y ejecutar el script de la base de datos que se encuentra en el repositorio.

### Setup Base de datos desde MySQL Workbench

Se abre MySQL Workbench 8.0 y se selecciona la opción de agregar una nueva conexión. Una vez establecida la conexión se procede a crear la base de datos, donde solamente se tiene que tomar el documento bdProyecto1Redes.sql y ejecutarlo.

Para generar firmas de archivos peligrosos las cuales se deben ingresar en la base de datos, en el proyecto ServidorProyectoRedes, se encuentra el documento CalcularHash.py, en el cual solo se tiene que actualizar la ruta de la carpeta donde se encuentran los archivos seleccionados como peligrosos y después darle click derecho al documento y la opción "Run'CalcularHash'", lo cual le imprimirá en consola los inserts con el nombre del archivo y su firma. Una vez teniendo todo los inserts de los archivos peligrosos se copian y se pegan en el script de la base de datos y se ejecutan.

Una vez creada, se debe acceder a la carpeta del proyecto ServidorProyectoRedes, luego buscar y abrir el archivo Configuracion.py y cambiar las credenciales necesarias para que pueda realizar la conexión con la base de datos de acuerdo a la dirección, usuario, contraseña y puerto del servidor de base de datos que este utilizando.

### Ejecutar el proyecto
Cuando todos los requerimientos estén instalados y listos, se podrá ejecutar la aplicación siguiendo los siguientes pasos:

Para el Servidor:

1. Abrir el ServidorProyectoRedes desde PyCharm
2. Click derecho sobre el archivo "main.py"
3. Se selecciona la opción "Run".

![Run Servidor](https://github.com/Eyleenqh/Proyecto1RedesEnLosNegocios/blob/main/Img/RunServer.png)

Para el Cliente:
1. Abrir el ClienteProyectoRedes desde PyCharm
2. Click derecho sobre el archivo "main.py"
3. Se selecciona la opción "Run".
 
![Run Cliente](https://github.com/Eyleenqh/Proyecto1RedesEnLosNegocios/blob/main/Img/RunCliente.png)

### Resultados
Una vez que se tienen los proyectos corriendo, el Servidor mostrará una ventana con 2 botones que permitirán mostrar tanto los clientes que se han conectado al servicio como los datos de los archivos que cada cliente ha detectado.

Por otro lado, el cliente mostrará varias opciones para hacer posible la programación y la ejecución inmediata de los escaneos, también tendra la seccion donde muestra la ruta del directorio qe se va a escanear y en caso de programar el escaneo los datos que se utilizaran para realizarlo. Para descripciones más gráficas, acceda al manual de usuario.