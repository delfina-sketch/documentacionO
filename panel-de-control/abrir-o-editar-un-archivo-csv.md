# 🖥️ Abrir o editar un archivo CSV

## Descripción

Esta sección te brinda una orientación general sobre el uso de archivos CSV. Si necesitas detalles sobre el uso de archivos CSV con productos, consulta _Importing and exporting products_ (Importación y exportación de productos).

### Archivos CSV <a href="#archivos-csv" id="archivos-csv"></a>

CSV significa valores separados por comas, un formato de archivo (.csv) para hojas de cálculo. Puedes usar archivos CSV para importar y exportar productos, clientes, inventario, pedidos (solo exportación) y descuentos (solo exportación).

Pueden ser útiles en muchas situaciones, como cuando te pasas a Shopify desde otra plataforma de ecommerce, necesitas importar una lista de cuentas de clientes o quieres cargar productos mediante una hoja de cálculo.

Los archivos CSV pueden parecer intimidantes al principio, pero después de comprender su formato y cómo funcionan, es posible que decidas usarlos para varias tareas.

Tus archivos CSV deben usar la **codificación UTF-8**.

{% hint style="warning" %}
Si estás actualizando un archivo CSV exportado, recuerda confirmar la codificación UTF-8 para evitar la generación de caracteres especiales no deseados en tu archivo. Si olvidas confirmar la codificación UTF-8 del archivo antes de guardarlo, los datos se dañarán cuando abras el archivo como una nueva hoja de cálculo. Shopify no puede recuperar los archivos dañados por ti.
{% endhint %}

{% hint style="info" %}
Al importar contenido con un archivo CVS, hay un límite de tamaño de 15 MB por archivo para productos e inventario, y 1 MB por archivo para datos de cliente. Si los archivos CVS superan estos límites, deberás importar la información en lotes.
{% endhint %}

En un archivo CSV, cada entrada representa una celda en una hoja de cálculo, cada línea representa una nueva fila, y cada coma indica dónde termina una entrada y comienza otra.

Por ejemplo, las entradas en este archivo CSV de cliente:

<figure><img src="../.gitbook/assets/4.jpg" alt=""><figcaption></figcaption></figure>

se ve así en un programa de hoja de cálculo:

<figure><img src="../.gitbook/assets/5.jpg" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
Shopify recomienda usar **Hojas de cálculo de Google** para trabajar con los archivos CSV. Para usar Hojas de cálculo de Google, debes importar el archivo CSV al programa. Después de realizar los cambios, exporta el archivo CSV a la computadora. Los caracteres especiales no siempre funcionan correctamente en los archivos CSV si estos se exportan y editan con otro programa de hoja de cálculo y luego se vuelven a importar a Shopify.
{% endhint %}

### Importar archivos CSV en Hojas de cálculo de Google <a href="#part-45795fae24de13fb" id="part-45795fae24de13fb"></a>

Cuando exportas un archivo CSV desde tu panel de control de Shopify, se abre como un archivo CSV en el editor de texto nativo de tu computadora. También puedes usar un editor de texto alternativo, pero es recomendable que uses un programa de hoja de cálculo para ver y editar tus archivos CVS.

{% hint style="info" %}
Puedes descargar las plantillas CSV de muestra de Shopify para productos y clientes.
{% endhint %}

**Pasos:**

1. Inicia sesión en tu cuenta de Google.
2. En la página **Hojas de cálculo de Google**, haz clic en **En blanco** en la sección **Nueva hoja de cálculo**.
3.  Desde la página de **Hoja de cálculo sin título**, ve a **Archivo**> **Importar**...:<br>

    <figure><img src="../.gitbook/assets/6.jpg" alt=""><figcaption></figcaption></figure>
4. Ubica y selecciona los elementos que deseas editar.
5. En el cuadro de diálogo **Importar archivo**, selecciona tus opciones preferidas en las secciones **Importar acción**, **Carácter separador** y **Convertir texto en números y fechas**.
6. Haz clic en **Importar**.

Desde aquí puedes editar tu archivo CSV. Cuando hayas terminado, puedes exportarlo desde Hojas de cálculo de Google como un archivo .csv.

### Exportar archivos CSV en Hojas de cálculo de Google <a href="#part-040aae1368071b42" id="part-040aae1368071b42"></a>

Cuando hayas terminado de ver o editar tu archivo CSV en Hojas de cálculo de Google, puedes exportarlo como un archivo csv a tu computadora.

**Pasos:**

1. Desde tu página de hoja de cálculo CSV, ve a **Archivo** > **Descargar** > **Valores separados por comas (.csv, hoja actual)**.

El archivo CSV se exporta a tu carpeta de descargas.

### Usar un editor de texto para editar el archivo CSV <a href="#edit-csv-with-text-editor" id="edit-csv-with-text-editor"></a>

Si no tienes un programa de hoja de cálculo, puedes editar archivos CSV usando un editor de texto.

{% hint style="warning" %}
Solo debes usar un editor de texto como último recurso. Por ejemplo, utiliza un editor de texto si hay errores de formato en tu archivo CSV y no puedes abrirlo en un programa de hoja de cálculo.

La mayoría de las computadoras tienen editores de texto que pueden abrir archivos CSV. También puedes usar un programa como [Visual Studio Code](https://code.visualstudio.com/) o [Sublime Text](https://sublimetext.com/) para editar y depurar tu archivo CSV.
{% endhint %}

{% hint style="info" %}
El único formato de archivo que se puede usar para importar o exportar desde Shopify es CSV con codificación UTF-8.
{% endhint %}

Cuando formatees tu archivo CSV en un editor de texto, toma en cuenta las siguientes consideraciones:

* Los encabezados de columna deben estar separados por comas (por ejemplo, **First Name,Last Name,Email,Company,Address1**).
* La lista de etiquetas debe estar entre comillas (por ejemplo, **"tag1,tag2,tag3"**).
* Las etiquetas no distinguen entre mayúsculas y minúsculas.
* Los diferentes registros deben estar separados por saltos de línea.

### Avanzado: Importaciones de productos CSV con envío obligatorio y variantes imponibles <a href="#part-96dafe507fd6f763" id="part-96dafe507fd6f763"></a>

Si necesitas editar la configuración de una gran cantidad de productos, quizás sea conveniente que hagas una actualización masiva. Para ello, exporta los productos que deben actualizarse como archivo `.csv`, luego edita las columnas que se muestran en la tabla:

| Variante requiere envío | Establécela en TRUE si la variante es un artículo tangible. De lo contrario, configúrala como FALSE o déjala en blanco.                                                                                                                           |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Variante gravable       | Establécela en TRUE si la variante es imponible. De lo contrario, configúrala como FALSE o déjala en blanco.                                                                                                                                      |
| Variante en gramos      | <p>Introduce un valor distinto de cero si <strong>Variante requiere envío</strong> se configuró como TRUE.</p><p>Deja en blanco o establece en cero si <strong>Variante requiere envío</strong> está configurada como FALSE o está en blanco.</p> |

Cuando hayas terminado de editar tu archivo `.csv`, impórtalo a tu tienda. Asegúrate de marcar la opción **Remplazar cualquier producto actual que tenga el mismo identificador**.

