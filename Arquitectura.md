# Arquitectura del proyecto
La arquitectura de este proyecto se basa en muchas de las arquitecturas estándar conocidas: _VIPER_, _MVVM_, _MVC_, etc. Se ha seleccionado lo mejor de cada una de ellas, para crear una arquitectura sólida y confiable, que permite desarrollo escalable, rápido y ágil.

Esta arquitectura ha sido diseñada por _Jorge J. Ramos_ y está en producción en la actualidad en múltiples proyectos de iOS.
Como siempre, está en constante evolución y las sugerencias siempre son bienvenidas.

Con la premisa de utilizar cuantas menos dependencias de terceros mejor, y buscando siempre la claridad en el proyecto, ésta arquitectura solo es compatible con _Swift Package Manager_ como administrador de paquetes. Otros gestores como _CocoaPods_ o _Carthage_ no son bienvenidos en esta ocasión.
Así, este proyecto solo depende de tres elementos externos:
- [Swinject](https://github.com/Swinject/Swinject) - para administrar la inyección de dependencias
- [PromiseKit](https://github.com/mxcl/PromiseKit) - para utilizar el patrón Promise en las respuestas a las solicitudes de red
- [Gráficos](https://github.com/danielgindi/Charts) - para manejar el dibujado de gráficas

Con esto en mente, podemos describir brevemente cada una de las capas de esta arquitectura.

## Infraestructura
La capa de infraestructura contiene los pilares de la aplicación: desde `AppDelegate` hasta los archivos de soporte como `Info.plist`. Esta capa contendrá *coordinadores* de sistema o arranque, inyección de dependencias con sus *contenedores*, o *servicios locales* como el observador de conexión de red.

## Negocio
La capa de negocio contendrá básicamente dos elementos:
- Modelos de negocio
- _Interactors_ (casos de uso)

Esta capa de negocio nos permitirá conocer las reglas básicas de la aplicación con poca documentación. Tanto los casos de uso como los modelos de negocio deben mantenerse tan limpios y autodefinidos como sea posible.

## Red
La capa de red contiene una definición estándar de la API o APIs utilizadas en la aplicación, así como un cliente HTTP que maneja las solicitudes de red y devuelve los resultados relevantes.
Ni mas ni menos.

## Datos
La capa de datos reúne dos elementos clave de la aplicación:

Modelos fuera de la capa de negocio: vista, DTOs, etc.
Los repositorios, clasificados por grupos de negocio, que devolverán la información solicitada por los _interactors_.

## Presentación
La capa de presentación contiene toda la interfaz y está organizada por módulos. Cada módulo puede contener:

* Un constructor (_builder_): encargado de inicializar todo el módulo.
* Un enrutador (_router_): encargado de navegar desde ese módulo a otros módulos de la aplicación.
* Un presentador (_presenter_): encargado de manejar lógicas de transformación o las solicitudes de datos para la vista.
* Un controlador de vista (_view_): responsable de toda la UI.

Cada módulo es autónomo y, desde su constructor, debe ser accesible desde cualquier otro. Esto hace que los cambios o ciertos ciclos de navegación complejos sean fáciles de seguir y mantener.

Dentro de cada módulo, se puede encontrar una carpeta llamada `UI Components`, que contendrá los elementos de interfaz custom, específicos para ese módulo.

Asimismo, la capa de presentación contiene elementos comunes, transversales a todos los módulos que se pueden encontrar en la carpeta `Common`.

## Recursos
La carpeta `Resources` contiene todos los recursos gráficos y/o externos al código, como por ejemplo: assets de imágenes, assets de color, storyboards, fuentes y otros.