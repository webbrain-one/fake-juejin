# Proyecto Frontend Simple

## Introducción
Este proyecto es una recreación de la página de inicio de la versión web de Juejin, realizada como proyecto final del cuarto campamento de entrenamiento de ByteDance. Se utilizó el framework `flask` de `python` para el backend, y principalmente el trío fundamental del frontend `HTML, CSS, JavaScript` para implementar aproximadamente el diseño web de Juejin.

El proyecto busca reproducir la apariencia, las funciones principales y los detalles de la página de inicio de Juejin, tales como los efectos de los componentes al pasar el ratón (hover), la carga infinita al deslizar la lista de artículos, el resaltado de sintaxis de código al abrir un artículo, y el cambio del índice del artículo al hacer scroll (no implementado).

**tips：** ``(El proyecto es bastante primitivo (no sigue estándares modernos / es antiguo) y la construcción del mismo es algo irracional; en el futuro, si hay tiempo, se realizará una reestructuración completa utilizando frameworks o herramientas más eficientes).``

## Arquitectura del Software

El siguiente árbol de directorios omite algunas librerías de construcción de proyectos python, archivos de imagen, archivos de recursos y archivos de configuración, dejando solo la arquitectura principal:

```
juejin:.
│  app.py
│  README.md
│  tree.txt
│  掘金文章路径.md
│  需求分析及分工.md
│  
├─apps
│  ├─data_reduction
│  │      整理文章和用户信息.py
│  │      
│  ├─page_jump
│  │      article.py
│  │      home_ai.py
│  │      home_android.py
│  │      home_article.py
│  │      home_backend.py
│  │      home_career.py
│  │      home_following.py
│  │      home_freebie.py
│  │      home_frontend.py
│  │      home_ios.py
│  │      home_recommended.py
│  │      
│  └─python_spider
│          article_get_TEMP.py
│          爬取文章.py
│          爬取文章和用户信息_fail.py
│          
├─static
│  ├─articles_file
│  ├─function
│  │  ├─article_list
│  │      article_list.js
│  │      article_list_ai.js
│  │      article_list_android.js
│  │      article_list_article.js
│  │      article_list_backend.js
│  │      article_list_career.js
│  │      article_list_following.js
│  │      article_list_freebie.js
│  │      article_list_frontend.js
│  │      article_list_ios.js
│  │      article_list_little.js
│  │      
│  │  ├─article_toc
│  │      article_toc.js
│  │      
│  │  ├─aside
│  │      aside.js
│  │      
│  │  ├─getTime
│  │      time.js
│  │      
│  │  ├─global_box
│  │      global_box.js
│  │      
│  │  └─header
│  │          header.js
│  │          header_article.js
│  │          
│  ├─js_package
│  │      highlight.min.js
│  │      jquery-1.8.3.min.js
│  │      jquery-ui-1.9.1.custom.min.js
│  │      jquery.min.js
│  │      jquery.tocify.min.js
│  │      marked.min.js
│  │      
│  ├─need_image
│  ├─resource
│  │  │  temp.txt
│  │  │  
│  │  ├─json
│  │  ├─响应返回的json数据
│  │  └─演示图片
│  └─style
│      ├─article
│      │      article.css
│      │      juejin_style.css
│      │      
│      ├─article_list
│      │      article_list.css
│      │      article_list_little.css
│      │      
│      ├─article_list_temp
│      │      文章列表加载时的格式.html
│      │      
│      ├─article_navigate
│      │      article_navigate.css
│      │      
│      ├─aside
│      │      aside.css
│      │      
│      ├─global_box
│      │      global_box.css
│      │      
│      ├─header
│      │      header.css
│      │      
│      ├─highlight
│      │     
│      │      
│      ├─infinite_scroll_temp
│      │      temp.css
│      │      temp.html
│      │      temp.js
│      │      
│      ├─main_style
│      │      main.css
│      │      
│      └─tocify
│              bootstrap.min.css
│              jquery.tocify.css
│              
└─templates
        article.html
        base.html
        home.html
        home_ai.html
        home_android.html
        home_article.html
        home_backend.html
        home_career.html
        home_following.html
        home_freebie.html
        home_frontend.html
        home_ios.html
        
```
- **En la raíz del proyecto**: `app.py` es el archivo de entrada. Si el paquete flask ya está configurado, puede ejecutarse directamente para ver el resultado. Los demás son archivos markdown.
- **Carpeta templates**: Contiene los archivos de plantilla (HTML). En flask, se puede llamar a `render_template()` para responder al cliente con el archivo de plantilla. Las plantillas de flask dependen del sistema de plantillas jinja2; por defecto, flask busca en la carpeta `templates`, aunque se puede personalizar.
	- En este proyecto, hay una plantilla base `base.html`. Las plantillas `home.html` y `article.html` utilizan la sintaxis de herencia de flask para añadir estructura. `home.html` es la plantilla de la página de inicio y `article.html` es la de detalle del artículo. Otros archivos como `home_article.html` heredan de `home.html` para definir la funcionalidad de devolver listas de artículos según la categoría (en combinación con diferentes archivos js).
