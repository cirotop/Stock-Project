# Requerimientos Funcionales - Stock Proyect

Funcionalidades que debe cumplir el sistema de control de stock por lote de la distribuidora de productos capilares, según lo relevado en las entrevistas con Darío Fabián Conti (1 a 7) y en la Charla Previa de Reestructuración. El sistema se centra **exclusivamente en el control de stock**: cuánto hay de cada producto, en qué lote y en qué habitación del edificio.

## RF-01 Gestión de usuarios y seguridad
- Acceso al sistema mediante usuario y contraseña.
- Dos roles: Administrador (acceso total) y Empleado (funciones limitadas).
- Cada usuario registra nombre de usuario, contraseña, nombre y apellido y rol.
- Alta, modificación (datos, contraseña y rol) y baja lógica de usuarios, exclusivas del Administrador.

## RF-02 Gestión de productos y categorías
- Alta, modificación y baja lógica de productos, exclusivas del Administrador.
- Cada producto se identifica por su código de barras de fábrica, único, y registra nombre, presentación, descripción, categoría y stock mínimo.
- Alta y modificación de categorías para agrupar los productos (shampoo, acondicionador, tinturas, fijadores, etc.), exclusivas del Administrador.
- La lectura del código de barras identifica el producto en todas las operaciones de stock.

## RF-03 Lotes e ingreso de mercadería
- El stock de cada producto se controla por lote. El número de lote y la fecha de vencimiento vienen de fábrica y solo se registran tal como vienen.
- Registro del ingreso de mercadería: se lee el código de barras y se cargan número de lote, fecha de vencimiento y cantidad.
- El número de lote es único en todo el sistema. Si se ingresa un lote ya existente del mismo producto y con la misma fecha de vencimiento, la cantidad se suma a ese lote; si coincide el número pero no el producto o la fecha, el ingreso se rechaza.
- Si al ingresar ya vienen unidades falladas, se registran por separado, con su motivo.

## RF-04 Salidas de mercadería por lote
- Registro de la salida de mercadería indicando, para cada producto, de qué lote o lotes sale cada cantidad (por ejemplo, 3 unidades del lote 500 y 7 del lote 502).
- Cada lote descuenta lo suyo y queda registrado qué lote salió.
- En cada salida se leen el código de barras y el número de lote de la caja. Un lote vencido no se puede elegir: si se lee un producto de un lote vencido, el sistema muestra "El producto está vencido".
- No se puede sacar de un lote más unidades sanas de las que tiene en la habitación de vigentes.

## RF-05 Fallas, vencimientos y traslado a la habitación de vencidos
- Registro de unidades falladas de un lote, con su motivo, separándolas de las sanas del mismo lote.
- El vencimiento es del lote entero: el sistema considera vencido un lote cuando llega su fecha de vencimiento, sin intervención del usuario.
- Registro del traslado, por lote, de la mercadería vencida y fallada desde la habitación de vigentes a la habitación de vencidos, leyendo cada caja al moverla. El traslado deja la fecha y el usuario.
- El stock de cada lote se muestra separado en: vigentes sanas, vigentes falladas, en vencidos por vencimiento y en vencidos por falla. La suma coincide con lo que hay físicamente en el edificio.

## RF-06 Retiro de fábrica y ajustes de stock
- Registro del retiro de fábrica en una sola operación: se descuenta toda la mercadería que está en la habitación de vencidos, sin leer unidad por unidad. Exclusivo del Administrador.
- Ajuste manual de cualquiera de las cantidades de un lote, con motivo obligatorio, cuando el conteo físico no coincide con el sistema. Exclusivo del Administrador.
- Toda operación de stock queda registrada como un movimiento, con su tipo, fecha y hora, usuario y detalle por lote.

## RF-07 Consultas y alertas
- Panel de alertas al ingresar al sistema, con cuatro listados:
  - **Stock bajo:** productos activos cuyo stock disponible está por debajo de su stock mínimo.
  - **Próximos a vencer:** lotes no vencidos, con vigentes sanas, que vencen dentro de los próximos 15 días.
  - **Vencidos en vigentes:** lotes vencidos que todavía tienen unidades en la habitación de vigentes.
  - **Fallados sin trasladar:** lotes con unidades falladas que todavía están en la habitación de vigentes.
- Consulta del stock de un producto, con el detalle de cada lote y de sus cantidades por habitación.

## Fuera de alcance
Quedan fuera de esta etapa: punto de venta / ventas con precios y cobros, listas de precios, clientes y cuenta corriente, medios de pago, caja y resúmenes mensuales, facturación e IVA, proveedores y pedidos, e integración con el sistema de la fábrica / laboratorio.
