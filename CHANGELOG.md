# Novedades

## 2.0.0-alpha.5 (en pruebas)

- Ventas: busca por producto y salen todos los tickets que lo llevan.
- Devoluciones: elige uno, varios o todos los productos de un ticket, y cuántas unidades de cada uno.
- El almacenero puede hacer devoluciones. Si no tiene turno abierto, elige de qué caja sale el efectivo.
- Resumen del negocio: se puede filtrar por vendedor.
- El tema por defecto se aplica al elegirlo.
- Punto de venta: fotos de los productos y mejor manejo con teclado y pantalla táctil.
- Avisa antes de salir con datos sin guardar y evita registrar dos veces la misma acción.
- Correcciones en caja, turnos, almacén y avisos.

## 2.0.0-alpha.2 (en pruebas)

- Se actualiza desde el propio programa: en Configuración > Actualizaciones avisa de la versión nueva, la descarga, comprueba que es de FluxAir y la instala cuando tú digas.
- Programa escrito de nuevo en Rust. En nuestras pruebas, abrir el punto de venta pasa de 7,5 a 1,2 ms y cobrar una venta de cinco productos, de 17 a 7 ms.
- El instalador ocupa 14 MB. El de la 1.1.5 ocupaba 54.
- Actualiza la 1.x conservando los datos, con respaldo previo y vuelta a la versión anterior si algo falla.
- El Negocio Restaurante todavía no está disponible en esta versión.

## 1.1.1

- Licencias por tipo de negocio y licencias temporales.
- Negocio Restaurante, con mesas, cocina y comandas.

## 1.0.2

- Impresión directa en impresora térmica y apertura del cajón.
- Lector de códigos de barras.
- Devolución parcial de una venta.
- Restauración de respaldos desde Configuración.
- Conexión cifrada para los dispositivos de la red.
- Cierre de caja imprimible.
