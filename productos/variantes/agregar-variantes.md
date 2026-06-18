# 🏷️ Agregar variantes

## Descripción

Puedes agregar variantes a un producto que tenga más de una opción, como la talla o el color. Cada combinación de valores de opción para un producto puede ser una variante de ese producto.

Cuando agregas un producto, puedes ajustar su configuración de **precios**, **inventario** y **envío** desde la página de detalles del producto. Sin embargo, cuando agregas variantes al producto, debes ajustar esa configuración para cada variante desde su página de detalles.

### Consideraciones para agregar variantes

Antes de agregar variantes al producto, revisa las siguientes consideraciones:

* Puedes crear hasta 100 variantes para un producto.
* Cada producto puede tener hasta tres opciones. Las opciones pueden ser diferentes de un producto a otro. Por ejemplo, un producto puede usar talla, color y estilo, y otro producto puede usar peso, acabado y material.
* Puedes usar **metacampos de categoría** para crear opciones de la variante. Los datos son reutilizables para que el contenido sea más consistente. Por ejemplo, si necesitas cambiar el nombre del color de `negro` a `grafito`, puedes realizar el cambio una vez y se modificará en cualquier lugar donde conectaste esa entrada de metacampo de categoría. Cuando usas entradas de color como opciones de la variante, puedes **exhibir dichas opciones como muestras de opciones de color** en las páginas de producto de la tienda online.
* Si quieres guardar información especializada para las variantes, puedes agregar campos personalizados a las páginas de detalles de la variante mediante **metacampos**. Si usas un tema de [Online Store 2.0](https://help.shopify.com/es/manual/online-store/themes/themes-by-shopify), puedes agregar referencias a los metacampos de variante de producto a través del editor de temas.
* Si tienes 50.000 variantes o más en la tienda, se te aplica un límite de tasa diario para subir variantes mediante una aplicación o la importación de un archivo CSV. Puedes agregar hasta 1.000 variantes nuevas en un día antes de alcanzar el límite. Si tienes el plan Shopify Plus, el límite de tasa diario para subir variantes no se aplica a tu tienda.

{% hint style="info" %}
Para crear un producto que tenga más de 100 variantes o más de tres opciones, puedes usar una aplicación externa de la [Shopify App Store](https://apps.shopify.com/search?utf8=%E2%9C%93\&q=variants+options) o personalizar el código del tema para extraer las **propiedades de la línea de artículo** a fin de poder aceptar requisitos personalizados de los clientes.
{% endhint %}

### Agregar variantes a un producto <a href="#add-options-to-an-existing-product" id="add-options-to-an-existing-product"></a>

Puedes agregar opciones y valores de opción para generar nuevas variantes para el producto. Después de guardar las variantes, puedes agregarles precios.

<figure><img src="../../.gitbook/assets/9 (2).png" alt=""><figcaption></figcaption></figure>

#### Pasos

<details>

<summary>Desktop</summary>

1. Desde tu panel de control de Shopify, ve a [**Productos**](https://admin.shopify.com/products).
2. Haz clic en el producto que deseas editar.
3. En la sección **Variantes**, haz clic en **+ Agregar opciones, como talla o color**.
4. En el campo **Nombre de opción**, introduce un nombre para la opción; p. ej., Talla. El nombre de la opción se muestra a los clientes.
5. En la sección **Valores de opción**, introduce cada valor de opción, como Pequeña, Mediana o Grande. Los valores de opción se muestran a los clientes cuando seleccionan una variante.
6. Opcional: Para agregar otra opción a la variante, como Color o Material, haz clic en **+ Agregar otra opción**. Puedes tener hasta tres opciones para cada producto.
7. Haz clic en **Listo** y luego haz clic en **Guardar**.

</details>

<details>

<summary>Iphone</summary>

1. Desde la [app de Shopify](https://www.shopify.com/install/detect), ve a **Productos** > **Todos los productos**.
2. Toca el producto que deseas editar.
3. En la sección **Variantes**, toca **+ Agregar opciones, como color, talla, etc.**.
4. En el campo **Opción**, introduce un nombre para la opción; p. ej., Talla. El nombre de la opción se muestra a los clientes.
5. En la sección **Valores**, introduce cada valor de opción, como Pequeña, Mediana o Grande. Los valores de opción se muestran a los clientes cuando seleccionan una variante.
6. Opcional: Para agregar otra opción a la variante, como Color o Material, toca **+ Agregar otra opción**. Puedes tener hasta tres opciones para cada producto.
7. Toca **Guardar**.

</details>

<details>

<summary>Android</summary>

1. Desde la [app de Shopify](https://www.shopify.com/install/detect), ve a **Productos** > **Todos los productos**.
2. Toca el producto que deseas editar.
3. En la sección **Variantes**, toca **+ Agregar opciones, como color, talla, etc.**.
4. En el campo **Opción**, introduce un nombre para la opción; p. ej., Talla. El nombre de la opción se muestra a los clientes.
5. En la sección **Valores**, introduce cada valor de opción, como Pequeña, Mediana o Grande, en un campo independiente. Los valores de opción se muestran a los clientes cuando seleccionan una variante.
6. Opcional: Para agregar otra opción a la variante, como Color o Material, toca **+ Agregar otra opción**. Puedes tener hasta tres opciones para cada producto.
7. Toca **✓**.

</details>

### Agregar una variante con metacampos de categoría <a href="#add-variant-category-metafields" id="add-variant-category-metafields"></a>

Puedes agregar variantes si conectas una opción de la variante a un metacampo de categoría. Cuando las opciones de la variante están conectadas a metacampos, hace que los datos sean reutilizables en toda la tienda y las ediciones de contenido sean mucho más fáciles. Por ejemplo, si necesitas cambiar el nombre del color de **negro** a **grafito**, puedes editar la entrada desde la página **Contenido** > **Metaobjetos** en el panel de control y el cambio se actualizará donde sea que esté conectado el color.

Cuando agregas una variante, se muestra una lista de metacampos de categoría a los que puedes conectar dicha variante o puedes crear una opción personalizada.

<figure><img src="../../.gitbook/assets/10 (2).png" alt=""><figcaption></figcaption></figure>

#### Pasos

<details>

<summary>Desktop</summary>

1. Desde tu panel de control de Shopify, ve a [**Productos**](https://admin.shopify.com/products).
2. Haz clic en el producto que deseas editar.
3. En la sección **Variantes**, haz clic en **+ Agregar opciones, como talla o color**.
4. Si está disponible un metacampo de categoría para conectar, selecciónalo. Los valores de opción se completan automáticamente con las entradas que has agregado al metacampo de categoría. Puedes seleccionar más valores de opción o crear otros nuevos.
5. Opcional: Si deseas agregar valores de opción personalizados, haz clic en **Editar** y luego en **Agregar nueva entrada**. Llena los campos de la entrada y luego haz clic en **Guardar**.
6. Haz clic en **Guardar** para guardar el producto.

</details>

<details>

<summary>Iphone</summary>

1. Desde la [app de Shopify](https://www.shopify.com/install/detect), ve a **Productos** > **Todos los productos**.
2. Toca un producto.
3. En la sección **Variantes**, toca **+ Agregar opciones, como talla o color**.
4. Si está disponible un metacampo de categoría para conectar, luego toca para seleccionarlo. Los valores de opción se completan automáticamente con las entradas que has agregado al metacampo de categoría. Puedes seleccionar más valores de opción o crear otros nuevos.
5. Opcional: Si deseas agregar valores de opción personalizados, escribe la opción en el campo **Agregar valor**. Toca **+ Agregar {option name}**, completa los campos de entrada y luego toca **Guardar**.
6. Toca **Guardar** para guardar el producto.

</details>

<details>

<summary>Android</summary>

1. Desde la [app de Shopify](https://www.shopify.com/install/detect), ve a **Productos** > **Todos los productos**.
2. Toca un producto.
3. Si no tienes opciones de la variante, en la sección **Variantes**, toca **+ Agregar opciones, como tamaño o color**. Si las tienes, en la sección **Opciones**, toca **Editar** y luego **Agregar opción**.
4. Si está disponible un metacampo de categoría para conectar, toca para seleccionarlo. Los valores de opción se completan automáticamente con las entradas que agregaste al metacampo de categoría. Puedes seleccionar más valores de opción o crear nuevos si tocas **Agregar valor** y luego los valores que desees agregar.
5. Opcional: Si deseas agregar valores de opción personalizados, escribe la opción en el campo **Agregar valor**. Toca **+ Agregar {option name}**, completa los campos de entrada y luego toca **✓**.
6. Toca **✓** para guardar el producto.

</details>

### Editar opciones de la variante conectadas a un metacampo de categoría <a href="#part-0b7bde6c5f8ab51d" id="part-0b7bde6c5f8ab51d"></a>

Puedes agregar o editar opciones de la variante conectadas a un metacampo de categoría.

<figure><img src="../../.gitbook/assets/image (25).png" alt=""><figcaption></figcaption></figure>

#### Pasos

<details>

<summary>Desktop</summary>

1. Desde tu panel de control de Shopify, ve a **Productos**.
2. Haz clic en el producto con los valores de opción que desees editar o agregar.
3. Haz clic en la opción de la variante y luego en el campo del valor de opción.
4. Haz clic en la entrada que desees editar y luego en **Editar**.
5. Edita los campos según sea necesario.
6. Haz clic en **Guardar**.

</details>

<details>

<summary>Iphone</summary>

1. Desde la [app de Shopify](https://www.shopify.com/install/detect), ve a **Productos** > **Todos los productos**.
2. Toca el producto con los valores de opción que desees editar o agregar.
3. Para editar los valores de las opciones conectadas a un metacampo de categoría, en la sección **Opciones**, toca **Editar** y luego las opciones de la variante que desees editar o a las que desees agregar valores. Toca **Agregar valor** y luego **Ver todo**. Selecciona los valores adicionales. Toca **Guardar**.
4. Para agregar los valores de las opciones conectadas a un metacampo de categoría, en la sección **Opciones**, toca **Editar** y luego las opciones de la variante que desees editar o a las que desees agregar valores. Toca **Agregar valor** y luego **Ver todo**. Toca **+**. Completa los campos de la nueva entrada para el metacampo de categoría.
5. Toca **Guardar**.

</details>

<details>

<summary>Android</summary>

1. Desde la [app de Shopify](https://www.shopify.com/install/detect), ve a **Productos** > **Todos los productos**.
2. Toca el producto con los valores de opciones que desees editar o agregar.
3. Para editar los valores de las opciones conectadas a un metacampo de categoría, en la sección **Opciones**, toca **Editar** y luego las opciones de la variante que desees editar o a las que desees agregar valores. Toca **Agregar valor** y luego **Ver todo**. Selecciona los valores adicionales. Toca **Guardar**.
4. Para agregar los valores de las opciones conectadas a un metacampo de categoría, en la sección **Opciones**, toca **Editar** y luego las opciones de la variante que desees editar o a las que desees agregar valores. Toca **Agregar valor** y luego **Ver todo**. Toca **+**. Completa los campos de la nueva entrada para el metacampo de categoría.
5. Toca **✓**.

</details>

### Desconectar un metacampo de categoría de una variante

Puedes desconectar un metacampo de categoría de una variante.

#### Pasos

<details>

<summary>Desktop</summary>

1. Desde tu panel de control de Shopify, ve a [**Productos**](https://admin.shopify.com/products).
2. Haz clic en el producto que deseas editar.
3. En la sección **Variantes**, haz clic en **Editar** junto a la opción que deseas desconectar del metacampo de categoría.
4. Haz clic en el nombre del metacampo de categoría y luego en **Desconectar**. La opción se elimina de la sección **Variantes** y se coloca en la sección **Metacampos**.
5. Haz clic en **Guardar** para guardar el producto.

</details>

<details>

<summary>Iphone</summary>

1. Desde la [app de Shopify](https://www.shopify.com/install/detect), ve a **Productos** > **Todos los productos**.
2. Toca el producto que deseas editar.
3. En la sección **Opciones**, toca **Editar** y luego la opción que desees desconectar del metacampo de categoría.
4. Toca **Conectado al metacampo** y luego **Desconectar**.
5. Toca **Guardar** para guardar el producto.

</details>

<details>

<summary>Android</summary>

1. Desde la [app de Shopify](https://www.shopify.com/install/detect), ve a **Productos** > **Todos los productos**.
2. Toca el producto que deseas editar.
3. En la sección **Opciones**, toca **Editar** y luego la opción que desees desconectar del metacampo de categoría.
4. Toca **Conectado al metacampo** y luego **Desconectar**.
5. Toca **✓** para guardar el producto.

</details>

### Migrar las opciones de la variante a los metacampos de categoría

Si ya creaste un producto con opciones de la variante, puedes migrar los valores a los metacampos de categoría y generar rápidamente múltiples combinaciones nuevas de variantes. Si usas metacampos de categoría para crear las opciones de la variante, puedes modificar los nombres de dichas opciones en una sola ubicación y se cambiarán en todos los lugares donde esté conectado el metacampo de categoría.

Por ejemplo, si actualmente ofreces tres tallas (Pequeña, Mediana y Grande) y dos colores (Rojo y Azul), y deseas agregar un tercer color (Amarillo), este método creará los tres tamaños posibles de variantes amarillas a la vez.

Para conectar el metacampo de categoría a una opción existente, haz clic en el ícono de fuente dinámica:

<figure><img src="https://cdn.shopify.com/shopifycloud/help/assets/manual/themes/theme-editor/add-datasource-single-143dd94c642e48fd5dfea3a667159808c9dc8dc6ca9e344493b58405e117aacf.png" alt="Conectar ícono de fuente dinámica" height="125" width="125"><figcaption><p>Fuente dinámica</p></figcaption></figure>

#### Pasos

<details>

<summary>Desktop</summary>

1. Desde tu panel de control de Shopify, ve a **Productos**.
2. Haz clic en el producto con las opciones de la variante que desees migrar a los metacampos de categoría.
3. Opcional: Si el producto no tiene una **Categoría**, completa uno de los siguientes pasos:
   * Introduce la categoría del producto y luego selecciona el resultado más preciso de la lista de **Categorías de productos**.
   * Haz clic en cada nivel de las categorías y subcategorías para encontrar la categoría de tu producto.
   * Haz clic en **Sugerida** para aceptar la categoría sugerida.
4. Para conectar la opción de la variante a un metacampo de categoría, realiza cualquiera de las siguientes tareas:
   * Haz clic en una opción existente, en el ícono de fuente dinámica y luego en el metacampo de categoría que desees conectar.
   * Haz clic en **Agregar otra opción** y luego en el metacampo de categoría que desees conectar.
5. Haz clic en **Guardar**.

</details>

<details>

<summary>Iphone</summary>

1. Desde la [app de Shopify](https://www.shopify.com/install/detect), ve a **Productos** > **Todos los productos**.
2. Toca el producto con las opciones de la variante que desees migrar a los metacampos de categoría.
3. Opcional: Si el producto no tiene una **Categoría**, completa uno de los siguientes pasos:
   * Toca **Seleccionar categoría**, introduce la categoría del producto y luego selecciona el resultado más preciso de la lista **Categoría**.
   * Toca **Seleccionar categoría**, toca a través de cada nivel de las categorías y subcategorías para encontrar la categoría de producto más precisa y luego toca la categoría para seleccionarla.
4. En la sección **Opciones**, toca **Editar**.
5. Para conectar la opción de la variante a un metacampo de categoría, realiza cualquiera de las siguientes tareas:
   * Toca una opción existente, **No hay fuente conectada** y luego el metacampo de categoría que desees conectar.
   * Toca **Agregar opción** y luego el metacampo de categoría que desees conectar.
6. Se muestra un cuadro de diálogo con un mensaje que indica que se borrarán los valores existentes. Toca **Continuar**.
7. Toca **Guardar**.

</details>

<details>

<summary>Android</summary>

1. Desde la [app de Shopify](https://www.shopify.com/install/detect), ve a **Productos** > **Todos los productos**.
2. Toca el producto con las opciones de la variante que desees migrar a los metacampos de categoría.
3. Opcional: Si el producto no tiene una **Categoría**, completa uno de los siguientes pasos:
   * Toca **Seleccionar categoría**, introduce la categoría del producto y luego selecciona el resultado más preciso de la lista **Categoría**.
   * Toca **Seleccionar categoría**, toca a través de cada nivel de las categorías y subcategorías para encontrar la categoría de producto más precisa y luego toca la categoría para seleccionarla.
4. En la sección **Opciones**, toca **Editar**.
5. Para conectar la opción de la variante a un metacampo de categoría, realiza cualquiera de las siguientes tareas:
   * Toca una opción existente, **No hay fuente conectada** y luego el metacampo de categoría que desees conectar.
   * Toca **Agregar opción** y luego el metacampo de categoría que desees conectar.
6. Se muestra un cuadro de diálogo con un mensaje que indica que se borrarán los valores existentes. Toca **Continuar**.
7. Toca **✓**.

</details>

### Agregar valores a una opción actual

Si ya creaste un producto con opciones de la variante, puedes agregarle nuevos valores para generar rápidamente las diversas combinaciones nuevas de variantes.

Por ejemplo, si actualmente ofreces tres tallas (Pequeña, Mediana y Grande) y dos colores (Rojo y Azul), y deseas agregar un tercer color (Amarillo), este método creará los tres tamaños posibles de variantes amarillas a la vez.

<figure><img src="../../.gitbook/assets/11 (2).png" alt=""><figcaption></figcaption></figure>

#### Pasos

<details>

<summary>Desktop</summary>

1. Desde tu panel de control de Shopify, ve a [**Productos**](https://admin.shopify.com/products).
2. Haz clic en el producto que deseas editar.
3. En la sección **Variantes**, haz clic en **Editar** junto a la opción a la que deseas agregar un valor.
4. En el campo **Agregar otro valor**, introduce otro valor.
5. Haz clic en **Listo**.
6. Opcional: agrega una **imagen del producto** diferente para cada nueva variante. También puedes agregar precios, cantidades, SKU, códigos de barras, códigos SA, país o región de origen y sucursales para las nuevas variantes, o usar los valores predeterminados en función de los detalles del producto.
7. Haz clic en **Guardar**.

</details>

<details>

<summary>Iphone</summary>

1. Desde la [app de Shopify](https://www.shopify.com/install/detect), ve a **Productos** > **Todos los productos**.
2. Toca el producto que deseas editar.
3. En la sección **Opciones**, toca **Editar**.
4. En la opción a la que desees agregar valores, toca **Valores**.
5. En el campo **Valor**, introduce otro valor.
6. Toca **Guardar**.

También puedes agregar i**mágenes del producto**, precios, cantidades, SKU, códigos de barras, códigos SA, país o región de origen y sucursales para las nuevas variantes, o usar los valores predeterminados en función de los detalles del producto.

</details>

<details>

<summary>Android</summary>

1. Desde la [app de Shopify](https://www.shopify.com/install/detect), ve a **Productos** > **Todos los productos**.
2. Toca el producto que deseas editar.
3. En la sección **Opciones**, toca **Editar**.
4. En la opción a la que desees agregar valores, toca **Valores**.
5. En el campo **Valor**, introduce otro valor.
6. Toca **✓**.

También puedes agregar **imágenes del producto**, precios, cantidades, SKU, códigos de barras, códigos SA, país o región de origen y sucursales para las nuevas variantes, o usar los valores predeterminados en función de los detalles del producto.

</details>

### Agregar una variante manualmente

Puedes agregar variantes de una en una. Para poder guardar una nueva variante, al menos uno de sus valores de opción debe ser nuevo. No puedes guardar un duplicado exacto de otra variante que ya existe.

<figure><img src="../../.gitbook/assets/9 (3).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
Este método crea una sola variante. No crea todas las combinaciones posibles del nuevo valor con las otras opciones de la variante existentes. Para agregar múltiples combinaciones de variantes a la vez, **agrega un nuevo valor a una opción** o **duplica múltiples variantes con una acción masiva**.
{% endhint %}

#### Pasos

<details>

<summary>Desktop</summary>

1. Desde tu panel de control de Shopify, ve a [**Productos**](https://admin.shopify.com/products).
2. Haz clic en el producto que deseas editar.
3. En la sección de **Variantes**, haz clic en **Agregar variante**.
4. Introduce los valores de opción en los campos de opciones existentes.
5. Opcional: Agrega una **imagen del producto** diferente para cada nueva variante. También puedes agregar precios, cantidades, SKU, códigos de barras, códigos SA, país o región de origen y sucursales para las nuevas variantes, o usar los valores predeterminados en función de los detalles del producto. Si realizas cambios, haz clic en **Guardar**.
6. Haz clic en **Guardar**.

</details>

<details>

<summary>Iphone</summary>

1. Desde la [app de Shopify](https://www.shopify.com/install/detect), ve a **Productos** > **Todos los productos**.
2. Toca el producto que deseas editar.
3. En la sección **Variantes**, toca **+**.
4. Introduce los valores de opción en los campos de opciones existentes.
5. Opcional: Para agregar una **imagen del producto** a la nueva variante, haz clic en **+** y, a continuación, selecciona una imagen de variante. También puedes agregar precios, cantidades, SKU, códigos de barras, códigos SA, país o región de origen y sucursales para las nuevas variantes.
6. Toca **Guardar**.

</details>

<details>

<summary>Android</summary>

1. Desde la [app de Shopify](https://www.shopify.com/install/detect), ve a **Productos** > **Todos los productos**.
2. Toca el producto que deseas editar.
3. En la sección **Variantes**, toca **+**.
4. Introduce los valores de opción en los campos de opciones existentes.
5. Opcional: Para agregar una **imagen del producto** a la nueva variante, haz clic en **+** y, a continuación, selecciona una imagen de variante. También puedes agregar precios, cantidades, SKU, códigos de barras, códigos SA, país o región de origen y sucursales para las nuevas variantes.
6. Toca **✓**.

</details>

### Agregar una variante al duplicar una variante existente <a href="#agregar-una-variante-al-duplicar-una-variante-existente" id="agregar-una-variante-al-duplicar-una-variante-existente"></a>

Puedes duplicar una variante para ahorrar tiempo cuando agregues variantes similares, en lugar de introducir los mismos detalles. nuevamente La variante duplicada tiene los mismos detalles que la variante original.

Antes de poder guardar una variante duplicada, debes editar al menos uno de sus valores de opción. No puedes guardar un duplicado exacto de sí mismo u otra variante que ya existe. Solo puedes duplicar una variante en el panel de control de Shopify desde una computadora de escritorio o un dispositivo móvil.

{% hint style="info" %}
Este método crea una sola variante. No crea todas las combinaciones posibles del nuevo valor con las otras opciones de la variante existentes. Para agregar múltiples combinaciones de variantes a la vez, **agrega un nuevo valor a una opción** o **duplica múltiples variantes con una acción masiva**.
{% endhint %}

#### Pasos

1. Desde tu panel de control de Shopify, ve a [**Productos**](https://admin.shopify.com/products).
2. Haz clic en el producto que deseas editar.
3. En la sección **Variantes**, haz clic en la variante que desees duplicar y luego en **Duplicar**.
4. Edita un valor de opción para crear una variante única. Puedes agregar un nuevo valor de opción o agregar uno que ya esté en uso para las variantes de producto.
5. Opcional: agrega una **imagen del producto** diferente para cada nueva variante. También puedes agregar precios, cantidades, SKU, códigos de barras, códigos SA, país o región de origen y sucursales para las nuevas variantes, o usar los valores predeterminados en función de los detalles del producto.
6. Haz clic en **Guardar**.

### Duplicar múltiples variantes de forma masiva <a href="#duplicate-bulk" id="duplicate-bulk"></a>

Si necesitas crear una nueva variante con las mismas opciones que una variante que ya personalizaste, puedes usar una acción masiva para duplicar la variante existente y agregar una nueva opción.

Para utilizar una acción masiva para agregar nuevas variantes, debes seleccionar múltiples variantes similares, duplicar sus detalles y luego cambiar al menos un valor de opción.

Por ejemplo, puedes vender camisetas con dos opciones: Talla y Color. Las camisetas azules y rojas tienen existencias suficientes y cuestan lo mismo, pero todas las camisetas amarillas son de edición limitada, cuestan más y se almacenan en un depósito diferente. Si deseas introducir el verde como un nuevo color de edición limitada, duplicar las variantes de color amarillo te ahorrará tiempo a la hora de establecer cantidades, precios y sucursales para las variantes verdes.

Si ya existe una variante, duplicarla no creará una segunda copia. Por ejemplo, vendes camisetas amarillas en tallas pequeña, mediana y grande. Agregas manualmente una variante de camiseta verde en talla pequeña. Si luego duplicas la variante de color (amarillo) para crear camisetas verdes en todas las tallas disponibles, la duplicación solo creará camisetas verdes en tallas mediana y grande, ya que la camiseta verde en talla pequeña ya existe.

<figure><img src="../../.gitbook/assets/12 (3).png" alt=""><figcaption></figcaption></figure>

**Pasos**

1. Desde tu panel de control de Shopify, ve a [**Productos**](https://admin.shopify.com/products).
2. Haz clic en el producto que deseas editar.
3. En la sección **Variantes**, selecciona las variantes que desees duplicar. Las variantes que selecciones deben tener el mismo valor de opción que estás agregando y diferentes valores para todas las demás opciones, como camisetas verdes en tallas pequeña y mediana.
4. Haz clic en **...**.
5. En la sección **DUPLICAR VARIANTES**, haz clic en **...en otro** > Opción en función del conjunto de variantes que seleccionaste.
6. En el cuadro de diálogo **Crear variantes duplicadas**, introduce el valor de las nuevas variantes que deseas crear y selecciona la información que se copiará de las variantes existentes.
7. Haz clic en **Duplicar**.
