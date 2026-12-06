# Reglas de Negocio - Stock Proyect

Reglas del sistema de control de stock por lote, alineadas a las entrevistas 1 a 7 con Darío Fabián Conti y a la normativa de ANMAT para productos capilares (cosméticos). El stock se controla **por lote** dentro de cada producto y cada lote se reparte entre la **habitación de vigentes** y la **habitación de vencidos** del mismo edificio.

---

## Hechos — condiciones que deben ser verdaderas

- **RN-01** El sistema maneja dos roles de usuario: Administrador (acceso total) y Empleado (acceso restringido).
- **RN-02** Cada producto se identifica por su código de barras de fábrica, que es único y no se repite entre productos.
- **RN-03** El número de lote es único en todo el sistema: lo asigna la fábrica, está controlado por ANMAT y nunca se repite (la distribuidora maneja una sola marca).
- **RN-04** Cada lote pertenece a un único producto y tiene una única fecha de vencimiento, impresa de fábrica en la caja junto con el número de lote (Disp. ANMAT 7809/2022). La distribuidora no define ni modifica esos datos.
- **RN-05** El stock de un lote se registra en cuatro cantidades: vigentes sanas, vigentes falladas (ambas en la habitación de vigentes), vencidos por vencimiento y vencidos por falla (ambas en la habitación de vencidos).
- **RN-06** Cada producto tiene definido un stock mínimo.
- **RN-07** Toda operación de stock (ingreso, salida, falla, traslado, retiro de fábrica y ajuste) se registra como un movimiento con su tipo, el usuario que la realizó, la fecha y hora y un detalle por lote.
- **RN-08** La mercadería vencida y la fallada se guardan segregadas en la habitación de vencidos hasta que la fábrica las retira (Disp. ANMAT 2069/18, Buenas Prácticas de Distribución).

## Restricciones — acciones prohibidas según una condición

- **RN-09** Ningún usuario puede operar el sistema sin autenticarse con usuario y contraseña.
- **RN-10** Las contraseñas no se pueden almacenar en texto plano: se guardan cifradas (hash).
- **RN-11** Ningún registro se elimina: usuarios y productos se dan de baja de forma lógica (quedan inactivos) y los movimientos no se borran.
- **RN-12** El Empleado puede registrar ingresos, salidas, fallas y traslados y hacer consultas. Solo el Administrador puede gestionar usuarios, categorías y productos, ajustar stock y registrar el retiro de fábrica.
- **RN-13** En una salida no se puede sacar de un lote más unidades que sus vigentes sanas; si el mismo lote aparece en varios renglones, se controla la suma. Si un lote no cumple, la salida completa se rechaza y no se descuenta nada.
- **RN-14** Un lote vencido no se puede elegir en una salida. Si se lee un producto de un lote vencido (código de barras y número de lote de la caja), el sistema muestra "El producto está vencido".
- **RN-15** Si en un ingreso se carga un número de lote que ya existe, la cantidad se suma a ese lote solo si coinciden el producto y la fecha de vencimiento; si no coinciden, el ingreso se rechaza.
- **RN-16** Registrar una falla o un ajuste exige indicar el motivo. También se exige motivo para las unidades que ingresan falladas.
- **RN-17** Ninguna cantidad de un lote puede quedar negativa: se rechaza toda falla, salida o ajuste que lo provoque.
- **RN-18** Las cantidades de un lote no se modifican directamente: solo cambian mediante un movimiento registrado.
- **RN-19** Un producto inactivo no admite ingresos nuevos, pero sus lotes existentes siguen visibles en consultas y alertas y pueden trasladarse y retirarse.

## Acciones disparadoras — disparan una acción al cumplirse una condición

- **RN-20** Un lote pasa a estar vencido automáticamente cuando su fecha de vencimiento es igual o anterior a la fecha actual. El vencimiento alcanza al lote entero; nadie lo marca a mano.
- **RN-21** Si un lote está vencido y todavía tiene vigentes sanas, el sistema lo muestra en la alerta "vencidos en vigentes" hasta que se registra su traslado.
- **RN-22** Si un lote tiene vigentes falladas, el sistema lo muestra en la alerta "fallados sin trasladar" hasta que se registra su traslado.
- **RN-23** Cuando faltan 15 días o menos para la fecha de vencimiento de un lote no vencido que tiene vigentes sanas, el sistema lo muestra en la alerta "próximos a vencer".
- **RN-24** Cuando el stock disponible de un producto activo queda por debajo de su stock mínimo, el sistema lo muestra en la alerta "stock bajo".
- **RN-25** Al registrar el traslado de un lote, el sistema pasa a la habitación de vencidos todo lo pendiente de ese lote: si está vencido, sus vigentes sanas pasan a vencidos por vencimiento; sus vigentes falladas pasan a vencidos por falla.
- **RN-26** Al registrar el retiro de fábrica, el sistema pone en cero las cantidades de vencidos por vencimiento y vencidos por falla de todos los lotes, en un solo movimiento con un detalle por cada lote afectado.

## Cálculos

- **Total físico del lote** = vigentes sanas + vigentes falladas + vencidos por vencimiento + vencidos por falla. Coincide con lo que hay de ese lote en el edificio.
- **Lote vencido** = fecha de vencimiento ≤ fecha actual (RN-20).
- **Stock disponible del producto** = suma de las vigentes sanas de sus lotes no vencidos. Es el que se compara con el stock mínimo (RN-24).
