******

### Historial de versiones

******

## v3.5.2

###### 2026/12/03

* `Corrección` Cuando la apariencia del plugin no coincidía con la del sistema (por ejemplo, un sistema claro con el plugin siguiendo un AutoJs6 oscuro), un arranque en frío mostraba primero el modo y el idioma del sistema y luego saltaba a los del plugin. Ahora el plugin recuerda el último idioma, modo y color de tema de AutoJs6, así que la primera pantalla de un arranque en frío ya los usa; en Android 12 y posteriores además comunica su apariencia al sistema, así que desde el segundo inicio después de instalarlo la pantalla de inicio también la usa desde el principio (en Android 11 y anteriores la pantalla de inicio sigue al sistema)
* `Corrección` Los botones Deshacer de la barra que aparece tras eliminar imágenes y del editor usaban un término de revocación (de cancelación de descarga en árabe) en las interfaces en francés, español, ruso y árabe
* `Mejora` Se reemplazaron los enlaces a autojs6.com por sus direcciones en GitHub (el dominio caduca en marzo de 2027)

## v3.5.1

###### 2026/11/20

* `Mejora` La página Historial de versiones se expande y contrae por versión: una versión contraída muestra su fecha y el número de entradas por categoría, una expandida nombra cada categoría una sola vez; todas las versiones se pueden expandir o contraer a la vez y la más reciente se abre expandida
* `Mejora` La página Historial de versiones tiene el título "Historial de versiones" y el nombre del plugin como subtítulo; "Historial de versiones" en los menús del visor y del editor abre esta página (antes mostraba el texto sin formato en un diálogo)
* `Mejora` Se reescribieron las instrucciones del Centro de plugins en cinco partes: primeros pasos, funciones principales, uso en scripts, requisitos y preguntas frecuentes

## v3.5.0

###### 2026/11/17

* `Aviso` Con salida PNG, gallery.convert en los scripts ahora escribe un PNG comprimido con pérdida cuando se indica quality (antes quality se ignoraba y el PNG era siempre sin pérdida); omita quality o póngalo en 100 para obtener un PNG sin pérdida
* `Función` Compresión PNG con pérdida: cuando el formato es PNG, el convertidor, la conversión por lotes y el diálogo de guardado del editor ofrecen un interruptor "Compresión con pérdida" (desactivado por defecto); al activarlo se puede usar el control de calidad y se admiten ligeras diferencias de color a cambio de un archivo más pequeño. La diferencia está acotada (como máximo 1 nivel por canal de color con calidad 90 o superior), la transparencia no cambia y la imagen no se reduce a 256 colores
* `Función` Un PNG comprimido con pérdida puede usar "Tamaño de archivo objetivo", que elige la calidad más alta que no supera el objetivo
* `Mejora` gallery.convert en los scripts acepta targetBytes para la salida PNG (AutoJs6 6.8.1 o posterior cuando las opciones indican format "png"); con quality indicado y PNG como formato de guardado, gallery.edit abre el diálogo de guardado con "Compresión con pérdida" activado

## v3.4.4

###### 2026/11/16

* `Corrección` Los ajustes de apariencia indicaban que AutoJs6 no estaba disponible aunque estuviera instalado y habilitado, lo que impedía seguir su idioma, modo nocturno y color del tema

## v3.4.3

###### 2026/11/07

* `Corrección` En el administrador de archivos de AutoJs6, las opciones "Ver como álbum" y "Convertir imágenes" de este plugin ya no aparecen en inglés en los demás idiomas de la interfaz

## v3.4.2

###### 2026/11/07

* `Mejora` El administrador de archivos de AutoJs6 agrupa las opciones de menú de este plugin en el submenú "3-Maple Image", con el mismo nombre que en el Centro de plugins (requiere AutoJs6 6.8.1 o posterior)

## v3.4.1

###### 2026/11/04

* `Corrección` Orden incorrecto de 3-Maple Image y los nombres de archivo en los títulos de la interfaz árabe
* `Mejora` Las entradas del historial de versiones admiten el foco del teclado y los lectores de pantalla leen cada versión completa

