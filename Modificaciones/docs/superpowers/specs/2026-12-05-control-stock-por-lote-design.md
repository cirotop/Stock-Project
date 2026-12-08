# Diseño – Control de stock por lote (Stock Project, reestructuración)

**Fecha:** 05/12/2026
**Proyecto:** Stock Project – Distribuidora de productos capilares (cliente: Darío Fabián Conti)
**Lugar de trabajo:** todo lo nuevo se escribe en `Modificaciones/`, copiando la estructura numerada de la raíz (`01-Entrevistas` … `08-Diagrama De Secuencia`). Las carpetas originales no se tocan; se usan solo como referencia.

> **Cambio del 06/12/2026 (pedido del usuario):** el lote pasa de cuatro a **tres cantidades**: `cantVigentesSanas`, `cantVencidos` y `cantFallados` (`tipoCantidad` = VIGENTES_SANAS, VENCIDOS, FALLADOS). Una falla pasa las unidades directamente de vigentes sanas a fallados, que se guardan junto con los vencidos; desaparece la alerta "fallados sin trasladar" y el traslado solo mueve lotes vencidos. Se quita `presentacion` del producto. En el diccionario: nombreRol, nombreUsuario y nombreCompleto son alfabéticos; contraseña de hasta 25 caracteres; nroLote de longitud 6. Donde este documento diga otra cosa, manda este cambio.

---

## 1. Intención y por qué

Rehacer el análisis del sistema (entrevista nueva, requerimientos, reglas de negocio, diccionario de datos, casos de uso, DER, diagrama de clases y diagramas de secuencia) para un **sistema de control de stock por lote**.

El problema central del cliente: la mercadería vigente y la vencida están en **dos habitaciones distintas del mismo edificio**, y hoy es difícil detectar cuándo un producto vencido sigue en la habitación de vigentes, o cuándo entró realmente a la de vencidos. Para el cliente este es el punto más delicado del stock: un vencido que se escapa es plata perdida y un riesgo con el cliente.

Además, los productos capilares están regulados por **ANMAT**: cada unidad trae de fábrica código de barras, número de lote y fecha de vencimiento (Disp. ANMAT 7809/2022 – rotulado de cosméticos, Res. GMC 48/21). Las buenas prácticas de distribución exigen que los vencidos y los no conformes (fallados) estén **identificados y segregados** en un área específica hasta su devolución al proveedor (referencia: Disp. ANMAT 2069/18, Buenas Prácticas de Distribución; sanción Disp. 10100/23 por mezclar vencidos con vigentes). El sistema tiene que reflejar esa segregación.

## 2. Objetivos

1. Saber en todo momento cuánto stock hay **por producto y por lote**, y dónde está (habitación de vigentes o habitación de vencidos).
2. Registrar cada salida descontando **de cada lote** lo que salió (ej.: 3 unidades del lote 500 y 7 del lote 502) y dejar registrado qué lote salió.
3. Detectar automáticamente cuándo un lote **vence** (vence entero) y avisar mientras tenga unidades en la habitación de vigentes.
4. Registrar unidades **falladas** dentro de un lote (sea al ingreso o después), separadas de las sanas, con su motivo.
5. Registrar el **traslado** de vencidos y fallados a la habitación de vencidos (fecha y usuario).
6. Registrar el **retiro de fábrica** de una sola vez: se descuenta todo lo que está en la habitación de vencidos.
7. Que la suma de todo lo registrado de un lote coincida siempre con lo que hay físicamente en el edificio.

## 3. No-objetivos (fuera de alcance en esta etapa)

- Punto de venta: precios, cobros, medios de pago, comprobantes, facturación, IVA, caja, resúmenes mensuales.
- Clientes y cuenta corriente.
- Proveedores (hay una sola marca/fábrica) y pedidos a proveedores.
- Integración con el laboratorio/fábrica.
- Control por unidad individual (no hay identificador por unidad).
- Varias sucursales: es un solo edificio.

## 4. Anti-objetivos (sería un fracaso aunque "funcione")

- Que un lote vencido pueda quedar en la habitación de vigentes **sin que el sistema lo marque**.
- Que el total del lote en el sistema no coincida con lo físico (vigentes + habitación de vencidos).
- Obligar a escanear unidad por unidad en el retiro de fábrica.
- Que el estado "vencido" dependa de que alguien lo cargue a mano.

## 5. Restricciones

