# Requerimientos No Funcionales - Stock Proyect

Cualidades y restricciones que debe cumplir el sistema de control de stock por lote, derivadas de lo relevado en las entrevistas con Darío Fabián Conti y de la normativa de ANMAT aplicable a los productos capilares.

## RNF-01 Seguridad
- Acceso autenticado con usuario y contraseña.
- Las contraseñas se almacenan cifradas (hash), nunca en texto plano.
- Restricción de funciones según el rol del usuario (Administrador / Empleado).

## RNF-02 Integridad y trazabilidad de los datos
- La información no se elimina físicamente: las bajas son lógicas (registros inactivos).
- Toda operación que modifica el stock queda registrada como un movimiento, con el usuario que la realizó, la fecha y hora y el detalle por lote.
- En todo momento, la suma de las cantidades de un lote coincide con lo que hay físicamente de ese lote en el edificio.
- Las cantidades de un lote solo cambian a través de un movimiento registrado.

## RNF-03 Cumplimiento de la normativa ANMAT
- Los productos capilares son cosméticos regulados por ANMAT: su rótulo debe traer número de lote y fecha de vencimiento (Disposición ANMAT 7809/2022, que incorpora la Resolución GMC 48/21, Reglamento Técnico MERCOSUR de rotulado de productos de higiene personal, cosméticos y perfumes). El sistema registra esos datos tal como vienen de fábrica y no permite inventarlos.
- Los productos vencidos y los no conformes (fallados) deben estar identificados y segregados en un área específica hasta su devolución al proveedor. El sistema refleja esa segregación con la habitación de vencidos y avisa cuando hay vencidos o fallados mezclados con los vigentes. Referencia de buenas prácticas: Disposición ANMAT 2069/18 (Buenas Prácticas de Distribución); la Disposición ANMAT 10100/23 sancionó a un distribuidor por mezclar productos vencidos con vigentes.

## RNF-04 Usabilidad
- Uso de lector de código de barras para identificar los productos en ingresos, salidas, fallas y traslados.
- Interfaz simple que reduzca la curva de aprendizaje en la transición del papel a una herramienta digital.
- Las alertas se presentan como un panel de consulta al ingresar al sistema.

## RNF-05 Alcance y despliegue
- Aplicación de escritorio, de uso interno de la distribuidora, para un único edificio (con dos habitaciones: vigentes y vencidos).

## RNF-06 Disponibilidad y respaldo
- Respaldo automático de la información, para asegurar la continuidad del control de stock.

## Fuera de alcance
Integración con el sistema de la fábrica / laboratorio y cualquier funcionalidad de ventas, precios, clientes, caja, facturación o proveedores.
