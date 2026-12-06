# Diagramas de Secuencia de Diseño (DSD) - Stock Proyect

## Índice

- **CU-01 - Iniciar sesión**: `iniciarSesion`
- **CU-02 - Gestionar usuario**: `altaUsuario`, `modificarUsuario`, `darBajaUsuario`
- **CU-03 - Gestionar categoría**: `altaCategoria`, `modificarCategoria`
- **CU-04 - Gestionar producto**: `altaProducto`, `modificarProducto`, `darBajaProducto`
- **CU-05 - Registrar ingreso de mercadería**: `registrarIngreso`
- **CU-06 - Registrar salida de mercadería**: `registrarSalida`
- **CU-07 - Registrar falla**: `registrarFalla`
- **CU-08 - Registrar traslado a vencidos**: `registrarTraslado`
- **CU-09 - Registrar retiro de fábrica**: `registrarRetiroFabrica`
- **CU-10 - Ajustar stock**: `ajustarStock`
- **CU-11 - Consultar alertas**: `consultarAlertas`
- **CU-12 - Consultar stock**: `consultarStock`

---

## CU-01 - Iniciar sesión - `iniciarSesion`

![DSD CU-01 iniciarSesion](DSD_CU-01_iniciarSesion.png)

<details>
<summary>Código PlantUML</summary>

```plantuml
@startuml DSD_CU-01_iniciarSesion
' Diagrama de Secuencia de Diseño (DSD) - CU-01 Iniciar sesión - iniciarSesion
' Control de stock por lote. Basado en Modificaciones/05-Caso De Uso y Modificaciones/07-Diagrama De Clases.
hide footbox
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 12
skinparam sequenceMessageAlign center
skinparam ArrowColor black
skinparam ParticipantBackgroundColor white
skinparam ParticipantBorderColor black
skinparam CollectionsBackgroundColor white
skinparam CollectionsBorderColor black
skinparam ActorBackgroundColor white
skinparam ActorBorderColor black
skinparam LifeLineBorderColor black
skinparam LifeLineBackgroundColor white
skinparam SequenceGroupBackgroundColor white
skinparam SequenceGroupBorderColor black
skinparam SequenceGroupHeaderFontColor black
skinparam NoteBackgroundColor white
skinparam NoteBorderColor black

actor "<u>u:Usuario</u>" as u
participant "<u>ci:ControladorIniciarSesion</u>" as ci
participant "<u>reg:«Singleton»RegistroDeUsuarios</u>" as reg
participant "<u>us:Usuario</u>" as us

u -> ci ++ : iniciarSesion(nombreUsuario : String, contraseña : String)
ci -> reg ++ : buscarUsuario(nombreUsuario : String)
reg --> ci -- : «us : Usuario»
alt us existe
  ci -> us ++ : estaActivo()
  us --> ci -- : «activo : boolean»
end
note right of ci : el control de acceso compara la contraseña\ningresada con la almacenada (hash) (RN-10)
alt el usuario existe, está activo y la contraseña es correcta
  ci -> us ++ : esAdministrador()
  us --> ci -- : «esAdmin : boolean»
  note right of ci : habilita las funciones del rol (RN-12)\ny muestra el panel de alertas (CU-11)
  ci --> u : «"sesión iniciada" : String»
else credenciales inválidas o usuario inactivo
  ci --> u : «"Usuario o contraseña incorrectos" : String»
end
deactivate ci
@enduml
```

</details>

---

## CU-02 - Gestionar usuario - `altaUsuario`

![DSD CU-02 altaUsuario](DSD_CU-02_altaUsuario.png)

<details>
<summary>Código PlantUML</summary>

```plantuml
@startuml DSD_CU-02_altaUsuario
' Diagrama de Secuencia de Diseño (DSD) - CU-02 Gestionar usuario - altaUsuario
' Control de stock por lote. Basado en Modificaciones/05-Caso De Uso y Modificaciones/07-Diagrama De Clases.
hide footbox
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 12
skinparam sequenceMessageAlign center
skinparam ArrowColor black
skinparam ParticipantBackgroundColor white
skinparam ParticipantBorderColor black
skinparam CollectionsBackgroundColor white
skinparam CollectionsBorderColor black
skinparam ActorBackgroundColor white
skinparam ActorBorderColor black
skinparam LifeLineBorderColor black
skinparam LifeLineBackgroundColor white
skinparam SequenceGroupBackgroundColor white
skinparam SequenceGroupBorderColor black
skinparam SequenceGroupHeaderFontColor black
skinparam NoteBackgroundColor white
skinparam NoteBorderColor black

actor "<u>adm:Usuario</u>" as u
participant "<u>cu:ControladorGestionarUsuario</u>" as cu
participant "<u>reg:«Singleton»RegistroDeUsuarios</u>" as reg
participant "<u>rol:Rol</u>" as rol
participant "<u>:Usuario</u>" as UsuarioClase
u -> cu ++ : altaUsuario(nombreUsuario : String, contraseña : String, nombreCompleto : String, nombreRol : TipoRol)
cu -> reg ++ : buscarUsuario(nombreUsuario : String)
reg --> cu -- : «existente : Usuario»
alt existente = null
  cu -> reg ++ : buscarRol(nombreRol : TipoRol)
  reg --> cu -- : «rol : Rol»
  cu -> UsuarioClase ++ : crear(nombreUsuario, contraseña, nombreCompleto, rol, adm)
  create participant "<u>nu:Usuario</u>" as nu
  UsuarioClase -> nu : <<create>>
  note right of nu : guarda la contraseña cifrada (RN-10)\ny el usuario activo
  UsuarioClase --> cu -- : «nu : Usuario»
  cu -> reg ++ : agregarUsuario(nu : Usuario)
  reg --> cu --
  cu --> u : «"usuario registrado" : String»
else el nombre de usuario ya existe
  cu --> u : «"El nombre de usuario ya existe" : String»
end
deactivate cu
@enduml
```