- **Una sola marca** con distintos productos.
- **Número de lote único en todo el sistema**: viene de fábrica y nunca se repite (ANMAT).
- Lote, vencimiento y código de barras **no los define la distribuidora**: solo se registran tal como vienen.
- **El vencimiento es del lote entero**: al llegar la fecha, todas sus unidades restantes quedan vencidas.
- Las unidades de una misma caja comparten lote y vencimiento (fotos en `01-Entrevistas`).
- El producto se identifica por el **código de barras de fábrica**.
- Formato de entregables: igual al proyecto original (Markdown para documentos, Graphviz `.dot` + `.png` para el DER Chen, PlantUML `.puml` + `.png` para clases y secuencia, nombres `DSD_CU-XX_accion`).

## 6. Enfoques considerados

| Enfoque | Qué es | A favor | En contra |
|---|---|---|---|
| **A. Lote con cantidades por ubicación + historial de movimientos** *(elegido)* | Cada lote guarda sus cantidades por ubicación y condición; cada operación queda como movimiento con detalle por lote | Consultas y alertas directas; DER y diagramas claros; fácil de defender | Las cantidades viven en el lote y en los movimientos: las reglas deben garantizar que coincidan |
| B. Solo movimientos (kardex) | El stock se calcula sumando movimientos | Trazabilidad total, sin duplicar datos | Cada consulta/alerta es un cálculo; diagramas y reglas más difíciles de leer |
| C. Control por unidad | Cada unidad física es un registro | Máximo detalle | No existe identificador por unidad; obliga a escanear todo una por una |

El cliente eligió **A**.

## 7. Lo que el cliente decidió

### 7.1 Modelo de stock de un lote

Cada lote tiene cuatro cantidades (ubicación × condición):

| Cantidad | Habitación | Significado |
|---|---|---|
| `cantVigentesSanas` | Vigentes | Unidades sanas en la habitación de vigentes |
| `cantVigentesFalladas` | Vigentes | Unidades marcadas como falladas que todavía no se trasladaron |
| `cantVencidosPorVencimiento` | Vencidos | Unidades trasladadas por vencimiento, esperando retiro |
| `cantVencidosPorFalla` | Vencidos | Unidades trasladadas por falla, esperando retiro |

**Total físico del lote** = la suma de las cuatro.

"Vencido" **no es una cantidad guardada**: un lote está vencido cuando `fechaVencimiento <= hoy`. Si un lote vencido tiene `cantVigentesSanas > 0`, esas unidades son **vencidas en la habitación de vigentes** → alerta.

### 7.2 Movimientos

Toda operación crea un **Movimiento** (tipo, fecha y hora, usuario, observación) con uno o más **detalles por lote** (lote, cantidad, y motivo cuando corresponde).

| Tipo | Efecto sobre el lote |
|---|---|
| **Ingreso** | Crea el lote (producto por código de barras, número de lote, fecha de vencimiento) con su cantidad en `cantVigentesSanas`; si vienen unidades falladas, van a `cantVigentesFalladas` con motivo |
| **Salida** | Por cada lote elegido: resta de `cantVigentesSanas`. **Los lotes vencidos no se pueden elegir**; si se escanea un producto de un lote vencido, el sistema muestra que **está vencido** y no lo deja salir |
| **Falla** | Pasa unidades de `cantVigentesSanas` a `cantVigentesFalladas`, con motivo |
| **Traslado** | **Por lote**: se escanea la caja al moverla y el sistema pasa a la habitación de vencidos todo lo pendiente de ese lote: lo vencido de `cantVigentesSanas` → `cantVencidosPorVencimiento`; lo de `cantVigentesFalladas` → `cantVencidosPorFalla`. Queda la fecha en que cada lote entró; los lotes no trasladados mantienen su alerta |
| **Retiro de fábrica** | Un solo movimiento que pone en cero `cantVencidosPorVencimiento` y `cantVencidosPorFalla` de **todos** los lotes, con un detalle por lote afectado. No se escanea unidad por unidad |
| **Ajuste** | Corrige una cantidad de un lote cuando el conteo físico no coincide, con motivo obligatorio |

### 7.3 Circuito acordado

