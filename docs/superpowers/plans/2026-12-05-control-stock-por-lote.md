# Control de stock por lote – Plan de trabajo

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Rehacer en `Modificaciones/` todo el análisis del Stock Project (entrevistas, requerimientos, reglas, diccionario, casos de uso, DER, clases y secuencia) para el sistema de control de stock por lote acordado.

**Architecture:** Son documentos, no código. Cada carpeta numerada se construye a partir de la anterior (01 → 08). Cada tarea termina con una verificación por comandos (conteos, búsquedas de consistencia y render de diagramas sin errores) en lugar de tests unitarios.

**Tech Stack:** Markdown; Graphviz `.dot` (DER Chen); PlantUML `.puml` (clases y secuencia); PNG generados desde esas fuentes.

**Spec:** `Modificaciones/docs/superpowers/specs/2026-12-05-control-stock-por-lote-design.md` (leerlo completo antes de cada tarea).

## Global Constraints

- Todo se escribe dentro de `Modificaciones/`. **Nunca** se modifica nada fuera de esa carpeta. Las carpetas de la raíz se leen solo como referencia de estilo.
- **No se usa** `01-Entrevistas/Entrevista_#7_Dario_Conti.md` de la raíz como fuente (el usuario pidió ignorarla). Manda el spec.
- Idioma: español rioplatense, mismo tono y formato que los originales.
- Nombre del proyecto en títulos: `Stock Proyect` (como en los originales).
- Fuera de alcance (no deben aparecer como funcionalidad): ventas/punto de venta, precios, listas de precios, clientes, cuenta corriente, medios de pago, caja, resúmenes, facturación/IVA, proveedores, pedidos, integración con el laboratorio. Solo pueden mencionarse en una sección "Fuera de alcance".
- Una sola marca. Número de lote **único en todo el sistema**.
- El vencimiento es del **lote entero**; "vencido" se calcula (`fechaVencimiento <= hoy`), no se guarda.
- Alerta "próximo a vencer": **15 días** antes.
- Mensaje al escanear en una salida un producto de lote vencido: **"El producto está vencido"**; ese lote no se puede elegir.
- Sin documentos "versión anterior": cada documento existe en una sola versión vigente.
- Fuentes ANMAT a citar donde aplique: Disp. ANMAT 7809/2022 (rotulado, Res. GMC 48/21), Disp. ANMAT 2069/18 (Buenas Prácticas de Distribución: segregación de vencidos y no conformes), Disp. ANMAT 10100/23 (sanción por mezclar vencidos con vigentes).

## Modelo fijo (lo usan todas las tareas)

**Entidades y claves naturales**

| Entidad | Atributos |
|---|---|
| `Rol` | @nombreRol (ADMINISTRADOR, EMPLEADO) + (descripcionRol) |
| `Usuario` | @nombreUsuario + contraseña (hash) + nombreCompleto + nombreRol + estadoUsuario (ACTIVO/INACTIVO) |
| `Categoria` | @nombreCategoria + (descripcionCategoria) |
| `Producto` | @codigoBarras + nombreProducto + presentacion + (descripcionProducto) + nombreCategoria + stockMinimo + estadoProducto |
| `Lote` | @nroLote + codigoBarras + fechaVencimiento + fechaIngreso + cantVigentesSanas + cantVigentesFalladas + cantVencidosPorVencimiento + cantVencidosPorFalla |
| `Movimiento` | @nroMovimiento + tipoMovimiento + fechaHora + nombreUsuario + (observacion) |
| `DetalleMovimiento` | @nroMovimiento + @nroLote + @tipoCantidad + cantidad + (motivo) + (cantidadAnterior) + (cantidadNueva) |

- `tipoMovimiento` ∈ {INGRESO, SALIDA, FALLA, TRASLADO, RETIRO_FABRICA, AJUSTE}
- `tipoCantidad` ∈ {VIGENTES_SANAS, VIGENTES_FALLADAS, VENCIDOS_POR_VENCIMIENTO, VENCIDOS_POR_FALLA}: indica qué cantidad del lote afecta el renglón (en FALLA y TRASLADO, la de destino).
- `cantidadAnterior`/`cantidadNueva` solo en AJUSTE. `motivo` obligatorio en FALLA y AJUSTE, y en INGRESO para unidades VIGENTES_FALLADAS.
- Derivados: `totalFisicoLote` = suma de las 4 cantidades; `estaVencido` = fechaVencimiento <= hoy; `stockDisponibleProducto` = suma de cantVigentesSanas de sus lotes no vencidos.

