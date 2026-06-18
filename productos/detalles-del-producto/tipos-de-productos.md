# 🏷️ Tipos de productos

## Descripción

Si proporcionas información detallada sobre los productos, ayudas a los clientes a encontrar lo que quieren comprar y a mantener los productos organizados.

Cada producto puede tener solo una categoría y un tipo de producto. Los tipos de producto no son obligatorios, pero son útiles como una forma de crear una categoría personalizada.

### Categoría de producto y tipos de producto <a href="#part-a65d3b55f318dc15" id="part-a65d3b55f318dc15"></a>

Las categorías y los tipos de productos se usan para etiquetar y categorizar los productos. Sin embargo, categoría y tipo no son lo mismo.

La categoría de producto es la categoría predefinida de un producto. No es necesario aplicar una, pero puede ayudarte a gestionar mejor los productos dentro de Shopify.

La categoría se utiliza para:

* Determinar la tasa de impuestos del producto. Los productos pueden estar sujetos a tasas o exenciones especiales. Si un producto está correctamente categorizado, la tasa de impuestos que se muestra en la pantalla de pago es más precisa.
* Facilitar la venta de productos en otros canales que requieran un tipo de producto estandarizado, como Facebook o Google.

{% hint style="info" %}
Para ver una lista de categorías y subcategorías de producto, puedes consultar la [taxonomía de productos estándar de Shopify](https://github.com/Shopify/product-taxonomy/blob/main/dist/es/categories.txt).
{% endhint %}

Un ejemplo de categoría de producto puede ser: **Home & Garden > Linens & Bedding > Bedding > Bed Sheets**.

El tipo de producto, conocido anteriormente como tipo de producto personalizado, es una forma de definir una categoría personalizada. El tipo de producto te permite usar categorías de producto diferentes a las que están disponibles en las categorías de producto estándar de Shopify.

Un ejemplo de tipo de producto puede ser: **Colorful linens**.

{% hint style="info" %}
El tipo de producto se puede referenciar con el **product-type** atributo en un archivo CSV o API. Este antes era **custom-product-type**.
{% endhint %}

#### Agregar un tipo de producto <a href="#add-a-custom-product-type" id="add-a-custom-product-type"></a>

Puedes agregar un tipo de producto único para cada producto. Un tipo de producto es una forma de crear una categoría personalizada si necesitas algo además de las categorías estándar de Shopify. Se recomienda usar las categorías de producto estándar de Shopify, ya que son más potentes y se reconocen en todo el panel de control. Si el producto no se alinea con una categoría estándar, crea un tipo de producto dentro del campo de tipo de producto.

<figure><img src="../../.gitbook/assets/4 (4).png" alt=""><figcaption></figcaption></figure>

#### Pasos

<details>

<summary>Desktop</summary>

1. Haz clic en [**Productos**](https://admin.shopify.com/products) (Productos) en tu panel de control de Shopify.
2. Haz clic en un producto.
3. En la sección **Organización de productos**, introduce los detalles en el **tipo de producto**.
4. Haz clic en **Guardar**.

</details>

<details>

<summary>Iphone</summary>

1. Desde la [app de Shopify](https://www.shopify.com/install/detect), ve a **Productos** > **Todos los productos**.
2. Toca un producto para editarlo o busca uno.
3. Toca **Más detalles** > **Organización de productos**.
4. En la sección **Organización de productos**, si ya tienes uno, toca **Tipo de producto**.
5. Toca **Regresar**.
6. Toca **Guardar**.

</details>

<details>

<summary>Android</summary>

1. Desde la [app de Shopify](https://www.shopify.com/install/detect), ve a **Productos** > **Todos los productos**.
2. Toca un producto para editarlo o busca uno.
3. Toca **Más detalles>** > **Organización**.
4. En la sección **Organización de productos**, si ya tienes uno, toca **Tipo de producto**.
5. Toca la flecha hacia atrás.
6. Toca el `✓` para guardar tu producto.

</details>

#### Edición masiva de tipos de productos <a href="#part-82731bd1c53913ac" id="part-82731bd1c53913ac"></a>

Puedes editar la categoría del producto y el tipo de producto personalizado de forma masiva, en lugar de hacerlo individualmente.

<figure><img src="../../.gitbook/assets/20 (2).png" alt=""><figcaption></figcaption></figure>

**Pasos:**

1. Haz clic en [**Productos**](https://admin.shopify.com/products) (Productos) en tu panel de control de Shopify.
2. Selecciona los productos que deseas modificar realizando una de las siguientes acciones:
   * Para editar productos específicos, marca la casilla junto a cada producto.
   * Para editar solo las variantes de un solo producto, selecciona únicamente ese producto.
   * Para seleccionar todos los artículos de la lista en una página, marca la casilla de verificación en la parte superior de la lista de productos.
   * Para seleccionar todos los productos de la tienda, marca la casilla de verificación en la parte superior de la lista de productos y luego haz clic en **Seleccionar los más de 50 artículos de la tienda**.
3. Haz clic en **Edición masiva**.
4. Si no tienes la columna **Tipo de producto** en la vista, haz clic en **Columnas** y luego selecciona **Tipo de producto**.
5. Agrega el **tipo de producto** para cada producto. Si quieres agregar un nuevo tipo de producto, haz clic en **+ Agregar** para agregarlo a la tienda.
6. Haz clic en **Guardar**.

### Gestionar tipos de productos usando un archivo CSV <a href="#gestionar-tipos-de-productos-usando-un-archivo-csv" id="gestionar-tipos-de-productos-usando-un-archivo-csv"></a>

Puedes **importar y editar** tipos de producto en el archivo CSV.

Puedes descargar y ver un archivo CSV de productos de muestra y usarlo como plantilla.
