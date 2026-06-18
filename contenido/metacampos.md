# 🖼️ Metacampos

## Descripción

Los metacampos te ayudan a personalizar la funcionalidad y el aspecto de la tienda Shopify, ya que te permiten guardar información especializada que, normalmente, no se captura en el panel de control de Shopify. Puedes usar metacampos para hacer seguimiento de manera interna o mostrar información especializada en la tienda online de varias maneras. Por ejemplo, un vendedor de velas quizá desee mostrar su tiempo de combustión en sus páginas de producto, mientras que una tienda de víveres quizá desee mostrar la fecha de caducidad de sus productos enlatados. Otros ejemplos de información especializada son los siguientes:

* Números de partes
* Muestras de colores
* Fechas de lanzamiento
* Productos relacionados
* Resumen de artículos del blog
* Archivos para descargar
* listas de ingredientes

Puedes agregar metacampos a los productos, colecciones, clientes, pedidos y otras partes de la tienda directamente desde el panel de control de Shopify.

Los metacampos de categoría son atributos del producto que se asignan a una categoría de producto específica. Te ayudan a agregar la información correcta a los productos para que los visitantes los descubran con mayor facilidad en el sitio web, en los mercados y en los motores de búsqueda.

Los metacampos de categoría tienen entradas predeterminadas para que agregar información a la tienda sea más fácil. Por ejemplo, si agregas la categoría de producto **Ropa y accesorios > Ropa > Prendas de ropa** **superiores > Camisas**, puedes agregar metacampos de categoría para **talla, cuello, tipo de largo de la manga, tipo de largo del top, grupo de edad, tejido, sexo objetivo, características de la ropa y color**. Los metacampos de categoría usan metaobjetos y entradas de metaobjeto para los valores. Por ejemplo, con el metacampo de categoría de `color`, puedes agregar `verde`, `rojo` y otras entradas de color.&#x20;

La configuración de nuevos metacampos implica las siguientes tareas:

1. Agregar **definiciones de metacampos** para agregar campos de información especializada a las páginas en el panel de control de Shopify
2. [**Agregar valores de metacampos**](https://help.shopify.com/es/manual/custom-data/metafields/adding-values-to-metafields) a partes de tu tienda, como productos o variantes
3. Opcional: [**conectar metacampos a tu tema**](https://help.shopify.com/es/manual/custom-data/metafields/displaying-metafields-on-your-online-store#theme-editor-metafields) para mostrar información especializada en la tienda online

También puedes migrar metacampos existentes a una definición. Al agregar definiciones para conjuntos de metacampos, se aplican reglas de validación para garantizar que los valores de los metacampos sean coherentes y confiables. Si los valores de los metacampos no coinciden con las reglas de validación de tu definición, puedes corregir los valores de metacampos no válidos después de la migración.

### Tipos de metacampos <a href="#tipos-de-metacampos" id="tipos-de-metacampos"></a>

Puedes crear los siguientes tipos de metacampos:

* **Metacampos con definiciones**: pueden ser definiciones estándar o personalizadas.
  * **Estándar**: se configuran automáticamente y están diseñadas para ofrecer compatibilidad universal en Shopify. Dado que estas definiciones siguen estándares que se usan en todas las tiendas de Shopify, son compatibles con aplicaciones, temas y otras partes de la tienda. Puedes agregar categorías de producto a los metacampos de producto estándar para que esos metacampos solo se muestren en productos para la categoría de producto específica.&#x20;
  * **Personalizado**: estas definiciones son exclusivas de la tienda. Usa definiciones personalizadas para cualquier metacampo que no tenga definiciones estándar o si deseas migrar metacampos no estructurados existentes a una definición.
* **Metacampos no estructurados**: son metacampos sin definiciones. Puedes editar metacampos sin definiciones.&#x20;
* **Metacampos propios de la aplicación**: estas definiciones se crean usando una aplicación de la [Shopify App Store](https://apps.shopify.com/?shpxid=a1f62832-FE83-462C-1BBF-6452C2EFBAFD).

### Definición de metacampo <a href="#metafield-definition" id="metafield-definition"></a>

Las definiciones de metacampos tienen las siguientes partes:

* **Nombre**: se usa para identificar el metacampo en el panel de control de Shopify, como por ejemplo `Color`.
* **Espacio de nombres y clave**: el identificador único para tu metacampo. Puedes utilizar un espacio de nombres para agrupar metacampos similares, pero cada espacio de nombres y cada clave deben ser únicos. Por ejemplo, `custom.color`.
* **Descripción** (opcional): permite incluir información descriptiva, como qué valores introducir para el metacampo.
* **Tipo**: el tipo de datos que almacena el metacampo, como texto, archivo o URL.
* **Categorías** (solo en definiciones de metacampo de producto estándar): las categorías de producto estándar a las que está asociado el metacampo de producto estándar.
* **Validaciones** (opcional): las reglas para introducir los valores, como límites de caracteres, o valores mínimos y máximos.
* **Opciones**: el lugar donde está disponible el metacampo para su uso.

Puedes **agregar instrucciones para el cuidado del producto** y **una ventana emergente a las páginas de producto** a fin de practicar el uso de metacampos.

### Ubicar los metacampos de la aplicación de solo lectura <a href="#part-07fea58f81f06019" id="part-07fea58f81f06019"></a>

Puedes acceder a una lista de metacampos propios de la aplicación en un recurso específico.

**Pasos:**

1. En el panel de control de Shopify, ve a un recurso que tenga metacampos. Por ejemplo, puedes ir a una página de producto.
2. En la sección **Metacampos**, haz clic en **Mostrar todo**.
3. Haz clic en **Más acciones** > **Ver metacampos de aplicación de solo lectura**.

<figure><img src="../.gitbook/assets/1 (6).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (50).png" alt=""><figcaption></figcaption></figure>
