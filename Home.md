# Delimitación del problema y Análisis previo:
## Los requisitos de la aplicación:

_**1. Inventario:**_ Mantiene la información de los productos existentes, de los pedidos realizados, los pedidos a realizar, los productos comprados y los productos vendidos.
Este tiene como objetivo controlar y gestionar el inventario.
Tiene asociados los productos, los proveedores, los pedidos y productos vendidos.
Elementos: Proveedor, producto, pedido, precio, cantidad, productos vendidos.

_**2. Venta:**_ Mantiene la información de las ventas realizadas, facturación creada y esta enlazada al registro de inventario para actualizar existencias y realizar pedidos para el almacén en caso de que se agoten las existencias.
Este tiene como objetivo controlar y gestionar las ventas.
Tiene asociados los productos y las ventas.
Elementos: Producto, pedido, factura, precio, cantidad.

_**3. Proveedor:**_ Mantiene la información de los proveedores, compras u órdenes realizadas a un proveedor, el producto comprado, el precio y la cantidad.
Este tiene como objetivo controlar y gestionar los proveedores.
Tiene asociados los productos, los proveedores y los pedidos.
Elementos: Nombre, NIT, teléfono, dirección, ciudad, producto, pedido, precio y cantidad.


_**Para ver el prototipo funcionando por favor siga el siguiente link: [Prototipo UML](http://env-0826801.jl.serv.net.mx/prototipoUML/)**_