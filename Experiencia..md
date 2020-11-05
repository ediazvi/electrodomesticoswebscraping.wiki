## Bloqueos

En los desarrollos iniciales del script se realizaron las primeras consultas a la pagina objetivo para estudiar el contenido y mapa del sitio.

A partir de entonces el sitio detectaba que las peticiones eran realizadas desde un script y no desde un navegador, bloqueandonos sin posibilidad de continuar con la practica. Después de varios intentos fue necesario crear una cabecera UserAgent para similar esta condición.

Al continuar con el desarrollo del script y "raspar" los productos, los patrones de frecuencia y cliente debieron ser detectados. Para evitar nuevamente los bloqueos pausas aleatorias entre peticiones y cambio de cabeceras fueron necesarios.


## Reflexión, conclusión

Para la realización de la practica no solo ha sido necesario comprender el concepto de web scraping sino aprender las técnicas para evitar los bloqueos por parte del sitio o servidor. Ha resultado muy interesante indagar e investigar las razones por las cuales la pagina objetivo nos bloqueo desde los primeros pasos del desarrollo del script.