# 🧩 Integración Shopify <> Link Up <> GM3

A continuación se detalla el proceso de integración entre Shopify | Link Up | GM3, el cual utilizaremos para actualizar el stock de los diferentes productos así como también informar las órdenes/pedidos realizados en Shopify, a GM3.

## Flujo de integración

<figure><img src="../.gitbook/assets/Oggi 1.png" alt=""><figcaption></figcaption></figure>

#### 1. Actualización de Stock y Precio&#x20;

Desde Link Up actualmente no se está actualizando el stock y precios.

{% hint style="info" %}
A futuro se podría implementar:

**Stock >** Hay una bodega para ecommerce y si está actualizada se puede usar→ bodega 96 Desde Pow se debe pasar a Oggi API y endpoint para actualizar Stock a través de Link Up

Aclaración: se puede hacer con link Up o directamente con Shopify.

**Precios >** Por el momento no van a utilizar el de GM3. Tienen que armar primero la planilla de precios para el ecommerce de parte de Oggi -> **Queda a futuro.**
{% endhint %}

#### 2. Actualización de Stock y precios en Shopify

Desde Link Up actualmente no se está actualizando el stock y precios.

#### **3. Recepción de órdenes de Shopify**

Link Up recibe nuevos pedidos creados en Shopify mediante API, y filtrando aquellos que se encuentran en estado "Pagado" se prepara el archivo a través del cual se informarán al ERP (GM3) y a la Picking List.

#### **4. Información de órdenes a GM3 y PL**

Link Up crea un archivo TXT y se deja en una carpeta dentro del FTP correspondiente para que GM3 busque dichos archivos.

<figure><img src="../.gitbook/assets/Captura de pantalla 2025-11-06 a la(s) 11.27.44 a. m..png" alt=""><figcaption></figcaption></figure>

También informa a la Picking List el nº de orden ingresado con la fecha, monto y Operador Logístico correspondiente.

{% hint style="info" %}
**Tiempo actualización:** Cuando la orden ingresa de Shopify con pago aprobado se informa inmediatamente.
{% endhint %}

## ENDPOINT para consultar Nº de seguimiento de orden | OGGI&#x20;

Oggi necesita consultar vía API (a un endpoint) un número de orden y que nosotros les devolvamos el seguimiento (tracking number) correspondiente a ese pedido.

### Método para realizar la consulta

Link Up le habilita un endpoint a Gm3 para que ellos vía API consulten los números de guías (tracking number).

Dentro de “account” se debe colocar el nombre del cliente, en este caso “oggimexico”.&#x20;

**CURL:** curl -X GET -H "Content-Type: application/json" -d '{"order\_ids": \["12345", "67890"]}' https://link-up.pow.la/tracking\_number<br>

**Endpoint** [https://link-up.pow.la/tracking\_number](https://link-up.pow.la/tracking_number)&#x20;

**Metodo GET**

<mark style="background-color:purple;">body:</mark>&#x20;

<mark style="background-color:purple;">{</mark>

<mark style="background-color:purple;">"order\_ids": \["1354660946211-01", "1354660946242-01"],</mark>

<mark style="background-color:purple;">"account" : "nombrecliente"</mark>

<mark style="background-color:purple;">}</mark>

<mark style="background-color:purple;">response:</mark>

<mark style="background-color:purple;">{</mark>

<mark style="background-color:purple;">"1354660946211-01": "S5NEGXO",</mark>

<mark style="background-color:purple;">"1354660946242-01": "SQZGOXK"</mark>

<mark style="background-color:purple;">}</mark>

## Automatización para importar SKUs | Link Up | OGGI&#x20;

Oggi carga en un excel, dentro de una determinada carpeta artículos que desea crear. De esta manera se desarrolla un sistema que toma del excel aquellos artículos faltantes y los crea.

**Proceso:**

1. Oggi  crea el excel con los SKU ([ejemplo](https://docs.google.com/spreadsheets/d/1wZI3TBzkvyFJg6oPHWfn9dyi3ZmsOgWN/edit?usp=drive_link\&ouid=117652492055793278724\&rtpof=true\&sd=true))

<figure><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXf4Uc45NLKYeSR_LzgXawndzUsjY7C3P2TNRg6pV2YzYIEL6SDW6Cp6Nwo4ejrJFL9l-mdB43ToIqvLGQF3UXTmlT6jzU79GZeYwFR1vDHfBWgJ_xJ-njAUraS8uJ_IrlWvDTABf7rFaG_7z-QJ-5IolvYG?key=y0W1T_C0vLhtvfEZfR8MEA" alt="" width="563"><figcaption></figcaption></figure>

2. Sube ese archivo en el FTP (Carpeta SKUs):

* Host: 34.214.174.78
* Username: oggi
* Password: Pow2023!
* Ruta: /SKUS
* El archivo se tiene q llamar new\_items.csv y tiene q estar separado por comas (,)

3. Un worker revisa cada una hora si hay un archivo en el FTP y crea los artículos que correspondan.
