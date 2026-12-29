# FluxAir POS

Punto de venta para Windows: ventas, inventario, turnos y caja de un negocio en un solo programa. Los datos se guardan en tu propio equipo y se puede vender sin internet.

[Descargar](https://fluxair.pages.dev/#descargas) · [Novedades](CHANGELOG.md) · [Pedir una licencia](https://wa.me/5353504106)

![Punto de venta con tres productos en el carrito](capturas/venta.png)

## Qué puedes hacer

- **Vender:** busca por nombre o con lector de códigos de barras, aparca ventas y cobra en varias monedas y métodos de pago.
- **Controlar el inventario:** existencias separadas de almacén y tienda, entradas, traslados, ajustes y aviso de lo que falta.
- **Cuadrar la caja:** turnos por cajero, fondo inicial, entradas y salidas de efectivo, y cierre imprimible.
- **Ver cómo va el negocio:** ventas, costos y ganancia por periodo, con exportación a Excel.
- **Trabajar en equipo:** cuentas con roles y permisos, y un registro de lo que hace cada uno.
- **Usar otros dispositivos:** teléfonos y tabletas de la misma red entran desde el navegador.
- **Imprimir:** tickets en impresora térmica con diseño propio y apertura del cajón.
- **Estar tranquilo:** respaldos automáticos y avisos por Telegram.

| Resumen del negocio | Productos |
|---|---|
| ![Resumen con ventas y ganancia del día](capturas/panel.png) | ![Catálogo con precios y existencias](capturas/productos.png) |

## Requisitos

- Windows 10 u 11 de 64 bits.
- Permiso de administrador para instalar.
- Microsoft Edge WebView2, que ya viene con Windows 11 y con la mayoría de los Windows 10.

## Instalar

1. Descarga el instalador desde [fluxair.pages.dev](https://fluxair.pages.dev/#descargas). Es el único sitio oficial, junto con este repositorio.
2. Ábrelo y escribe el nombre del negocio y la cuenta del dueño.
3. Copia el código del equipo, que empieza por `FXA-`, y [envíanoslo](https://wa.me/5353504106) para recibir tu licencia.
4. Pega la licencia en el equipo donde instalaste FluxAir POS.

La licencia es para un equipo y se comprueba en él, sin internet. Si vence, tus datos siguen siendo tuyos: puedes consultarlos, pero no abrir turnos ni cobrar hasta renovarla.

## Actualizar

En la versión 2, entra en **Configuración > Actualizaciones** desde el equipo donde está instalado: descarga la versión nueva, comprueba que es de FluxAir y la instala al momento o al cerrar. Mientras se instala no se puede vender.

Desde la versión 1, ejecuta el instalador nuevo encima del que tienes. Antes de cambiar nada respalda la base de datos y, si algo falla, restaura la versión anterior. Se conservan las ventas, los productos, las cuentas y la licencia.

La versión 2 todavía no incluye el Negocio Restaurante. En esos equipos el instalador se detiene sin tocar nada.

## Ayuda y seguridad

Para soporte, escribe por [WhatsApp](https://wa.me/5353504106). Si encuentras un fallo de seguridad, cuéntanoslo por ahí en privado y no en un «issue» público. No publiques capturas con tu licencia, contraseñas o datos de clientes.

## Derechos

© 2026 FluxAir Enterprise. Todos los derechos reservados. FluxAir POS es un programa comercial: este repositorio contiene su presentación y sus novedades, no el código fuente.

El instalador incluye [MariaDB Server](https://mariadb.org) 12.3.3, que es software libre con licencia GPLv2. Su código fuente está en [mariadb.org/download](https://mariadb.org/download/).
