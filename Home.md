# PriceScraper

***

### Descripción

Extrae los precios de diferentes productos textiles de la página web https://latiendadevalentina.com/.
Extrae estos datos de las secciones de zapatos y moda:
"categoria", "subcategoria", "nombre_articulo", "color", "url", "talla", "precio", "descripcion"
***
## Miembros del equipo
La actividad ha sido realizada de manera individual por Carlos Garabatos.

### Para ejecutar el script es necesario instalar la siguientes bibliotecas:
pip install csv
pip install requests
pip install urllib
pip install beautifulsoup4
pip install random
pip install time

## Ficheros del código fuente
***

main.py: punto de entrada al programa. Inicia el proceso de scraping.
    src/scraper.py: contiene la implementación de la clase AccidentsScraper cuyos métodos generan el conjunto de datos a partir de la base de datos online PlaneCrashInfo.
    src/reason_classifier.py: contiene la implementación de la clase que se encarga de asignar una causa a un resumen de accidente dado. Para ello, utiliza la librería TextBlob.

