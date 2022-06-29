INSERT INTO Fecha
	( Fecha, dia, mes, Anio, Numero_semana_ISO )
VALUES
	( '1964-12-28 19:30:00', 28, 'Dec', 1964, 52);
INSERT INTO Fecha
	( Fecha, dia, mes, Anio, Numero_semana_ISO )
VALUES
	( '2001-07-08 20:00:00', 07, 'Jul', 2001, 20);
INSERT INTO Fecha
	( Fecha, dia, mes, Anio, Numero_semana_ISO )
VALUES
	( '2004-05-07 16:00:00', 07, 'May', 2004, 15);
INSERT INTO Fecha
	( Fecha, dia, mes, Anio, Numero_semana_ISO )
VALUES
	( '2009-30-03 14:00:00', 30, 'Mar', 2009, 37);
INSERT INTO Cliente
	( ID_Cliente, Cliente_Factura, Grupo_compras, Categoria, Codigo_postal, Contacto_principal )
VALUES
	( 1, 701, 'DIURNO','VIP', 'ZIPAQUIRA', 'PEDRO LOPEZ');
INSERT INTO Cliente
	( ID_Cliente, Cliente_Factura, Grupo_compras, Categoria, Codigo_postal, Contacto_principal )
VALUES
	( 2, 702, 'DIURNO','VIP', 'BOGOTA', 'JUAN PEREZ');
INSERT INTO Cliente
	( ID_Cliente, Cliente_Factura, Grupo_compras, Categoria, Codigo_postal, Contacto_principal )
VALUES
	( 3, 703, 'NOCTURNO','GOLD', 'CHIA', 'ZULMA ROJAS');
INSERT INTO Cliente
	( ID_Cliente, Cliente_Factura, Grupo_compras, Categoria, Codigo_postal, Contacto_principal )
VALUES
	( 4, 704, 'NOCTURNO','GOLD', 'CAJICA', 'JUAN PEREZ');
INSERT INTO Cliente
	( ID_Cliente, Cliente_Factura, Grupo_compras, Categoria, Codigo_postal, Contacto_principal )
VALUES
	( 5, 705, 'DIURNO','PLATINUM', 'CHIA', 'JUAN PEREZ');
INSERT INTO Proveedor
	( ID_Proveedor, Nombre, Categoria, Contacto_principal, Referencia, Dias_pago, Codigo_postal)
VALUES
	( 10, 'ABC', 'AAA','JORGE', 'MAYORISTA', 30 , 1010);
INSERT INTO Proveedor
	( ID_Proveedor, Nombre, Categoria, Contacto_principal, Referencia, Dias_pago, Codigo_postal)
VALUES
	( 11, 'DEF', 'AA','JUAN', 'MAYORISTA', 40 , 1111);
INSERT INTO Proveedor
	( ID_Proveedor, Nombre, Categoria, Contacto_principal, Referencia, Dias_pago, Codigo_postal)
VALUES
	( 12, 'GHI', 'A','PEDRO', 'MINORISTA', 45 , 1212);
INSERT INTO Proveedor
	( ID_Proveedor, Nombre, Categoria, Contacto_principal, Referencia, Dias_pago, Codigo_postal)
VALUES
	( 13, 'JKL', 'BB','PEDRO', 'MINORISTA', 60 , 1313);
INSERT INTO Proveedor
	( ID_Proveedor, Nombre, Categoria, Contacto_principal, Referencia, Dias_pago, Codigo_postal)
VALUES
	( 14, 'MNN', 'ABB','KILO', 'MINORISTA', 10 , 1414);
INSERT INTO Producto
	( ID_Producto, Nombre, Marca, Paquete_de_compra, Color, Necesita_refrigeracion, Dias_tiempo_entrega, cantidad_por_salida, Precio_minorista_recomendado, Paquete_de_venta, Precio_unitario )
VALUES
	( 100 ,'Silla', 'Rimax', 'Muebles','Azul', true, 10 , 100,20.5,'PROMOCION', 2.3);