**Casos de uso y operaciones de sistema (nombres fijos)**

| CU | Nombre | Operaciones (DSD) | Actor |
|---|---|---|---|
| CU-01 | Iniciar sesión | `iniciarSesion` | Ambos |
| CU-02 | Gestionar usuario | `altaUsuario`, `modificarUsuario`, `darBajaUsuario` | Administrador |
| CU-03 | Gestionar categoría | `altaCategoria`, `modificarCategoria` | Administrador |
| CU-04 | Gestionar producto | `altaProducto`, `modificarProducto`, `darBajaProducto` | Administrador |
| CU-05 | Registrar ingreso de mercadería | `registrarIngreso` | Ambos |
| CU-06 | Registrar salida de mercadería | `registrarSalida` | Ambos |
| CU-07 | Registrar falla | `registrarFalla` | Ambos |
| CU-08 | Registrar traslado a vencidos | `registrarTraslado` | Ambos |
| CU-09 | Registrar retiro de fábrica | `registrarRetiroFabrica` | Administrador |
| CU-10 | Ajustar stock | `ajustarStock` | Administrador |
| CU-11 | Consultar alertas | `consultarAlertas` | Ambos |
| CU-12 | Consultar stock | `consultarStock` | Ambos |

`consultarAlertas` devuelve cuatro listados: stock bajo, próximos a vencer, vencidos en vigentes, fallados sin trasladar.

## Review Focus

1. **Salida que pide más de lo que hay en un lote** → se rechaza ese renglón con la cantidad disponible; no se descuenta nada de la salida (todo o nada). Pin: camino alternativo en CU-06, regla RN-13 y `alt` en `DSD_CU-06_registrarSalida`.
2. **Traslado de un lote sin nada pendiente** (ni vencido con sanas ni falladas) → el sistema informa "El lote no tiene unidades pendientes de traslado". Pin: CU-08 alternativo y DSD.
3. **Retiro de fábrica con la habitación de vencidos vacía** → "No hay mercadería para retirar"; no se crea movimiento. Pin: CU-09 alternativo y DSD.
4. **Falla o ajuste que dejaría una cantidad negativa** → se rechaza. Pin: RN-17 y caminos alternativos de CU-07 y CU-10.
5. **Producto dado de baja con stock en lotes** → no aparece para ingresos nuevos, pero sus lotes siguen en consultas, alertas, traslado y retiro (no se pierde la trazabilidad de vencidos). Pin: CU-04 baja (postcondición) y CU-05 alternativo.

---

### Task 1: Estructura y entrevistas

**Files:**
- Create: `Modificaciones/00-Anexos/` (copia de los 3 PDF de la raíz, sin cambios)
- Create: `Modificaciones/01-Entrevistas/` con copia sin cambios de `Charla_Previa_Reestructuracion.md`, `Entrevista_#1…#6_Dario_Conti.md`, `Imagen 1.jpeg`, `Imagen 2.jpeg`, `Imagen 3.jpeg`
- Create: `Modificaciones/01-Entrevistas/Entrevista_#7_Dario_Conti.md` (nueva)
- Create: carpetas vacías `02-Requerimientos` … `08-Diagrama De Secuencia` (se llenan en las tareas siguientes)

**Interfaces:**
- Produces: la entrevista #7 nueva, fuente de todas las tareas siguientes.

- [ ] **Step 1: Copiar anexos, entrevistas 1–6, charla previa e imágenes** con `cp` (no reescribir).
- [ ] **Step 2: Escribir `Entrevista_#7_Dario_Conti.md`** con el formato de la #6 (encabezado Entrevistado/Contexto/Objetivo, secciones numeradas, preguntas en negrita y respuestas). Objetivo: "Definir el control de stock por lote, el circuito de vencidos y fallados entre las dos habitaciones y el retiro de fábrica". Secciones: 1) Identificación de productos y lotes (código de barras, lote y vencimiento vienen de fábrica, ANMAT, una sola marca, lote nunca se repite); 2) Salidas por lote (no es punto de venta; ejemplo 3 del lote 500 y 7 del 502; lote vencido no se puede elegir y al escanearlo avisa que está vencido); 3) Vencimiento del lote entero; 4) Fallados (al ingreso o después; algunas unidades del lote; van con los vencidos y vuelven a fábrica); 5) Dos habitaciones y traslado por lote (escaneando cada caja); 6) Retiro de fábrica de una sola vez, sin escanear unidad por unidad; 7) Cierre con resumen confirmado. Solo contenido de las secciones 7.1–7.4 del spec como respuestas del cliente; las decisiones de 7.5 **no** van como dichas por el cliente.
- [ ] **Step 3: Verificar**
  Run: `ls Modificaciones/01-Entrevistas | wc -l` → `11`; `diff -q "01-Entrevistas/Entrevista_#6_Dario_Conti.md" "Modificaciones/01-Entrevistas/Entrevista_#6_Dario_Conti.md"` → sin salida; `git status --short -- . ':!Modificaciones'` → sin salida.
