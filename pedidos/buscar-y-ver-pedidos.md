---
layout:
  width: default
  title:
    visible: true
  description:
    visible: false
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
---

# 📥 Buscar y ver pedidos

Descripción

De forma predeterminada, todos tus pedidos se muestran en la página **Pedidos**. Puedes personalizar las vistas de pedidos o crear nuevas vistas que incluyan los filtros, la clasificación y la organización de las columnas que te ayuden a acceder con rapidez y a priorizar grupos de pedidos en el futuro.

## Ver detalles de la lista de pedidos

Si haces clic en partes de la lista de pedidos, puedes ver rápidamente los detalles del pedido en ventanas emergentes.

<figure><img src="../.gitbook/assets/2 (1).gif" alt=""><figcaption></figcaption></figure>

Las ventanas emergentes están disponibles para las siguientes columnas:

* **Cliente**
* **Artículos**
* **Destino**

Por ejemplo, puedes hacer clic en el nombre de un cliente para obtener información como su ubicación, la cantidad de pedidos que realizó y su información de contacto.

Los íconos junto a los números de pedido también proporcionan información adicional. Por ejemplo, puedes saber si hay notas o comentarios en el pedido, o si este tiene un [alto riesgo de fraude](https://help.shopify.com/es/manual/fulfillment/managing-orders/protecting-orders/fraud-analysis). Desplaza el cursor sobre un ícono para abrir la ventana emergente.

## Filtrar pedidos

En tu panel de control de Shopify puedes usar diferentes tipos de filtros para cambiar los pedidos que se muestran y para realizar acciones masivas en varios pedidos. También puedes filtrar tus pedidos a través de una búsqueda personalizada. Para volver a usar filtros o combinaciones de filtros, guárdalos como vistas de pedidos.

Puedes hacer lo siguiente con los filtros de pedidos:

* Filtra tus pedidos
* Filtrar por sucursal
* Filtro con un término personalizado
* Usar acciones masivas con una vista o un filtro
* Coteja la información de pagos externos con los pedidos de Shopify

<figure><img src="../.gitbook/assets/3 (2).png" alt=""><figcaption></figcaption></figure>

## Filtrar tus pedidos <a href="#filter-your-orders" id="filter-your-orders"></a>

Los filtros determinan los pedidos que se muestran en una vista de pedidos. Por ejemplo, la vista **Todos** no tiene filtros. La vista predeterminada **No preparado** usa el filtro **Estado de preparación de pedidos** con un valor de no preparado para mostrar todos los pedidos no preparados de la tienda.

Cuando seleccionas los filtros, también puedes combinarlos para mostrar los pedidos que coinciden con varios criterios. Por ejemplo, puedes combinar los filtros **Bajo riesgo** y **No pagados** para ver una lista de los pedidos de la tienda que son de bajo riesgo y no se pagaron.

Puedes usar los siguientes filtros en la lista de pedidos:

* **Forma de entrega**: entrega local, retiro en tienda, envío al cliente.
* **Destino**: continente, país y estado o provincia donde se envía un pedido
* **Estado**: abierto, archivado, cancelado
* **Estado de pago**: autorizado, pagado, parcialmente pagado, parcialmente reembolsado, pendiente, reembolsado, no pagado, anulado
* **Producto**: filtrar por nombre de producto o SKU
* **Estado de preparación**: preparado, no preparado, parcialmente preparado, programado, o en espera
* **Estado de la entrega**: en tránsito, en proceso de entrega, intento de entrega, demora, entrega fallida, entregado, seguimiento agregado, ningún estado
* **Estado de la devolución**: devolución solicitada, devolución en curso, devuelto
* **Etiquetado con**: filtrar por una **etiqueta de pedido personalizada**
* **No etiquetado con**: filtra los pedidos que no se han etiquetado con una **etiqueta de pedido personalizado.**
* **Aplicación**: filtrar pedidos por aplicación
* **Canal**: filtrar por canal de ventas
* **Estado del contracargo y la investigación**: abierto, enviado, ganado, perdido, ninguno
* **Nivel de riesgo**: alto, mediano, bajo
* **Fecha**: en la última semana, en el último mes, en los últimos 3 meses, en el último año, o personalizado
* **Tarjeta de crédito**: los últimos 4 dígitos de la tarjeta de crédito
* **Estado de la etiqueta**: el estado de las etiquetas de Shopify Shipping en el proceso de envío puede ser preliminar, pendiente de compra, comprada, pendiente de cancelación o cancelada.
* **B2B**: Filtra los pedidos de negocio a negocio (B2B), es decir, aquellos que se realizan en nombre de una empresa.
* **Validación de la dirección**: no validada, tiene problemas, no tiene problemas.

{% hint style="info" %}
Solo puedes guardar los cambios de las vistas de pedidos a través del panel de control de Shopify en tu computadora de escritorio.
{% endhint %}

### Pasos para realizarlo

<details>

<summary>Desktop</summary>

1. En el panel de control de Shopify, ve a [**Pedidos**](https://admin.shopify.com/orders).
2. Haz clic en el ícono de búsqueda y filtro.
3. Haz clic en **Agregar filtro +**.
4. Selecciona una categoría de filtro para filtrar los pedidos.
5. Selecciona un valor para el filtro específico. Los valores disponibles pueden cambiar según el filtro que selecciones.
6. Opcional: para guardar esta vista, haz clic en **Guardar como** para introducir un nombre para la vista guardada y luego haz clic en **Guardar vista**

</details>

<details>

<summary>Iphone</summary>

1. Desde la [aplicación de Shopify](https://www.shopify.com/install/detect), ve a **Pedidos** > **Todos los pedidos**.
2. Toca el ícono de filtro.
3. En la pantalla **Filtros**, toca para seleccionar cada filtro que deseas agregar.
4. Para eliminar filtros de la pantalla **Filtros**, toca `x` junto al nombre del filtro

</details>

<details>

<summary>Android</summary>

1. Desde la [aplicación de Shopify](https://www.shopify.com/install/detect), ve a **Pedidos** > **Todos los pedidos**.
2. Toca el ícono de filtro.
3. En la pantalla **Filtros**, toca para seleccionar cada filtro que deseas agregar.
4. Para eliminar filtros de la pantalla **Filtros**, toca `x` junto al nombre del filtro.

</details>

## Filtrar los pedidos con términos personalizados <a href="#filter-orders-using-custom-terms" id="filter-orders-using-custom-terms"></a>

Puedes usar la barra de búsqueda para filtrar tus pedidos con un término personalizado. Un término personalizado se puede usar como filtro por sí solo, o en combinación con filtros en las categorías existentes. Por ejemplo, puedes filtrar tus pedidos buscando el nombre del cliente, el nombre del producto, el SKU, el número de pedido o el país.

Si crees que debes volver a usar el término de búsqueda personalizado por sí solo o combinado con otros filtros, guárdalo en una vista.

<figure><img src="../.gitbook/assets/4.png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
Solo puedes guardar los cambios de las vistas de pedidos a través del panel de control de Shopify en tu computadora de escritorio.
{% endhint %}

### Pasos para realizarlo

<details>

<summary>Desktop</summary>

1. En el panel de control de Shopify, ve a [**Pedidos**](https://admin.shopify.com/orders).
2. Haz clic en el ícono de búsqueda y filtro.
3. En la barra de búsqueda, introduce un término personalizado, como `name:value`.
4. Opcional: para guardar esta vista, haz clic en **Guardar como** para introducir un nombre para la vista guardada y luego haz clic en **Guardar vista**.

</details>

<details>

<summary>Iphone</summary>

1. Desde la [aplicación de Shopify](https://www.shopify.com/install/detect), ve a **Pedidos** > **Todos los pedidos**.
2.  En la barra de búsqueda de **Filtrar pedidos**, introduce un término personalizado como <mark style="background-color:purple;">**name:value**</mark>.



</details>

<details>

<summary>Android</summary>

1. Desde la [aplicación de Shopify](https://www.shopify.com/install/detect), ve a **Pedidos** > **Todos los pedidos**.
2. En la barra de búsqueda de **Filtrar pedidos**, introduce un término personalizado como <mark style="background-color:purple;">**name:value**</mark>.

</details>

{% hint style="info" %}
Para obtener más información sobre los diferentes términos personalizados que puedes usar, consulta [_Parámetros de filtros admitidos_](https://shopify.dev/api/admin-graphql/latest/queries/orders).

Para afinar aún más tus resultados, puedes usar operadores de búsqueda estructurados. Para ver más información sobre los operadores que puedes usar, consulta [_Sintaxis de búsqueda_](https://shopify.dev/api/usage/search-syntax#search-query-grammar-overview)
{% endhint %}

## Filtrar los pedidos por sucursal

Si tu tienda tiene múltiples sucursales, puedes filtrar tus pedidos por sucursal. La sucursal se configura por separado respecto a los otros filtros que puedes guardar en las vistas de pedidos. Al cambiar la sucursal, la nueva sucursal se aplica a todas las vistas.

### Pasos para realizarlo

<details>

<summary>Desktop</summary>

1. En el panel de control de Shopify, ve a [**Pedidos**](https://admin.shopify.com/orders).
2. Haz clic en el selector de sucursales.
3. Selecciona la sucursal adecuada.

</details>

<details>

<summary>Iphone</summary>

1. Desde la [aplicación de Shopify](https://www.shopify.com/install/detect), ve a **Pedidos** > **Todos los pedidos**.
2. Toca el selector de sucursales.
3. Selecciona la sucursal adecuada.

</details>

<details>

<summary>Android</summary>

1. Desde la [aplicación de Shopify](https://www.shopify.com/install/detect), ve a **Pedidos** > **Todos los pedidos**.
2. Toca el selector de sucursales.
3. Selecciona la sucursal adecuada.

</details>

## Comparar la información de pago externo con los pedidos de Shopify <a href="#match-3ppayment-with-orders" id="match-3ppayment-with-orders"></a>

Cuando se produce un cargo, reembolso o captura en tu tienda Shopify, se envía una identificación de pago al proveedor de pagos. Si el proveedor de pagos registra y usa esta identificación de pago, puedes usarla para buscar el pedido en tu cuenta de Shopify. Si el proveedor de pagos no registra o usa esta identificación de pago, comunícate con tu proveedor de pagos para encontrar la mejor manera de vincular los pedidos en Shopify con sus registros de pedidos.

### Pasos:

1. En el panel de control de Shopify, ve a [**Pedidos**](https://admin.shopify.com/orders).
2. Realiza una búsqueda usando el término personalizado <mark style="background-color:purple;">**payment\_id:**</mark> y el valor de identificación del pago. Por ejemplo, <mark style="background-color:purple;">**payment\_id:xxx**</mark>. O bien, puedes buscar usando el código **payment\_id** directamente, sin ningún término personalizado.
3. Haz clic en el pedido.
