SELECT
    productos.Nombre AS producto,
    Cantidad,
    Fecha_movimiento,
    transaccion.Tipo,
    clientes.ID_cliente
FROM
    Estudiante_1.Producto AS productos,
    Estudiante_1.Cliente AS clientes,
    Estudiante_1.Hecho_Movimiento AS movimientos,
    Estudiante_1.TipoTransaccion AS transaccion
WHERE
    movimientos.Fecha_movimiento BETWEEN '1960-01-01 00:00:00' AND '2022-01-01 00:00:00'
    AND clientes.ID_cliente = 1
    AND productos.Nombre = 'Silla';