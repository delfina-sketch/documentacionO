# 📌 Validaciones de campos en checkout

## **Descripción:**

Se sumaron algunas validaciones de campos existentes en el checkout y nuevos campos solicitados por Oggi. Para eso creamos una app del tipo checkout ui que nos permite agregar bloques y validadores en diferentes partes de la pantalla de pago. En base a esto se sumaron los validadores solicitados y se sumo el input de colonia y de solicitar factura.

{% hint style="warning" %}
Para poder implementar este desarrollo es necesario que la marca que lo solicite cuente con el plan Shopify Plus, para poder gestionar cambios en el checkout
{% endhint %}

### Validaciones de campos

En esta sección se detallan las validaciones realizadas en los campos existentes en el checkout y sus limitaciones. También los campos nuevos agregados.

* Limitar el campo **Código postal** a solo números
* Limitar el campo **Dirección** a una cantidad limitada de caracteres (35 caracteres)
* Se modificó la leyenda del campo **Dirección** a **Calle y Número**
* Se agregó el campo **Colonia**
* Se agregó un check para que el cliente pueda **Solicitar Facturación**

<figure><img src="../../.gitbook/assets/image (53).png" alt=""><figcaption></figcaption></figure>