</details>

---

## CU-02 - Gestionar usuario - `modificarUsuario`

![DSD CU-02 modificarUsuario](DSD_CU-02_modificarUsuario.png)

<details>
<summary>Código PlantUML</summary>

```plantuml
@startuml DSD_CU-02_modificarUsuario
' Diagrama de Secuencia de Diseño (DSD) - CU-02 Gestionar usuario - modificarUsuario
' Control de stock por lote. Basado en Modificaciones/05-Caso De Uso y Modificaciones/07-Diagrama De Clases.
hide footbox
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 12
skinparam sequenceMessageAlign center
skinparam ArrowColor black
skinparam ParticipantBackgroundColor white
skinparam ParticipantBorderColor black
skinparam CollectionsBackgroundColor white
skinparam CollectionsBorderColor black
skinparam ActorBackgroundColor white
skinparam ActorBorderColor black
skinparam LifeLineBorderColor black
skinparam LifeLineBackgroundColor white
skinparam SequenceGroupBackgroundColor white
skinparam SequenceGroupBorderColor black
skinparam SequenceGroupHeaderFontColor black
skinparam NoteBackgroundColor white
skinparam NoteBorderColor black

actor "<u>adm:Usuario</u>" as u
participant "<u>cu:ControladorGestionarUsuario</u>" as cu
participant "<u>reg:«Singleton»RegistroDeUsuarios</u>" as reg
participant "<u>us:Usuario</u>" as us

u -> cu ++ : modificarUsuario(nombreUsuario : String, nombreCompleto : String, contraseña : String, nombreRol : TipoRol)
cu -> reg ++ : buscarUsuario(nombreUsuario : String)
reg --> cu -- : «us : Usuario»
alt us existe
  cu -> reg ++ : buscarRol(nombreRol : TipoRol)
  reg --> cu -- : «rol : Rol»
  cu -> us ++ : modificar(nombreCompleto : String, contraseña : String, rol : Rol)
  us --> cu --
  cu --> u : «"usuario modificado" : String»
else el usuario no existe
  cu --> u : «"El usuario no existe" : String»
end
deactivate cu
@enduml
```

</details>

---

## CU-02 - Gestionar usuario - `darBajaUsuario`

![DSD CU-02 darBajaUsuario](DSD_CU-02_darBajaUsuario.png)

<details>
<summary>Código PlantUML</summary>

```plantuml
@startuml DSD_CU-02_darBajaUsuario
' Diagrama de Secuencia de Diseño (DSD) - CU-02 Gestionar usuario - darBajaUsuario
' Control de stock por lote. Basado en Modificaciones/05-Caso De Uso y Modificaciones/07-Diagrama De Clases.
hide footbox
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 12
skinparam sequenceMessageAlign center
skinparam ArrowColor black
skinparam ParticipantBackgroundColor white
skinparam ParticipantBorderColor black
skinparam CollectionsBackgroundColor white
skinparam CollectionsBorderColor black
skinparam ActorBackgroundColor white
skinparam ActorBorderColor black
skinparam LifeLineBorderColor black
skinparam LifeLineBackgroundColor white
skinparam SequenceGroupBackgroundColor white
skinparam SequenceGroupBorderColor black
skinparam SequenceGroupHeaderFontColor black
skinparam NoteBackgroundColor white
skinparam NoteBorderColor black

actor "<u>adm:Usuario</u>" as u
participant "<u>cu:ControladorGestionarUsuario</u>" as cu
participant "<u>reg:«Singleton»RegistroDeUsuarios</u>" as reg
participant "<u>us:Usuario</u>" as us

u -> cu ++ : darBajaUsuario(nombreUsuario : String)
cu -> reg ++ : buscarUsuario(nombreUsuario : String)
reg --> cu -- : «us : Usuario»
alt us existe
  cu -> us ++ : darBaja()
  note right of us : baja lógica: queda inactivo (RN-11)
  us --> cu --
  cu --> u : «"usuario dado de baja" : String»
else el usuario no existe
  cu --> u : «"El usuario no existe" : String»
end
deactivate cu
@enduml
```

</details>

---

## CU-03 - Gestionar categoría - `altaCategoria`

![DSD CU-03 altaCategoria](DSD_CU-03_altaCategoria.png)

<details>
<summary>Código PlantUML</summary>

```plantuml
@startuml DSD_CU-03_altaCategoria
' Diagrama de Secuencia de Diseño (DSD) - CU-03 Gestionar categoría - altaCategoria
' Control de stock por lote. Basado en Modificaciones/05-Caso De Uso y Modificaciones/07-Diagrama De Clases.
hide footbox
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 12
skinparam sequenceMessageAlign center
skinparam ArrowColor black
skinparam ParticipantBackgroundColor white
skinparam ParticipantBorderColor black
skinparam CollectionsBackgroundColor white
skinparam CollectionsBorderColor black
skinparam ActorBackgroundColor white
skinparam ActorBorderColor black
skinparam LifeLineBorderColor black
skinparam LifeLineBackgroundColor white
skinparam SequenceGroupBackgroundColor white
skinparam SequenceGroupBorderColor black
skinparam SequenceGroupHeaderFontColor black
skinparam NoteBackgroundColor white
skinparam NoteBorderColor black

actor "<u>adm:Usuario</u>" as u
participant "<u>cc:ControladorGestionarCategoria</u>" as cc
participant "<u>reg:«Singleton»RegistroDeCategorias</u>" as reg
participant "<u>:Categoria</u>" as CategoriaClase
u -> cc ++ : altaCategoria(nombreCategoria : String, descripcionCategoria : String)
cc -> reg ++ : buscarCategoria(nombreCategoria : String)
reg --> cc -- : «existente : Categoria»
alt existente = null
  cc -> CategoriaClase ++ : crear(nombreCategoria, descripcionCategoria, adm)
  create participant "<u>cat:Categoria</u>" as cat
  CategoriaClase -> cat : <<create>>
  CategoriaClase --> cc -- : «cat : Categoria»
  cc -> reg ++ : agregarCategoria(cat : Categoria)
  reg --> cc --
  cc --> u : «"categoría registrada" : String»
else la categoría ya existe
  cc --> u : «"La categoría ya existe" : String»
end
deactivate cc
@enduml
```