- [ ] **Step 4: Commit** `docs(modificaciones): estructura y entrevista #7 de control por lote`

### Task 2: Requerimientos

**Files:**
- Create: `Modificaciones/02-Requerimientos/Requerimientos_Funcionales.md`
- Create: `Modificaciones/02-Requerimientos/Requerimientos_No_Funcionales.md`

**Interfaces:**
- Consumes: entrevista #7 nueva y entrevistas 1–6.
- Produces: RF-01…RF-07 y RNF-01…RNF-06, referenciados desde CU.

- [ ] **Step 1: Escribir RF** con el formato del original (`## RF-xx Título` + viñetas): RF-01 Usuarios y seguridad; RF-02 Productos y categorías; RF-03 Lotes e ingreso de mercadería; RF-04 Salidas por lote; RF-05 Fallas, vencimientos y traslado a la habitación de vencidos; RF-06 Retiro de fábrica y ajustes; RF-07 Consultas y alertas (los 4 listados). Agregar sección final "Fuera de alcance".
- [ ] **Step 2: Escribir RNF**: RNF-01 Seguridad (hash, roles); RNF-02 Integridad y trazabilidad (baja lógica, todo movimiento con usuario y fecha-hora, total del lote = físico); RNF-03 Cumplimiento ANMAT (citar las 3 disposiciones del Global Constraints); RNF-04 Usabilidad (lector de código de barras, alertas como panel al ingresar); RNF-05 Alcance y despliegue (escritorio, un edificio, uso interno); RNF-06 Respaldo.
- [ ] **Step 3: Verificar**
  Run: `grep -c "^## RF-" .../Requerimientos_Funcionales.md` → `7`; `grep -c "^## RNF-" .../Requerimientos_No_Funcionales.md` → `6`; `grep -niE "precio|cliente|factura|caja|proveedor" Modificaciones/02-Requerimientos/*.md` → solo líneas de "Fuera de alcance".
- [ ] **Step 4: Commit** `docs(modificaciones): requerimientos de control por lote`

### Task 3: Reglas de negocio

**Files:**
- Create: `Modificaciones/03-Reglas De Negocio/Reglas_de_Negocio.md`

**Interfaces:**
- Produces: RN-01…RN-26 con estos números (CU, diccionario y diagramas los citan).

- [ ] **Step 1: Escribir** con las secciones del original (Hechos / Restricciones / Acciones disparadoras) más "Cálculos". Reglas y números fijos:
  - Hechos: RN-01 dos roles; RN-02 código de barras único por producto; RN-03 nro de lote único en todo el sistema (una sola marca, ANMAT); RN-04 lote = un producto + una fecha de vencimiento de fábrica; RN-05 un lote tiene 4 cantidades (modelo fijo); RN-06 cada producto tiene stock mínimo; RN-07 toda operación es un Movimiento con usuario y fecha-hora; RN-08 vencidos y fallados se guardan segregados en la habitación de vencidos hasta el retiro (Disp. 2069/18).
  - Restricciones: RN-09 sin autenticación no se opera; RN-10 contraseñas con hash; RN-11 bajas lógicas; RN-12 permisos (Empleado: ingreso, salida, falla, traslado, consultas; solo Administrador: usuarios, categorías, productos, ajuste, retiro); RN-13 una salida no puede superar `cantVigentesSanas` del lote (todo o nada); RN-14 un lote vencido no puede elegirse en una salida y al escanearlo se muestra "El producto está vencido"; RN-15 ingreso de nro de lote existente: suma si coincide producto y fecha, se rechaza si no; RN-16 falla y ajuste exigen motivo; RN-17 ninguna cantidad puede quedar negativa; RN-18 las cantidades solo cambian mediante un Movimiento; RN-19 un producto inactivo no admite ingresos nuevos.
  - Acciones disparadoras: RN-20 el lote pasa a vencido solo cuando `fechaVencimiento <= hoy`; RN-21 alerta "vencido en vigentes" si está vencido y `cantVigentesSanas > 0`; RN-22 alerta "fallados sin trasladar" si `cantVigentesFalladas > 0`; RN-23 alerta "próximo a vencer" 15 días antes; RN-24 alerta "stock bajo" si `stockDisponibleProducto < stockMinimo`; RN-25 el traslado de un lote pasa todo lo pendiente (sanas si está vencido → VENCIDOS_POR_VENCIMIENTO; falladas → VENCIDOS_POR_FALLA); RN-26 el retiro de fábrica pone en cero las dos cantidades de vencidos de todos los lotes.
  - Cálculos: totalFisicoLote, estaVencido, stockDisponibleProducto (definiciones del modelo fijo).