## v3.4.0

###### 2026/10/15

* `Aviso` El objeto de script de AutoJs6 gallery requiere AutoJs6 6.8.0 (compilación 5439) o posterior; ver, editar y convertir desde el administrador de archivos siguen requiriendo solo la compilación 5352
* `Aviso` Con gallery, un script solo trata archivos a los que él mismo puede acceder: AutoJs6 abre las imágenes y se las entrega al plugin, AutoJs6 escribe los resultados y una selección solo devuelve imágenes que el script puede leer
* `Función` Seleccionar imágenes desde scripts: los scripts de AutoJs6 pueden llamar a gallery.pick para abrir el selector de 3-Maple Image y dejarle elegir una o varias imágenes (el script puede limitar la cantidad y los tipos de imagen); el script recibe la ruta, las dimensiones, el tamaño y la fecha de captura de cada imagen. Sin acceso a las fotos, el plugin se lo pide primero
* `Función` Ver desde scripts: gallery.view abre en el visor de 3-Maple Image las imágenes que indica un script; el script sabe cuál está mirando y puede cerrar el visor
* `Función` Editar desde scripts: gallery.edit abre una imagen en el editor de 3-Maple Image; cuando usted guarda, AutoJs6 escribe el resultado (por defecto junto al original como nombre_edited), y si sale sin guardar el script recibe null
* `Función` Convertir desde scripts: gallery.convert convierte una imagen sin mostrar nada, con las opciones del convertidor (formato, calidad, tamaño, tamaño de archivo objetivo, color de fondo, conservar EXIF), por defecto junto al original como nombre_converted

## v3.3.0

###### 2026/10/15

