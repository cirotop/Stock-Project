# Casos de Uso - Stock Proyect

Documentación de los requerimientos funcionales del sistema de control de stock por lote de la distribuidora de productos capilares, desde el punto de vista de los usuarios. El sistema controla el stock **por lote** dentro de cada producto y lo reparte entre la **habitación de vigentes** y la **habitación de vencidos** del mismo edificio, hasta que la fábrica retira lo vencido y lo fallado.

**Fuera de alcance:** punto de venta / ventas con precios y cobros, listas de precios, clientes, cuenta corriente, medios de pago, caja y resúmenes, facturación, proveedores e integración con el sistema de la fábrica.

---

## Actores

**Primarios** (utilizan las funciones principales del sistema):

- **Administrador:** acceso total. Gestiona usuarios, categorías y productos, registra todas las operaciones de stock (incluidos el retiro de fábrica y los ajustes) y hace todas las consultas.
- **Empleado:** funciones limitadas. Registra ingresos, salidas, fallas y traslados, y consulta alertas y stock. No gestiona usuarios, categorías ni productos, no ajusta stock y no registra el retiro de fábrica (RN-12).

**Secundarios:**

- **Fábrica:** destino físico de la mercadería vencida y fallada. No interactúa con el sistema.

---

## CU-01 - Iniciar sesión

**Actores:** Administrador, Empleado (primario).

**Precondiciones:** El usuario debe estar dado de alta en el sistema con un nombre de usuario y una contraseña.

**Camino básico:**
1. El usuario ingresa su nombre de usuario y su contraseña.
2. El sistema valida las credenciales.
3. El sistema identifica el rol del usuario (Administrador o Empleado).
4. El sistema habilita las funciones correspondientes a ese rol y muestra el panel de alertas (CU-11).

**Caminos alternativos:**
2.a El usuario o la contraseña son incorrectos, o el usuario está inactivo.
2.a.1 El sistema muestra el mensaje "Usuario o contraseña incorrectos" y vuelve al paso 1.

**Postcondiciones:** El usuario queda autenticado con los permisos de su rol.

**Escenario de éxito:** el usuario ingresó al sistema con los permisos de su rol.

**Reglas:** RN-01, RN-09, RN-10, RN-12.

---

## CU-02 - Gestionar usuario

**Actores:** Administrador (primario).

**Precondiciones:** El Administrador inició sesión.

**Camino básico (alta):**
1. El Administrador elige dar de alta un usuario.
2. El Administrador ingresa nombre de usuario, contraseña, nombre y apellido y rol.
3. El sistema verifica que el nombre de usuario no exista.
4. El sistema guarda el usuario activo, con la contraseña cifrada.

**Camino básico (modificación):**
1. El Administrador busca el usuario por su nombre de usuario.
2. El sistema muestra sus datos.
3. El Administrador cambia nombre y apellido, contraseña o rol.
4. El sistema guarda los cambios.

**Camino básico (baja):**
1. El Administrador busca el usuario por su nombre de usuario.
2. El Administrador confirma la baja.
3. El sistema deja el usuario inactivo.

**Caminos alternativos:**
Alta 3.a El nombre de usuario ya existe.
Alta 3.a.1 El sistema muestra "El nombre de usuario ya existe" y vuelve al paso 2.
Modificación 1.a / Baja 1.a El usuario no existe.
Modificación 1.a.1 / Baja 1.a.1 El sistema muestra "El usuario no existe".

**Postcondiciones:** El usuario queda creado, modificado o inactivo. Un usuario inactivo no puede iniciar sesión.

**Escenario de éxito:** el usuario quedó registrado con sus datos y su rol.

**Reglas:** RN-01, RN-10, RN-11, RN-12.

---

## CU-03 - Gestionar categoría

**Actores:** Administrador (primario).

**Precondiciones:** El Administrador inició sesión.

**Camino básico (alta):**
1. El Administrador ingresa el nombre y, opcionalmente, la descripción de la categoría.
2. El sistema verifica que el nombre no exista.
3. El sistema guarda la categoría.

**Camino básico (modificación):**
1. El Administrador elige una categoría.
2. El Administrador cambia su descripción.
3. El sistema guarda los cambios.

**Caminos alternativos:**
Alta 2.a Ya existe una categoría con ese nombre.
Alta 2.a.1 El sistema muestra "La categoría ya existe" y vuelve al paso 1.
Modificación 1.a La categoría no existe.
Modificación 1.a.1 El sistema muestra "La categoría no existe".

