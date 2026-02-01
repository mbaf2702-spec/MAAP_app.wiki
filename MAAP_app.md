# Análisis del sistema

## Problemática
En la tienda de ropa MAAP, el registro de las facturas se realiza actualmente de forma manual, lo que genera errores en los datos, pérdida de información y dificultades para mantener un control adecuado de las ventas. Este procedimiento también complica la búsqueda de facturas por número o fecha y el cálculo correcto de los totales, especialmente cuando el volumen de transacciones aumenta. Como consecuencia, la gestión de ventas se vuelve lenta, poco confiable y propensa a fallos humanos, afectando la organización y el control administrativo del negocio.

## Objetivo del sistema
El objetivo principal del sistema es desarrollar una aplicación con un menú de opciones que permita registrar y gestionar eficientemente las facturas de la tienda de ropa MAAP, automatizando el proceso de facturación. La aplicación permitirá registrar facturas, calcular automáticamente los totales, consultar información de ventas y visualizar un registro general, facilitando el acceso a la información y mejorando el control de las ventas mediante un sistema organizado, rápido y seguro.

## Requerimientos funcionales
El sistema de gestión de facturación para la tienda MAAP deberá permitir:
•	Registrar nuevas facturas, incluyendo datos como fecha, cliente, número de factura y productos vendidos.
•	Ingresar productos con su respectivo precio y cantidad dentro de cada factura.
•	Calcular automáticamente el monto total a pagar por cada factura.
•	Consultar facturas registradas mediante el número de factura.
•	Consultar facturas por fecha o por rangos de fechas.
•	Visualizar un listado general de todas las facturas registradas.
•	Editar la información de una factura, como datos del cliente o la fecha.
•	Eliminar facturas de manera segura, solicitando confirmación antes de realizar la acción.

## Relación con la solución propuesta
Estos requerimientos se cumplen mediante el desarrollo de una aplicación en Java Swing conectada a una base de datos MySQL, que reemplaza el registro manual de facturas por un sistema automatizado, confiable y fácil de usar, contribuyendo a una mejor gestión de la información y al control eficiente de las ventas de la tienda MAAP.
El sistema centraliza productos (con color y modelo), clientes y proveedores, y registra transacciones de compra y venta. Cada venta genera su factura con detalle y total calculado automáticamente, permitiendo consultas por número y fecha.