- **Carpeta static**: Contiene: archivos markdown de artículos recolectados (`articles_file`), iconos necesarios (`need_image`), librerías js (`js_package`), archivos js de funcionalidad (`function`), archivos json con información de artículos y usuarios y otros recursos (`resource`), y archivos de estilo (`style`).
  - `Carpeta style`: Contiene archivos css y css de plugins.
    - `article`: Estilos de la página de artículo y estilos de markdown (estilo oficial de Juejin).
    - `article_list`: Estilos de la lista de artículos (lista principal y lista de recomendaciones al final de un artículo).
    - `article_navigate`: Estilos de la barra de navegación de categorías.
    - `aside`: Estilos del componente de la barra lateral de la página de inicio.
    - `global_box`: Estilos del botón en la parte inferior derecha de la página.
    - `main_style`: Archivos de estilo de inicialización para todas las interfaces.
    - `header`: Estilos de la barra de navegación superior.
    - `highlight`: Archivos de estilo disponibles proporcionados por el plugin de resaltado de código.
  - `Carpeta function`: Sigue la misma regla de nomenclatura que la carpeta style; los nombres de las carpetas coinciden con sus funciones.
- `Carpeta apps`: Contiene los archivos de rutas de flask y archivos py para organizar y recolectar datos. Omitiendo detalles de configuración de python:
  - `data_reduction`: Archivos py que organizan los datos json recolectados y los escriben en un nuevo archivo json.
  - `page_jump`: Archivos py para el redireccionamiento de rutas de flask.
  - `python_spider`: Archivos del crawler (spider).

## Capturas de pantalla de las funciones del proyecto:
- **Efecto de la barra de navegación principal (header):**

![bandicam 2022-08-25 10-28-25-054 00_00_12-00_00_25~1.gif](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/d3aa2551522b4d819110dbb827ff66ff~tplv-k3u1fbpfcp-watermark.image?)

- **Estilo de la barra lateral (aside):**

![bandicam 2022-08-25 11-20-38-414 00_00_00-00_00_30.gif](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/2ad819d4e62245c88f285b6faa00b593~tplv-k3u1fbpfcp-watermark.image?)

- **Botón de volver arriba en un clic**

![bandicam 2022-08-25 10-28-25-054 00_01_16-00_01_25.gif](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/2c5eadc9c146402aa5e7d48e004570c4~tplv-k3u1fbpfcp-watermark.image?)

- **Desplazamiento infinito de la lista de artículos**

