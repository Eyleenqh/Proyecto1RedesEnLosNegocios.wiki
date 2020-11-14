Steven Vargas y Eyleen Quirós

CREATE DATABASE bdRedes;

use bdRedes;

CREATE TABLE archivosPeligrosos(

	id int primary key  AUTO_INCREMENT,

	nombre varchar(100) not null,

	firma varchar(200) not null

);

CREATE  TABLE clientes(

	id int primary key AUTO_INCREMENT,

	direccionIp varchar(50) not null

);

CREATE TABLE cliente_archivo(

	id int primary key AUTO_INCREMENT,

	idCliente int not null,

	idArchivoPeligroso int not null

);

DELIMITER $$

create procedure obtenerArchivosPeligrosos()

BEGIN

	select c.direccionIp, a.nombre , count(*) as cantidadDetecciones 

              from cliente_archivo ca 
                  join archivospeligrosos a 
                      on a.id = ca.idArchivoPeligroso
                         join clientes c 
                             on c.id = ca.idCliente
                                GROUP BY ca.idArchivoPeligroso, ca.idCliente ORDER BY c.direccionIp asc;

END$$

DELIMITER ;