1. Llega una caja → **ingreso** (se escanea el código de barras, se cargan lote, vencimiento, cantidad; fallados de origen se marcan ahí).
2. Sale mercadería → **salida**, eligiendo de qué lote(s) sale cada cantidad. Un lote vencido no se puede elegir; al escanearlo el sistema avisa que está vencido.
3. Se detecta una falla después → **falla** sobre ese lote.
4. Llega la fecha → el lote queda **vencido** solo; el sistema avisa mientras tenga unidades en vigentes.
5. Se mueven físicamente vencidos y fallados → **traslado por lote** (se escanea cada caja; fecha y usuario); la alerta de ese lote desaparece.
6. La fábrica retira → **retiro de fábrica**, de una vez.

Fallados y vencidos siguen **el mismo circuito físico** (habitación de vencidos → fábrica); se distinguen por el motivo.

### 7.4 Heredado de las entrevistas 1 a 5 (confirmado por el cliente)

- **Usuarios:** roles Administrador y Empleado; usuario, contraseña, nombre y apellido. Alta, modificación y baja (lógica) solo por el Administrador.
- **Productos:** código de barras único, nombre, presentación, descripción, categoría, stock mínimo. Baja lógica.
- **Categorías:** las crea y modifica el Administrador.
- **Alertas:** stock bajo (por producto, contra su stock mínimo); próximo a vencer (15 días antes); vencido en vigentes; fallados sin trasladar.
- **Permisos:** el Empleado registra ingresos, salidas, fallas y traslados y consulta. Solo el Administrador hace ajustes, retiro de fábrica, y la gestión de usuarios, productos y categorías.

### 7.5 Decisiones tomadas por el analista (a revisar por el cliente)

- **Lote repetido en un ingreso:** como el número de lote nunca se repite, si se escanea un lote ya existente del mismo producto y misma fecha de vencimiento, la cantidad **se suma** a ese lote (otra caja de la misma partida). Si el número existe con otro producto u otra fecha, el ingreso **se rechaza**.
- **Ingreso de un lote ya vencido:** se permite; las unidades entran en `cantVigentesSanas` y de inmediato disparan la alerta "vencido en vigentes" hasta que se registre el traslado. No hace falta un flujo especial.
- **Ajuste:** solo Administrador; puede corregir cualquiera de las cuatro cantidades de un lote, hacia arriba o hacia abajo, con motivo obligatorio. Queda como movimiento con detalle (lote, cantidad afectada, valor anterior y nuevo).
- **Retiro con diferencias:** si lo físico en la habitación de vencidos no coincide con el sistema, primero se hace un **ajuste** y después el retiro total. El retiro siempre pone en cero la habitación de vencidos.
- **Stock mínimo:** se compara contra la suma de `cantVigentesSanas` de los lotes **no vencidos** del producto (lo que realmente se puede sacar).
- **Entrevista #7 original:** por indicación del usuario se ignora. Lo que allí se acordó (salida automática por orden de llegada, lotes que se repiten con otra fecha, ingreso directo a vencidos) **no se usa**; manda lo de esta conversación.
- **Entrevistas en `Modificaciones/01-Entrevistas`:** se copian las #1 a #6 sin cambios y la nueva se llama `Entrevista_#7_Dario_Conti.md` (reemplaza a la #7 original dentro de esta versión).

## 8. Entregables (en `Modificaciones/`)

| Carpeta | Contenido |
|---|---|
| `01-Entrevistas/` | Nueva entrevista (`Entrevista_#7_...` u otro nombre a definir) que deja asentadas las respuestas de esta conversación, mismo formato que las anteriores |
| `02-Requerimientos/` | Requerimientos funcionales y no funcionales |
| `03-Reglas De Negocio/` | Reglas de negocio (incluye invariantes de cantidades y alertas) |
| `04-Diccionario De Datos/` | Diccionario de datos |
| `05-Caso De Uso/` | Casos de uso |
| `06-Diagrama Entidad Relacion/` | DER Chen (`.dot` + `.png`) |
| `07-Diagrama De Clases/` | Diagrama de clases (`.puml` + `.png`) |
| `08-Diagrama De Secuencia/` | Diagramas de secuencia por caso de uso (`.puml` + `.png`) y su índice `.md` |

Orden de trabajo: 01 → 08, cada documento basado en el anterior.

## 9. Lo que queda al criterio del constructor

- Redacción, numeración (RF-xx, RN-xx, CU-xx) y nivel de detalle de cada documento, siguiendo el estilo de los originales.
- Nombres exactos de atributos y clases, respetando el modelo de 7.1 y 7.2.
- Cómo se agrupan los casos de uso (ej. un CU "Gestionar lotes" o varios).
- Las fuentes ANMAT se citan en los documentos donde aplique (reglas de negocio, requerimientos no funcionales).
