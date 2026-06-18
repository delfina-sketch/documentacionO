# 🖼️ Metaobjetos

## Descripción

Los metaobjetos te ayudan a agregar y almacenar información estructurada adicional para la tienda. Por ejemplo, puedes almacenar información de un producto, como características, especificaciones y tablas de tallas.

Puedes recuperar y editar los datos que se almacenan en los metaobjetos desde el panel de control de Shopify. Las aplicaciones pueden acceder a los metaobjetos a través de la API de metaobjetos. También puedes acceder a los metaobjetos en los temas mediante Liquid y a través de la Storefront API.&#x20;

Los metaobjetos tienen dos componentes clave:

1. Definición: el grupo de campos que define la estructura del objeto. Esto se gestiona en **Configuración** > **Datos personalizados** en el panel de control de Shopify.
2. Entradas: el contenido o los datos del metaobjeto. Las entradas se crean y gestionan en **Contenido** > **Metaobjetos** en el panel de control de Shopify.

Cuando creas una definición de metaobjeto, especificas la siguiente información:

* **Nombre**: se usa para identificar el metaobjeto en el panel de control de Shopify, como por ejemplo `Authors`.
* **Tipo**: el tipo de datos que almacena el metacampo, como texto, archivo o URL.
* **Campos**: define el tipo de contenido que deseas mostrar en el metaobjeto.
  * Cada campo tiene un nombre (obligatorio), descripción, tipo y reglas de validación, como límites de caracteres, valores mínimos y máximos, o preestablecidos.
  * El **nombre de visualización** se asigna a un solo nombre de campo y se utiliza para identificar una entrada individual de metaobjeto. Puedes cambiar el campo al que se asigna el nombre de visualización en cualquier momento. El nombre de visualización se asigna automáticamente al primer campo de texto en una entrada de metaobjeto o se genera automáticamente si no hay campos de texto en la definición de metaobjeto.
  * Por ejemplo, podrías agregar un campo para texto e indicarlo como nombre de visualización, un campo para una imagen y un campo para color.
* **Opciones**: el lugar donde está disponible el metaobjeto para su uso.

Los campos en la definición de metaobjeto determinan los campos en las entradas de metaobjeto. Por ejemplo, si creas un metaobjeto para perfiles de programa de embajadores con un nombre, biografía e imagen para los campos, las entradas de metaobjeto tendrán un campo para ingresar el nombre y la biografía, y cargar una imagen. Cada entrada en este ejemplo sería un único perfil de programa de embajadores.

La taxonomía de productos estándar y las categorías estándar de Shopify utilizan metaobjetos. Cuando agregas una categoría a un producto, puedes agregar **metacampos de categoría** específicos para ese producto. Cada metacampo de categoría tiene entradas predeterminadas y se crea con definiciones de metaobjeto. Por ejemplo, si agregas la categoría de producto **Ropa y accesorios > Ropa > Prendas de ropa superiores > Camisas**, puedes agregar metacampos de categoría para **talla, cuello, tipo de largo de la manga, tipo de largo del top, grupo de edad, tejido, sexo objetivo, características de la ropa y color**.

## Crear un metaobjeto

Puedes crear metaobjetos desde dos lugares en el panel de control de Shopify:

* Desde **Contenido** > **Metaobjetos**
* Desde **Configuración** > **Datos personalizados**

Cuando creas una definición de metaobjeto, especificas la siguiente información:

* **Nombre**: se usa para identificar el metaobjeto en el panel de control de Shopify, como por ejemplo `Authors`.
* **Tipo**: el tipo de datos que almacena el metacampo, como texto, archivo o URL.
* **Campos**: define el tipo de contenido que deseas mostrar en el metaobjeto.
  * Cada campo tiene un nombre (obligatorio), descripción, tipo y reglas de validación, como límites de caracteres, valores mínimos y máximos, o preestablecidos.
  * El **nombre de visualización** se asigna a un solo nombre de campo y se utiliza para identificar una entrada individual de metaobjeto. Puedes cambiar el campo al que se asigna el nombre de visualización en cualquier momento. El nombre de visualización se asigna automáticamente al primer campo de texto en una entrada de metaobjeto o se genera automáticamente si no hay campos de texto en la definición de metaobjeto.
  * Por ejemplo, podrías agregar un campo para texto e indicarlo como nombre de visualización, un campo para una imagen y un campo para color.

<figure><img src="../.gitbook/assets/2 (5).png" alt=""><figcaption></figcaption></figure>

**Pasos:**

1. Desde tu panel de control de Shopify, ve a **Contenido** > **Metaobjetos** o **Configuración** > **Datos personalizados**.
2. Haz clic en **Agregar definición**.
3. En el campo **Nombre**, introduce un nombre para tu definición. Se genera automáticamente un tipo de metaobjeto que puede editarse antes de guardar el metaobjeto.
4. Haz clic en **Agregar campo** y selecciona el tipo de contenido que deseas incluir en este metaobjeto. Por ejemplo, texto de una sola línea. Cada campo tiene su propio conjunto de opciones y reglas de validación.
5. Configura el campo y su información de validación:
   1. Introduce el **nombre** de la entrada.
   2. Opcional: en el campo **Descripción**, introduce una descripción para tu metaobjeto.
   3. Opcional: Selecciona **Usar este campo como nombre de visualización** para usar el campo como nombre de visualización para buscar en el índice.
   4. Configura las reglas de validación para el campo y luego haz clic en **Listo**.
