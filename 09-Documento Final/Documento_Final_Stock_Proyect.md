<!-- portada -->
INSTITUTO SUPERIOR PARTICULAR INCORPORADO N.º 9045 "ZONA OESTE"

Técnico Superior en Desarrollo de Software, 2.º año

# Stock Proyect

## Sistema de control de stock por lote para una distribuidora de productos capilares

Documento final

**Materia:** Prácticas Profesionalizantes 1

**Profesor:** Sebastián Bruselario

**Integrantes:** Ciro Peñas · Juan Cruz Mansilla · Tiziano Barbaglia

Rosario, Santa Fe, 2026
<!-- /portada -->

# 1. Resumen

Stock Proyect es un sistema de escritorio para controlar el stock de una distribuidora de productos capilares que trabaja con una sola marca. De cada producto lleva la cuenta por lote: cuántas unidades hay, en qué habitación del edificio están y si están vigentes, vencidas o falladas.

El cliente, Darío Fabián Conti, llevaba el stock en papel y no controlaba los vencimientos. La mercadería vigente y la vencida se guardan en dos habitaciones del mismo edificio, y con el papel era difícil saber si un producto vencido seguía en la habitación de vigentes o si ya lo habían pasado a la de vencidos. Cada vencido que sale con un pedido es plata perdida y un problema con el cliente final.

Con el sistema, cada movimiento de mercadería se registra por lote. El sistema calcula solo qué lotes vencieron y avisa cuando un lote vencido sigue en la habitación de vigentes.

# 2. Contexto normativo

Los productos capilares son cosméticos y los regula la ANMAT. Cada unidad trae de fábrica su código de barras, su número de lote y su fecha de vencimiento. La distribuidora no define esos datos, los carga tal como vienen.

Para el análisis tuvimos en cuenta tres disposiciones:

- Disposición ANMAT 7809/2022, que incorpora el Reglamento MERCOSUR GMC 48/21. Obliga a que el rótulo de los cosméticos tenga número de lote y fecha de vencimiento.
- Disposición ANMAT 2069/18, de Buenas Prácticas de Distribución. Pide que los productos vencidos y los no conformes estén identificados y separados en un área propia hasta que se devuelvan al proveedor.
- Disposición ANMAT 10100/23. Sancionó a un distribuidor que guardaba productos vencidos mezclados con los vigentes.

En el sistema, esa área separada es la habitación de vencidos. Mientras un lote vencido tenga unidades en la habitación de vigentes, aparece en una alerta.

# 3. Alcance

El sistema cubre la gestión de usuarios, categorías y productos, el ingreso y la salida de mercadería por lote, el registro de fallas, el traslado a la habitación de vencidos, el retiro de fábrica, los ajustes de stock y las consultas y alertas de stock.

Quedan afuera el punto de venta (precios, cobros y medios de pago), los clientes y su cuenta corriente, la caja, la facturación, los proveedores y la conexión con el sistema de la fábrica.

# 4. Cómo se maneja el stock

Las unidades de cada lote se reparten en tres cantidades. Sumadas, dan lo que hay de ese lote en el edificio.

| Cantidad | Habitación | Qué representa |
| --- | --- | --- |
| Vigentes | Vigentes | Unidades en buen estado. Son las únicas que pueden salir, y solo si el lote no está vencido. |
| Vencidos | Vencidos | Unidades de un lote vencido que ya se trasladaron. Esperan el retiro de fábrica. |
| Fallados | Vencidos | Unidades falladas, guardadas junto con los vencidos. Esperan el retiro de fábrica. |

El vencimiento es del lote entero y nadie lo carga a mano: un lote pasa a estar vencido cuando llega su fecha de vencimiento.

## Circuito de la mercadería

1. Cuando llega una caja, se lee el código de barras y se cargan el número de lote, la fecha de vencimiento y la cantidad. Si vienen unidades falladas, se cargan como fallados, con el motivo.
2. En una salida se lee el código de barras y el lote de cada caja y se indica la cantidad. Cada lote descuenta sus unidades, por ejemplo 3 del lote 500 y 7 del lote 502. Si el lote está vencido, el sistema no deja elegirlo y muestra "El producto está vencido".
3. Si aparece una unidad fallada, se registra la falla. Esas unidades pasan de vigentes a fallados y se llevan con los vencidos.
4. Cuando llega la fecha de vencimiento, el lote queda vencido. Mientras tenga unidades en la habitación de vigentes, aparece en la alerta "vencidos en vigentes".
5. Al llevar el lote a la habitación de vencidos se lee la caja. El sistema pasa sus vigentes a vencidos y el lote sale de la alerta.
6. Cuando la fábrica se lleva lo vencido y lo fallado, se registra todo en una sola operación, sin leer unidad por unidad.