* `Aviso` Los ajustes se reorganizan en Apariencia, Álbumes y cuadrícula, Visor, Edición y salida, Gestión de medios, Almacenamiento y Acerca de; se conservan las opciones que ya tenía
* `Aviso` La ubicación sigue oculta de forma predeterminada y se sigue eliminando al guardar; active Ajustes > Visor > Mostrar ubicación cuando la necesite
* `Función` Presentación: menú del visor (arriba a la derecha) > Presentación, con intervalo (de 1 a 60 segundos), en orden o aleatorio, reproducir al revés, repetir, incluir GIF animados y una transición (Ninguna, Fundido, Deslizar); mientras se reproduce, los botones se ocultan y la pantalla sigue encendida, y un toque la pausa
* `Función` Establecer como fondo de pantalla: menú del visor > Establecer como fondo de pantalla; un marco de recorte con la forma de la pantalla elige qué se muestra, en la Pantalla de inicio, la Pantalla de bloqueo o Ambas
* `Función` Compartir una copia: menú del visor > Compartir una copia comparte una copia a tamaño completo sin metadatos (cámara, fecha, ubicación, etc.) o una copia más pequeña según su lado largo (1080, 1920 o un número de píxeles personalizado); el menú añade también Editar con otra aplicación
* `Función` Mostrar ubicación (Ajustes > Visor): los detalles muestran las coordenadas del lugar donde se tomó una foto, con Abrir en el mapa; mientras está activado, al guardar desde el editor, el convertidor y la conversión por lotes se ofrece Conservar la ubicación
* `Función` Detalles ampliados (Ajustes > Visor): los detalles elegidos se muestran como texto en la parte inferior del visor y se ocultan con los botones: ruta, resolución, tamaño del archivo, fecha de captura, fecha de modificación, cámara, obturador y apertura, distancia focal, ISO y ubicación
* `Función` Gestos del visor (Ajustes > Visor): Zoom con un dedo (toque dos veces, mantenga el dedo y arrastre hacia arriba o hacia abajo), al tocar dos veces ampliar a 2,5x o a píxeles reales, zoom máximo (5x, 10x o píxeles reales), tocar los bordes para pasar de página, deslizar hacia abajo para cerrar, deslizar a la izquierda para el brillo
* `Función` Pantalla del visor (Ajustes > Visor): orientación de la pantalla (seguir el sistema, mantener la orientación al abrir, según la forma de la imagen), fondo negro, brillo máximo, ocultar las barras del sistema, mantener la pantalla encendida, tira de miniaturas, máxima calidad
* `Función` Álbumes y cuadrícula (Ajustes > Álbumes y cuadrícula): columnas de álbumes y de imágenes (por separado en vertical y en horizontal), esquinas y espacio de las miniaturas, recortar miniaturas en cuadrado, etiquetas de tipo de archivo, número de imágenes, nombres de álbumes en una línea, reproducir miniaturas animadas y portadas de álbumes con la imagen más reciente o la más antigua; un álbum también puede tener la suya: seleccione una imagen del álbum y elija Más > Usar como portada del álbum
* `Función` Tabletas, plegables y horizontal: en una ventana lo bastante ancha, la pantalla de inicio muestra los álbumes a la izquierda y el álbum abierto a la derecha; en horizontal, la tira de miniaturas del visor pasa al lado derecho; al plegar, desplegar, girar o usar la pantalla dividida, el álbum abierto se mantiene
* `Función` Teclados y mandos a distancia: la imagen o el álbum con el foco en una cuadrícula tiene un contorno visible; en el visor, las flechas izquierda y derecha y Page Up / Page Down pasan de página; la tecla de borrar (Retroceso o Supr) elimina la imagen actual y, en una cuadrícula de imágenes, las seleccionadas o la que tiene el foco
* `Corrección` En Android 11 y posteriores, deshacer una sobrescritura o una rotación guardada pedía dos veces la confirmación del sistema para la misma imagen
* `Corrección` Al tocar dos veces y arrastrar para hacer zoom, la imagen saltaba primero a 2,5x antes de empezar el zoom
* `Corrección` En Android 7, cambiar el nombre de un álbum dejaba en la lista un álbum con el nombre anterior cuyas imágenes no se podían abrir
* `Mejora` Lectores de pantalla (TalkBack): cada imagen de una cuadrícula lee su nombre de archivo y su fecha; los títulos de los grupos de ajustes son encabezados para saltar entre ellos
* `Mejora` El texto de la barra superior y de la parte inferior del visor es ahora blanco puro, así que se lee bien también sobre imágenes claras
* `Mejora` Con Quitar animaciones activado en el sistema, los cambios de página con teclas y las transiciones de la presentación en el visor tampoco se animan
* `Mejora` El tamaño de la caché de miniaturas sigue el espacio libre del teléfono (menor cuando queda poco espacio, como máximo 250 MB); cuando falta memoria o la aplicación lleva un rato en segundo plano, la galería libera la memoria que ocupa

## v3.2.0

###### 2026/10/15

