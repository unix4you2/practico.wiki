# Requisitos mínimos

Los requerimientos para hacer funcionar el framework son mínimos, a continuación se listan:

* Servidor Web.  Apache, Cherokee, Lighttpd, IIS o cualquiera con soporte para el preprocesador de hipertexto PHP[2]
* Posibilidad de escritura de archivos y cambio de permisos sobre el servidor web.  No obligatorio pero sí recomendado.
* Intérprete PHP (versión 5.3+).  Pueden requerirse algunas extensiones de PHP adicionales para generar imágenes, PDF, Web Services, etc.  Práctico realizará un chequeo del cumplimiento de extensiones mínimas en tiempo de ejecución.
* Motor de base de datos y su driver para PHP-PDO correspondiente.


|   |      De interés...      |
|---|---|
| <img src="https://user-images.githubusercontent.com/2445412/184933551-d6d36573-ae0d-4055-a509-9e95e1f3ea80.png" width=48 heigth=48> |  Aunque se ha probado su funcionamiento en diversas plataformas, el desarrollo de Práctico se lleva a cabo sobre un servidor web Apache y motor de base de datos MariaDB/MySQL |


# Haciendo una Instalación "fresca" de Práctico
En esta sección, se explican los pasos a seguir, para instalar el framework en nuestros ambientes de desarrollo y producción.


Aunque en esencia todas las instalaciones se realizan con el mismo asistente, la selección de ciertas opciones hace que se obtengan resultados totalmente diferentes según el escenario deseado para su aplicación.  Los procedimientos específicos según ciertos escenarios (integración con otras aplicaciones, reinstalación, actualización, etc) serán descritos en apartados siguientes a éste.

## Obteniendo la última versión estable