</details>

---

## CU-03 - Gestionar categoría - `modificarCategoria`

![DSD CU-03 modificarCategoria](DSD_CU-03_modificarCategoria.png)

<details>
<summary>Código PlantUML</summary>

```plantuml
@startuml DSD_CU-03_modificarCategoria
' Diagrama de Secuencia de Diseño (DSD) - CU-03 Gestionar categoría - modificarCategoria
' Control de stock por lote. Basado en Modificaciones/05-Caso De Uso y Modificaciones/07-Diagrama De Clases.
hide footbox
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 12
skinparam sequenceMessageAlign center
skinparam ArrowColor black
skinparam ParticipantBackgroundColor white
skinparam ParticipantBorderColor black
skinparam CollectionsBackgroundColor white
skinparam CollectionsBorderColor black
skinparam ActorBackgroundColor white
skinparam ActorBorderColor black
skinparam LifeLineBorderColor black
skinparam LifeLineBackgroundColor white
skinparam SequenceGroupBackgroundColor white
skinparam SequenceGroupBorderColor black
skinparam SequenceGroupHeaderFontColor black
skinparam NoteBackgroundColor white
skinparam NoteBorderColor black

actor "<u>adm:Usuario</u>" as u
participant "<u>cc:ControladorGestionarCategoria</u>" as cc
participant "<u>reg:«Singleton»RegistroDeCategorias</u>" as reg
participant "<u>cat:Categoria</u>" as cat

u -> cc ++ : modificarCategoria(nombreCategoria : String, descripcionCategoria : String)
cc -> reg ++ : buscarCategoria(nombreCategoria : String)
reg --> cc -- : «cat : Categoria»
alt cat existe
  cc -> cat ++ : modificar(descripcionCategoria : String)
  cat --> cc --
  cc --> u : «"categoría modificada" : String»
else la categoría no existe
  cc --> u : «"La categoría no existe" : String»
end
deactivate cc
@enduml
```

</details>

---

## CU-04 - Gestionar producto - `altaProducto`

![DSD CU-04 altaProducto](DSD_CU-04_altaProducto.png)

<details>
<summary>Código PlantUML</summary>

```plantuml
@startuml DSD_CU-04_altaProducto
' Diagrama de Secuencia de Diseño (DSD) - CU-04 Gestionar producto - altaProducto
' Control de stock por lote. Basado en Modificaciones/05-Caso De Uso y Modificaciones/07-Diagrama De Clases.
hide footbox
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 12
skinparam sequenceMessageAlign center
skinparam ArrowColor black
skinparam ParticipantBackgroundColor white
skinparam ParticipantBorderColor black
skinparam CollectionsBackgroundColor white
skinparam CollectionsBorderColor black
skinparam ActorBackgroundColor white
skinparam ActorBorderColor black
skinparam LifeLineBorderColor black
skinparam LifeLineBackgroundColor white
skinparam SequenceGroupBackgroundColor white
skinparam SequenceGroupBorderColor black
skinparam SequenceGroupHeaderFontColor black
skinparam NoteBackgroundColor white
skinparam NoteBorderColor black

actor "<u>adm:Usuario</u>" as u
participant "<u>cp:ControladorGestionarProducto</u>" as cp
participant "<u>rp:«Singleton»RegistroDeProductos</u>" as rp
participant "<u>rc:«Singleton»RegistroDeCategorias</u>" as rc
participant "<u>:Producto</u>" as ProductoClase
u -> cp ++ : altaProducto(codigoBarras : String, nombreProducto : String, presentacion : String, descripcionProducto : String, nombreCategoria : String, stockMinimo : int)
cp -> rp ++ : buscarProducto(codigoBarras : String)
rp --> cp -- : «existente : Producto»
alt existente = null
  cp -> rc ++ : buscarCategoria(nombreCategoria : String)
  rc --> cp -- : «cat : Categoria»
  alt cat existe
    cp -> ProductoClase ++ : crear(codigoBarras, nombreProducto, presentacion, descripcionProducto, cat, stockMinimo, adm)
    create participant "<u>pr:Producto</u>" as pr
    ProductoClase -> pr : <<create>>
    ProductoClase --> cp -- : «pr : Producto»
    cp -> rp ++ : agregarProducto(pr : Producto)
    rp --> cp --
    cp --> u : «"producto registrado" : String»
  else la categoría no existe
    cp --> u : «"La categoría no existe" : String»
  end
else el código de barras ya existe (RN-02)
  cp --> u : «"El producto ya existe" : String»
end
deactivate cp
@enduml
```

</details>

---

## CU-04 - Gestionar producto - `modificarProducto`

![DSD CU-04 modificarProducto](DSD_CU-04_modificarProducto.png)

<details>
<summary>Código PlantUML</summary>

