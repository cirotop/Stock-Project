<!-- portada -->
INSTITUTO SUPERIOR PARTICULAR INCORPORADO N.º 9045 "ZONA OESTE"

Técnico Superior en Desarrollo de Software — 2.º año

# Stock Proyect

## Sistema de control de stock por lote para una distribuidora de productos capilares

Documento final

**Materia:** Prácticas Profesionalizantes 1

**Profesor:** Sebastián Bruselario

**Integrantes:** Ciro Peñas · Juan Cruz Mansilla · Tiziano Barbaglia

Rosario, Santa Fe — 2026
<!-- /portada -->

# 1. Resumen

Stock Proyect es un sistema de escritorio para controlar el stock de una distribuidora de productos capilares que trabaja con una sola marca. El sistema lleva la cuenta de cada producto **por lote**: cuántas unidades hay, en qué habitación del edificio están y en qué estado se encuentran (vigentes, vencidas o falladas).

El cliente, Darío Fabián Conti, tenía el stock en papel y sin control de vencimientos. Su problema principal es que la mercadería vigente y la vencida se guardan en **dos habitaciones distintas del mismo edificio**, y era difícil detectar cuándo un producto vencido seguía en la habitación de vigentes o cuándo había entrado efectivamente a la de vencidos. Un vencido que se escapa es plata perdida y un riesgo con el cliente final.

El sistema resuelve eso registrando cada movimiento de mercadería por lote, calculando solo los vencimientos y avisando cuando hay algo fuera de lugar.

# 2. Contexto normativo

Los productos capilares son cosméticos regulados por la **ANMAT**. Cada unidad trae de fábrica su código de barras, su número de lote y su fecha de vencimiento; la distribuidora no los define, solo los registra.

- **Disposición ANMAT 7809/2022** (Reglamento MERCOSUR GMC 48/21): el rótulo de los cosméticos debe incluir número de lote y fecha de vencimiento.
- **Disposición ANMAT 2069/18** (Buenas Prácticas de Distribución): los productos vencidos y los no conformes deben estar identificados y separados en un área específica hasta su devolución al proveedor.
- **Disposición ANMAT 10100/23**: sanción a un distribuidor por mezclar productos vencidos con vigentes.

El sistema refleja esa separación con la habitación de vencidos y avisa cuando lo vencido sigue mezclado con lo vigente.

# 3. Alcance

**Incluye:** gestión de usuarios, categorías y productos; ingreso de mercadería por lote; salidas por lote; registro de fallas; traslado a la habitación de vencidos; retiro de fábrica; ajustes de stock; alertas y consultas de stock.

**No incluye:** punto de venta (precios, cobros, medios de pago), clientes y cuenta corriente, caja, facturación, proveedores e integración con el sistema de la fábrica.

# 4. Cómo se maneja el stock

Cada lote reparte sus unidades en **tres cantidades**. La suma de las tres siempre coincide con lo que hay de ese lote físicamente en el edificio.

| Cantidad | Habitación | Qué representa |
| --- | --- | --- |
| Vigentes | Vigentes | Unidades en buen estado. Son las únicas que pueden salir, siempre que el lote no esté vencido. |
| Vencidos | Vencidos | Unidades de un lote vencido que ya se trasladaron. Esperan el retiro de fábrica. |
| Fallados | Vencidos | Unidades falladas, separadas junto con los vencidos. Esperan el retiro de fábrica. |

El vencimiento es del **lote entero** y nadie lo marca a mano: el sistema considera vencido un lote cuando llega su fecha de vencimiento.

## Circuito de la mercadería

1. **Ingreso:** llega una caja, se lee el código de barras y se cargan el número de lote, la fecha de vencimiento y la cantidad. Si vienen unidades falladas, se cargan como fallados con su motivo.
2. **Salida:** se lee el código de barras y el lote de cada caja que sale y se indica la cantidad. Cada lote descuenta lo suyo (por ejemplo, 3 unidades del lote 500 y 7 del lote 502). Un lote vencido no se puede elegir: el sistema avisa "El producto está vencido".
3. **Falla:** si se detecta una falla, las unidades pasan de vigentes a fallados y se separan con los vencidos.
4. **Vencimiento:** al llegar la fecha, el lote queda vencido y aparece en la alerta "vencidos en vigentes" mientras tenga unidades en la habitación de vigentes.
5. **Traslado:** al mover el lote a la habitación de vencidos se lee la caja y el sistema pasa sus vigentes a vencidos. La alerta desaparece.
6. **Retiro de fábrica:** la fábrica se lleva todo lo que hay en la habitación de vencidos y se registra en una sola operación, sin leer unidad por unidad.

Cada una de estas operaciones queda registrada como un **movimiento**, con su tipo, la fecha y hora, el usuario que la hizo y un detalle por lote.

# 5. Usuarios y permisos

| Función | Administrador | Empleado |
| --- | --- | --- |
| Registrar ingresos, salidas, fallas y traslados | Sí | Sí |
| Consultar alertas y stock | Sí | Sí |
| Registrar el retiro de fábrica | Sí | No |
| Ajustar stock | Sí | No |
| Gestionar usuarios, categorías y productos | Sí | No |

# 6. Alertas

Al ingresar al sistema se muestra un panel con tres listados:

- **Stock bajo:** productos activos cuyo stock disponible (vigentes de lotes no vencidos) está por debajo de su stock mínimo.
- **Próximos a vencer:** lotes con unidades vigentes que vencen dentro de los próximos 15 días.
- **Vencidos en vigentes:** lotes vencidos que todavía tienen unidades en la habitación de vigentes.

# 7. Diagrama de clases

El diagrama muestra las entidades del sistema (Usuario, Rol, Categoría, Producto, Lote, Movimiento y DetalleMovimiento), los registros que guardan las colecciones y un controlador por cada caso de uso. El **Lote** concentra la lógica del stock: sus tres cantidades, el cálculo de si está vencido y las operaciones de salida, falla, traslado, retiro y ajuste. Cada operación genera un **Movimiento** con un **DetalleMovimiento** por lote afectado.

Por su ancho, el diagrama se presenta en dos partes. El diagrama completo está en `07-Diagrama De Clases/DCC.png`.

<!-- apaisado -->
### Parte 1: modelo de dominio y registros

![Diagrama de clases, parte 1: modelo de dominio y registros](img/DCC_1_dominio.png)

### Parte 2: controladores y tipos de datos

![Diagrama de clases, parte 2: controladores y tipos de datos](img/DCC_2_controladores.png)
<!-- /apaisado -->

# 8. Casos de uso y diagramas de secuencia

Se presentan los tres casos de uso que recorren el circuito principal de un lote: su ingreso, su salida y su traslado a la habitación de vencidos.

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

Stock Proyect reemplaza el control en papel por un registro por lote que le dice a la distribuidora, en todo momento, cuánto tiene de cada producto, dónde está y en qué estado. El punto más delicado para el cliente, que ningún vencido se mezcle con lo vigente, queda cubierto por el cálculo automático del vencimiento, el bloqueo de salidas de lotes vencidos, la alerta de vencidos en vigentes y el registro del traslado y del retiro de fábrica, en línea con lo que exige la normativa de ANMAT.

La documentación completa del análisis (entrevistas, requerimientos, reglas de negocio, diccionario de datos, casos de uso, DER y diagramas de secuencia) se encuentra en las carpetas 01 a 08 del proyecto.