Cada una de estas operaciones se guarda como un movimiento, con el tipo, la fecha y hora, el usuario que la hizo y un detalle por lote.

# 5. Usuarios y permisos

Hay dos roles. El empleado hace el trabajo diario con la mercadería. El administrador puede hacer lo mismo y además maneja los usuarios, las categorías, los productos, el retiro de fábrica y los ajustes de stock.

| Función | Administrador | Empleado |
| --- | --- | --- |
| Registrar ingresos, salidas, fallas y traslados | Sí | Sí |
| Consultar alertas y stock | Sí | Sí |
| Registrar el retiro de fábrica | Sí | No |
| Ajustar stock | Sí | No |
| Gestionar usuarios, categorías y productos | Sí | No |

# 6. Alertas

Al iniciar sesión, el sistema muestra un panel con tres listas:

- Stock bajo: productos activos que tienen menos stock disponible que su stock mínimo. El stock disponible son las vigentes de los lotes que no vencieron.
- Próximos a vencer: lotes con unidades vigentes que vencen en los próximos 15 días.
- Vencidos en vigentes: lotes vencidos que todavía tienen unidades en la habitación de vigentes.

# 7. Diagrama de clases

El diagrama tiene las clases del dominio (Usuario, Rol, Categoría, Producto, Lote, Movimiento y DetalleMovimiento), un registro para cada colección y un controlador por caso de uso. Casi toda la lógica del stock está en Lote, que guarda las tres cantidades, sabe si está vencido y tiene las operaciones de salida, falla, traslado, retiro y ajuste. Cada operación crea un Movimiento con un DetalleMovimiento por cada lote que toca.

El diagrama es demasiado ancho para una hoja A4, así que va partido en dos y girado: para leerlo hay que girar la hoja. El original completo está en `07-Diagrama De Clases/DCC.png`.

<!-- apaisado -->
### Parte 1: modelo de dominio y registros

![Diagrama de clases, parte 1: modelo de dominio y registros](img/DCC_1_dominio.png)

### Parte 2: controladores y tipos de datos

![Diagrama de clases, parte 2: controladores y tipos de datos](img/DCC_2_controladores.png)
<!-- /apaisado -->

# 8. Casos de uso y diagramas de secuencia

Elegimos tres casos de uso que siguen a un lote desde que entra al edificio hasta que pasa a la habitación de vencidos. Cada uno va con su diagrama de secuencia.

## CU-05 - Registrar ingreso de mercadería

**Actores:** Administrador, Empleado (primario).

**Precondiciones:** El usuario inició sesión.

**Camino básico:**

1. El usuario lee el código de barras de la caja.
2. El sistema muestra el producto.
3. El usuario ingresa el número de lote, la fecha de vencimiento y la cantidad de unidades vigentes, tal como vienen de fábrica.
4. Si vienen unidades falladas, el usuario ingresa su cantidad y el motivo.
5. El sistema verifica que el número de lote no exista.
6. El sistema crea el lote con sus vigentes y sus fallados.
7. El sistema registra un movimiento de INGRESO con la fecha y hora, el usuario y su detalle.

**Caminos alternativos:**

- 2.a El código de barras no corresponde a ningún producto o el producto está inactivo.
  - 2.a.1 El sistema muestra "El producto no existe o está inactivo" y termina.
- 3.a Alguna cantidad es negativa, o la suma de vigentes y falladas es cero.
  - 3.a.1 El sistema muestra "La cantidad debe ser mayor a cero" y vuelve al paso 3.
- 4.a Se ingresan unidades falladas sin motivo.
  - 4.a.1 El sistema pide el motivo.
- 5.a El número de lote ya existe, para el mismo producto y con la misma fecha de vencimiento.
  - 5.a.1 El sistema suma las cantidades a ese lote y sigue en el paso 7.
- 5.b El número de lote ya existe con otro producto u otra fecha de vencimiento.
  - 5.b.1 El sistema muestra "El número de lote ya existe con otros datos" y vuelve al paso 3.

**Postcondiciones:** El lote tiene las unidades ingresadas en la habitación de vigentes. Si el lote ya está vencido o vence en 15 días o menos, aparece en las alertas (CU-11).

**Escenario de éxito:** el ingreso quedó registrado y el stock del lote actualizado.

**Reglas:** RN-03, RN-04, RN-07, RN-15, RN-16, RN-19.

### Diagrama de secuencia CU-05: registrarIngreso