```plantuml
@startuml DSD_CU-04_modificarProducto
' Diagrama de Secuencia de Diseño (DSD) - CU-04 Gestionar producto - modificarProducto
' Control de stock por lote. Basado en Modificaciones/05-Caso De Uso y Modificaciones/07-Diagrama De Clases.
hide footbox
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 12
skinparam sequenceMessageAlign center
skinparam ArrowColor black
skinparam ParticipantBackgroundColor white
skinparam ParticipantBorderColor black
skinparam CollectionsBackgroundColor white
skinparam CollectionsBorderColor black
skinparam ActorBackgroundColor white
skinparam ActorBorderColor black
skinparam LifeLineBorderColor black
skinparam LifeLineBackgroundColor white
skinparam SequenceGroupBackgroundColor white
skinparam SequenceGroupBorderColor black
skinparam SequenceGroupHeaderFontColor black
skinparam NoteBackgroundColor white
skinparam NoteBorderColor black

actor "<u>adm:Usuario</u>" as u
participant "<u>cp:ControladorGestionarProducto</u>" as cp
participant "<u>rp:«Singleton»RegistroDeProductos</u>" as rp
participant "<u>rc:«Singleton»RegistroDeCategorias</u>" as rc
participant "<u>pr:Producto</u>" as pr

u -> cp ++ : modificarProducto(codigoBarras : String, nombreProducto : String, presentacion : String, descripcionProducto : String, nombreCategoria : String, stockMinimo : int)
cp -> rp ++ : buscarProducto(codigoBarras : String)
rp --> cp -- : «pr : Producto»
alt pr existe
  cp -> rc ++ : buscarCategoria(nombreCategoria : String)
  rc --> cp -- : «cat : Categoria»
  alt cat existe
    cp -> pr ++ : modificar(nombreProducto, presentacion, descripcionProducto, cat, stockMinimo)
    pr --> cp --
    cp --> u : «"producto modificado" : String»
  else la categoría no existe
    cp --> u : «"La categoría no existe" : String»
  end
else el producto no existe
  cp --> u : «"El producto no existe" : String»
end
deactivate cp
@enduml
```

</details>

---

## CU-04 - Gestionar producto - `darBajaProducto`

![DSD CU-04 darBajaProducto](DSD_CU-04_darBajaProducto.png)

<details>
<summary>Código PlantUML</summary>

```plantuml
@startuml DSD_CU-04_darBajaProducto
' Diagrama de Secuencia de Diseño (DSD) - CU-04 Gestionar producto - darBajaProducto
' Control de stock por lote. Basado en Modificaciones/05-Caso De Uso y Modificaciones/07-Diagrama De Clases.
hide footbox
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 12
skinparam sequenceMessageAlign center
skinparam ArrowColor black
skinparam ParticipantBackgroundColor white
skinparam ParticipantBorderColor black
skinparam CollectionsBackgroundColor white
skinparam CollectionsBorderColor black
skinparam ActorBackgroundColor white
skinparam ActorBorderColor black
skinparam LifeLineBorderColor black
skinparam LifeLineBackgroundColor white
skinparam SequenceGroupBackgroundColor white
skinparam SequenceGroupBorderColor black
skinparam SequenceGroupHeaderFontColor black
skinparam NoteBackgroundColor white
skinparam NoteBorderColor black

actor "<u>adm:Usuario</u>" as u
participant "<u>cp:ControladorGestionarProducto</u>" as cp
participant "<u>rp:«Singleton»RegistroDeProductos</u>" as rp
participant "<u>pr:Producto</u>" as pr

u -> cp ++ : darBajaProducto(codigoBarras : String)
cp -> rp ++ : buscarProducto(codigoBarras : String)
rp --> cp -- : «pr : Producto»
alt pr existe
  cp -> pr ++ : darBaja()
  note right of pr : baja lógica (RN-11). Sus lotes siguen\nen consultas, alertas, traslado y retiro (RN-19)
  pr --> cp --
  cp --> u : «"producto dado de baja" : String»
else el producto no existe
  cp --> u : «"El producto no existe" : String»
end
deactivate cp
@enduml
```

</details>

---

## CU-05 - Registrar ingreso de mercadería - `registrarIngreso`

![DSD CU-05 registrarIngreso](DSD_CU-05_registrarIngreso.png)

<details>
<summary>Código PlantUML</summary>

