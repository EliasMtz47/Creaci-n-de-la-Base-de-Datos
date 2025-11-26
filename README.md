# Creaci-n-de-la-Base-de-Datos
Practica 01
use PRACTICA01
SELECT * FROM Empleado

INSERT INTO Puestos (noPuesto, puesto, descripcion)
VALUES (201, 'Ventas', 'Atención a clientes')

select * from Puestos

INSERT INTO Puestos (noPuesto, puesto, descripcion)
VALUES (203, 'Cajas', 'Cobranza')

INSERT INTO Puestos (noPuesto, puesto, descripcion)
VALUES (205, 'Muebles', 'Mostrador')

INSERT INTO Puestos (noPuesto, puesto, descripcion)
VALUES (207, 'Ropa', 'Encargado_probador')

select * from Empleado

INSERT INTO [dbo].[centroTrabajo] ([noCentro], [nombreCentro], [ciudad]) VALUES 
(N'000201', N'Tiendas Angel Flores Ropa', N'Culiacan'),
(N'000202', N'Tiendas Angel Flores Muebles', N'Culiacan'),
(N'000203', N'Tiendas Angel Flores Cajas', N'Culiacan'),
(N'049001', N'La Primavera Ropa', N'Culiacan'),
(N'049002', N'La Primavera Muebles', N'Culiacan'),
(N'049003', N'La Primavera Cajas', N'Culiacan')
GO

select * from centroTrabajo

INSERT INTO Empleado 
(nombre, apellidoP, apellidoM, fecha_Nacimiento, RFC, centroTrabajo, puesto, descripcionPuesto, directivo)
VALUES 
('Zaira', 'Maldonado', 'Guerra', '1986-12-30', 'MAGZ861230XXX', 'Tienda Muebles', 5, 'Demostradora', 0);

INSERT INTO Empleado 
(nombre, apellidoP, apellidoM, fecha_Nacimiento, RFC, centroTrabajo, puesto, descripcionPuesto, directivo)
VALUES 
('Samuel', 'Samarripa', 'Rios', '1979-10-07', 'SARS791007XXX', 'Tienda Ropa', 11, 'Encargado', 0);

INSERT INTO Empleado 
(nombre, apellidoP, apellidoM, fecha_Nacimiento, RFC, centroTrabajo, puesto, descripcionPuesto, directivo)
VALUES 
('Uriel', 'Guerrero', 'Rojas', '1991-02-27', 'GUER910227XXX', 'Tienda Electronica', 7, 'Distribuidor', 0);

INSERT INTO Empleado 
(nombre, apellidoP, apellidoM, fecha_Nacimiento, RFC, centroTrabajo, puesto, descripcionPuesto, directivo)
VALUES 
('Antonio', 'Mendez', 'Tejeda', '1975-02-24', 'META750224XXX', 'Tienda Envio', 13, 'Subgerente', 1);

INSERT INTO Empleado 
(nombre, apellidoP, apellidoM, fecha_Nacimiento, RFC, centroTrabajo, puesto, descripcionPuesto, directivo)
VALUES 
('Andrea', 'Perez', 'Ramirez', '2007-03-11', 'PERA070311XXX', 'Tienda Accesorios', 16, 'Gerente', 1);

INSERT INTO Empleado 
(nombre, apellidoP, apellidoM, fecha_Nacimiento, RFC, centroTrabajo, puesto, descripcionPuesto, directivo)
VALUES 
('David', 'Galvan', 'Estala', '1971-05-12', 'GAED710512XXX', 'Tienda Deportes', 21, 'Auxiliar', 0);

INSERT INTO Empleado 
(nombre, apellidoP, apellidoM, fecha_Nacimiento, RFC, centroTrabajo, puesto, descripcionPuesto, directivo)
VALUES 
('Ricardo', 'Malagon', 'Ruiz', '1999-07-22', 'MARR990722XXX', 'Tienda Sistemas', 11, 'Ayudante', 0);