![Diagrama de secuencia CU-05: registrarIngreso](img/DSD_CU-05_registrarIngreso.png)

## CU-06 - Registrar salida de mercadería

**Actores:** Administrador, Empleado (primario).

**Precondiciones:** El usuario inició sesión.

**Camino básico:**

1. El usuario lee el código de barras y el número de lote de la caja del producto que sale.
2. El sistema verifica que el lote exista, que corresponda a ese producto y que no esté vencido, y muestra sus vigentes.
3. El usuario ingresa la cantidad que sale de ese lote.
4. El usuario repite los pasos 1 a 3 por cada producto y lote que sale (por ejemplo, 3 unidades del lote 500 y 7 del lote 502).
5. El usuario confirma la salida.
6. El sistema verifica que cada lote tenga las vigentes suficientes, sumando los renglones del mismo lote.
7. El sistema descuenta de cada lote la cantidad que salió.
8. El sistema registra un movimiento de SALIDA con un detalle por lote.

**Caminos alternativos:**

- 2.a El número de lote no existe.
  - 2.a.1 El sistema muestra "El lote no existe" y vuelve al paso 1.
- 2.b El lote no corresponde al producto leído.
  - 2.b.1 El sistema muestra "El lote no corresponde al producto" y vuelve al paso 1.
- 2.c El lote está vencido.
  - 2.c.1 El sistema muestra "El producto está vencido", no deja elegir ese lote y vuelve al paso 1.
- 5.a La salida no tiene ningún renglón.
  - 5.a.1 El sistema no deja confirmar.
- 6.a Un lote no tiene vigentes suficientes para la cantidad pedida.
  - 6.a.1 El sistema muestra "Stock insuficiente en el lote" con el número de lote y la cantidad disponible, no descuenta nada y vuelve al paso 3.

**Postcondiciones:** Cada lote quedó descontado y el movimiento registra qué lote salió y cuánto.

**Escenario de éxito:** la salida quedó registrada por lote.

**Reglas:** RN-07, RN-13, RN-14, RN-17.

### Diagrama de secuencia CU-06: registrarSalida

![Diagrama de secuencia CU-06: registrarSalida](img/DSD_CU-06_registrarSalida.png)

## CU-08 - Registrar traslado a vencidos

**Actores:** Administrador, Empleado (primario).

**Precondiciones:** El usuario inició sesión.

**Camino básico:**

1. El usuario consulta los lotes pendientes de traslado (alerta "vencidos en vigentes").
2. El usuario lleva una caja a la habitación de vencidos y lee su código de barras y su lote.
3. El sistema pasa las vigentes del lote vencido a vencidos.
4. El usuario repite los pasos 2 y 3 por cada lote que traslada. Si un lote viene en varias cajas, se lee una vez, cuando ya se movieron todas sus cajas; las lecturas repetidas del mismo lote en un traslado se ignoran.
5. El sistema registra un movimiento de TRASLADO con un detalle por lote y por cantidad trasladada.

**Caminos alternativos:**

- 2.a El número de lote no existe.
  - 2.a.1 El sistema muestra "El lote no existe" y vuelve al paso 2.
- 3.a El lote no tiene nada pendiente (no está vencido o no le quedan vigentes).
  - 3.a.1 El sistema muestra "El lote no tiene unidades pendientes de traslado" y vuelve al paso 2.

**Postcondiciones:** Los lotes trasladados salen de la alerta "vencidos en vigentes". Los que no se trasladaron siguen en la alerta. Queda la fecha en que cada lote entró a la habitación de vencidos.

**Escenario de éxito:** el traslado quedó registrado lote por lote.

**Reglas:** RN-07, RN-08, RN-21, RN-25.

### Diagrama de secuencia CU-08: registrarTraslado

![Diagrama de secuencia CU-08: registrarTraslado](img/DSD_CU-08_registrarTraslado.png)

# 9. Conclusión

Con Stock Proyect la distribuidora deja el control en papel y sabe, para cada producto, cuánto tiene, de qué lote y en qué habitación. Lo que más le preocupaba a Darío era que un vencido quedara mezclado con lo vigente. Para evitarlo, el sistema calcula el vencimiento de cada lote, no deja sacar lotes vencidos, avisa cuando uno sigue en la habitación de vigentes y registra el traslado y el retiro de fábrica. Es la separación que pide la Disposición ANMAT 2069/18.

El resto del análisis (entrevistas, requerimientos, reglas de negocio, diccionario de datos, casos de uso, DER y diagramas de secuencia) está en las carpetas 01 a 08 del repositorio.