```plantuml
@startuml DSD_CU-05_registrarIngreso
' Diagrama de Secuencia de Diseño (DSD) - CU-05 Registrar ingreso de mercadería - registrarIngreso
' Control de stock por lote. Basado en Modificaciones/05-Caso De Uso y Modificaciones/07-Diagrama De Clases.
hide footbox
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 12
skinparam sequenceMessageAlign center
skinparam ArrowColor black
skinparam ParticipantBackgroundColor white
skinparam ParticipantBorderColor black
skinparam CollectionsBackgroundColor white
skinparam CollectionsBorderColor black
skinparam ActorBackgroundColor white
skinparam ActorBorderColor black
skinparam LifeLineBorderColor black
skinparam LifeLineBackgroundColor white
skinparam SequenceGroupBackgroundColor white
skinparam SequenceGroupBorderColor black
skinparam SequenceGroupHeaderFontColor black
skinparam NoteBackgroundColor white
skinparam NoteBorderColor black

actor "<u>u:Usuario</u>" as u
participant "<u>ci:ControladorRegistrarIngreso</u>" as ci
participant "<u>rp:«Singleton»RegistroDeProductos</u>" as rp
participant "<u>pr:Producto</u>" as pr
participant "<u>rl:«Singleton»RegistroDeLotes</u>" as rl
participant "<u>:Lote</u>" as LoteClase
participant "<u>lo:Lote</u>" as lo
participant "<u>:Movimiento</u>" as MovClase
participant "<u>rm:«Singleton»RegistroDeMovimientos</u>" as rm

u -> ci ++ : registrarIngreso(codigoBarras : String, nroLote : String, fechaVencimiento : Date, cantidadSanas : int, cantidadFalladas : int, motivo : String)
ci -> rp ++ : buscarProducto(codigoBarras : String)
rp --> ci -- : «pr : Producto»
alt pr = null o no está activo (RN-19)
  ci --> u : «"El producto no existe o está inactivo" : String»
else cantidadSanas < 0, cantidadFalladas < 0 o cantidadSanas + cantidadFalladas = 0
  ci --> u : «"La cantidad debe ser mayor a cero" : String»
else cantidadFalladas > 0 y motivo vacío (RN-16)
  ci --> u : «"Debe indicar el motivo de las unidades falladas" : String»
else producto activo
  ci -> rl ++ : buscarLote(nroLote : String)
  rl --> ci -- : «lo : Lote»
  alt lo = null
    ci -> LoteClase ++ : crear(nroLote, pr, fechaVencimiento, cantidadSanas, cantidadFalladas)
    create participant "<u>lo:Lote</u>" as nl
    LoteClase -> nl : <<create>>
    LoteClase --> ci -- : «lo : Lote»
    ci -> rl ++ : agregarLote(lo : Lote)
    rl --> ci --
    ci -> pr ++ : agregarLote(lo : Lote)
    pr --> ci --
  else lo existe
    ci -> lo ++ : coincide(pr : Producto, fechaVencimiento : Date)
    lo --> ci -- : «coincide : boolean»
    alt coincide (RN-15)
      ci -> lo ++ : sumarIngreso(cantidadSanas : int, cantidadFalladas : int)
      lo --> ci --
    else otro producto u otra fecha (RN-15)
      ci --> u : «"El número de lote ya existe con otros datos" : String»
    end
  end
  opt el lote fue creado o se le sumó el ingreso
    ci -> MovClase ++ : crear(INGRESO, u, "")
    create participant "<u>mov:Movimiento</u>" as mov
    MovClase -> mov : <<create>>
    MovClase --> ci -- : «mov : Movimiento»
    opt cantidadSanas > 0
      ci -> mov ++ : agregarDetalle(lo, VIGENTES_SANAS, cantidadSanas, "")
      mov --> ci --
    end
    opt cantidadFalladas > 0
      ci -> mov ++ : agregarDetalle(lo, VIGENTES_FALLADAS, cantidadFalladas, motivo)
      mov --> ci --
    end
    ci -> rm ++ : agregarMovimiento(mov : Movimiento)
    rm --> ci --
    ci --> u : «"ingreso registrado" : String»
  end
end
deactivate ci
@enduml
```

</details>

---

## CU-06 - Registrar salida de mercadería - `registrarSalida`

![DSD CU-06 registrarSalida](DSD_CU-06_registrarSalida.png)

<details>
<summary>Código PlantUML</summary>

```plantuml
@startuml DSD_CU-06_registrarSalida
' Diagrama de Secuencia de Diseño (DSD) - CU-06 Registrar salida de mercadería - registrarSalida
' Control de stock por lote. Basado en Modificaciones/05-Caso De Uso y Modificaciones/07-Diagrama De Clases.
hide footbox
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 12
skinparam sequenceMessageAlign center
skinparam ArrowColor black
skinparam ParticipantBackgroundColor white
skinparam ParticipantBorderColor black
skinparam CollectionsBackgroundColor white
skinparam CollectionsBorderColor black
skinparam ActorBackgroundColor white
skinparam ActorBorderColor black
skinparam LifeLineBorderColor black
skinparam LifeLineBackgroundColor white
skinparam SequenceGroupBackgroundColor white
skinparam SequenceGroupBorderColor black
skinparam SequenceGroupHeaderFontColor black
skinparam NoteBackgroundColor white
skinparam NoteBorderColor black

actor "<u>u:Usuario</u>" as u
participant "<u>cs:ControladorRegistrarSalida</u>" as cs
participant "<u>rl:«Singleton»RegistroDeLotes</u>" as rl
participant "<u>lotes[i]:Lote</u>" as lo
participant "<u>pr:Producto</u>" as pr
participant "<u>:Movimiento</u>" as MovClase
participant "<u>rm:«Singleton»RegistroDeMovimientos</u>" as rm

u -> cs ++ : registrarSalida(renglones : RenglonSalida[])
note right of cs : cada renglón: codigoBarras y nroLote leídos de la caja, y cantidad\n(ej.: 3 del lote 500 y 7 del lote 502)
alt renglones vacío
  cs --> u : «"Debe cargar al menos un producto" : String»
else hay renglones
  group bucle [para cada renglón de renglones: validación, sin descontar]
    cs -> rl ++ : buscarLote(renglon.nroLote : String)
    rl --> cs -- : «lotes[i] : Lote»
    opt lotes[i] existe
      cs -> lo ++ : getProducto()
      lo --> cs -- : «pr : Producto»
      cs -> pr ++ : getCodigoBarras()
      pr --> cs -- : «codigo : String»
      cs -> lo ++ : estaVencido()
      lo --> cs -- : «vencido : boolean»
      cs -> lo ++ : getCantidad(VIGENTES_SANAS)
      lo --> cs -- : «disponible : int»
    end
    note right of cs : acumula la suma pedida por cada nroLote\n(un mismo lote puede estar en varios renglones)
  end
  alt algún lote no existe
    cs --> u : «"El lote no existe" + nroLote : String»
  else algún lote no corresponde al codigoBarras de su renglón
    cs --> u : «"El lote no corresponde al producto" + nroLote : String»
  else algún lote está vencido (RN-14)
    cs --> u : «"El producto está vencido" : String»
  else la suma pedida de algún lote supera su disponible (RN-13)
    cs --> u : «"Stock insuficiente en el lote" + nroLote + disponible : String»
  else todos los renglones son válidos
    cs -> MovClase ++ : crear(SALIDA, u, "")
    create participant "<u>mov:Movimiento</u>" as mov
    MovClase -> mov : <<create>>
    MovClase --> cs -- : «mov : Movimiento»
    group bucle [para cada renglón de renglones]
      cs -> lo ++ : descontarSanas(renglon.cantidad : int)
      lo --> cs --
      cs -> mov ++ : agregarDetalle(lotes[i], VIGENTES_SANAS, renglon.cantidad, "")
      mov --> cs --
    end
    cs -> rm ++ : agregarMovimiento(mov : Movimiento)
    rm --> cs --
    cs --> u : «"salida registrada" : String»
  end
end
deactivate cs
@enduml
```