Para instalar el Framework, se debe descargar su archivo comprimido desde la sección de descargas del sitio oficial [https://www.practico.org/](https://www.practico.org/) para obtener su versión más reciente.

![image](https://user-images.githubusercontent.com/2445412/184936787-be9a26b0-e90d-4d74-a0e6-63e675ce3cac.png)


Vaya al sitio web oficial, localice el enlace de descargas y haga clic sobre él.   Tenga en cuenta que la presentación de un sitio web puede cambiar con facilidad, así que siga estos pasos de manera genérica.

Con esto su navegador será redireccionado a la página de descarga, donde residen los repositorios de código y descargas del proyecto.  Allí encontrará el número de la última versión disponible y una lista de cambios y mejoras incluidos en la misma.  

![image](https://user-images.githubusercontent.com/2445412/184936939-27e2dab0-a0ac-4fe9-b161-fac9859fa78b.png)

En la lista de descargas disponibles puede que encuentre diferentes archivos.  Para una instalación fresca seleccione aquel que indica solamente la versión a instalar.  Otros archivos pueden ser únicamente para actualización desde versiones previas o aplicar actualizaciones ya liberadas para la versión actual según como lo indique su nombre.


Si desea versiones anteriores podrá encontrarlas en la página general de Releases del proyecto: [https://github.com/unix4you2/practico/releases](https://github.com/unix4you2/practico/releases)  donde encontrará la última versión estable y hacia abajo en orden cronológico las versiones anteriores.

## Descomprimiendo el archivo en su servidor web

A continuación guarde el archivo en el directorio raíz de su servidor web (DocumentRoot).

Para asegurar cierta uniformidad en el documento, en todos los ejemplos que requieran referenciar archivos específicos vamos a suponer que se ha descomprimido el paquete del framework en el directorio practico/.

El proceso de descompresión y la ubicación cambiarán de acuerdo a su sistema operativo, sin embargo algunas ubicaciones comunes de su DocumentRoot por defecto (si no ha sido personalizado) son:

* Debian / Ubuntu / Mint / Pear y derivados:  /var/www
* Redhat / CentOS / Fedora y derivados:  /var/www/html
* Windows (IIS): C:\Inetpub\wwwroot
* Windows (XAMPP, WAMP, EasyPHP, Otros): Ver path de instalación propia del programa y subcarpeta www o htdocs
* Servicios de hosting: Normalmente estará sobre la raíz de su dominio y dependerá de las herramientas suministradas por su proveedor (FTP, Cpanel, etc) la forma en que cargue el archivo comprimido a él.

Al finalizar la descompresión del archivo tendrá una estructura similar a la siguiente (los tamaños y archivos pueden variar entre versiones):
![image](https://user-images.githubusercontent.com/2445412/184937814-9eca71b1-716f-48b8-a54e-5b85924a0ca2.png)

## Iniciando el asistente de instalación
Abra un navegador abra la dirección correspondiente del servidor web utilizado y la carpeta de descompresión.  Aquí dependerá de si usted está instalando Práctico localmente (en su máquina) o si lo tiene sobre un servidor disponible en la web o su red LAN.

Básicamente la dirección de acceso puede tener una de las siguientes estructuras:


Dirección del servidor | Carpeta | Escenario
-- | -- | --
http://localhost | / | Instalaciones en su máquina local y sobre la raíz del servidor
http://localhost | /practico | Instalación sobre máquina local pero usted ha descomprimido todo dentro de una carpeta llamada practico
http://sudominio.com | / | Instalación sobre la raíz de un servidor disponible en Internet accesible en sudominio.com
http://sudominio.com | /practico | Instalación sobre una carpeta llamada practico en un servidor disponible en Internet accesible en sudominio.com
http://192.168.1.254 | /practico | Instalación disponible en una máquina o servidor de su red LAN.  La dirección y carpeta podrá cambiar según su configuración de red al igual que las combinaciones anteriores.


**Pero antes para los más ansiosos...  un proceso simplificado del asistente:**
Esta sección está para aquellos que requieren simplemente los pasos sin descripciones para instalar Práctico de manera rápida con sus opciones predeterminadas.  Para el proceso detallado de instalación con pantallazos y más detalles vaya a la próxima página.

1. Cuando visualice el asistente en pantalla, seleccione el idioma deseado y clic en [Siguiente].
1. Revise la licencia y clic en [Continuar]
1. Verifique configuraciones hasta que todo diga [Correcto]  y clic en [Continuar]
1. Configure la herramienta ingresando al menos:
> * Tipo de servidor
> * Dirección IP o host del servidor (o localhost si todo está en la misma máquina)
> * Base de datos previamente creada para Práctico
> * Usuario y contraseña para el acceso al motor
> * Nombre de su organización, aplicación y versión inicial  y clic en [Continuar]
1. Verifique que no tiene mensajes con problemas de conexión, generalmente cuando se ingresan mal las credenciales o servidor de base de datos  y haga clic en [1. Agregar información a la BD]
1. Verifique la ejecución de los scripts   y clic en [Ir a su instalación de Práctico]
1. Se desplegará un mensaje de cierre de sesión (de instalación) haga clic en [Ingresar]
1. En la ventana de login ingrese ahora con el usuario admin y clave admin



***


**Ahora sí...  el proceso detallado de instalación:**
### Pantalla de bienvenida y selección de idioma

Una vez ingresada la dirección correcta en su navegador de Internet debería ver una página con el asistente de instalación de Práctico similar a esta:

![image](https://user-images.githubusercontent.com/2445412/184938794-5f4a2a96-14f9-40ef-9b34-e354f3ca9442.png)

Seleccione aquí el idioma deseado para el proceso de instalación y la plataforma definitiva.  Tenga en cuenta que el idioma podrá ser cambiado en cualquier momento “en caliente” mediante el panel de configuración por el usuario administrador.

Luego haga clic en Continuar/Next para ir al siguiente paso.


|   |      Importante...      |
|---|---|
| <img src="https://user-images.githubusercontent.com/2445412/184939051-bec8ecde-5ce6-4892-ba2e-1f11516c3bec.png" width=48 heigth=48> |  _Se ha reportado que en algunos servidores web bajo windows la lista de selección de idioma presenta la misma descripción.  Aquí deberá guiarse por el nombre de archivo (es.php para español, en.php para inglés, etc.)_ |


**Revisión de la licencia**

Básicamente en la siguiente pantalla que aparece después de la selección del idioma, podrá usted encontrar la licencia bajo la cual es liberado Práctico: Licencia GNU/GPL versión 3.0.  Esta licencia le garantiza a usted las siguientes libertades:
* Ejecutar Práctico sin importar el propósito
* Estudiar el funcionamiento de Práctico y modificarlo si así lo desea por medio de la edición de sus códigos fuente.
* Redistribuir copias o hacer todas las instalaciones que desee de Práctico.
* Distribuir copias o instalaciones de las versiones de Práctico que usted haya modificado, caso en el que deberá poner a disposición también su código fuente.

En pocas palabras, usted puede ejecutar Práctico en cualquier entorno y sin importar su finalidad o incluso regalar copias a otros o redistribuirlo por la red.

Una vez revisada la licencia haga clic en [Continuar] para seguir adelante con la instalación.

[2] Se asume que el usuario cuenta con un servidor web instalado.  En caso de no ser así podrá realizar su instalación bajo Linux o Windows siguiendo cualquier de los procedimientos descritos en la web.  Como por ejemplo la instalación de XAMPP en Windows o instalación de LAMP para linux.