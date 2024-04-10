# Seguridad General
## HTTPS
Se implementaron distintos servicios mediante Cloud Google Function, las cuales con accesibles mediante TCP/IP. Debido a la anterior y que se transmiten datos, si bien no de alto riesgo, resulta prudente contar con una conexión HTTPS con el fin de evitar intercepción de los datos

## Autenticación
### Autenticación para edición de servicios
En cuestión de edición, eliminación o actualización de las Cloud Function y distintos servicios dentro del proyecto de Google, requiere administrar con un grado de seguridad fuerte el acceso, ya que comprometer este acceso puede implicar perdida de datos o eliminación no deseado de los recursos. En este caso se utiliza Identity and Access Management (IAM), la cual mediante administración de Roles y politicas de organización puede asignar a cada usuario parte del proyecto lo mínimos permisos requeridos de acceso. Esta por ejemplo es una medida tomada, en donde solo se le asignaron los roles necesarios para el trabajo de cada integrante.

### Autenticació para solicitud a los servicios
En este caso, se puede analizar el tipo de información que brindan los distintos servicios en este caso
* Información de menu del restaurante
* Recomendaciones de comida
* Recomendación de hora de cita
* Análisis de sentimiento
Se puede notar que ninguna de estas representa información critica y particularmente incluso puede resultar ventajoso para el negocio que puedan ser accedidos sin autenticación, ya que facilitaría la integración a servicios externos como aplicaciones de comida u otro estilo si se desea.

Una excepción puede constituir al API especializado al acceso de sentimientos, que si bien de manera directa no revela información fundamental, puede exponer al menos de manera indirecta información que podría utilizarse para generar el propio conjunto de datos a entrenar, debido a esto, además de que por propias necesidad del servicio, este servicio se debe acceder mediante token, esto se discutira más extendido en la sesión correspondiente.

# Seguridad en cada servicio
## Sentiment-Analysis model
En este caso, este corresponde a un API la cual permite el acceso a la utilización del modelo de analisis de sentimiento entrenado. En este caso, como se explico anteriormente este requiere de un token de acceso, por lo tanto el servicio que lo vaya a utilizar requiere de este token para poder acceder, como tal es fundamental proveer acceso y utilización segura de dicho token, con el fin de que usuarios indeseados no consigan acceso. Para ello se utiliza el Google Cloud Secret Manager, el cual permite el almacenamiento de contraseñas y tokens para la utilización por otros servicios en el mismo proyecto de Cloud sin comprometer la seguridad del sistema exponiendo el token

## Sentiment-Analysis API
En este caso esta consiste en un entry point para el modelo anteriormente descrito. Este integra la utilización del token mencionado. Además de realizar la gestión de códigos de error para evitar tanto metodos como formatos no esperados. En cuanto el acceso en si al api, esta se encuentra para acceso publico si autorización, ya que no entrega información fundamental ni realiza ningun tipo de modificación. A futuro, planeando actualización del dataset con nuevas reseñas puede ser que esto deba ser actualizado, incluyendo algun mecanismo de acceso de tal manera que solo los clientes que hayan asistido al restaurante puedan agregar nuevas reseñas, por ejemplo, dado el tipo de acceso un código o token de acceso de un  solo uso podría ser lo indicado

## Menu API
En este caso, esta API esta dispuesta para brindar, en forma de listas, los distintos items disponibles en el menu. En este caso, como se puede deducir esta no costa de información crítica, ya que el menu de un restaurante generalmente es publico e incluso suele publicarse en distintas redes sociales para que clientes pueda solicitarlo. Por lo anterior y previendo el uso de esta API para algun servicio externo que lo desee, en este caso se permiten solicitudes sin autorización al API, asi como si regulación de origines. 