</details>

---

## CU-07 - Registrar falla - `registrarFalla`

![DSD CU-07 registrarFalla](DSD_CU-07_registrarFalla.png)

<details>
<summary>Código PlantUML</summary>

```plantuml
@startuml DSD_CU-07_registrarFalla
' Diagrama de Secuencia de Diseño (DSD) - CU-07 Registrar falla - registrarFalla
' Control de stock por lote. Basado en Modificaciones/05-Caso De Uso y Modificaciones/07-Diagrama De Clases.
hide footbox
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 12
skinparam sequenceMessageAlign center
skinparam ArrowColor black
skinparam ParticipantBackgroundColor white
skinparam ParticipantBorderColor black
skinparam CollectionsBackgroundColor white
skinparam CollectionsBorderColor black
skinparam ActorBackgroundColor white
skinparam ActorBorderColor black
skinparam LifeLineBorderColor black
skinparam LifeLineBackgroundColor white
skinparam SequenceGroupBackgroundColor white
skinparam SequenceGroupBorderColor black
skinparam SequenceGroupHeaderFontColor black
skinparam NoteBackgroundColor white
skinparam NoteBorderColor black

actor "<u>u:Usuario</u>" as u
participant "<u>cf:ControladorRegistrarFalla</u>" as cf
participant "<u>rl:«Singleton»RegistroDeLotes</u>" as rl
participant "<u>lo:Lote</u>" as lo
participant "<u>:Movimiento</u>" as MovClase
participant "<u>rm:«Singleton»RegistroDeMovimientos</u>" as rm

u -> cf ++ : registrarFalla(nroLote : String, cantidad : int, motivo : String)
alt motivo vacío (RN-16)
  cf --> u : «"Debe indicar el motivo" : String»
else hay motivo
  cf -> rl ++ : buscarLote(nroLote : String)
  rl --> cf -- : «lo : Lote»
  opt lo existe
    cf -> lo ++ : getCantidad(VIGENTES_SANAS)
    lo --> cf -- : «sanas : int»
  end
  alt lo = null
    cf --> u : «"El lote no existe" : String»
  else cantidad <= 0
    cf --> u : «"La cantidad debe ser mayor a cero" : String»
  else cantidad > sanas (RN-17)
    cf --> u : «"La cantidad supera las unidades sanas del lote" : String»
  else cantidad válida
    cf -> lo ++ : marcarFalladas(cantidad : int)
    note right of lo : vigentes sanas -= cantidad\nvigentes falladas += cantidad
    lo --> cf --
    cf -> MovClase ++ : crear(FALLA, u, "")
    create participant "<u>mov:Movimiento</u>" as mov
    MovClase -> mov : <<create>>
    MovClase --> cf -- : «mov : Movimiento»
    cf -> mov ++ : agregarDetalle(lo, VIGENTES_FALLADAS, cantidad, motivo)
    mov --> cf --
    cf -> rm ++ : agregarMovimiento(mov : Movimiento)
    rm --> cf --
    cf --> u : «"falla registrada" : String»
  end
end
deactivate cf
@enduml
```

</details>

---

## CU-08 - Registrar traslado a vencidos - `registrarTraslado`

![DSD CU-08 registrarTraslado](DSD_CU-08_registrarTraslado.png)

<details>
<summary>Código PlantUML</summary>

```plantuml
@startuml DSD_CU-08_registrarTraslado
' Diagrama de Secuencia de Diseño (DSD) - CU-08 Registrar traslado a vencidos - registrarTraslado
' Control de stock por lote. Basado en Modificaciones/05-Caso De Uso y Modificaciones/07-Diagrama De Clases.
hide footbox
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 12
skinparam sequenceMessageAlign center
skinparam ArrowColor black
skinparam ParticipantBackgroundColor white
skinparam ParticipantBorderColor black
skinparam CollectionsBackgroundColor white
skinparam CollectionsBorderColor black
skinparam ActorBackgroundColor white
skinparam ActorBorderColor black
skinparam LifeLineBorderColor black
skinparam LifeLineBackgroundColor white
skinparam SequenceGroupBackgroundColor white
skinparam SequenceGroupBorderColor black
skinparam SequenceGroupHeaderFontColor black
skinparam NoteBackgroundColor white
skinparam NoteBorderColor black

actor "<u>u:Usuario</u>" as u
participant "<u>ct:ControladorRegistrarTraslado</u>" as ct
participant "<u>rl:«Singleton»RegistroDeLotes</u>" as rl
participant "<u>lotes[i]:Lote</u>" as lo
participant "<u>:Movimiento</u>" as MovClase
participant "<u>rm:«Singleton»RegistroDeMovimientos</u>" as rm

u -> ct ++ : registrarTraslado(nrosLote : String[])
note right of ct : un número de lote por cada lote movido a la habitación de vencidos;\nlos números repetidos se toman una sola vez
ct -> MovClase ++ : crear(TRASLADO, u, "")
create participant "<u>mov:Movimiento</u>" as mov
MovClase -> mov : <<create>>
MovClase --> ct -- : «mov : Movimiento»
group bucle [para cada nroLote de nrosLote]
  ct -> rl ++ : buscarLote(nroLote : String)
  rl --> ct -- : «lotes[i] : Lote»
  opt lotes[i] existe
    ct -> lo ++ : tienePendienteDeTraslado()
    lo --> ct -- : «pendiente : boolean»
  end
  alt lotes[i] = null
    ct --> u : «"El lote no existe" : String»
  else pendiente
    ct -> lo ++ : trasladar(mov : Movimiento)
    note right of lo : si está vencido: vigentes sanas -> vencidos por vencimiento\nvigentes falladas -> vencidos por falla (RN-25)
    lo -> mov ++ : agregarDetalle(lotes[i], VENCIDOS_POR_VENCIMIENTO / VENCIDOS_POR_FALLA, cantidad, "")
    mov --> lo --
    lo --> ct --
  else sin pendientes
    ct --> u : «"El lote no tiene unidades pendientes de traslado" : String»
  end
end
ct -> mov ++ : tieneDetalles()
mov --> ct -- : «hayDetalles : boolean»
opt hayDetalles
  ct -> rm ++ : agregarMovimiento(mov : Movimiento)
  rm --> ct --
  ct --> u : «"traslado registrado" : String»
end
deactivate ct
@enduml
```