* `Aviso` Requiere AutoJs6 6.8.0 (una versión de desarrollo del 2026-10-15 o posterior, o una versión estable, con número de compilación 5352 o superior); las versiones de desarrollo anteriores también numeradas 5352 no cumplen este requisito
* `Aviso` Los hosts sin el protocolo v24 ignoran todas las acciones de este plugin en el gestor de archivos, incluidas la visualización de una imagen o de imágenes seleccionadas, la exploración de una carpeta como álbum, la edición, la conversión y la conversión por lotes
* `Aviso` Sobrescribir el original se puede deshacer una vez, desde su aviso: al editar o convertir en esta aplicación se guarda una copia del original hasta la siguiente sobrescritura (las imágenes de más de 256 MiB avisan antes de que no se podrá deshacer); al editar o convertir desde el gestor de archivos AutoJs6, se puede deshacer durante 8 segundos
* `Función` Editor rediseñado: la barra superior tiene Deshacer, Rehacer, Comparar (mantén pulsado para ver el original) y Guardar; las herramientas se agrupan en Transformar, Ajustar, Filtros, Dibujar, Anotar y Texto; el lienzo se puede ampliar con dos dedos y arrastrar
* `Función` Filtros: 14 (como Mono, Sepia, Vintage, Película, Desvaído), con intensidad ajustable y combinables con los ajustes
* `Función` Ajustar añade Exposición, Tono, Altas luces, Sombras, Nitidez y Viñeta
* `Función` Transformar añade Cambiar tamaño: por porcentaje, por lado largo o con ancho y alto personalizados (con proporción bloqueada)
* `Función` Anotar: rectángulos, elipses, flechas y líneas que se dibujan arrastrando sobre la imagen y luego se mueven y cambian de tamaño; los rectángulos y elipses pueden ser de contorno o rellenos
* `Función` Mantén pulsado el lienzo para tomar un color: una lupa muestra los píxeles bajo tu dedo y el valor del color, que pasa a ser el color del pincel y de las anotaciones al levantar el dedo
* `Función` Al guardar se puede elegir Sobrescribir el original (desactivado por defecto) y Conservar los datos de captura (cámara, fecha y ajustes de exposición; la ubicación siempre se quita), y se muestra el nombre del archivo que se guardará
* `Función` Las imágenes giradas se pueden guardar desde el visor: en JPEG solo cambia la marca de orientación, sin volver a comprimir; PNG y WebP se vuelven a codificar. Se puede desactivar en Ajustes > Visor > Ofrecer guardar las rotaciones
* `Función` El conversor usa la misma pantalla de ajustes que la conversión por lotes y también puede sobrescribir el original
* `Función` Desde el gestor de archivos AutoJs6: Editar imagen y Convertir imagen pueden sobrescribir el original; Ver imagen puede eliminar las imágenes abiertas o seleccionadas, que van a la Papelera de AutoJs6 y se pueden recuperar con Deshacer (las demás imágenes de la carpeta a las que se llega deslizando no se pueden eliminar)
* `Corrección` Ausencia de las acciones de edición y conversión de imágenes en el menú "Más" de los archivos de imagen del gestor de archivos AutoJs6
* `Corrección` En Android 15, al renombrar o eliminar imágenes de una tarjeta de almacenamiento se pedía una confirmación del sistema, incluso para imágenes guardadas por esta aplicación
* `Corrección` En un teléfono en horizontal, un panel de herramientas del editor (como Pincel) podía ocupar toda la pantalla y ocultar la imagen y el botón OK; ahora los paneles ocupan como máximo media pantalla y el resto se desplaza

## v3.1.2

###### 2026/10/14

* `Aviso` La conversión por lotes desde el administrador de archivos de AutoJs6 necesita una versión de AutoJs6 con un botón Más en la barra de selección, que las versiones publicadas de AutoJs6 todavía no tienen; mientras tanto, convierta por lotes desde los álbumes de este complemento
* `Función` Conversión por lotes: seleccione imágenes en un álbum y elija Más > Convertir para convertirlas todas con los mismos ajustes (formato, calidad, tamaño original / porcentaje / lado largo, giro en sentido horario, fondo JPEG para la transparencia, conservar o no los datos EXIF seguros)
* `Función` Las imágenes convertidas por lotes se guardan junto a las originales como <nombre>_converted y nunca las sustituyen; los álbumes en los que Android no deja añadir imágenes (como Download) se guardan en una carpeta con el mismo nombre dentro de Pictures
* `Función` El lote muestra su progreso y se puede cancelar en cualquier momento (la imagen en curso se guarda completa o no se guarda); las imágenes que no se pudieron convertir aparecen con el motivo y se pueden reintentar con los mismos ajustes
* `Función` En el administrador de archivos de AutoJs6, Convertir imágenes funciona sobre las imágenes seleccionadas: las imágenes nuevas se guardan junto a las originales y solo si se convierten todas, así que un fallo no deja ningún archivo nuevo
* `Corrección` Tras abrir una imagen desde un álbum, la imagen siguiente o anterior a veces seguía cargando sin fin, e Imprimir quedaba sin poder usarse

## v3.1.1

###### 2026/10/14

