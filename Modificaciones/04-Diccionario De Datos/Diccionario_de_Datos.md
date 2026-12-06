# Diccionario de Datos - Stock Proyect

Listado organizado con las definiciones precisas y rigurosas de los datos del sistema de control de stock por lote de la distribuidora de productos capilares, siguiendo la notación de la metodología estructurada. Se documentan únicamente los datos que el usuario maneja: **no se incluyen identificadores internos (IDs autoincrementales)**, ya que no son visibles para el usuario; cada estructura se identifica por su **clave natural** (nombre, código o número). El stock se controla **por lote** y cada lote se reparte entre la habitación de vigentes y la habitación de vencidos.

---

## Notación

| Símbolo | Relación | Significado |
| :--- | :--- | :--- |
| `=` | Definición | "está compuesto de". |
| `+` | Secuencial | Componentes que siempre están presentes. |
| `[ \| ]` | Selección | Alternativas; solo se elige una. |
| `vi{ }vf` | Repetición | El componente se itera entre vi y vf veces. |
| `( )` | Opcional | El componente puede estar o no. |
| `@` | Identificador | Campo único que no se repite ni admite nulos (clave natural). |

---

## Almacenamientos

Flujos de datos en reposo. Cada uno se identifica por su clave natural (@):

    Rol = @nombreRol + (descripcionRol)

    Usuario = @nombreUsuario + contraseña + nombreCompleto + nombreRol + estadoUsuario

    Categoria = @nombreCategoria + (descripcionCategoria)

    Producto = @codigoBarras + nombreProducto + presentacion + (descripcionProducto) + nombreCategoria + stockMinimo + estadoProducto

    Lote = @nroLote + codigoBarras + fechaVencimiento + fechaIngreso + cantVigentesSanas + cantVigentesFalladas + cantVencidosPorVencimiento + cantVencidosPorFalla

    Movimiento = @nroMovimiento + tipoMovimiento + fechaHora + nombreUsuario + (observacion) + 1{DetalleMovimiento}n

    DetalleMovimiento = @nroMovimiento + @nroLote + @tipoCantidad + cantidad + (motivo) + (cantidadAnterior) + (cantidadNueva)

El **lote** se identifica solo por su número, porque la fábrica nunca lo repite y la distribuidora maneja una sola marca (RN-03). El número de lote, la fecha de vencimiento y el código de barras vienen impresos de fábrica (RN-04). Las cuatro cantidades del lote indican dónde está cada unidad (RN-05):

| Cantidad | Habitación | Contenido |
| :--- | :--- | :--- |
| cantVigentesSanas | Vigentes | Unidades sanas. Son las únicas que pueden salir, si el lote no está vencido. |
| cantVigentesFalladas | Vigentes | Unidades falladas que todavía no se trasladaron. |
| cantVencidosPorVencimiento | Vencidos | Unidades trasladadas porque el lote venció; esperan el retiro de fábrica. |
| cantVencidosPorFalla | Vencidos | Unidades trasladadas por falla; esperan el retiro de fábrica. |

Cada **movimiento** es una operación de stock (RN-07) y tiene uno o más **detalles**: un renglón por lote y por cantidad afectada. El `tipoCantidad` del detalle indica qué cantidad del lote cambia; en la falla y el traslado es la cantidad de destino. `cantidadAnterior` y `cantidadNueva` solo se usan en el ajuste. `motivo` es obligatorio en la falla, en el ajuste y en las unidades que ingresan falladas (RN-16).

| tipoMovimiento | Detalles que genera | Efecto sobre el lote |
| :--- | :--- | :--- |
| INGRESO | VIGENTES_SANAS y, si hay, VIGENTES_FALLADAS | Suma a esas cantidades (crea el lote si no existe) |
| SALIDA | VIGENTES_SANAS, uno por lote elegido | Resta de vigentes sanas |
| FALLA | VIGENTES_FALLADAS | Pasa unidades de vigentes sanas a vigentes falladas |
| TRASLADO | VENCIDOS_POR_VENCIMIENTO y/o VENCIDOS_POR_FALLA | Pasa lo pendiente del lote a la habitación de vencidos (RN-25) |
| RETIRO_FABRICA | VENCIDOS_POR_VENCIMIENTO y/o VENCIDOS_POR_FALLA, por cada lote con unidades en vencidos | Pone en cero las cantidades de vencidos (RN-26) |
| AJUSTE | La cantidad corregida | Reemplaza cantidadAnterior por cantidadNueva |

