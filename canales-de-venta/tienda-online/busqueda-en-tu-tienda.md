# 💻 Búsqueda en tu tienda

## Descripción

La búsqueda de la tienda online es una herramienta completa y potente que permite a los clientes hacer búsquedas en todos los productos, artículos del blog y páginas de la tienda.

### Comportamiento de búsqueda <a href="#part-67b7e0642cf2b981" id="part-67b7e0642cf2b981"></a>

Shopify aplica una serie de comportamientos a los términos de búsqueda para aumentar la cantidad de resultados relevantes.

{% hint style="info" %}
La configuración regional principal de la tienda determinará qué comportamientos son compatibles.
{% endhint %}

#### Términos de búsqueda en singular y plural <a href="#singular-and-plural" id="singular-and-plural"></a>

La búsqueda de la tienda online intenta hacer coincidir los términos en ambas formas: singular y plural.

La búsqueda `puppies` coincide con resultados que contienen los términos "puppy" (cachorro) o "puppies" (cachorros).

Tratar términos singulares y plurales como equivalente es un ejemplo de lematización, cuando una palabra se traza en su lema común (raiz). La lematización de Shopify también tiene en cuenta la raíz común de diferentes palabras.

Buscar `body:leggings` coincide con los resultados que contengan "leg" or "leggings".

Si deseas buscar una palabra en función de la coincidencia de patrones parciales, usa buscar prefijo.

#### Tolerancia de errores ortográficos <a href="#typo-tolerance" id="typo-tolerance"></a>

La búsqueda en la tienda online incluye tolerancia de errores ortográficos, que encuentra concordancias correctas para términos de búsqueda que contienen errores ortográficos.

Los resultados de búsqueda incluyen concordancias que difieren del término de búsqueda por 1 letra o que tienen 2 letras en el orden diferente. Se deben introducir las primeras 4 letras de un término de búsqueda correctamente para que pueda aplicarse la tolerancia a errores ortográficos.

Por ejemplo, en la búsqueda de `chocollate`, se mostrarán los resultados que contienen `chocolate` o `chocolates` en el título o en la descripción.

La tolerancia de errores ortográficos no se aplica cuando las búsquedas utilizan la **sintaxis de búsqueda** en la consulta.

La tolerancia de errores ortográficos no se aplica a todos los campos al crear resultados de búsqueda. Por ejemplo, `chocollate` no coincidiría con ninguna etiqueta de producto o de artículo del blog con el texto `chocolate`. Los siguientes campos de recursos admiten tolerancia a errores ortográficos:

| Tipo de recurso   | Campos admitidos                                                                    |
| ----------------- | ----------------------------------------------------------------------------------- |
| Productos         | <ul><li>título</li><li>product_type</li><li>variants.title</li><li>vendor</li></ul> |
| Páginas           | <ul><li>autor</li><li>título</li></ul>                                              |
| Entradas del blog | <ul><li>autor</li><li>título</li></ul>                                              |

### Sintaxis de búsqueda <a href="#search-syntax" id="search-syntax"></a>

La sintaxis de búsqueda determina cómo se tratan los términos de búsqueda cuando Shopify busca resultados.

#### Usar operadores AND, OR y NOT <a href="#and-or-not" id="and-or-not"></a>

**AND**

La búsqueda de resultados con el operador `AND` entre los términos de búsqueda, devuelve resultados cuando todos los términos están en el resultado.

De forma predeterminada, todos los términos de búsqueda se trata como si tuviera `AND` entre ellos. Buscar `artichoke hearts` (corazones de alcachofa) o `artichoke AND hearts` (corazones Y alcachofas) devolverá resultados que contienen ambos términos, "corazones" y "alcachofa". No hace falta operadores de unión.

**OR**

Buscar resultados con el operador `OR` entre términos de búsqueda devuelve resultados cuando cualquier término de búsqueda es un resultado.

Buscar `artichoke OR hearts` (corazones O alcachofa) devuelve resultados que contienen al menos uno de los dos términos, es decir, "corazones" o "alcachofa".

**NOT**

Se pueden buscar resultados que no contengan algún término colocando un signo menos como prefijo (`-`).

Buscar `artichoke -heart` (corazones -alcachofa) devuelve resultados que coinciden con "alcachofa", pero no con "corazón".

#### Búsqueda de prefijos <a href="#prefix-search" id="prefix-search"></a>

La búsqueda de prefijos mostrará resultados donde el término de búsqueda coincida con el comienzo de otros términos en los resultados. La búsqueda de prefijos se realiza automáticamente en todas las búsquedas.

Buscar `artich` (alcach) coincide con términos que comienzan con "alcach", como "alcachofa". Esto también funciona en el último término de una búsqueda. Buscar `artichoke hea` (corazón de alcach) coincide con los términos que comienzan con "corazón de alcach".

#### Búsqueda de frases <a href="#phrase-search" id="phrase-search"></a>