- [ ] **Step 2: Verificar**
  Run: `grep -oE "^- \*\*RN-[0-9]+" ".../Reglas_de_Negocio.md" | wc -l` → `26`; `grep -c "El producto está vencido"` → `≥1`.
- [ ] **Step 3: Commit** `docs(modificaciones): reglas de negocio de control por lote`

### Task 4: Diccionario de datos

**Files:**
- Create: `Modificaciones/04-Diccionario De Datos/Diccionario_de_Datos.md`

**Interfaces:**
- Consumes: modelo fijo, RN.
- Produces: nombres de datos exactos para DER y clases.

- [ ] **Step 1: Escribir** con la misma notación del original (tabla `=`, `+`, `[ | ]`, `vi{ }vf`, `( )`, `@`), secciones Almacenamientos (las 7 entidades del modelo fijo), Flujos de datos (uno por operación de sistema del cuadro de CU) y Elementos de datos (cada atributo: descripción, tipo, dominio/rango; `tipoMovimiento` y `tipoCantidad` con sus valores). Sin IDs internos.
- [ ] **Step 2: Verificar** que cada nombre de atributo del modelo fijo aparezca: `for a in nroLote fechaVencimiento cantVigentesSanas cantVigentesFalladas cantVencidosPorVencimiento cantVencidosPorFalla nroMovimiento tipoMovimiento tipoCantidad codigoBarras stockMinimo; do grep -q "$a" ".../Diccionario_de_Datos.md" || echo FALTA $a; done` → sin salida.
- [ ] **Step 3: Commit** `docs(modificaciones): diccionario de datos por lote`

### Task 5: Casos de uso

**Files:**
- Create: `Modificaciones/05-Caso De Uso/Casos_de_Uso.md`

**Interfaces:**
- Produces: CU-01…CU-12 con caminos básicos/alternativos que los DSD siguen paso a paso.

- [ ] **Step 1: Escribir** con el formato del original (intro + "Fuera de alcance", Actores primarios/secundarios —Fábrica como secundario sin interacción—, y por CU: Actores, Precondiciones, Camino básico, Caminos alternativos `n.a`, Postcondiciones, Escenario de éxito, y referencia a RN). Los 12 CU del cuadro. Incluir obligatoriamente los alternativos del Review Focus y: CU-05 lote existente con otro producto/fecha → rechazo (RN-15); CU-06 producto de lote vencido escaneado → "El producto está vencido" (RN-14); CU-01 credenciales inválidas.
- [ ] **Step 2: Verificar**
  Run: `grep -c "^## CU-" ".../Casos_de_Uso.md"` → `12`; `grep -c "No hay mercadería para retirar\|El lote no tiene unidades pendientes de traslado\|El producto está vencido"` → `≥3`.
- [ ] **Step 3: Commit** `docs(modificaciones): casos de uso de control por lote`

### Task 6: DER Chen

**Files:**
- Create: `Modificaciones/06-Diagrama Entidad Relacion/DER_Chen.dot`
- Create: `Modificaciones/06-Diagrama Entidad Relacion/DER_Chen.png`

**Interfaces:**
- Consumes: diccionario (Task 4).

- [ ] **Step 1: Escribir `.dot`** con el estilo del original (comentario de leyenda, colores y formas: box = entidad, diamond = relación, ellipse = atributo, clave subrayada con `<<u>…</u>>`, derivados con elipse punteada, entidad débil con `peripheries=2`). Entidades: las 7 del modelo; `DetalleMovimiento` débil (depende de Movimiento y Lote). Relaciones: Usuario–tiene–Rol, Producto–pertenece–Categoria, Lote–es de–Producto, Movimiento–registra–Usuario, Movimiento–contiene–DetalleMovimiento, DetalleMovimiento–afecta–Lote, con cardinalidades. Derivados: totalFisicoLote, estaVencido.
- [ ] **Step 2: Renderizar** con la herramienta acordada (ver "Render" abajo) a `DER_Chen.png`.
  Expected: sin errores; el PNG existe y su tamaño es > 10 KB.