</details>

---

## CU-09 - Registrar retiro de fábrica - `registrarRetiroFabrica`

![DSD CU-09 registrarRetiroFabrica](DSD_CU-09_registrarRetiroFabrica.png)

<details>
<summary>Código PlantUML</summary>

```plantuml
@startuml DSD_CU-09_registrarRetiroFabrica
' Diagrama de Secuencia de Diseño (DSD) - CU-09 Registrar retiro de fábrica - registrarRetiroFabrica
' Control de stock por lote. Basado en Modificaciones/05-Caso De Uso y Modificaciones/07-Diagrama De Clases.
hide footbox
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 12
skinparam sequenceMessageAlign center
skinparam ArrowColor black
skinparam ParticipantBackgroundColor white
skinparam ParticipantBorderColor black
skinparam CollectionsBackgroundColor white
skinparam CollectionsBorderColor black
skinparam ActorBackgroundColor white
skinparam ActorBorderColor black
skinparam LifeLineBorderColor black
skinparam LifeLineBackgroundColor white
skinparam SequenceGroupBackgroundColor white
skinparam SequenceGroupBorderColor black
skinparam SequenceGroupHeaderFontColor black
skinparam NoteBackgroundColor white
skinparam NoteBorderColor black

actor "<u>adm:Usuario</u>" as u
participant "<u>cr:ControladorRegistrarRetiroFabrica</u>" as cr
participant "<u>rl:«Singleton»RegistroDeLotes</u>" as rl
participant "<u>lotes[i]:Lote</u>" as lo
participant "<u>:Movimiento</u>" as MovClase
participant "<u>rm:«Singleton»RegistroDeMovimientos</u>" as rm

u -> cr ++ : registrarRetiroFabrica(observacion : String)
cr -> rl ++ : listarLotesEnVencidos()
rl --> cr -- : «lotes : Lote[]»
alt lotes vacío
  cr --> u : «"No hay mercadería para retirar" : String»
else hay mercadería en la habitación de vencidos
  cr -> MovClase ++ : crear(RETIRO_FABRICA, adm, observacion)
  create participant "<u>mov:Movimiento</u>" as mov
  MovClase -> mov : <<create>>
  MovClase --> cr -- : «mov : Movimiento»
  group bucle [para cada lote de lotes]
    cr -> lo ++ : retirar(mov : Movimiento)
    note right of lo : vencidos por vencimiento = 0\nvencidos por falla = 0 (RN-26)
    lo -> mov ++ : agregarDetalle(lotes[i], VENCIDOS_POR_VENCIMIENTO / VENCIDOS_POR_FALLA, cantidad, "")
    mov --> lo --
    lo --> cr --
  end
  cr -> rm ++ : agregarMovimiento(mov : Movimiento)
  rm --> cr --
  cr --> u : «"retiro de fábrica registrado" : String»
end
deactivate cr
@enduml
```

</details>

---

## CU-10 - Ajustar stock - `ajustarStock`

![DSD CU-10 ajustarStock](DSD_CU-10_ajustarStock.png)

<details>
<summary>Código PlantUML</summary>

```plantuml
@startuml DSD_CU-10_ajustarStock
' Diagrama de Secuencia de Diseño (DSD) - CU-10 Ajustar stock - ajustarStock
' Control de stock por lote. Basado en Modificaciones/05-Caso De Uso y Modificaciones/07-Diagrama De Clases.
hide footbox
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 12
skinparam sequenceMessageAlign center
skinparam ArrowColor black
skinparam ParticipantBackgroundColor white
skinparam ParticipantBorderColor black
skinparam CollectionsBackgroundColor white
skinparam CollectionsBorderColor black
skinparam ActorBackgroundColor white
skinparam ActorBorderColor black
skinparam LifeLineBorderColor black
skinparam LifeLineBackgroundColor white
skinparam SequenceGroupBackgroundColor white
skinparam SequenceGroupBorderColor black
skinparam SequenceGroupHeaderFontColor black
skinparam NoteBackgroundColor white
skinparam NoteBorderColor black

actor "<u>adm:Usuario</u>" as u
participant "<u>ca:ControladorAjustarStock</u>" as ca
participant "<u>rl:«Singleton»RegistroDeLotes</u>" as rl
participant "<u>lo:Lote</u>" as lo
participant "<u>:Movimiento</u>" as MovClase
participant "<u>rm:«Singleton»RegistroDeMovimientos</u>" as rm

u -> ca ++ : ajustarStock(nroLote : String, tipo : TipoCantidad, cantidadNueva : int, motivo : String)
alt motivo vacío (RN-16)
  ca --> u : «"Debe indicar el motivo" : String»
else cantidadNueva < 0 (RN-17)
  ca --> u : «"La cantidad no puede ser negativa" : String»
else datos válidos
  ca -> rl ++ : buscarLote(nroLote : String)
  rl --> ca -- : «lo : Lote»
  opt lo existe
    ca -> lo ++ : getCantidad(tipo : TipoCantidad)
    lo --> ca -- : «cantidadAnterior : int»
  end
  alt lo = null
    ca --> u : «"El lote no existe" : String»
  else cantidadNueva = cantidadAnterior
    ca --> u : «"No hay diferencia para ajustar" : String»
  else hay diferencia
    ca -> lo ++ : ajustar(tipo : TipoCantidad, cantidadNueva : int)
    lo --> ca -- : «cantidadAnterior : int»
    ca -> MovClase ++ : crear(AJUSTE, adm, "")
    create participant "<u>mov:Movimiento</u>" as mov
    MovClase -> mov : <<create>>
    MovClase --> ca -- : «mov : Movimiento»
    ca -> mov ++ : agregarDetalleAjuste(lo, tipo, cantidadAnterior, cantidadNueva, motivo)
    mov --> ca --
    ca -> rm ++ : agregarMovimiento(mov : Movimiento)
    rm --> ca --
    ca --> u : «"ajuste registrado" : String»
  end
end
deactivate ca
@enduml
```

