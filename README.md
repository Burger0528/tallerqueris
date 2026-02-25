# 📘 CONSULTAS BASE DE DATOS TIENDA

====================================================
1️CONSULTAS BÁSICAS


-- OFICINAS
SELECT codigo_oficina, ciudad 
FROM oficina;

-- OFICINAS EN ESPAÑA
SELECT ciudad, telefono 
FROM oficina 
WHERE pais = 'España';

-- EMPLEADOS Y JEFES (JEFE = 7)
SELECT nombre, apellido1, apellido2, email 
FROM empleado 
WHERE codigo_jefe = 7;

-- EL GRAN JEFE (SIN JEFE)
SELECT puesto, nombre, apellido1, apellido2, email 
FROM empleado 
WHERE codigo_jefe IS NULL;

-- FORMAS DE PAGO
SELECT DISTINCT forma_pago 
FROM pago;

-- STOCK ORNAMENTAL
SELECT * 
FROM producto 
WHERE gama = 'Ornamentales' 
AND cantidad_en_stock > 100 
ORDER BY precio_venta DESC;

-- CLIENTES MADRID (REP 11 O 30)
SELECT nombre_cliente, ciudad, codigo_empleado_rep_ventas 
FROM cliente 
WHERE ciudad = 'Madrid' 
AND (codigo_empleado_rep_ventas = 11 
     OR codigo_empleado_rep_ventas = 30);

-- NO COMERCIALES
SELECT nombre, apellido1, puesto 
FROM empleado 
WHERE puesto <> 'Representante Ventas';

-- CLIENTES NACIONALES
SELECT nombre_cliente 
FROM cliente 
WHERE pais = 'Spain';

-- ESTADOS DE PEDIDO
SELECT DISTINCT estado AS "Estado pedido" 
FROM pedido;

-- PAGOS 2008
SELECT DISTINCT codigo_cliente AS 'Codigo cliente que pagaron en 2008' 
FROM pago 
WHERE YEAR(fecha_pago) = 2008;

-- PEDIDOS RECHAZADOS 2009
SELECT * 
FROM pedido 
WHERE estado = 'Rechazado' 
AND YEAR(fecha_pedido) = 2009;

-- ENTREGAS DE ENERO
SELECT * 
FROM pedido 
WHERE MONTH(fecha_entrega) = 1;

-- PAYPAL 2008 (MAYOR A MENOR)
SELECT * 
FROM pago 
WHERE forma_pago = 'PayPal' 
AND YEAR(fecha_pago) = 2008
ORDER BY total DESC;


2️ CONSULTAS MULTITABLA (JOINs)


-- CLIENTES Y REPRESENTANTES
SELECT c.nombre_cliente, e.nombre, e.apellido1
FROM cliente c
JOIN empleado e ON c.codigo_empleado_rep_ventas = e.codigo_empleado;

-- PAGOS REALIZADOS
SELECT DISTINCT c.nombre_cliente, e.nombre, e.apellido1
FROM cliente c
JOIN pago p ON c.codigo_cliente = p.codigo_cliente
JOIN empleado e ON c.codigo_empleado_rep_ventas = e.codigo_empleado;

-- CLIENTES SIN PAGOS
SELECT c.nombre_cliente, e.nombre, e.apellido1
FROM cliente c
JOIN empleado e ON c.codigo_empleado_rep_ventas = e.codigo_empleado
LEFT JOIN pago p ON c.codigo_cliente = p.codigo_cliente
WHERE p.codigo_cliente IS NULL;

-- LOCALIZACIÓN
SELECT DISTINCT c.nombre_cliente, e.nombre, e.apellido1, o.ciudad
FROM cliente c
JOIN pago p ON c.codigo_cliente = p.codigo_cliente
JOIN empleado e ON c.codigo_empleado_rep_ventas = e.codigo_empleado
JOIN oficina o ON e.codigo_oficina = o.codigo_oficina;

-- OFICINAS CON CLIENTES EN FUENLABRADA
SELECT DISTINCT o.linea_direccion1, o.linea_direccion2
FROM oficina o
JOIN empleado e ON o.codigo_oficina = e.codigo_oficina
JOIN cliente c ON e.codigo_empleado = c.codigo_empleado_rep_ventas
WHERE c.ciudad = 'Fuenlabrada';

-- EMPLEADOS Y SUS JEFES
SELECT e.nombre AS empleado, j.nombre AS jefe
FROM empleado e
LEFT JOIN empleado j ON e.codigo_jefe = j.codigo_empleado;

-- EMPLEADO, JEFE Y JEFE DEL JEFE
SELECT e.nombre AS empleado,
       j.nombre AS jefe,
       jj.nombre AS jefe_del_jefe
