## Instalación y ejecución de herramientas

### Ghost

#### Prerequisistos

* Un computador corriendo MacOS, Windows o Linux
* Una versión soportada de Node.js, se recomienda la versión 14.21.x
* Un gestor de paquetes como npm o yarn
* Un directorio vacío en su computador

#### Instalación de Ghost CLI

El módulo npm se puede instalar con npm o yarn en una máquina local, según sus preferencias:

```bash
npm install ghost-cli@latest -g
```

#### Instalación de Ghost

En su terminal, diríjase en un directorio vacío y ejecute el comando de instalación:

```
ghost install local
```

Una vez que finalice la instalación, podrá ingresar en http://localhost:2368/ghost para acceder a Ghost Admin

### Kraken

#### Prerequisistos

* Descargar el repositorio
* Haber instalado Ghost en su computador
* Ghost Admin se ejecuta y despliega correctamente en http://localhost:2368/ghost
* Tener un usuario administrador de Ghost creado y activo en su computador
* Una versión soportada de Node.js, se recomienda la versión 14.21.x
* Un gestor de paquetes como npm o yarn

### Playwright

#### Instalación de dependencias

En una terminal diríjase a la carpeta Playwright del repositorio y ejecute el siguiente comando:

```bash
npm install
```

Este comando instalará los paquetes de los que depende el proyecto

#### Configuración de propiedades

Antes de empezar a ejecutar las pruebas, es necesario configurar las propiedades que se van a utilizar. Para esto, diríjase a la carpeta Kraken del repositorio y ubíquese en el archivo *properties.json*. Posteriormente, configure cada una de las propiedades como se indica a continuación:

```json
{
  "LOGIN_URL": "URL de inicio de sesión, ej: http://localhost:2368/ghost/#/signin",
  "USERNAME": "Nombre de usuario administrador, ej: dc.tafur@uniandes.edu.co",
  "PASSWORD": "Contraseña de usuario administrador, ej: MISW202215",
  "NEW_PASSWORD": "Nueva contraseña de usuario administrador: ej: MISW202216",
  "WRONG_PASSWORD": "Contraseña errónea de pruebas, ej: WRONGPASSWORD"
}
```

#### Ejecución de pruebas

Una vez que haya instalado las dependencias del proyecto y haya configurado las propiedades a utilizar en las pruebas, en una terminal diríjase a la carpeta Playwright del repositorio y ejecute el siguiente comando:

```bash
.\node_modules\.bin\kraken-node run
```

Este comando ejecutará las pruebas sobre Ghost

#### Prerequisistos

* Descargar el repositorio
* Haber instalado Ghost en su computador
* Ghost Admin se ejecuta y despliega correctamente en http://localhost:2368/ghost
* Tener un usuario administrador de Ghost creado y activo en su computador
* Una versión soportada de Node.js, se recomienda la versión 14.21.x
* Un gestor de paquetes como npm o yarn

#### Instalación de dependencias

En una terminal diríjase a la carpeta Playwright del repositorio y ejecute el siguiente comando:

```bash
npm install
```

Este comando instalará los paquetes de los que depende el proyecto

#### Ejecución de pruebas

En una terminal diríjase a la carpeta Playwright del repositorio y ejecute el siguiente comando:

```bash
node index.js
```

Este comando le solicitará las credenciales de su usuario administrador de Ghost y empezará a ejecutar las pruebas.

Cuando lea el mensaje de que todas las pruebas finalizaron, podrá ingresar a la carpeta correspondiente dentro de Playwright para ver los resultados en imágenes. Por ejemplo, para la funcionalidad Crear Post - Escenario 1, encontrará la carpeta "Crear Post - escenario1"
