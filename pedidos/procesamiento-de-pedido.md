# 📥 Procesamiento de pedido

## Descripción

Cuando un cliente compra algo en tu tienda online o en cualquier otro canal de ventas, aparece como un nuevo pedido en la página [**Pedidos**](https://admin.shopify.com/orders) de Shopify.

## ¿Qué sucede cuando recibes un pedido en línea?

<figure><img src="../.gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>

Cuando recibes un pedido en línea:

* Recibes una nueva notificación de pedido por correo electrónico.
* La página [**Pedidos**](https://admin.shopify.com/orders) de Shopify muestra el nuevo pedido.
* El cliente recibe un correo electrónico de confirmación del pedido.
* Se empieza a procesar el pedido.

{% hint style="info" %}
Un **pedido abandonado** se crea cuando no se finalizó un pedido, aunque el cliente llegó hasta la pantalla de pago.
{% endhint %}

## ¿Qué sucede cuando procesas un pedido de Shopify POS? <a href="#part-eb40be5a5fd9481f" id="part-eb40be5a5fd9481f"></a>

<figure><img src="../.gitbook/assets/11.png" alt=""><figcaption></figcaption></figure>

Cuando realizas una venta en persona utilizando Shopify POS:

* La página [**Pedidos**](https://admin.shopify.com/orders) de Shopify muestra el pedido con un estado de pago: Pagado o Parcialmente pagado.
* Si el cliente suministró su dirección de correo electrónico, recibirá un recibo de POS por correo electrónico.

## Flujo de procesamiento característico para pedidos en línea <a href="#part-95c049951163c9cd" id="part-95c049951163c9cd"></a>

Cada pedido en línea pasa por 3 etapas. Para cada etapa, se requiere una acción diferente en Shopify. Puedes configurar Shopify para realizar estas acciones automáticamente, o puedes realizarlas manualmente:

| Estado del pedido                                      | Lo que necesitas hacer |
| ------------------------------------------------------ | ---------------------- |
| 1. Se recibió un pedido.                               | **Captura el pago.**   |
| 2. Se recibió el pago del pedido.                      | **Preparar el pedido** |
| 3. El pedido está pago y los artículos ya se enviaron. | **Archiva el pedido**  |

Dependiendo de tus propias necesidades comerciales, puedes automatizar el procesamiento de tu pedido total o parcialmente en cada etapa.

## Automatizar tu procesamiento de pedidos <a href="#automatizar-tu-procesamiento-de-pedidos" id="automatizar-tu-procesamiento-de-pedidos"></a>

Si estás vendiendo productos digitales o estás utilizando un servicio de envío de productos, es posible que desees automatizar el procesamiento de tus pedidos activando los siguientes mecanismos automáticos:

* **Captura automática de pagos**, para realizar la captura de tus pagos al momento de pasar el pedido.
* **Preparación de pedidos automática**, para notificar al servicio de logística (y hacer que las descargas digitales estén disponibles).
* **Archivado automático de pedidos**, para configurar el estado de tu pedido de manera que se cierre.