FROM empleado e
LEFT JOIN empleado j ON e.codigo_jefe = j.codigo_empleado
LEFT JOIN empleado jj ON j.codigo_jefe = jj.codigo_empleado;

-- CLIENTES CON RETRASOS
SELECT DISTINCT c.nombre_cliente
FROM cliente c
JOIN pedido p ON c.codigo_cliente = p.codigo_cliente
WHERE p.fecha_entrega > p.fecha_esperada;

-- GAMAS COMPRADAS POR CLIENTE
SELECT DISTINCT c.nombre_cliente, g.gama
FROM cliente c
JOIN pedido p ON c.codigo_cliente = p.codigo_cliente
JOIN detalle_pedido dp ON p.codigo_pedido = dp.codigo_pedido
JOIN producto pr ON dp.codigo_producto = pr.codigo_producto
JOIN gama_producto g ON pr.gama = g.gama;


3️ CONSULTAS DE CONJUNTOS


-- CLIENTES SIN PAGOS
SELECT nombre_cliente
FROM cliente
WHERE codigo_cliente NOT IN (SELECT codigo_cliente FROM pago);

-- CLIENTES SIN PEDIDOS
SELECT nombre_cliente
FROM cliente
WHERE codigo_cliente NOT IN (SELECT codigo_cliente FROM pedido);

-- CLIENTES SIN PAGOS NI PEDIDOS
SELECT nombre_cliente
FROM cliente
WHERE codigo_cliente NOT IN (SELECT codigo_cliente FROM pago)
AND codigo_cliente NOT IN (SELECT codigo_cliente FROM pedido);

-- EMPLEADOS SIN OFICINA
SELECT nombre
FROM empleado
WHERE codigo_oficina IS NULL;

-- EMPLEADOS SIN CLIENTES
SELECT e.nombre
FROM empleado e
LEFT JOIN cliente c ON e.codigo_empleado = c.codigo_empleado_rep_ventas
WHERE c.codigo_cliente IS NULL;

-- EMPLEADOS SIN CLIENTES + OFICINA
SELECT e.nombre, o.ciudad
FROM empleado e
LEFT JOIN cliente c ON e.codigo_empleado = c.codigo_empleado_rep_ventas
LEFT JOIN oficina o ON e.codigo_oficina = o.codigo_oficina
WHERE c.codigo_cliente IS NULL;

-- PRODUCTOS NUNCA PEDIDOS
SELECT pr.nombre, pr.descripcion, g.imagen
FROM producto pr
JOIN gama_producto g ON pr.gama = g.gama
LEFT JOIN detalle_pedido dp ON pr.codigo_producto = dp.codigo_producto
WHERE dp.codigo_producto IS NULL;

-- OFICINAS SIN REPRESENTANTES QUE VENDAN 'FRUTALES'
SELECT o.codigo_oficina
FROM oficina o
WHERE o.codigo_oficina NOT IN (
    SELECT e.codigo_oficina
    FROM empleado e
    JOIN cliente c ON e.codigo_empleado = c.codigo_empleado_rep_ventas
    JOIN pedido p ON c.codigo_cliente = p.codigo_cliente
    JOIN detalle_pedido dp ON p.codigo_pedido = dp.codigo_pedido
    JOIN producto pr ON dp.codigo_producto = pr.codigo_producto
    WHERE pr.gama = 'Frutales'
);

-- CLIENTES CON PEDIDOS PERO SIN PAGOS
SELECT DISTINCT c.nombre_cliente
FROM cliente c
JOIN pedido p ON c.codigo_cliente = p.codigo_cliente
LEFT JOIN pago pa ON c.codigo_cliente = pa.codigo_cliente
WHERE pa.codigo_cliente IS NULL;

-- EMPLEADOS SIN CLIENTES Y SU JEFE
SELECT e.nombre AS empleado, j.nombre AS jefe
FROM empleado e
LEFT JOIN cliente c ON e.codigo_empleado = c.codigo_empleado_rep_ventas
LEFT JOIN empleado j ON e.codigo_jefe = j.codigo_empleado
WHERE c.codigo_cliente IS NULL;

4️ AGREGACIÓN Y ESTADÍSTICAS


-- TOTAL EMPLEADOS
SELECT COUNT(*) AS total_empleados
FROM empleado;

-- CLIENTES POR PAÍS
SELECT pais, COUNT(*) AS total_clientes
FROM cliente
GROUP BY pais;

-- PAGO MEDIO EN 2009
SELECT AVG(total) AS pago_medio_2009
FROM pago
WHERE YEAR(fecha_pago) = 2009;






## AUTORES

- Carlos Andres Colimba Botina  
- Jorge Andres Hurtado

