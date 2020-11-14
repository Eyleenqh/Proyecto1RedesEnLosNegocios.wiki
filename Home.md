## Descripción del trabajo

Este proyecto consiste en una estructura cliente servidor elaborada en Python, con conexión a MySQL y que utiliza MD5 para obtener el hash de diferentes archivos del sistema de archivos de windows con el fin de simular la detección de archivos peligrosos (virus) que realiza un sistema Anti-virus.
El cliente permite programar la frecuencia (diaria, semanal o mensual), hora y el tipo de escaneo que se desea realizar en el equipo (completo o de una carpeta específica), el cual analizará todos los archivos que se encuentran dentro de la carpeta o de todo el sistema según la selección del usuario y mostrará una ventana con las rutas de los archivos peligrosos que se han encontrado al finalizar el escaneo. De igual manera se puede ejecutar un escaneo inmediato sin necesidad de programar uno. Cuando el escaneo termina enviará las firmas detectadas al servidor.

Por otra parte, el servidor se encarga de mantener en una base de datos la información de los clientes conectados al servicio (IP) y las firmas (hash) de los archivos que se tienen como "peligrosos" para la simulación, así como de recibir todas las detecciones que realizan los clientes para registrarlas en la base de datos y llevar un registro de ellos. También permite mostrar datos de los clientes y de los archivos que cada cliente ha detectado.

## Objetivos
Crear un servidor que permita la conexión de clientes para enviarle las firmas de archivos peligrosos y recibir las firmas de los archivos detectados por los clientes.

Crear un cliente que tenga acceso al servidor para que con las firmas de archivos peligrosos recibidas realice un escaneo en su equipo en busca de archivos peligrosos y luego envié las firmas al servidor.

## Referencias
Para obtener los archivos de un directorio: https://www.tutorialspoint.com/python/os_listdir.htm

Para calcular hash MD5: https://living-sun.com/es/python/707864-python-generating-a-md5-hash-of-a-file-using-hashlib-python-python-3x-hash-md5.html

Para comunicación por sockets: https://www.geeksforgeeks.org/socket-programming-multi-threading-python/

Para conexión a mysql: https://www.neoguias.com/como-conectarse-a-mysql-usando-python/#mysql-connector-python

Para crear ventanas con tkinter y otros atributos de tkinter: 

* https://python-para-impacientes.blogspot.com/2015/12/tkinter-interfaces-graficas-en-python-i.html

* https://docs.hektorprofe.net/python/interfaces-graficas-con-tkinter/widget-label-etiqueta-de-texto/

* https://programacionpython80889555.wordpress.com/2020/06/23/listas-desplegables-combobox-en-python-con-tkinter/

* https://docs.python.org/3/library/dialog.html

Para buscar entre todas las carpetas y sub-carpetas del sistema: https://www.python.org/dev/peps/pep-0471/

Para la elaboración de hilos: https://www.geeksforgeeks.org/start-and-stop-a-thread-in-python/

Para obtener y manipular fecha y hora: 

* https://micro.recursospython.com/recursos/como-obtener-la-fecha-y-hora-actual.html#:~:text=La%20funci%C3%B3n%20est%C3%A1ndar%20datetime.,la%20fecha%20y%20hora%20actual.&text=Podemos%20acceder%20individualmente%20a%20los%20valores%20de%20la%20fecha.

* https://python-para-impacientes.blogspot.com/2014/02/operaciones-con-fechas-y-horas.html