**Postcondiciones:** La categoría queda disponible para clasificar productos.

**Escenario de éxito:** la categoría quedó registrada.

**Reglas:** RN-12.

---

## CU-04 - Gestionar producto

**Actores:** Administrador (primario).

**Precondiciones:** El Administrador inició sesión. Existe al menos una categoría.

**Camino básico (alta):**
1. El Administrador lee el código de barras del producto.
2. El sistema verifica que el código de barras no exista.
3. El Administrador ingresa nombre, presentación, descripción, categoría y stock mínimo.
4. El sistema guarda el producto activo.

**Camino básico (modificación):**
1. El Administrador lee el código de barras del producto.
2. El sistema muestra sus datos.
3. El Administrador cambia nombre, presentación, descripción, categoría o stock mínimo.
4. El sistema guarda los cambios.

**Camino básico (baja):**
1. El Administrador lee el código de barras del producto.
2. El Administrador confirma la baja.
3. El sistema deja el producto inactivo.

**Caminos alternativos:**
Alta 2.a El código de barras ya existe.
Alta 2.a.1 El sistema muestra "El producto ya existe" y termina.
Alta 3.a / Modificación 3.a La categoría indicada no existe.
Alta 3.a.1 / Modificación 3.a.1 El sistema muestra "La categoría no existe" y vuelve al paso 3.
Modificación 1.a / Baja 1.a El código de barras no corresponde a ningún producto.
Modificación 1.a.1 / Baja 1.a.1 El sistema muestra "El producto no existe".

**Postcondiciones:** El producto queda creado, modificado o inactivo. Un producto inactivo no admite ingresos nuevos, pero sus lotes existentes siguen en consultas y alertas y pueden trasladarse y retirarse (RN-19).

**Escenario de éxito:** el producto quedó registrado con su código de barras, su categoría y su stock mínimo.

**Reglas:** RN-02, RN-06, RN-11, RN-12, RN-19.

---

## CU-05 - Registrar ingreso de mercadería

**Actores:** Administrador, Empleado (primario).

**Precondiciones:** El usuario inició sesión.

**Camino básico:**
1. El usuario lee el código de barras de la caja.
2. El sistema muestra el producto.
3. El usuario ingresa el número de lote, la fecha de vencimiento y la cantidad de unidades sanas, tal como vienen de fábrica.
4. Si vienen unidades falladas, el usuario ingresa su cantidad y el motivo.
5. El sistema verifica que el número de lote no exista.
6. El sistema crea el lote con sus vigentes sanas y vigentes falladas.
7. El sistema registra un movimiento de INGRESO con la fecha y hora, el usuario y su detalle.

**Caminos alternativos:**
2.a El código de barras no corresponde a ningún producto o el producto está inactivo.
2.a.1 El sistema muestra "El producto no existe o está inactivo" y termina.
3.a Alguna cantidad es negativa, o la suma de sanas y falladas es cero.
3.a.1 El sistema muestra "La cantidad debe ser mayor a cero" y vuelve al paso 3.
4.a Se ingresan unidades falladas sin motivo.
4.a.1 El sistema pide el motivo.
5.a El número de lote ya existe, para el mismo producto y con la misma fecha de vencimiento.
5.a.1 El sistema suma las cantidades a ese lote y sigue en el paso 7.
5.b El número de lote ya existe con otro producto u otra fecha de vencimiento.
5.b.1 El sistema muestra "El número de lote ya existe con otros datos" y vuelve al paso 3.

**Postcondiciones:** El lote tiene las unidades ingresadas en la habitación de vigentes. Si el lote ya está vencido o vence en 15 días o menos, aparece en las alertas (CU-11).

**Escenario de éxito:** el ingreso quedó registrado y el stock del lote actualizado.

**Reglas:** RN-03, RN-04, RN-07, RN-15, RN-16, RN-19.

---

## CU-06 - Registrar salida de mercadería

**Actores:** Administrador, Empleado (primario).

**Precondiciones:** El usuario inició sesión.