* `Aviso` Ocultar un álbum coloca un archivo .nomedia en su carpeta, así que las demás galerías tampoco muestran sus imágenes (no se elimina nada); en Android 11 y posteriores primero hace falta el acceso a todos los archivos. Para quitar un álbum solo de esta galería use Excluir
* `Aviso` Excluir solo afecta a esta galería: los álbumes excluidos no aparecen en la lista de álbumes, todas las imágenes, favoritos ni la búsqueda, los archivos del dispositivo no cambian y Ajustes > Carpetas excluidas los recupera
* `Función` Selección múltiple en la lista de álbumes: mantenga pulsado un álbum para fijar, excluir, ocultar, eliminar álbumes completos (a la papelera, con deshacer) o cambiar el nombre de un álbum
* `Función` Los álbumes fijados van justo después de Favoritos, antes del resto, con una marca de chincheta
* `Función` Ajustes > Carpetas ocultas muestra las carpetas ocultas y permite volver a mostrarlas, y también listarlas al final de la lista de álbumes (solo ver y compartir)
* `Función` La ordenación pasa a un diálogo: orden aleatorio y grupos por día o por mes (el título del grupo queda fijo arriba), opcionalmente solo para el álbum actual; la lista de álbumes se ordena por nombre, fecha de modificación, fecha de captura o número de imágenes y lo recuerda
* `Función` Búsqueda: el inicio busca nombres de álbumes y de archivos, y la imagen abierta pasa por los resultados; dentro de un álbum se filtra por nombre de archivo
* `Corrección` Al mover una imagen de una tarjeta de memoria a un álbum del almacenamiento interno (o al revés) se quedaba en su almacenamiento original, en otro álbum con el mismo nombre, y las copias siempre iban al almacenamiento interno; ahora ambas llegan al álbum elegido
* `Corrección` En Android 7-10 eliminar, mover o cambiar el nombre de imágenes de una tarjeta de memoria podía dejar copias o crear carpetas sobrantes en el almacenamiento interno; esas versiones no permiten que las aplicaciones modifiquen la tarjeta, así que ahora esas imágenes se quedan como están con un aviso

## v3.1.0

###### 2026/10/14

* `Aviso` Las imágenes eliminadas van primero a una papelera: en Android 11+ la del sistema (también la ven otras galerías), que el sistema vacía tras unos 30 días; en Android 7-10 la de la aplicación, que las guarda 30 días y usa como máximo la décima parte del espacio libre (hasta 2 GiB), y se borra junto con la aplicación. Se puede desactivar en Ajustes > Papelera; entonces eliminar pide confirmación y no se puede deshacer
* `Aviso` En Android 11+ el sistema confirma cada lote que elimina, mueve o cambia el nombre de imágenes guardadas por otras aplicaciones; activar Gestión de contenido multimedia (Android 12+) en Ajustes > Permiso de almacenamiento quita esas confirmaciones
* `Función` La cuadrícula de imágenes admite selección múltiple: mantén pulsada una imagen para empezar, toca para añadir o quitar, tras la pulsación larga arrastra sin levantar el dedo para seleccionar un tramo (la cuadrícula se desplaza cerca del borde superior o inferior), selecciona todo o invierte; comparte, marca como favoritas, mueve, copia o elimina varias imágenes a la vez, cambia el nombre de una o mira sus detalles
* `Función` Una eliminación se puede deshacer desde la barra inferior; el menú de inicio añade Papelera, que muestra los días restantes de cada imagen y permite restaurar, eliminar para siempre o vaciar
* `Función` Mover y copiar ofrecen un álbum o un álbum nuevo en Pictures, con los usados recientemente primero; si el destino ya tiene imágenes con los mismos nombres preguntan una vez: conservar ambos (se añade un número al nombre nuevo), omitir o reemplazar (las imágenes existentes van a la papelera); los lotes muestran el progreso y se pueden cancelar; mover y cambiar el nombre se pueden deshacer
* `Función` Favoritos: las imágenes favoritas se reúnen en el álbum Favoritos al principio de la lista; en Android 11+ Sincronizar favoritos del sistema en Ajustes permite que otras galerías también los vean
* `Función` Abierto desde un álbum, el visor añade un botón de corazón en la barra superior, y Eliminar sustituye a Abrir con en la barra inferior; Abrir con, Cambiar nombre, Mover y Copiar están en el menú superior derecho
* `Función` Las imágenes de las carpetas autorizadas se pueden eliminar (definitivamente, tras confirmar, sin papelera) y cambiar de nombre
* `Dependencia` Se añade Room 2.8.1 para guardar los favoritos y los registros de la papelera de Android 7-10