---

## Datos derivados

No se almacenan: el sistema los calcula a partir de los lotes.

    totalFisicoLote = cantVigentesSanas + cantVigentesFalladas + cantVencidosPorVencimiento + cantVencidosPorFalla
    estaVencido = fechaVencimiento <= fecha actual                                          (RN-20)
    stockDisponibleProducto = suma de cantVigentesSanas de los lotes del producto que no están vencidos   (RN-24)

Un lote vencido conserva sus vigentes sanas en la habitación de vigentes hasta que se registra su traslado; mientras tanto aparece en la alerta "vencidos en vigentes" (RN-21) y no cuenta en el stock disponible.

---

## Flujos de datos (operaciones de stock)

Datos que el usuario ingresa en cada operación:

    DatosIngreso = codigoBarras + nroLote + fechaVencimiento + cantidadSanas + (cantidadFalladas + motivo)

    DatosSalida = 1{codigoBarras + nroLote + cantidad}n          (se leen de la caja: código de barras y número de lote)

    DatosFalla = nroLote + cantidad + motivo

    DatosTraslado = 1{nroLote}n

    DatosRetiroFabrica = (observacion)

    DatosAjuste = nroLote + tipoCantidad + cantidadNueva + motivo

    ConsultaStock = codigoBarras

    ResultadoConsultaStock = codigoBarras + nombreProducto + stockDisponibleProducto + stockMinimo + 0{nroLote + fechaVencimiento + estaVencido + cantVigentesSanas + cantVigentesFalladas + cantVencidosPorVencimiento + cantVencidosPorFalla + totalFisicoLote}n

    PanelAlertas = 0{StockBajo}n + 0{ProximoAVencer}n + 0{VencidoEnVigentes}n + 0{FalladoSinTrasladar}n

    StockBajo = codigoBarras + nombreProducto + stockDisponibleProducto + stockMinimo

    ProximoAVencer = codigoBarras + nombreProducto + nroLote + fechaVencimiento + cantVigentesSanas

    VencidoEnVigentes = codigoBarras + nombreProducto + nroLote + fechaVencimiento + cantVigentesSanas

    FalladoSinTrasladar = codigoBarras + nombreProducto + nroLote + cantVigentesFalladas

Cada operación de stock genera un Movimiento con su tipo, fecha y hora y usuario; los datos ingresados se guardan en sus DetalleMovimiento.

---

## Estructuras con relación de selección

Datos elementales cuyo valor se elige de un conjunto cerrado de alternativas:

    nombreRol = [ ADMINISTRADOR | EMPLEADO ]
    estadoUsuario = [ ACTIVO | INACTIVO ]
    estadoProducto = [ ACTIVO | INACTIVO ]
    tipoMovimiento = [ INGRESO | SALIDA | FALLA | TRASLADO | RETIRO_FABRICA | AJUSTE ]
    tipoCantidad = [ VIGENTES_SANAS | VIGENTES_FALLADAS | VENCIDOS_POR_VENCIMIENTO | VENCIDOS_POR_FALLA ]

---

## Datos elementales

Mínimas unidades indivisibles de datos, con su nombre, descripción, longitud, tipo y dominio de valores admisibles.