**Camino básico:**
1. El usuario lee el código de barras y el número de lote de la caja del producto que sale.
2. El sistema verifica que el lote exista, que corresponda a ese producto y que no esté vencido, y muestra sus vigentes sanas.
3. El usuario ingresa la cantidad que sale de ese lote.
4. El usuario repite los pasos 1 a 3 por cada producto y lote que sale (por ejemplo, 3 unidades del lote 500 y 7 del lote 502).
5. El usuario confirma la salida.
6. El sistema verifica que cada lote tenga las vigentes sanas suficientes, sumando los renglones del mismo lote.
7. El sistema descuenta de cada lote la cantidad que salió.
8. El sistema registra un movimiento de SALIDA con un detalle por lote.

**Caminos alternativos:**
2.a El número de lote no existe.
2.a.1 El sistema muestra "El lote no existe" y vuelve al paso 1.
2.b El lote no corresponde al producto leído.
2.b.1 El sistema muestra "El lote no corresponde al producto" y vuelve al paso 1.
2.c El lote está vencido.
2.c.1 El sistema muestra "El producto está vencido", no deja elegir ese lote y vuelve al paso 1.
5.a La salida no tiene ningún renglón.
5.a.1 El sistema no deja confirmar.
6.a Un lote no tiene vigentes sanas suficientes para la cantidad pedida.
6.a.1 El sistema muestra "Stock insuficiente en el lote" con el número de lote y la cantidad disponible, no descuenta nada y vuelve al paso 3.

**Postcondiciones:** Cada lote quedó descontado y el movimiento registra qué lote salió y cuánto.

**Escenario de éxito:** la salida quedó registrada por lote.

**Reglas:** RN-07, RN-13, RN-14, RN-17.

---

## CU-07 - Registrar falla

**Actores:** Administrador, Empleado (primario).

**Precondiciones:** El usuario inició sesión. El lote tiene vigentes sanas.

**Camino básico:**
1. El usuario lee el código de barras y elige el lote.
2. El sistema muestra las vigentes sanas del lote.
3. El usuario ingresa la cantidad de unidades falladas y el motivo.
4. El sistema pasa esa cantidad de vigentes sanas a vigentes falladas.
5. El sistema registra un movimiento de FALLA con su detalle.

**Caminos alternativos:**
1.a El número de lote no existe.
1.a.1 El sistema muestra "El lote no existe" y vuelve al paso 1.
3.a La cantidad es cero o supera las vigentes sanas del lote.
3.a.1 El sistema muestra "La cantidad debe ser mayor a cero" o "La cantidad supera las unidades sanas del lote" y vuelve al paso 3.
3.b No se ingresó el motivo.
3.b.1 El sistema pide el motivo.

**Postcondiciones:** Las unidades falladas quedan separadas de las sanas y el lote aparece en la alerta "fallados sin trasladar" (RN-22).

**Escenario de éxito:** la falla quedó registrada con su motivo.

**Reglas:** RN-05, RN-07, RN-16, RN-17, RN-22.

---

## CU-08 - Registrar traslado a vencidos

**Actores:** Administrador, Empleado (primario).

**Precondiciones:** El usuario inició sesión.

**Camino básico:**
1. El usuario consulta los lotes pendientes de traslado (alertas "vencidos en vigentes" y "fallados sin trasladar").
2. El usuario lleva una caja a la habitación de vencidos y lee su código de barras y su lote.
3. El sistema pasa a la habitación de vencidos todo lo pendiente del lote: si está vencido, sus vigentes sanas pasan a vencidos por vencimiento; sus vigentes falladas pasan a vencidos por falla.
4. El usuario repite los pasos 2 y 3 por cada lote que traslada. Si un lote viene en varias cajas, se lee una vez, cuando ya se movieron todas sus cajas; las lecturas repetidas del mismo lote en un traslado se ignoran.
5. El sistema registra un movimiento de TRASLADO con un detalle por lote y por cantidad trasladada.

**Caminos alternativos:**
2.a El número de lote no existe.
2.a.1 El sistema muestra "El lote no existe" y vuelve al paso 2.
3.a El lote no tiene nada pendiente (no está vencido con vigentes sanas y no tiene vigentes falladas).
3.a.1 El sistema muestra "El lote no tiene unidades pendientes de traslado" y vuelve al paso 2.

**Postcondiciones:** Los lotes trasladados salen de las alertas de pendientes. Los que no se trasladaron siguen en sus alertas. Queda la fecha en que cada lote entró a la habitación de vencidos.

**Escenario de éxito:** el traslado quedó registrado lote por lote.

