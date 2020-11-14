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

Una vez que se selecciona la carpeta en esta ventana, el programa habrá programado un escaneo para dicha carpeta que se repetirá cada vez que se cumpla la hora y frecuencia seleccionadas, por lo que se mostrará parte de la información de los datos seleccionados en los campos de texto.

![Imagen datos programa escaneo cliente](https://github.com/Eyleenqh/Proyecto1RedesEnLosNegocios/blob/main/Img/DatosCuandoPrograma.PNG)


En caso de haber seleccionado la opción de "Completo", el sistema programará un escaneo para la raíz del sistema de archivos en el que se encuentra almacenado el proyecto, por lo que la ruta que se muestra en la parte de "Ruta de carpeta para escaneo programado" se mostraría el nombre o la letra de identificación del dispositivo de almacenamiento (Ej: "C:/").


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