![bandicam 2022-08-25 10-28-25-054 00_01_05-00_01_19~1.gif](https://p6-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/3f7e321f95464951ba799c99d0b948f8~tplv-k3u1fbpfcp-watermark.image?)
- **Cambio de la lista de artículos al hacer clic en la navegación de categorías:**

![bandicam 2022-08-25 10-28-25-054 00_00_31-00_00_51.gif](https://p6-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/1ee1992490c54afa80ac8d9a57873875~tplv-k3u1fbpfcp-watermark.image?)

- **Acceso a la página de detalle del artículo:**

![bandicam 2022-08-26 13-22-39-651 00_00_06-00_00_19.gif](https://p1-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/c636f6509cb24422879a3e267f95f298~tplv-k3u1fbpfcp-watermark.image?)

- **Contenido del artículo:**

![bandicam 2022-08-26 13-19-38-951 00_00_19-00_00_30.gif](https://p1-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/4114689ac6674f7ea49c90c6981c794d~tplv-k3u1fbpfcp-watermark.image?)

- **Botón de volver arriba en la página del artículo:**

![bandicam 2022-08-26 15-35-37-194 00_00_00-00_00_30.gif](https://p9-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/1476dfb1504741179abbc0400e5dee5e~tplv-k3u1fbpfcp-watermark.image?)

- **Recomendaciones relacionadas al final de la página del artículo:**

De hecho, los datos son los mismos que los de la lista de artículos de la página de inicio.   

![bandicam 2022-08-26 13-34-30-031 00_00_06-00_00_13.gif](https://p1-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/b0cf7700e3664cba9cbcf45e4a836a29~tplv-k3u1fbpfcp-watermark.image?)

- **Navegación desde la lista de recomendaciones:**

![bandicam 2022-08-26 13-34-51-299 00_00_03-00_00_20.gif](https://p1-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/df5fa2cec58141899a890cc053a9a210~tplv-k3u1fbpfcp-watermark.image?)
</br>
## Implementación del Proyecto:
Solo se enumeran algunas partes:
### Interfaz Frontend: HTML y CSS:
Dado que este proyecto es una imitación de Juejin, se intentó que la UI fuera lo más cercana posible. Por limitaciones de capacidad, tiempo y el principio de no reinventar la rueda, la estructura HTML y los estilos CSS estáticos son idénticos a los del sitio oficial de Juejin. Sin embargo, para implementar efectos dinámicos fue necesaria la adición de JS.

### Interfaz Frontend: JS
#### Estilos dinámicos de la barra lateral (aside):
Quienes hayan usado el sitio oficial de Juejin notarán que, cuando el scroll llega al punto donde la barra lateral desaparece, el banner publicitario reaparece y se queda fijo en la parte superior derecha de la página. Al analizar el HTML oficial, se descubre que esto no se logra cambiando el posicionamiento del componente, sino ajustando la **opacity** (opacidad).

```js
$(window).scroll((e) => {
    // Calcular la distancia del scroll desde la parte superior
    let scrollTop = $(document).scrollTop();
    let temp = document.querySelector(".sidebar-block.sticky-block")
    if(scrollTop>1200){
        temp.style.opacity = "1";
        let img = temp.querySelectorAll(".sticky-banner .banner-image")
        img[0].height = "200";
        img[1].height = "200";
    }else{
        temp.style.opacity = "0";
        let img = temp.querySelectorAll(".sticky-banner .banner-image")
        img[0].height = "0";
        img[1].height = "0";
    }
})
```
Cuando se hace scroll hasta una posición específica (por ejemplo, cuando la posición es mayor a cierta longitud), se establece la propiedad `opacity` del componente en 1; en cualquier otro caso, se vuelve a establecer en 0.

El botón de volver arriba en la esquina inferior derecha funciona bajo el mismo principio de ocultar y mostrar.

#### Botón de volver arriba:
Al hacer clic en el botón de volver arriba, la página regresa al inicio. El código es sencillo:

```
document.querySelector(".btn1.to-top-btn").addEventListener('click', (e)=>{
    document.documentElement.scrollTop = 0;
})
```

La propiedad `documentElement` devuelve el elemento raíz del documento. En un documento HTML, este es el elemento `<html>`. Al establecer `scrollTop` de todo el objeto del documento en 0, se regresa inmediatamente a la parte superior de la web.

#### Desplazamiento infinito de artículos:

**tips：** En el código, `article_html` es una cadena de texto con el HTML del componente de bloque de artículo, la cual se ha omitido aquí:

```js
let requestFlag = false;
let sum = 0;

$(function(){
    rendering(17);
})

// Cargar lista de artículos
function rendering(size){
    for (let i = sum; i < sum+size; i++) {
        let article_div = $(article_html)[0];
        read(i, article_div);
        $('.entry-list')[0].appendChild(article_div);
    }
    sum+=size;
}

// Leer y escribir información de datos json
function read(i, div1){
   $.getJSON("../../static/resource/json/all_article_info.json", function (data){
        let temp = Object.values(data);
        let lens = temp.length;
        let temp_book = temp[i%lens];
        let article_id = temp_book["article_id"];
        let user_id = temp_book["user_id"];
        let cover_image = temp_book["cover_image"];
        let time_count = temp_book["collect_count"];
        let time = (new Date().getTime()) - (1000 * 60 * 60 * 24 * Number(time_count));
        let article_title = div1.querySelector('.article_title');
        let article_abs = div1.querySelector('.abstract div');
        article_title.innerHTML = temp_book["title"];
        article_title.title = temp_book["title"];
        article_abs.innerHTML = temp_book["brief_content"];
        article_abs.title = temp_book["brief_content"];
        div1.querySelector('.date').innerHTML = getDistanceDay(time);
        div1.querySelector('.view span').innerHTML = temp_book["view_count"];
        div1.querySelector('.like span').innerHTML = temp_book["digg_count"];
        div1.querySelector('.comment span').innerHTML = temp_book["comment_count"];
        div1.querySelector('.tag_list .tag1').innerHTML = temp_book["category_name"];
        div1.addEventListener('click', function (){window.open('/'+article_id, '_blank')});
        if(cover_image!==''){
           let img_html = "<img alt="" class="lazy thumb" loading="lazy">";
           let img = $(img_html)[0];
           img.alt = temp_book["title"];
           img.src = cover_image;
           div1.querySelector('.content-wrapper').appendChild(img);
        }

       // Obtener información de cuenta del autor del artículo
       $.getJSON("../../static/resource/json/all_user_info.json", function (data){
            let temp_id = data[user_id];
            div1.querySelector('.popover-box.user-popover').appendChild(document.createTextNode(temp_id["name"]));
       })
   });
}

// Añadir evento listener al scroll de la ventana
$(window).scroll((e) => {
    // Calcular la distancia del scroll respecto al fondo
    let navHeight = 178;
    let scrollHeight = $(".entry-list").outerHeight();
    let windowHeight = $(window).height();
    let scrollTop = $(document).scrollTop();
    let scrollBottom = scrollHeight - scrollTop - windowHeight + navHeight;
    // console.log(scrollBottom);
    if(scrollBottom < 100 && !requestFlag){
      request();
    }
})

// Función de petición
function request(){
    requestFlag = true;
    setTimeout(() => {
      requestFlag = false;
      rendering(7);
    }, 500);
}
```

El código incluye principalmente tres funciones: `request`, `read` y `rendering`.

- La función `request` se encarga de llamar repetidamente a la función `rendering` en intervalos de tiempo fijos.

- La función `read` abre el archivo json e inserta la información en el código HTML según sea necesario. El índice del dato json a insertar depende del parámetro pasado por `rendering`.

- El parámetro de la función `rendering` indica cuántos componentes de archivo deben renderizarse. Inicializa el string HTML (`$(article_html)[0]`) y luego llama a la función `read`, pasando el índice del componente y el objeto DOM del bloque de artículo inicializado. La función `read` abre el archivo json e inserta el i-ésimo dato en el objeto DOM.

- Para verificar si se debe renderizar el siguiente lote de artículos, se añade un listener a la ventana. Cuando el scroll está a una cierta distancia del final, se llama a la función `request`. La fórmula para calcular la distancia del scroll al fondo de la ventana es: `scrollHeight - scrollTop - windowHeight + navHeight`, lo que significa: longitud total del componente de lista de artículos - distancia del scroll al tope - tamaño de la ventana (longitud del scroll) + altura de la barra de navegación de artículos. Se suma la altura de la barra de navegación porque los componentes de artículos no comienzan exactamente en el tope de la ventana; de lo contrario, habría un desfase y se cargarían los artículos prematuramente.

- El código para insertar datos en el componente de artículo es:

```js
div1.querySelector('.view span').innerHTML = temp_book["view_count"];
```
Aquí, `temp_book` es el diccionario formado tras parsear el archivo json, y `temp_book["view_count"]` obtiene el número de vistas mediante la clave `view_count`. Los datos del archivo json provienen de la página de inicio de Juejin (recolectados) y ya han sido organizados.

- Sobre la función **getDistanceDay()** que aparece en el código:

```js
let time_count = temp_book["collect_count"];
let time = (new Date().getTime()) - (1000 * 60 * 60 * 24 * Number(time_count));
div1.querySelector('.date').innerHTML = getDistanceDay(time);
```
En el fragmento anterior no se detalla **getDistanceDay()**, pero esta función convierte la fecha de publicación del artículo en formatos como *hace unos días, hace unos meses, hace unos años*.

#### Conversión de archivos markdown a HTML:
Para convertir archivos markdown a HTML se utilizó el plugin **marked**, y para el resaltado de sintaxis el plugin **highlight**.

En realidad, el sitio oficial de Juejin utiliza el parser de markdown [**marked**](https://github.com/bytedance/bytemd.git) y la [**interfaz de renderizado de estilo de artículos de Juejin**](https://github.com/bytedance/bytemd/tree/main/packages/plugin-frontmatter). Debido a que mi tiempo de contacto con el frontend fue muy corto (comencé en agosto) y no sabía usar componentes de Vue, y dado que ambos plugins se inicializan usando Vue, no se implementó el estilo exacto de la página de artículos de Juejin.

La forma de iniciar el plugin marked es sencilla:

```js
var rendererMD = new marked.Renderer();
marked.setOptions({
    renderer: rendererMD,
    gfm: true,
    tables: true,
    breaks: false,
    pedantic: false,
    sanitize: false,
    smartLists: true,
    smartypants: false
});
marked.setOptions({
    highlight: function (code) {
        return hljs.highlightAuto(code).value;
    }
});

function loadMD() {
    var response;
    response = new XMLHttpRequest();
    response.open("GET", "{{ url_for('static', filename='articles_file/'+article_inf['article_id']+'.md') }}", true);
    response.send();
    response.onreadystatechange=function() {
        if (response.readyState===4 && response.status===200) {
            $('.markdown-body').append(marked(response.responseText));
        }
    };
}
loadMD();
// $('code').each((e)=>{
//    let code = $(this).text();
//    let highCode = hljs.highlightAuto(code).value;
//    $(this).html(highCode);
// });
```
Tras inicializar marked, los parámetros del primer `setOptions` se explican así:
- **gfm**: Valor booleano, por defecto `true`. Permite el estándar de `markdown` de GitHub.

- **tables**: Valor booleano, por defecto `true`. Permite la sintaxis de tablas. Requiere que `gfm` sea `true`.

- **breaks**: Valor booleano, por defecto `false`. Permite saltos de línea por retorno de carro. Requiere que `gfm` sea `true`.

- **pedantic**: Valor booleano, por defecto `false`. Intenta ser compatible con las partes oscuras de `markdown.pl`. No corrige comportamientos erróneos del modelo original.

- **sanitize**: Valor booleano, por defecto `false`. Filtra (limpia) la salida, ignorando cualquier código HTML (etiquetas) ya ingresado. **smartLists**: Valor booleano, por defecto `false`. Utiliza listas más modernas que el `markdown` nativo. Las listas antiguas podrían filtrarse como contenido `pedantic`.

- **smartypants**: Valor booleano, por defecto `false`. Utiliza puntuación más moderna, como añadir guiones en la sintaxis de citas.

El segundo `setOptions` sirve para configurar el resaltado de código, para lo cual es necesario descargar el plugin **highlight** (se puede buscar en Google para ir al sitio oficial).

La función **loadMD** se encarga de solicitar el archivo md utilizando AJAX.

### ¡¡¡ATENCIÓN!!!
Los datos de artículos y usuarios en este proyecto no fueron recolectados masivamente, sino copiados manualmente, debido a que:
- Durante el proceso de crawling, descubrí que los datos recolectados eran siempre los mismos 20, sin importar cuánto aumentara el parámetro **cursor** (en el cuerpo de la petición del programa crawler). Por lo tanto, al final tuve que copiar los datos manualmente.

Mis habilidades técnicas son limitadas y no pude encontrar una solución; lo resolveré y completaré una vez que aprenda los conocimientos relacionados.

## Instrucciones de Uso
- Este proyecto utiliza el entorno PyCharm.
- Ejecutar con un compilador de Python, descargando el paquete flask localmente.
- Si usa PyCharm, seleccione un proyecto de Flask; esto configurará automáticamente el entorno del proyecto, la disposición de archivos y descargará las dependencias necesarias.
- Si usa otro entorno, busque en internet cómo ejecutar proyectos de flask, ya que no se detalla aquí.
- El punto de entrada del proyecto es el archivo `app.py`.
