# Séptima Entrevista - Stock Proyect

**Entrevistado:** Darío Fabián Conti  
**Contexto:** Distribuidora de productos capilares  
**Objetivo:** Definir el control de stock por lote, el circuito de vencidos y fallados entre las dos habitaciones y el retiro de fábrica.

---

## 1. Identificación de productos y lotes

**¿Cómo vienen identificados los productos que te llegan?**
Cada producto trae su código de barras, su número de lote y su fecha de vencimiento. Nada de eso lo ponemos nosotros: viene directo de fábrica. Son productos de la rama de la medicina y químicos, así que los lotes y los vencimientos están controlados por ANMAT.

**¿Trabajás con varias marcas?**
No, manejamos una sola marca, con distintos productos.

**¿Puede pasar que te lleguen dos cajas con el mismo número de lote de partidas distintas?**
No. Como está todo controlado por ANMAT, el número de lote no se repite entre partidas distintas. Nunca se va a repetir: todas las cajas de una misma partida traen el mismo lote y la misma fecha.

## 2. Salidas de mercadería

**¿Vamos a registrar las ventas como un punto de venta, con precios y cobros?**
No, por ahora no. Lo que necesito es el control del stock para cuando algo sale.

**Cuando sale mercadería, ¿cómo se descuenta?**
Se tiene que descontar del lote del que salió. Por ejemplo, si saco 10 desodorantes, 3 del lote 500 y 7 del lote 502, que se descuente de cada lote lo que salió y que quede marcado qué lote salió.

**¿Y si alguien intenta sacar un producto de un lote que ya está vencido?**
Que no lo deje elegir. Y si se escanea un producto que está vencido, que avise que está vencido.

## 3. Vencimiento

**Cuando llega la fecha de vencimiento, ¿se vence todo el lote o puede vencerse una parte?**
Se vence entero. Todo lo que queda de ese lote está vencido.

## 4. Productos fallados

**Además de los vencidos, ¿hay productos que te lleguen con fallas?**
Sí. Puede pasar que de un mismo lote algunos productos estén bien y otros vengan fallados. Necesito poder diferenciar esos productos y descontar los fallados, y seguir controlando los que sí se pueden vender aunque hayan venido en la misma caja.

**¿Qué hacés con un producto fallado?**
Se manda con los vencidos y se manda a la fábrica de nuevo.

## 5. Las dos habitaciones

**¿Dónde está guardada la mercadería?**
Los productos vigentes y los vencidos están en habitaciones distintas, pero dentro del mismo edificio. El problema que tengo es que es difícil detectar cuándo un producto vencido salió de la habitación de vigentes, o si nunca salió.

**¿Qué necesitás controlar entonces?**
Saber cuándo hay productos vencidos en la habitación de vigentes y cuándo los vencidos entraron a la habitación de vencidos.

**Para registrar ese paso, ¿te sirve hacerlo lote por lote, pasando cada caja por el lector al moverla?**
Sí, por lote.

## 6. Retiro de fábrica

**Cuando la fábrica viene a buscar lo vencido, ¿cómo se registra?**
La mercadería se va toda junta. Agarramos todo lo que está en la aplicación como vencido y se lo llevan. No es que vas escaneando producto por producto qué se va y qué no, porque uno ya tiene el control de qué es lo que se está yendo. Los productos se identifican por el código de barras de fábrica.

## 7. Cierre

**Para cerrar: el sistema controla el stock por lote dentro de cada producto; las salidas se descuentan de cada lote; un lote vencido no se puede sacar y avisa si se escanea; el lote vence entero; los fallados se separan con los vencidos; el traslado a la habitación de vencidos se registra por lote; y el retiro de fábrica se registra de una sola vez. ¿Es así?**
Está bien así.