Colocar un término de búsqueda entre comillas dobles (`""`) busca esa palabra o frase exacta en uno de los campos de búsqueda.

Buscar `"artichoke hearts"` (corazones de alcachofa) mostrará un producto con el título "Can of artichoke hearts" (corazones de alcachofa en lata), pero no un producto con el título "Canned hearts of artichoke" (corazones de alcachofa enlatados).

#### Buscar campos específicos <a href="#searching-specific-fields" id="searching-specific-fields"></a>

Agrega un nombre de campo con dos puntos a tu término de búsqueda para limitar la búsqueda de ese término al campo especificado.

Por ejemplo, buscar `title:artichoke` (título:alcachofa) busca títulos que incluyan el término "alcachofa".

La búsqueda de una palabra mal escrita no funcionará cuando se buscan campos específicos, ya que la búsqueda solo toma en cuenta una coincidencia exacta. Por ejemplo, buscar `title:artichoqe` (título:alcachosa) no arroja ningún resultado.

Dependiendo del recurso que busques (producto, página, artículo del blog), los resultados se pueden basar en diferentes propiedades de búsqueda.

| Recurso           | Propiedades de búsqueda                                                                                                                                            |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Productos         | <ul><li>mensaje</li><li>product_type</li><li>etiqueta</li><li>título</li><li>variants.barcode</li><li>variants.sku</li><li>variants.title</li><li>vendor</li></ul> |
| Páginas           | <ul><li>autor</li><li>mensaje</li><li>título</li></ul>                                                                                                             |
| Entradas del blog | <ul><li>autor</li><li>mensaje</li><li>etiqueta</li><li>título</li></ul>                                                                                            |

### Hacer que los productos, las páginas y los artículos del blog se puedan buscar <a href="#searching-for-products-pages-articles" id="searching-for-products-pages-articles"></a>

Los productos, las páginas y los artículos del blog deben publicarse en la tienda online para que se muestren en los resultados de búsqueda. Además, no se pueden buscar los tipos de recursos que estén [ocultos en los motores de búsqueda](https://help.shopify.com/es/manual/online-store/storefront-search#search-hide-resources).

Para hacer que los productos, las páginas y las publicaciones del blog sean visibles en tu tienda online, establece las siguientes configuraciones:

| Tipo de recurso      | Configuración de visibilidad                        |
| -------------------- | --------------------------------------------------- |
| Producto             | Publica tu producto en el canal de la tienda online |
| Página               | Publica la pagina                                   |
| publicación del blog | Configurar el artículo del blog como visible.       |

### Oculta productos, páginas y publicaciones del blog en los motores de búsqueda y mapas de sitio <a href="#search-hide-resources" id="search-hide-resources"></a>

Puedes ocultar las páginas de productos, los artículos del blog u otras páginas específicas para que no se muestren en los motores de búsqueda con los siguientes métodos:

* Agregar un metacampo personalizado desde el panel de control
* Agregar metadatos de clientes mediante la API
* Edita el código de tu tema

{% hint style="warning" %}
Agregar el metacampo `seo.hidden` oculta el producto, la página o el artículo del blog de los mapas del sitio, los motores de búsqueda y la búsqueda de tu tienda online.
{% endhint %}

#### Agregar un metacampo personalizado en el panel de control de Shopify <a href="#seo-hidden-metafield" id="seo-hidden-metafield"></a>

Puedes agregar un metacampo personalizado a un producto, una página o un artículo del blog en el panel de control de Shopify y establecer el valor en `1` para ocultar el producto, la página o el artículo del blog de las búsquedas y los mapas del sitio.

**Pasos**

1. Ve a **Configuración** > **Datos personalizados**.
2. En **Metacampos**, selecciona el tipo de página elegible (producto, página o artículo del blog) que desees ocultar.
3. Toca o haz clic en **Agregar definición**.
4. Establece los siguientes campos:
   * Establece **Nombre** como SEO Hidden.
   * Establece **Espacio de nombres y clave** como seo.hidden.
5. Toca o haz clic en **Seleccionar tipo** y selecciona **Entero**. Asegúrate de que se haya seleccionado **Un valor**.
6. Navega hasta el producto, la página o el artículo del blog que desees ocultar de los motores de búsqueda.
7. Establece el valor del metacampo SEO Hidden como 1.

Para hacer que el producto, la página o el artículo del blog sean visibles para las búsquedas, elimina el valor de metacampo SEO Hidden.

### Personalizar la búsqueda <a href="#customizing-your-search" id="customizing-your-search"></a>

Puedes personalizar los resultados de búsqueda con la [aplicación Search & Discovery](https://help.shopify.com/es/manual/online-store/search-and-discovery) de Shopify. La aplicación ofrece una serie de funciones y configuraciones que cambian el comportamiento de la búsqueda de la tienda online.

Para personalizaciones más avanzadas, puedes editar el código del tema para cambiar la forma en que se solicitan los resultados de búsqueda.&#x20;