## v3.0.0

###### 2026/10/13

* `Aviso` Al abrirse por sí sola, la aplicación pide una vez acceso a fotos (fotos y videos en Android 13+, almacenamiento en versiones anteriores) para mostrar los álbumes; si lo rechaza no vuelve a pedirlo por sí misma, ver, editar y convertir siguen funcionando con el selector del sistema, y puede concederlo después desde el inicio o en Ajustes > Permiso de almacenamiento. Abrir imágenes desde AutoJs6 u otras aplicaciones nunca pide permisos
* `Función` La pantalla de inicio pasa a ser una vista de álbumes: imágenes del dispositivo agrupadas por carpeta (portada, nombre, cantidad) o una vista plana del contenido de todas las carpetas; la cuadrícula ofrece 3-6 columnas (menú o pellizco), orden por nombre, fecha de modificación, fecha de captura o tamaño recordado por álbum, barra de desplazamiento rápido con indicación de fecha y deslizar para actualizar
* `Función` El visor recorre todo el álbum deslizando a izquierda y derecha, una tira de miniaturas salta a una página al tocarla y la cuadrícula vuelve a la última imagen vista
* `Función` Gire una imagen con dos dedos; al soltar se ajusta al cuarto de vuelta más cercano, solo cambia la visualización, se puede deshacer y se desactiva en Ajustes > Visor
* `Función` La nueva página Permiso de almacenamiento en Ajustes muestra el acceso actual, lo vuelve a conceder, gestiona las fotos seleccionadas en Android 14+, añade o quita carpetas autorizadas (se muestran como álbumes incluso sin acceso a fotos) y ofrece el opcional Acceso a todos los archivos
* `Función` El menú de carpeta del gestor de archivos de AutoJs6 incorpora Ver como álbum, que muestra las imágenes de la carpeta en cuadrícula y abre sus subcarpetas
* `Dependencia` Se añade Navigation Compose 2.10.2 para la navegación entre el inicio y las páginas de álbum

## v2.1.0

###### 2026/10/13