| Nombre | Descripción | Longitud | Tipo | Dominio |
| :--- | :--- | :---: | :--- | :--- |
| nombreRol | Nombre del rol de usuario (clave). | 20 | Alfanumérico | Discreto: {ADMINISTRADOR; EMPLEADO} |
| descripcionRol | Detalle de los permisos del rol. | 100 | Alfanumérico | Texto libre |
| nombreUsuario | Nombre de acceso al sistema (clave, único). | 30 | Alfanumérico | Texto libre |
| contraseña | Contraseña almacenada cifrada (hash) (RN-10). | 255 | Alfanumérico | Texto libre |
| nombreCompleto | Nombre y apellido del usuario. | 80 | Alfanumérico | Texto libre |
| estadoUsuario | Estado del usuario (baja lógica). | 1 | Booleano | Discreto: {(1, ACTIVO); (0, INACTIVO)} |
| nombreCategoria | Nombre de la categoría de producto (clave). | 50 | Alfanumérico | Texto libre |
| descripcionCategoria | Descripción de la categoría. | 150 | Alfanumérico | Texto libre |
| codigoBarras | Código de barras de fábrica del producto (clave, único) (RN-02). | 30 | Alfanumérico | Texto libre |
| nombreProducto | Nombre del producto. | 100 | Alfanumérico | Texto libre |
| presentacion | Presentación o tamaño del producto (por ejemplo, 500 ml). | 50 | Alfanumérico | Texto libre |
| descripcionProducto | Descripción del producto. | 200 | Alfanumérico | Texto libre |
| stockMinimo | Umbral del stock disponible que dispara la alerta de stock bajo (RN-24). | — | Numérico (entero) | Continuo: {vi: 0; vf: n} |
| estadoProducto | Estado del producto (baja lógica). | 1 | Booleano | Discreto: {(1, ACTIVO); (0, INACTIVO)} |
| nroLote | Número de lote impreso de fábrica en la caja (clave, único en todo el sistema) (RN-03). | 30 | Alfanumérico | Texto libre |
| fechaVencimiento | Fecha de vencimiento impresa de fábrica; vale para todo el lote (RN-04, RN-20). | — | Fecha | Continuo: {vi: 01/01/2000; vf: n} |
| fechaIngreso | Fecha y hora del primer ingreso del lote. | — | Fecha y hora | Continuo: {vi: 01/01/2026; vf: fecha actual} |
| cantVigentesSanas | Unidades sanas del lote en la habitación de vigentes (RN-05). | — | Numérico (entero) | Continuo: {vi: 0; vf: n} |
| cantVigentesFalladas | Unidades falladas del lote todavía en la habitación de vigentes (RN-05). | — | Numérico (entero) | Continuo: {vi: 0; vf: n} |
| cantVencidosPorVencimiento | Unidades del lote en la habitación de vencidos por vencimiento (RN-05). | — | Numérico (entero) | Continuo: {vi: 0; vf: n} |
| cantVencidosPorFalla | Unidades del lote en la habitación de vencidos por falla (RN-05). | — | Numérico (entero) | Continuo: {vi: 0; vf: n} |
| nroMovimiento | Número del movimiento de stock (clave). | — | Numérico (entero) | Continuo: {vi: 1; vf: n} |
| tipoMovimiento | Tipo de operación de stock. | 15 | Alfanumérico | Discreto: {INGRESO; SALIDA; FALLA; TRASLADO; RETIRO_FABRICA; AJUSTE} |
| fechaHora | Fecha y hora del movimiento (RN-07). | — | Fecha y hora | Continuo: {vi: 01/01/2026; vf: fecha actual} |
| observacion | Comentario libre del movimiento. | 200 | Alfanumérico | Texto libre |
| tipoCantidad | Cantidad del lote que afecta el detalle (en falla y traslado, la de destino). | 25 | Alfanumérico | Discreto: {VIGENTES_SANAS; VIGENTES_FALLADAS; VENCIDOS_POR_VENCIMIENTO; VENCIDOS_POR_FALLA} |
| cantidad | Unidades que mueve el detalle. | — | Numérico (entero) | Continuo: {vi: 1; vf: n} |
| motivo | Motivo de la falla o del ajuste (RN-16). | 150 | Alfanumérico | Texto libre |
| cantidadAnterior | En un ajuste, la cantidad que tenía el lote antes de corregirla. | — | Numérico (entero) | Continuo: {vi: 0; vf: n} |
| cantidadNueva | En un ajuste, la cantidad real contada que reemplaza a la anterior. | — | Numérico (entero) | Continuo: {vi: 0; vf: n} |
| cantidadSanas | En un ingreso, unidades que llegan sanas. | — | Numérico (entero) | Continuo: {vi: 0; vf: n} |
| cantidadFalladas | En un ingreso, unidades que llegan falladas. | — | Numérico (entero) | Continuo: {vi: 0; vf: n} |