- [ ] **Step 3: Verificar visualmente** el PNG (abrirlo y revisar que no haya nodos superpuestos ni etiquetas cortadas).
- [ ] **Step 4: Commit** `docs(modificaciones): DER Chen por lote`

### Task 7: Diagrama de clases

**Files:**
- Create: `Modificaciones/07-Diagrama De Clases/Diagrama_de_Clases.puml`
- Create: `Modificaciones/07-Diagrama De Clases/DCC.png`

**Interfaces:**
- Consumes: diccionario, RN, CU.
- Produces: clases y métodos que usan los DSD: `Lote.estaVencido(): boolean`, `Lote.getTotalFisico(): int`, `Lote.descontarSanas(cantidad: int)`, `Lote.marcarFalladas(cantidad: int)`, `Lote.trasladar(): DetalleMovimiento[]`, `Lote.retirar(): DetalleMovimiento[]`, `Lote.ajustar(tipo: TipoCantidad, cantidadNueva: int)`, `Producto.getStockDisponible(): int`, `Movimiento.agregarDetalle(lote: Lote, tipo: TipoCantidad, cantidad: int, motivo: String)`, registros Singleton `RegistroDeUsuarios`, `RegistroDeProductos`, `RegistroDeLotes`, `RegistroDeMovimientos`, `RegistroDeCategorias`, y un controlador por CU (`ControladorRegistrarSalida`, etc.).

- [ ] **Step 1: Escribir `.puml`** con el estilo del original (comentario de cabecera con fuentes, mismos `skinparam`, enums `TipoRol`, `TipoMovimiento`, `TipoCantidad`, `EstadoRegistro`; altas como operación `{static}` de la clase creada; atributos con tipo; parámetros y retornos tipados).
- [ ] **Step 2: Renderizar** a `DCC.png`. Expected: sin errores de sintaxis.
- [ ] **Step 3: Verificar** que cada operación de Interfaces exista: `grep -c "estaVencido\|getTotalFisico\|descontarSanas\|marcarFalladas\|trasladar\|retirar\|ajustar\|getStockDisponible\|agregarDetalle"` → `≥9`.
- [ ] **Step 4: Commit** `docs(modificaciones): diagrama de clases por lote`

### Task 8: Diagramas de secuencia

**Files:**
- Create: `Modificaciones/08-Diagrama De Secuencia/DSD_CU-XX_<operacion>.puml` + `.png` por cada operación del cuadro de CU (17 diagramas)
- Create: `Modificaciones/08-Diagrama De Secuencia/Diagramas_de_Secuencia.md` (índice + cada diagrama con imagen y `<details>` con el código, como el original)

**Interfaces:**
- Consumes: clases y métodos de Task 7 (mismos nombres), caminos de Task 5.

- [ ] **Step 1: Escribir los 17 `.puml`** con el estilo del original (mismo bloque de `skinparam`, actor `u:Usuario`, participantes subrayados `objeto:Clase`, `group bucle`, `alt/else`, retornos «valor : Tipo»). Cada DSD cubre el camino básico y los alternativos de su CU, incluidos los del Review Focus.
- [ ] **Step 2: Renderizar** los 17 a PNG. Expected: 17 PNG, ninguno con el texto de error de PlantUML.
- [ ] **Step 3: Escribir el índice `.md`**. Verificar: `ls Modificaciones/08-Diagrama\ De\ Secuencia/*.puml | wc -l` → `17`; mismo conteo para `.png`; cada nombre de archivo aparece en el `.md`.
- [ ] **Step 4: Commit** `docs(modificaciones): diagramas de secuencia por lote`

### Task 9: Revisión cruzada final

- [ ] **Step 1: Consistencia de nombres**: cada CU citado en DSD existe en Casos_de_Uso; cada RN citada en CU/DSD existe en Reglas; cada clase/método de los DSD existe en el `.puml` de clases.
- [ ] **Step 2: Alcance**: `grep -rniE "precio|cliente|factura|cuenta corriente|caja|proveedor" Modificaciones --include=*.md --include=*.puml --include=*.dot` (excluyendo entrevistas 1–6 copiadas y `docs/`) → solo menciones en "Fuera de alcance".
- [ ] **Step 3: Raíz intacta**: `git status --short -- . ':!Modificaciones'` → sin salida.
- [ ] **Step 4: Commit** de correcciones si las hubo.

## Render

No hay Graphviz, PlantUML ni Java instalados en esta máquina (sí Node 24 y Python 3.14). El método de render se define con el usuario antes de la Task 6; las Tasks 1–5 no lo necesitan.
