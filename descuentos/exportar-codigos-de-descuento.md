---
icon: percent
---

# Exportar códigos de descuento

## Descripción

Puedes exportar tus códigos de descuento a un archivo CSV en la página [**Descuentos**](https://admin.shopify.com/discounts) de tu panel de control de Shopify para ver una descripción general amplia de tu historial de códigos de descuento.

### Archivos CSV <a href="#archivos-csv" id="archivos-csv"></a>

CSV significa valores separados por comas, y es un formato de archivo (.csv) para hojas de cálculo. Shopify acepta la importación y exportación de archivos CSV para [productos](https://help.shopify.com/es/manual/products/import-export), [clientes](https://help.shopify.com/es/manual/customers/import-export-customers), [pedidos (solo exportación)](https://help.shopify.com/manual/orders/manage-orders/exporting-orders) y [descuentos (solo exportación)](https://help.shopify.com/es/manual/discounts) de tu tienda.

Los archivos CSV pueden parecer intimidantes al principio, pero cuando comprendas lo que el texto y los caracteres representan en una hoja de cálculo, podrás usarlos para realizar tareas más grandes (como la edición de lotes de productos y descuentos).

**Nota**

El único formato de archivo que se puede usar para importar o exportar desde Shopify es CSV con [codificación UTF-8](https://www.w3schools.com/charsets/ref_html_utf8.asp).

En un archivo CSV, cada entrada representa una celda en una hoja de cálculo, cada línea representa una nueva fila, y cada coma indica dónde termina una entrada y comienza otra.

Por ejemplo, las entradas en este archivo CSV de cliente:

<figure><img src="https://cdn.shopify.com/shopifycloud/help/assets/manual/products/csv-file1-0a2b0e43c4cea1f35e7095e7872c6688f5371df31ba0d3be7c45ea67cf2c47aa.png" alt="" height="144" width="1170"><figcaption></figcaption></figure>

se ve así en un programa de hoja de cálculo:

<figure><img src="https://cdn.shopify.com/shopifycloud/help/assets/manual/products/csv-file2-00a23ca7c334977cfd1135f17061acb444a8fd9f866dc1a60f3afa225977682d.png" alt="" height="182" width="976"><figcaption></figcaption></figure>

Shopify recomienda usar las [Hojas de cálculo de Google](https://docs.google.com/spreadsheets) para ver una versión formateada de tus archivos CSV. Para usar las Hojas de cálculo de Google, [debes importar el archivo CSV al programa.](https://help.shopify.com/es/manual/discounts/export-discount-codes#import-your-discounts-csv-into-google-sheets) Los archivos CSV son útiles para tiendas que:

* están cambiando a Shopify desde otra plataforma de comercio electrónico.
* tienen una lista de cuentas de clientes.
* prefieren subir los productos usando una hoja de cálculo.
* Tienen conexión limitada a internet temporalmente.

### Exportar los códigos de descuento <a href="#part-b28900e9bef79c0a" id="part-b28900e9bef79c0a"></a>

<figure><img src="../.gitbook/assets/11 (4).png" alt=""><figcaption></figcaption></figure>

**Pasos:**

1. Desde tu panel de control de Shopify, ve a [**Descuentos**](https://admin.shopify.com/discounts).
2. Desde la página de [**Descuentos**](https://admin.shopify.com/discounts), haz clic en **Exportar**.
3. Selecciona una de las siguientes opciones de exportación:
   * **Página actual** para exportar los descuentos que se muestran en tu panel de control
   * **Todos los descuentos** para exportar todos los descuentos de tu tienda
   * **Descuentos seleccionados** para exportar los descuentos que seleccionaste
   * **Búsqueda actual** para exportar una lista filtrada de descuentos.
4. Selecciona el formato de archivo que deseas:
   * Selecciona **CSV para Excel, Números y otros programas de hoja de cálculo** si planeas usar un programa de hoja de cálculo con tu CSV de descuento.
   * Selecciona el **Archivo CSV sin formato** si planeas usar un editor de texto sin formato con tu CSV de descuento.
5. Haz clic en **Exportar descuentos** para descargar tus descuentos CSV.

Después de exportar tus códigos de descuento a un archivo CSV, puedes **importarlos a las Hojas de cálculo de Google** para ver una versión formateada de tu CSV de descuentos.

### Importa tu CSV de descuentos a Hojas de cálculo de Google <a href="#part-d04b27ea4d9c08e7" id="part-d04b27ea4d9c08e7"></a>

**Pasos:**

1. Inicia sesión en tu cuenta de Google y comienza una nueva hoja de cálculo.
2.  Desde la página de **Hoja de cálculo sin título**, ve a **Archivo**> **Importar**...:

    <figure><img src="https://cdn.shopify.com/shopifycloud/help/assets/intl-images/02-06-nsi4r-5wria-e0f5b99d81af569d6e276ea10df8e0512c521e0d9b3b61788ed3338bf1b27c22.png" alt="" height="404" width="550"><figcaption></figcaption></figure>


3. Ubica y selecciona los elementos que deseas editar.
4. En el cuadro de diálogo **Importar archivo**, selecciona tus opciones preferidas en las secciones **Importar acción**, **Carácter separador** y **Convertir texto en números y fechas**.
5. Haz clic en **Importar**.

{% hint style="info" %}
Un archivo CSV con [codificación UTF-8](https://www.w3schools.com/charsets/ref_html_utf8.asp) es el único formato de archivo que se puede usar para importar o exportar desde Shopify.
{% endhint %}

Desde aquí puedes editar tu archivo CSV. Cuando hayas terminado, puedes exportarlo desde Hojas de cálculo de Google como un archivo .csv.

\## Usar un editor de texto para editar el archivo CSV discounts {#edit-csv-with-text-editor}

Si no tienes un programa de hoja de cálculo, puedes editar archivos CSV usando un editor de texto.

{% hint style="warning" %}
Solo debes usar un editor de texto como último recurso. Por ejemplo, utiliza un editor de texto si hay errores de formato en tu archivo CSV y no puedes abrirlo en un programa de hoja de cálculo.
{% endhint %}

La mayoría de las computadoras tienen editores de texto que pueden abrir archivos CSV. También puedes usar un programa como [Visual Studio Code](https://code.visualstudio.com/) o [Sublime Text](https://sublimetext.com/) para editar y depurar tu archivo CSV.

{% hint style="info" %}
El único formato de archivo que se puede usar para importar o exportar desde Shopify es CSV con codificación UTF-8.
{% endhint %}

Cuando formatees tu archivo CSV en un editor de texto, toma en cuenta las siguientes consideraciones:

* Los encabezados de columna deben estar separados por comas (por ejemplo, `First Name,Last Name,Email,Company,Address1`).
* La lista de etiquetas debe estar entre comillas (por ejemplo, `"tag1,tag2,tag3"`).
* Las etiquetas no distinguen entre mayúsculas y minúsculas.
* Los diferentes registros deben estar separados por saltos de línea.
