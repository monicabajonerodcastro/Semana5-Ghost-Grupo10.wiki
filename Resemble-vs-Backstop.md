## Resemble.js vs BackstopJS

### Ventajas

#### Resemble.js

* Esta librería presenta una diferenciación de imagen flexible. Se pueden ignorar los colores, el suavizado y los efectos de transparencia.
* Tiene la opción de cuadros delimitadores, por lo que se puede ejecutar la comparación de partes separadas de las imágenes.
* Se pueden ignorar algunas regiones de las imágenes durante la comparación.

#### BackstopJS

* Genera reportes automáticamente.
* Los reportes son interactivos y ayudan a identificar y resaltar diferencias más detalladamente.
* El análisis y generación de reportes son rápidos.
* La herramienta es intuitiva, y permite una configuración rápida.
* Proporciona niveles específicos de diferencia como diff%, diff-x, diff-y.
* Simula interacciones del usuario con Playwright o Puppeteers scripts.

### Desventajas

#### Resemble.js

* La función de comparación de imágenes se basa en la coincidencia de píxeles, es decir, comprobar diferencias entre pixeles RGB, lo cual no es óptimo para las pruebas de interfaz de usuario en la vida real.
* No genera reportes automáticamene.

#### BackstopJS

* Cuando la ejecución de las pruebas son realizadas con esta herramienta, actualmente solo pueden ser realizadas contra Chrome.