INSERT INTO Producto
	( ID_Producto, Nombre, Marca, Paquete_de_compra, Color, Necesita_refrigeracion, Dias_tiempo_entrega, cantidad_por_salida, Precio_minorista_recomendado, Paquete_de_venta, Precio_unitario )
VALUES
	( 101 ,'mesa', 'Rimax', 'Muebles','blanca', true, 20 , 100,24.5,'PROMOCION',5.3);
INSERT INTO Producto
	( ID_Producto, Nombre, Marca, Paquete_de_compra, Color, Necesita_refrigeracion, Dias_tiempo_entrega, cantidad_por_salida, Precio_minorista_recomendado, Paquete_de_venta, Precio_unitario )
VALUES
	( 102 ,'mueble', 'Rimax', 'Muebles','negro', true, 20 , 100,100.5,'PROMOCION',50.9);
INSERT INTO Producto
	( ID_Producto, Nombre, Marca, Paquete_de_compra, Color, Necesita_refrigeracion, Dias_tiempo_entrega, cantidad_por_salida, Precio_minorista_recomendado, Paquete_de_venta, Precio_unitario )
VALUES
	( 103 ,'cama', 'Madera', 'Muebles','cafe', true, 30 , 100,200.5,'PROMOCION',400.9);
INSERT INTO Producto
	( ID_Producto, Nombre, Marca, Paquete_de_compra, Color, Necesita_refrigeracion, Dias_tiempo_entrega, cantidad_por_salida, Precio_minorista_recomendado, Paquete_de_venta, Precio_unitario )
VALUES
	( 104 ,'ccortina', 'Tela', 'Muebles','azul', true, 30 , 100,50.5,'PROMOCION',50.9);
INSERT INTO Producto
	( ID_Producto, Nombre, Marca, Paquete_de_compra, Color, Necesita_refrigeracion, Dias_tiempo_entrega, cantidad_por_salida, Precio_minorista_recomendado, Paquete_de_venta, Precio_unitario )
VALUES
	( 104 ,'ccortina', 'Tela', 'Muebles','azul', true, 30 , 100,50.5,'PROMOCION',50.9);
INSERT INTO TipoTransaccion 
	( ID_Tipo_transaccion, Tipo )
VALUES
	( 1, 'compra');
INSERT INTO TipoTransaccion 
	( ID_Tipo_transaccion, Tipo )
VALUES
	( 2, 'venta');
INSERT INTO TipoTransaccion 
	( ID_Tipo_transaccion, Tipo )
VALUES
	( 3, 'credito');
INSERT INTO TipoTransaccion 
	( ID_Tipo_transaccion, Tipo )
VALUES
	( 4, 'pago');
INSERT INTO TipoTransaccion 
	( ID_Tipo_transaccion, Tipo )
VALUES
	( 5, 'devolucion');
INSERT INTO Hecho_Movimiento
( Fecha_movimiento, ID_producto, ID_Proveedor, ID_Cliente, ID_Tipo_transaccion, Cantidad)
VALUES
('1964-12-28 19:30:00',101,12,4,3,100);
INSERT INTO Hecho_Movimiento
( Fecha_movimiento, ID_producto, ID_Proveedor, ID_Cliente, ID_Tipo_transaccion, Cantidad)
VALUES
('2001-07-08 20:00:00',102,11,3,2,300);
INSERT INTO Hecho_Movimiento
( Fecha_movimiento, ID_producto, ID_Proveedor, ID_Cliente, ID_Tipo_transaccion, Cantidad)
VALUES
('2008-07-08 20:00:00',100,13,2,1,700);
INSERT INTO Hecho_Movimiento
( Fecha_movimiento, ID_producto, ID_Proveedor, ID_Cliente, ID_Tipo_transaccion, Cantidad)
VALUES
('2010-12-08 10:00:00',104,11,1,2,900);
INSERT INTO Hecho_Movimiento
( Fecha_movimiento, ID_producto, ID_Proveedor, ID_Cliente, ID_Tipo_transaccion, Cantidad)
VALUES
('2009-03-03 14:00:00',100,14,3,2,1000);