6. Agrega campos adicionales al metaobjeto según sea necesario.
7. Opcional: Para desactivar el acceso a la tienda online, desmarca **Tienda online** desde la sección **Acceso**.
8. Opcional: Para permitir que las entradas de este metaobjeto se publiquen como páginas independientes, selecciona [Páginas web](https://help.shopify.com/es/manual/custom-data/metaobjects/webpages) en **Funciones**.
9. Haz clic en **Guardar**.

Después de guardar el metaobjeto, puedes comenzar a **crear entradas**.

### Eliminar un metaobjeto <a href="#eliminar-un-metaobjeto" id="eliminar-un-metaobjeto"></a>

La eliminación de un metaobjeto no se puede deshacer. Si eliminas un metaobjeto, también se eliminarán todas las entradas del metaobjeto.

{% hint style="warning" %}
Antes de borrar un metaobjeto, asegúrate de que no esté conectado a un bloque o sección del tema activo. Eliminar metaobjetos que están conectados al tema puede provocar errores de visualización para los clientes que visitan la tienda online. Debes resolver estos errores antes de poder realizar cualquier otro cambio en las plantillas de tema asociadas con ese metaobjeto.
{% endhint %}

<figure><img src="../.gitbook/assets/3 (6).png" alt=""><figcaption></figcaption></figure>

**Pasos:**

1. Desde el panel de control de Shopify, ve a **Configuración** > **Datos personalizados**.
2. En la sección **Metaobjetos**, haz clic en el metaobjeto que deseas eliminar.
3. Haz clic en **Eliminar**. Se muestra un mensaje de texto para que confirmes que deseas eliminar la definición.
4. Haz clic en **Eliminar** para borrar la definición.

## Crear entradas

Las entradas de metaobjetos almacenan los datos personalizados correspondientes a tus recursos de Shopify. Los datos personalizados vienen determinados por los campos presentes en tu definición de metaobjeto. Después de crear una **definición de metaobjeto**, puedes agregar información para los campos en cada entrada a partir de dicha definición.

Por ejemplo, puedes agregar una definición de metaobjeto llamada "Aspectos destacados del producto" con un encabezado, una leyenda, una imagen y una descripción. Esta definición crea la estructura para cada entrada de metaobjeto. Puedes hacer varias entradas con "Aspectos destacados del producto" para mostrar con productos específicos.

Los metacampos de categoría vienen con entradas de metaobjeto predeterminadas basadas en la categoría de producto estándar. Por ejemplo, si agregas la categoría de producto **Ropa y accesorios > Ropa > Tops > Camisas, puedes agregar metacampos de categoría para talla, cuello, tipo de largo de la manga, tipo de largo del top, grupo de edad, tejido, sexo objetivo, características de la prenda y color.** Todos estos metacampos tienen entradas de metaobjeto predeterminadas que puedes usar tal y como están o personalizar aún más. Puedes usar la entrada de color llamada **negro** o personalizar el nombre a **grafito** para que se ajuste mejor a tu marca.

<figure><img src="../.gitbook/assets/4 (8).png" alt=""><figcaption></figcaption></figure>

### Crear entradas de metaobjeto <a href="#crear-entradas-de-metaobjeto" id="crear-entradas-de-metaobjeto"></a>

1. Desde el panel de control de Shopify, ve a **Contenido** > **Metaobjetos**.
2. Haz clic en la definición de metaobjeto a la que deseas agregar entradas.
3. Haz clic en **Añadir entrada**.
4. Completa los campos de la entrada. La definición de metaobjeto determina estos campos. El campo que se marca como **Nombre** o **Etiqueta** se puede usar para buscar la entrada.
5. Si creas una entrada para un metaobjeto estándar, tienes que seleccionar un valor **Base** al que asignar la nueva entrada. Shopify determina estos valores de forma previa para mejorar la búsqueda y organización.
6. Opcional: Establece el estado del metaobjeto. Las entradas nuevas se establecen como **Activas** de forma predeterminada. El estado **Activo** significa que están listas para mostrarse en la tienda, pero los clientes no las verán hasta que las publiques. Si una entrada se establece como **Borrador**, no podrás publicarla en la tienda.
7. Opcional: Si el metaobjeto no está publicando entradas como páginas web, puedes editar el identificador generado automáticamente. Para ello, haz clic en el ícono de lápiz junto a **Identificador**.
8. Opcional: Si estás construyendo una página web con la entrada, elige una plantilla de tema. Puedes hacer clic en el ícono del ojo para previsualizar la plantilla con la entrada de metaobjeto.
9. Haz clic en **Guardar**.

Después de crear la entrada, para usarla dinámicamente en una parte de la tienda, crea una **referencia de metacampo** para las entradas personalizadas. Luego puedes [conectar las entradas en productos individuales](https://help.shopify.com/es/manual/custom-data/metaobjects/referencing-metaobjects#connecting-entries) o [mostrarlas en la tienda online mediante fuentes dinámicas en el tema](https://help.shopify.com/es/manual/custom-data/metaobjects/connecting-to-your-online-store).

### Editar una entrada <a href="#editar-una-entrada" id="editar-una-entrada"></a>

Puedes editar entradas en cualquier momento si haces clic en una definición de metaobjeto desde el panel de control **Contenido** > **Metaobjetos**.

Si la entrada se publica en cualquier lugar de la tienda, tus ediciones se reflejarán automáticamente dondequiera que se utilice la entrada.

Si deseas realizar cambios en los campos que usa la entrada, debes editar la definición del metaobjeto y no la entrada individual.

<figure><img src="../.gitbook/assets/5 (8).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (51).png" alt=""><figcaption></figcaption></figure>

**Pasos:**

1. Desde el panel de control de Shopify, ve a **Contenido** > **Metaobjetos**.
2. Haz clic en una definición de metaobjeto que tenga una entrada que desees editar.
3. Haz clic en una entrada para cargar los detalles.
4. Realiza los cambios necesarios en la entrada.
5. Usa el menú desplegable para establecer el estado en **Borrador** o **Activa**.
6. Haz clic en **Guardar**.

