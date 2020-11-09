## Desarrollo

En un primer momento consensuamos el tipo de dataset que formaríamos y el web objetivo del que recolectar datos necesarios. Una vez elegido estudiamos los archivos robots.txt y sitemap_index.xml e iniciamos un análisis manual de las webs de los productos. Identificamos en el código de donde extraer los datos que nos interesaban y empezamos a recorrer las webs (nos surgió el problema de los bloqueos que explicamos más abajo) analizándolas con la biblioteca Beautiful Soup extrayendo los datos y tratándolos para insertarlos en un archivo csv que forma nuestro dataset. Posteriormente volcamos este csv con el doble propósito de comprobar que está bien formado y realizar un pequeño análisis descriptivo. Finalmente subimos el dataset a la plataforma Zenodo que nos facilitó el DOI.



## Bloqueos

Al recorrer las webs el sitio detectaba que las peticiones eran realizadas desde un script y no desde un navegador, bloqueándonos sin posibilidad de continuar con la práctica. Después de varios intentos fue necesario crear una cabecera UserAgent para simular un navegador.

Al continuar con el desarrollo del script y "raspar" los productos, los patrones de frecuencia y cliente debieron ser detectados. Para evitar nuevamente los bloqueos, pausas aleatorias entre peticiones y cambio de cabeceras fueron necesarios.


## Reflexión, conclusión

Para la realización de la práctica no solo ha sido necesario comprender el concepto de web scraping sino aprender las técnicas para evitar los bloqueos por parte del sitio o servidor. Ha resultado muy interesante indagar e investigar las razones por las cuales la página objetivo nos bloqueó desde los primeros pasos del desarrollo del script.
También ha sido necesario hacer transformaciones de los datos capturados para poder insertarlos en el dataset. Hemos indagado en el tema de las licencias y la plataforma Zenodo.
Todo esto nos ha permitido visualizar de una forma global el proceso de captura de datos.