**Reglas:** RN-07, RN-08, RN-21, RN-22, RN-25.

---

## CU-09 - Registrar retiro de fábrica

**Actores:** Administrador (primario). Fábrica (secundario).

**Precondiciones:** El Administrador inició sesión.

**Camino básico:**
1. El Administrador elige registrar el retiro de fábrica.
2. El sistema muestra todo lo que está en la habitación de vencidos, por lote, con sus vencidos por vencimiento y por falla.
3. El Administrador confirma el retiro.
4. El sistema pone en cero las cantidades de vencidos de todos esos lotes.
5. El sistema registra un movimiento de RETIRO_FABRICA con un detalle por cada lote y cantidad retirada.

**Caminos alternativos:**
2.a No hay mercadería en la habitación de vencidos.
2.a.1 El sistema muestra "No hay mercadería para retirar" y termina sin registrar movimiento.
3.a Lo que hay físicamente no coincide con lo que muestra el sistema.
3.a.1 El Administrador cancela, corrige con un ajuste (CU-10) y vuelve a empezar.

**Postcondiciones:** La habitación de vencidos queda en cero en el sistema y el retiro queda registrado.

**Escenario de éxito:** la mercadería vencida y fallada salió del edificio y del stock en una sola operación.

**Reglas:** RN-07, RN-12, RN-26.

---

## CU-10 - Ajustar stock

**Actores:** Administrador (primario).

**Precondiciones:** El Administrador inició sesión.

**Camino básico:**
1. El Administrador lee el código de barras y elige el lote.
2. El sistema muestra las cuatro cantidades del lote.
3. El Administrador elige la cantidad a corregir, ingresa la cantidad real contada y el motivo.
4. El sistema reemplaza la cantidad anterior por la nueva.
5. El sistema registra un movimiento de AJUSTE con la cantidad anterior, la nueva y el motivo.

**Caminos alternativos:**
1.a El número de lote no existe.
1.a.1 El sistema muestra "El lote no existe" y vuelve al paso 1.
3.a La cantidad nueva es negativa.
3.a.1 El sistema muestra "La cantidad no puede ser negativa" y vuelve al paso 3.
3.b No se ingresó el motivo.
3.b.1 El sistema pide el motivo.
3.c La cantidad nueva es igual a la anterior.
3.c.1 El sistema muestra "No hay diferencia para ajustar" y termina.

**Postcondiciones:** La cantidad del lote coincide con el conteo físico y el ajuste queda registrado.

**Escenario de éxito:** el stock del lote quedó corregido con su motivo.

**Reglas:** RN-07, RN-12, RN-16, RN-17, RN-18.

---

## CU-11 - Consultar alertas

**Actores:** Administrador, Empleado (primario).

**Precondiciones:** El usuario inició sesión.

**Camino básico:**
1. El usuario abre el panel de alertas (también se muestra al iniciar sesión).
2. El sistema calcula y muestra cuatro listados:
   - Stock bajo: productos activos con stock disponible menor a su stock mínimo (RN-24).
   - Próximos a vencer: lotes no vencidos con vigentes sanas que vencen dentro de 15 días (RN-23).
   - Vencidos en vigentes: lotes vencidos con vigentes sanas (RN-21).
   - Fallados sin trasladar: lotes con vigentes falladas (RN-22).

**Caminos alternativos:**
2.a Un listado no tiene elementos.
2.a.1 El sistema muestra "Sin alertas" en ese listado.

**Postcondiciones:** Ninguna (consulta).

**Escenario de éxito:** el usuario sabe qué reponer, qué está por vencer y qué tiene que trasladar.

**Reglas:** RN-20 a RN-24.

---

## CU-12 - Consultar stock

**Actores:** Administrador, Empleado (primario).

**Precondiciones:** El usuario inició sesión.

**Camino básico:**
1. El usuario lee el código de barras del producto.
2. El sistema muestra el producto, su stock disponible y su stock mínimo.
3. El sistema muestra cada lote con su fecha de vencimiento, si está vencido, sus cuatro cantidades y su total físico.

**Caminos alternativos:**
1.a El código de barras no corresponde a ningún producto.
1.a.1 El sistema muestra "El producto no existe".

**Postcondiciones:** Ninguna (consulta).

**Escenario de éxito:** el usuario ve cuánto hay de cada lote y en qué habitación.

**Reglas:** RN-05, RN-20.
