## Análisis de herramientas

### Ventajas

#### Kraken

* Ejecución rápida de casos de prueba 
* Buena cobertura de escenarios (teniendo en cuenta que sean programados correctamente)
* Baja probabilidad de eventos inválidos
* La ejecución de pruebas realizá un registro automático de evidencias durante el proceso 

#### Playwright

* La documentación es extensa y soportada por una comunidad
* El proceso de instalación no requiere de librerías adicionales para plataformas que no sean Web

### Desventajas

#### Kraken

* Poca documentación en línea                                                           
* Curva de aprendizaje                                                                 
* A veces la implementación de steps se limita un poco a lo que ofrece Gherkin/Cucumber
* Pese a que sólo se realizaron pruebas en plataforma Web, la herramienta requiere la instalación de librerías y paquetes para plataforma Mobile

#### Playwright

* La ejecución de pruebas requiere de código extra para el registro gráfico de evidencia durante los pasos en el proceso