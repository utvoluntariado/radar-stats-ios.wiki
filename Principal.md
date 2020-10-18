> # IMPORTANTE
>
> Dado que estamos teniendo problemas para obtener la autorización de descarga de la aplicación desde la App Store, dejamos este enlace público en TestFlight desde el cual puede descargarla en modo beta.
>
> Es la misma aplicación que está pendiente de revisión por parte de Apple, pero hasta que no se obtenga la autorización, no será accesible desde la App Store.
>
> [Haga clic aquí para descargar Radar STATS de TestFlight](https://testflight.apple.com/join/QelyuSYZ)
>
> Este enlace se desactivará una vez que la aplicación esté disponible en la App Store.

# Radar STATS para iOS
Radar STATS para iOS es una aplicación para visualizar estadísticas proporcionadas por el proyecto [Radar STATS](https://github.com/Radar-STATS/Radar-STATS) sobre el servicio de notificación de exposición de la aplicación Radar COVID de España.

## Preguntas y respuestas introductorias
### ¿Por qué no usar SwiftUI?
La idea es crear un proyecto rápido para mostrar información estadística relevante. La primera beta 100% operativa aprobada por TestFlight se preparó en sólo 9 días, trabajando a tiempo parcial. Optar por SwiftUI siempre es una gran idea en este momento, pero en este caso específico pretendemos manejar la compatibilidad con versiones anteriores de iOS 12 si fuera necesario.
Sin embargo, la arquitectura utilizada nos permite pasar a SwiftUI en el futuro sin prejuicios.

### ¿Dónde están los test de interfaz?
Sabemos que la mayor parte de la aplicación es interfaz, y deberíamos tener algunas pruebas mínimas listas para verificarla. Sin embargo, sólo hemos podido agregar pruebas unitarias por el momento.
Más adelante presentaremos las pruebas de IU. Lamentamos las molestias, pero el tiempo es limitado.

### ¿Sin comentarios?
Sí, así es. Creemos que la forma de escribir código cada vez mejor, es precisamente hacerlo cada vez con mayor claridad. El uso y abuso de los comentarios son fuente de malos hábitos y un genera un sinfín de archivos de clase que no permiten una visión clara de su contenido.

Nuestro lema es: si no sabes lo que hace tu código es porque no está bien escrito. Refactorizalo.