</details>

---

## CU-11 - Consultar alertas - `consultarAlertas`

![DSD CU-11 consultarAlertas](DSD_CU-11_consultarAlertas.png)

<details>
<summary>Código PlantUML</summary>

```plantuml
@startuml DSD_CU-11_consultarAlertas
' Diagrama de Secuencia de Diseño (DSD) - CU-11 Consultar alertas - consultarAlertas
' Control de stock por lote. Basado en Modificaciones/05-Caso De Uso y Modificaciones/07-Diagrama De Clases.
hide footbox
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 12
skinparam sequenceMessageAlign center
skinparam ArrowColor black
skinparam ParticipantBackgroundColor white
skinparam ParticipantBorderColor black
skinparam CollectionsBackgroundColor white
skinparam CollectionsBorderColor black
skinparam ActorBackgroundColor white
skinparam ActorBorderColor black
skinparam LifeLineBorderColor black
skinparam LifeLineBackgroundColor white
skinparam SequenceGroupBackgroundColor white
skinparam SequenceGroupBorderColor black
skinparam SequenceGroupHeaderFontColor black
skinparam NoteBackgroundColor white
skinparam NoteBorderColor black

actor "<u>u:Usuario</u>" as u
participant "<u>cal:ControladorConsultarAlertas</u>" as cal
participant "<u>rp:«Singleton»RegistroDeProductos</u>" as rp
participant "<u>rl:«Singleton»RegistroDeLotes</u>" as rl

u -> cal ++ : consultarAlertas()
cal -> rp ++ : listarStockBajo()
note right of rp : productos activos con stockDisponible < stockMinimo (RN-24)
rp --> cal -- : «stockBajo : Producto[]»
cal -> rl ++ : listarProximosAVencer(15)
note right of rl : lotes no vencidos con vigentes sanas\nque vencen dentro de 15 días (RN-23)
rl --> cal -- : «proximos : Lote[]»
cal -> rl ++ : listarVencidosEnVigentes()
note right of rl : lotes vencidos con vigentes sanas (RN-21)
rl --> cal -- : «vencidosEnVigentes : Lote[]»
cal -> rl ++ : listarFalladosSinTrasladar()
note right of rl : lotes con vigentes falladas (RN-22)
rl --> cal -- : «fallados : Lote[]»
cal --> u : «panel : PanelAlertas»
note right of u : un listado vacío se muestra como "Sin alertas"
deactivate cal
@enduml
```

</details>

---

## CU-12 - Consultar stock - `consultarStock`

![DSD CU-12 consultarStock](DSD_CU-12_consultarStock.png)

<details>
<summary>Código PlantUML</summary>

```plantuml
@startuml DSD_CU-12_consultarStock
' Diagrama de Secuencia de Diseño (DSD) - CU-12 Consultar stock - consultarStock
' Control de stock por lote. Basado en Modificaciones/05-Caso De Uso y Modificaciones/07-Diagrama De Clases.
hide footbox
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 12
skinparam sequenceMessageAlign center
skinparam ArrowColor black
skinparam ParticipantBackgroundColor white
skinparam ParticipantBorderColor black
skinparam CollectionsBackgroundColor white
skinparam CollectionsBorderColor black
skinparam ActorBackgroundColor white
skinparam ActorBorderColor black
skinparam LifeLineBorderColor black
skinparam LifeLineBackgroundColor white
skinparam SequenceGroupBackgroundColor white
skinparam SequenceGroupBorderColor black
skinparam SequenceGroupHeaderFontColor black
skinparam NoteBackgroundColor white
skinparam NoteBorderColor black

actor "<u>u:Usuario</u>" as u
participant "<u>cst:ControladorConsultarStock</u>" as cst
participant "<u>rp:«Singleton»RegistroDeProductos</u>" as rp
participant "<u>pr:Producto</u>" as pr
participant "<u>lotes[i]:Lote</u>" as lo

u -> cst ++ : consultarStock(codigoBarras : String)
cst -> rp ++ : buscarProducto(codigoBarras : String)
rp --> cst -- : «pr : Producto»
alt pr existe
  cst -> pr ++ : getStockDisponible()
  pr --> cst -- : «disponible : int»
  cst -> pr ++ : getStockMinimo()
  pr --> cst -- : «minimo : int»
  cst -> pr ++ : getLotes()
  pr --> cst -- : «lotes : Lote[]»
  group bucle [para cada lote de lotes]
    cst -> lo ++ : estaVencido()
    lo --> cst -- : «vencido : boolean»
    cst -> lo ++ : getTotalFisico()
    lo --> cst -- : «total : int»
  end
  cst --> u : «resultado : ConsultaStock»
  note right of u : muestra el producto, su stock disponible y mínimo, y cada lote\ncon su vencimiento, sus cuatro cantidades y su total físico
else el producto no existe
  cst --> u : «"El producto no existe" : String»
end
deactivate cst
@enduml
```

</details>

---