* `Aviso` El APK ahora incluye libandroidx.graphics.path.so, una biblioteca nativa incluida con Jetpack Compose (unos 10 KB para cada una de arm64-v8a, armeabi-v7a, x86_64 y x86); el plugin en sí sigue sin contener código nativo y sigue siendo un único APK universal
* `Aviso` Los primeros arranques tras la instalación son algo más lentos en dispositivos antiguos hasta que el sistema termina su optimización en segundo plano
* `Función` Toda la interfaz pasa a Material 3 (Jetpack Compose): inicio, ajustes, acerca de, historial de versiones, visor, editor y conversor se rehacen, siguen el color del tema y el modo oscuro, y admiten fuentes grandes y diseño de derecha a izquierda
* `Función` La barra de herramientas del editor pasa a ser tiras de herramientas agrupadas con iconos y etiquetas (transformar, ajustar, dibujar, texto); el panel de parámetros sigue a la herramienta activa y se rehacen los diálogos de texto, guardado y paleta
* `Función` El conversor deja de ser un diálogo y pasa a ser una página completa que solo muestra las entradas del modo de tamaño actual, con la resolución de salida, el tamaño estimado y el sufijo fijados en la parte inferior
* `Función` La barra inferior del visor ofrece ahora Detalles, Rotar, Editar, Compartir y Abrir con; las imágenes abiertas desde el inicio independiente o desde otra aplicación pueden pasar directamente al editor y guardar el resultado
* `Corrección` La página de historial de versiones dentro de la aplicación estaba en blanco (no se reconocían los encabezados ## de versión del archivo generado)
* `Corrección` Tras cambiar el idioma de la aplicación a árabe, las páginas ya abiertas mantenían el diseño de izquierda a derecha
* `Corrección` En modo claro los iconos de la barra de estado del visor y del editor seguían el tema de la página y se volvían oscuros, por lo que no se veían sobre el lienzo oscuro
* `Mejora` Los iconos del centro de plugins usan los tamaños, posiciones, imágenes claras y oscuras y fondos circulares ajustados en Icon Studio, conservando fuentes y parámetros reproducibles
* `Mejora` Los iconos de información de la aplicación de Android comparten las imágenes y los fondos claros y oscuros de Icon Studio, conservando las imágenes transparentes del centro de plugins y las opciones del lanzador
* `Mejora` Los iconos se unifican como vectores Material de 24 dp; se eliminan los iconos de mapa de bits y los recursos de color, estilo y texto sin uso
* `Mejora` Un perfil base de arranque integrado reduce el coste de arranque en frío del inicio tras la migración de interfaz una vez que el sistema ejecuta su optimización en segundo plano
* `Dependencia` Se añade Jetpack Compose BOM 2026.09.00 para la migración de la interfaz
* `Dependencia` Se añade la integración Glide Compose 1.0.0-beta10 para cargar imágenes en las pantallas Compose
* `Dependencia` Se actualiza Glide 5.0.5 -> 5.0.9
* `Dependencia` Se actualizan los plugins AutoJs6 Gradle Platform Versions y Native Alignment 1.9.0 -> 1.9.1

## v2.0.0

###### 2026/10/04

* `Aviso` El identificador cambia de io.github.supermonster003.autojs6.plugin.imageviewer / io.github.supermonster003.autojs6.plugin.imagetools a io.github.supermonster003.autojs6.plugin.three.maple.image. Android lo instala como una aplicación independiente; se pueden conservar las aplicaciones y los datos anteriores, sin migración automática de ajustes
* `Función` Image Viewer e Image Tools se combinan en 3-Maple Image para ver, editar y convertir imágenes
* `Función` Una pantalla de inicio independiente permite abrir, editar o convertir imágenes locales y guardar el resultado en el destino elegido
* `Función` Los ajustes comunes ofrecen idioma, modo oscuro, color y cuatro opciones de icono del lanzador

## v1.3.1

###### 2026/09/19

* `Corrección` Advertencias de lectura de SDK XML v4 con AGP 9.1 y comprobaciones de alineación nativa de APK activadas por error al ensamblar pruebas unitarias JVM, mediante los plugins de compilación compartidos 1.8.3
* `Mejora` compileSdk y targetSdk suben a 37 (Android 17); el comportamiento del plugin no depende del nuevo objetivo

## v1.3.0

###### 2026/09/13

* `Función` Historial de versiones local desde la interfaz con traducciones y alternativa en inglés
* `Mejora` Comprobación de la firma completa, los APK esperados y la documentación reproducible de cada versión

## v1.2.0

###### 2026/09/12

* `Función` Visor rediseñado como una pantalla inmersiva a sangre completa: la imagen ocupa ahora toda la ventana bajo las barras de estado y de navegación, y las barras superior e inferior son capas translúcidas que se ocultan o vuelven con un solo toque
* `Función` Barra de título superpuesta con el nombre del archivo, un contador de páginas del tipo `3 / 12` al recorrer una carpeta o una selección, y un menú en la esquina superior derecha con `Restablecer zoom` e `Imprimir / guardar PDF`
* `Función` Barra de acciones inferior con botones de icono para `Detalles`, `Girar`, `Compartir` y `Abrir con`, más un botón flotante de pausa / reanudación que solo aparece con GIF animados
* `Función` Los detalles de la imagen se abren ahora en un panel inferior arrastrable con el nombre del archivo, el tipo MIME, el tamaño, la resolución, la información de color decodificada y los campos EXIF; deslice hacia abajo, toque la imagen o pulse atrás para cerrarlo
* `Mejora` Gestión de barras del sistema de borde a borde y de recortes de pantalla, para que la interfaz siga siendo completamente visible en Android 15 y posteriores en lugar de quedar cubierta por las barras del sistema
* `Mejora` Cada control de icono incluye una descripción de accesibilidad equivalente a su antigua etiqueta de texto
* `Mejora` La verificación de compilación rechaza dependencias nativas accidentales y genera un informe JSON

## v1.1.0

###### 2026/08/31

* `Aviso` La navegación por la misma carpeta y la selección múltiple explícita mediante explorer-action v12 requieren la build 5276 o posterior del anfitrión AutoJs6
* `Función` Recorre las imágenes compatibles de la misma carpeta deslizando en el orden natural de sus nombres, o abre una selección explícita de hasta 128 imágenes conservando el orden elegido en el anfitrión
* `Función` Gestos y controles mejorados con zoom de pellizco centrado en el toque, zoom 2.5x con doble toque, rotación de vista de 90 grados, indicador temporal de aumento y pausa/reanudación de GIF animados
* `Función` Detalles EXIF bajo demanda con corrección automática de las 8 orientaciones y coordenadas GPS siempre ocultas, profundidad de píxel y espacio de color cuando estén disponibles, e impresión o guardado de la imagen completa como PDF
* `Función` Compatibilidad con HEIC / HEIF en Android 9 o posterior y AVIF en Android 12 o posterior, con pruebas reales de capacidad del decodificador y mensajes claros cuando no estén disponibles
* `Función` Visualización por mosaicos de imágenes JPEG / PNG y HEIC / HEIF estáticas de gran tamaño, con vista previa acotada y mosaicos de alta resolución para la zona visible dentro de un presupuesto de memoria limitado
* `Mejora` Validación reforzada de solicitudes explorer-action v12, objetivos, contenido, tamaño e hijos directos en todas las entradas, manteniendo el acceso temporal de solo lectura y sin permisos de almacenamiento ni de red
* `Mejora` Interfaz y documentación de usuario ampliadas en 10 idiomas, incluida una galería de cinco capturas de la interfaz Android real
* `Dependencia` Se añade AndroidX ExifInterface 1.4.2 para analizar metadatos EXIF en modo de solo lectura

## v1.0.1

###### 2026/08/08

* `Corrección` La activación del complemento en el centro de plugins de AutoJs6 fallaba porque el servicio devolvía un enlace vacío (onNullBinding)
* `Mejora` Nombre y descripción del complemento más concisos, con una redacción coherente en los documentos de todos los idiomas

## v1.0.0

###### 2026/08/02

* `Función` Primera versión de Image Viewer: una acción principal `Ver imagen` para el gestor de archivos de AutoJs6, que abre los archivos de imagen compatibles en un visor dedicado con un solo toque
* `Función` Compatibilidad con 8 extensiones, BMP / GIF / JFIF / JPE / JPEG / JPG / PNG / WEBP, decodificadas por Android y Glide, con reproducción automática de los GIF animados
* `Función` Visor con ajuste a pantalla, zoom de pellizco de hasta 5x centrado en los dedos, desplazamiento con un dedo, restauración con doble toque y ocultación de controles con un toque
* `Función` Nombre del archivo en la barra de título, tipo MIME, tamaño y resolución decodificada en la barra de información, más las acciones `Restablecer zoom`, `Compartir` y `Abrir con otra aplicación` (excluyendo al propio complemento)
* `Función` Entradas aisladas para el gestor de archivos y para `ACTION_VIEW` externo, ambas protegidas por URI de contenido temporales de solo lectura y validación punto por punto, con un tope de 8 TiB por archivo y sin permisos de almacenamiento ni de red
* `Función` Servicio del complemento registrado en la versión 2 del protocolo explorer-action, que requiere la build 5269 o posterior del anfitrión
* `Función` Metadatos del complemento, interfaz, instrucciones y documentos en chino simplificado, chino tradicional (Hong Kong / Taiwán), inglés, francés, español, japonés, coreano, ruso y árabe
* `Dependencia` Se introduce Glide 5.0.5 como motor de decodificación y renderizado de imágenes
