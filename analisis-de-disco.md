# Análisis de disco

## 1. Alcance y metodología

En este documento se recoge el análisis realizado sobre la imagen de disco y sobre los artefactos extraídos de ella para esta parte de la práctica. El objetivo de esta fase es revisar qué hallazgos persistentes han quedado en el sistema, reconstruir en la medida de lo posible lo ocurrido a partir del disco y dejar documentados los hallazgos más relevantes.

Para esta fase se han revisado principalmente los listados de metadatos de la instalación WordPress, del directorio wp-content y de los logs de Apache, además de varias capturas que aportan contexto sobre la actividad asociada al ataque. A partir de esos datos se ha intentado ordenar la secuencia de hechos y relacionar los vestigios encontrados con el posible compromiso del sitio web.

## 2. Integridad y evidencias revisadas

La evidencia principal analizada en esta fase es la imagen de disco:

| Evidencia | MD5 | SHA1 |
| --- | --- | --- |
| `Disc.E01` | `bac5561328b477f0508fab7c5d9ee0a6` | `5b0a9cc8ff4ebd5aa3e1e36d8713e3b24b072e79` |


Estos valores se han calculado sobre la imagen de disco original y se incorporan como referencia de integridad de la evidencia analizada. Su finalidad es permitir la identificación de la evidencia utilizada durante el análisis y verificar que el soporte de trabajo corresponde con la imagen adquirida. Se ha comprobado, además, que coinciden con los valores proporcionados inicialmente.

Además de la imagen principal, en esta fase se han revisado los siguientes artefactos derivados o asociados:

| Evidencia | Descripción |
| --- | --- |
| `wordpress-20260415064839.csv` | Metadatos del directorio raíz de WordPress. |
| `wp-content-20260415065816.csv` | Metadatos del directorio `wp-content`. |
| `apache2-20260415064816.csv` | Metadatos del directorio `/var/log/apache2`. |
| `reconocimiento.png` | Captura con actividad de reconocimiento mediante WPScan. |
| `exploit.png` | Captura con peticiones `POST` al componente vulnerable. |
| `archivos_subidos.png` | Captura con accesos a archivos PHP subidos a `uploads/2018/07/`. |
| `pagina_modificada.png` | Captura del defacement visible en el sitio web. |
| `P5b-memoria-ram.md` | Documento usado solo como referencia para la estructura. |

| Evidencia                     | Descripción                                                    |
| ----------------------------- | -------------------------------------------------------------- |
| wordpress-20260415064839.csv  | Metadatos del directorio raíz de WordPress.                    |
| wp-content-20260415065816.csv | Metadatos del directorio wp-content.                           |
| apache2-20260415064816.csv    | Metadatos del directorio /var/log/apache2.                     |
| reconocimiento.png`           | Captura con actividad de reconocimiento mediante WPScan.       |
| exploit.png                   | Captura con peticiones POST al componente vulnerable.          |
| archivos_subidos.png          | Captura con accesos a archivos PHP subidos a uploads/2018/07/. |
| remplazo_index.png            | Captura del reemplazo de index.html en la raíz del sitio.      |
| pagina_modificada.png         | Captura del defacement visible en el sitio web.                |
| P5b-memoria-ram.md            | Documento usado solo como referencia para la estructura.       |


En los listados CSV aparecen campos reservados para hashes MD5 y SHA-256, pero en los registros concretos revisados esos valores no están cumplimentados. Por ese motivo, en esta memoria no siempre se puede incluir el hash individual de cada hallazgo y se deja constancia expresa de esa limitación.

Aun así, sí se ha podido documentar con suficiente precisión el nombre de los archivos o directorios, su ruta completa, sus marcas temporales MAC, el tamaño lógico y el contexto en el que aparecen dentro del sistema analizado.

## 3. Sistema y aplicación analizada

La estructura revisada corresponde a una instalación WordPress ubicada en la ruta:

```text
/img_Disc.E01/var/www/html/wordpress/
```

Dentro de esa ubicación aparecen elementos propios de una instalación WordPress funcional, entre ellos `wp-admin`, `wp-content`, `wp-includes`, `wp-config.php`, `index.php`, `readme.html` y `xmlrpc.php`. Esto permite afirmar que la imagen de disco contiene una web WordPress desplegada y operativa.

También llama la atención la presencia de index.html en la raíz del sitio. Ese archivo no constituye por sí solo una prueba concluyente de compromiso, pero sí resulta especialmente relevante por su cronología y por su relación con la modificación visible de la página principal.


## 4. Contexto de logs y artefactos

En el directorio:

```text
/img_Disc.E01/var/log/apache2/
```

se localizaron los ficheros `access.log`, `access.log.1`, `access.log.2.gz`, `error.log`, `error.log.1`, `error.log.2.gz` y `other_vhosts_access.log`.

De todos ellos, los más relevantes para esta fase son `access.log`, con un tamaño lógico de `111514` bytes, y `error.log`, con un tamaño lógico de `1369` bytes. Aunque en esta memoria no se reproduce íntegramente el contenido de ambos ficheros, sí se consultan entradas relevantes de `access.log` para reconstruir la secuencia del incidente. Su presencia confirma que el sistema conservaba trazas persistentes de actividad web dentro de la ventana temporal de interés.

Además de los logs, los metadatos del propio directorio WordPress y del subdirectorio `wp-content` aportan información temporal útil. En concreto, las marcas asociadas a `uploads`, `wp-config.php` e `index.html` ayudan a situar mejor la secuencia de actividad observada en el sitio.

## 5. Cronología de disco

A partir de los metadatos revisados, se puede reconstruir la siguiente secuencia básica de hechos:


| Nº ev. | Evento                                       | Cuándo ocurrió           | Artefacto                                               | Interpretación                                                           |
| ------ | -------------------------------------------- | ------------------------ | ------------------------------------------------------- | ------------------------------------------------------------------------ |
| E-01   | Presencia de la instalación WordPress        | Anterior al incidente    | /img_Disc.E01/var/www/html/wordpress/                   | El servidor alojaba una instalación WordPress operativa.                 |
| E-02   | Existencia del directorio uploads            | 20/07/2018 12:06:20 CEST | /img_Disc.E01/var/www/html/wordpress/wp-content/uploads | El directorio de subidas estaba disponible y en uso.                     |
| E-03   | Acceso posterior a uploads                   | 23/07/2018 13:08:48 CEST | /img_Disc.E01/var/www/html/wordpress/wp-content/uploads | Compatible con actividad sobre la zona de archivos subidos.              |
| E-04   | Acceso a wp-config.php                       | 23/07/2018 13:26:39 CEST | /img_Disc.E01/var/www/html/wordpress/wp-config.php      | Archivo accedido durante la franja temporal del incidente.               |
| E-05   | Cambio en el directorio raíz de WordPress    | 23/07/2018 14:00:15 CEST | /img_Disc.E01/var/www/html/wordpress/                   | El directorio refleja actividad coincidente con la alteración del sitio. |
| E-06   | Creación de index.html                       | 23/07/2018 14:00:15 CEST | /img_Disc.E01/var/www/html/wordpress/index.html         | Indicio fuerte de incorporación de una nueva portada.                    |
| E-07   | Modificación de index.html                   | 23/07/2018 14:00:18 CEST | /img_Disc.E01/var/www/html/wordpress/index.html         | Compatible con la inserción final del contenido visible.                 |
| E-08   | Acceso a index.html                          | 23/07/2018 14:00:25 CEST | /img_Disc.E01/var/www/html/wordpress/index.html         | Compatible con una comprobación posterior del resultado.                 |
| E-09   | Persistencia de trazas web tras el incidente | 24/07/2018 07:19:11 CEST | /img_Disc.E01/var/log/apache2/access.log                | El sistema seguía conservando registros después de los hechos.           |


## 6. Contexto web

Las capturas incluidas como hallazgos muestran una fase previa de reconocimiento sobre el sitio `ganga.site`. En ellas se observan peticiones automatizadas orientadas a enumerar recursos del sitio y a localizar posibles archivos sensibles.

![reconocimiento](/hallazgos/Disco/capturas/reconocimiento.png)

También aparece una ruta especialmente relevante:

```text
/wp-content/plugins/reflex-gallery/admin/scripts/FileUploader/php.php?Year=2018&Month=07
```

Esa ruta apunta al componente `FileUploader` del plugin ReFlex Gallery. Además, en otras capturas se observan accesos a archivos PHP dentro de `wp-content/uploads/2018/07/`, lo que encaja con una posible secuencia de subida y acceso posterior a esos ficheros.

En cualquier caso, conviene precisar que esta parte del informe no presenta esos datos como hallazgos extraídos directamente del CSV de disco, sino como contexto complementario aportado por las capturas asociadas al caso. El análisis de disco, por su parte, sí respalda la existencia de actividad sobre `uploads` y la aparición posterior de `index.html` en la raíz del sitio.

## 7. Ficheros subidos y ejecución

En el directorio de subidas correspondiente al mes de julio de 2018 se localizaron varios ficheros PHP con nombres aleatorios:

```text
/img_Disc.E01/var/www/html/wordpress/wp-content/uploads/2018/07/
```

Este hallazgo es relevante porque `wp-content/uploads` debería contener principalmente recursos estáticos, como imágenes o documentos subidos a WordPress. La presencia de ficheros `.php` en esta ruta es anómala y encaja con el vector observado en el apartado anterior.

Los ficheros identificados en el CSV del directorio `07` son los siguientes:


| Nº ev. | Fichero             | Ruta original                                                                       | MAC time                                                                                 | Tamaño lógico | Estado                      |
| ------ | ------------------- | ----------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ------------- | --------------------------- |
| E-10   | PLoeJFOEVoc.php     | /img_Disc.E01/var/www/html/wordpress/wp-content/uploads/2018/07/PLoeJFOEVoc.php     | M/C/A/Cr: 23/07/2018 16:22:37 CEST                                                       | 102 bytes     | Unallocated, meta Allocated |
| E-11   | vmGAbaiewrSSuMs.php | /img_Disc.E01/var/www/html/wordpress/wp-content/uploads/2018/07/vmGAbaiewrSSuMs.php | M: 24/07/2018 01:59:00 CEST; C/A: 24/07/2018 02:46:56 CEST; Cr: 24/07/2018 02:46:54 CEST | 106824 bytes  | Unallocated, meta Allocated |
| E-12   | XLPYhlEtQOyiMKb.php | /img_Disc.E01/var/www/html/wordpress/wp-content/uploads/2018/07/XLPYhlEtQOyiMKb.php | M: 23/07/2018 20:34:03 CEST; C/A: 24/07/2018 02:46:56 CEST; Cr: 24/07/2018 02:46:55 CEST | 4257532 bytes | Unallocated, meta Allocated |
| E-13   | yDdoSpsx.php        | /img_Disc.E01/var/www/html/wordpress/wp-content/uploads/2018/07/yDdoSpsx.php        | M: 24/07/2018 01:59:00 CEST; C/A: 24/07/2018 02:46:56 CEST; Cr: 24/07/2018 02:46:54 CEST | 109196 bytes  | Unallocated, meta Allocated |


El estado `Unallocated` indica que los ficheros no estaban activos en la vista normal del sistema de ficheros en el momento de la extracción, aunque sus metadatos seguían siendo recuperables. Esto puede deberse a borrado posterior, limpieza del atacante o recuperación desde espacio no asignado.

Además de los metadatos de disco, las trazas de Apache muestran accesos posteriores a ficheros PHP dentro de esa misma ruta. Entre los nombres observados aparecen `PSMOfbPom.php`, `yDdoSpsx.php`, `XLPYhlEtQOyiMKb.php`, `vmGAbaiewrSSuMs.php` y `PLoeJFOEVoc.php`.

La secuencia es importante: primero se observan peticiones `POST` contra el componente `FileUploader/php.php` y, a continuación, peticiones `GET` contra ficheros PHP alojados en `wp-content/uploads/2018/07/`. Esta relación permite interpretar que no solo se subieron ficheros, sino que posteriormente fueron invocados desde el servidor web.

Por su ubicación, extensión y relación temporal con las peticiones de explotación, estos ficheros son compatibles con webshells o scripts PHP utilizados para ejecutar acciones posteriores en el servidor. En particular, `PLoeJFOEVoc.php` destaca por aparecer asociado a la fase final antes de la comprobación del defacement, por lo que se considera un artefacto relevante dentro de la cadena de intrusión.

![archivos_subidos](/hallazgos/Disco/capturas/archivos_subidos.png)

## 8. Modificación del sitio

El artefacto principal asociado al defacement es el fichero:

```text
/img_Disc.E01/var/www/html/wordpress/index.html
```

En los metadatos del directorio raíz de WordPress aparece con los siguientes valores:

| Nº ev. | Fichero | Ruta original | MAC time | Tamaño lógico | Estado |
| --- | --- | --- | --- | ---: | --- |
| E-14 | `index.html` | `/img_Disc.E01/var/www/html/wordpress/index.html` | M/C: `23/07/2018 14:00:18 CEST`; A: `23/07/2018 14:00:25 CEST`; Cr: `23/07/2018 14:00:15 CEST` | `259510` bytes | `Allocated` |

Estas marcas temporales son coherentes con la aparición de una nueva portada en la raíz del sitio. El fichero fue creado a las `14:00:15 CEST`, modificado tres segundos después y accedido a las `14:00:25 CEST`, lo que encaja con una escritura breve seguida de una comprobación del resultado.

El contenido recuperado de `index.html` no corresponde a una página normal de WordPress. Se trata de una página de defacement con el texto:

```text
- This Website Was Hacked -
```

Además, el fichero contiene una imagen incrustada en Base64 dentro del propio HTML. Esto explica su tamaño elevado y permite que la página alterada se muestre sin depender de recursos externos.

Las capturas asociadas muestran tanto el reemplazo del `index.html` como el resultado visual de la página alterada.

![remplazo_index](/hallazgos/Disco/capturas/remplazo_index.png)

![pagina_modificada](/hallazgos/Disco/capturas/pagina_modificada.png)

## 9. Secuencia reconstruida

A partir de los metadatos del disco, de los logs de Apache y de las capturas disponibles, la secuencia más probable del incidente es la siguiente:

| Nº ev. | Evento | Cuándo ocurrió | Artefacto | Interpretación |
| --- | --- | --- | --- | --- |
| E-15 | Reconocimiento de WordPress | `23/07/2018 11:08:35 UTC` aprox. | `access.log`, captura `reconocimiento` | Escaneo automatizado con `WPScan v2.9.5-dev` desde `94.242.54.22`. |
| E-16 | Enumeración del plugin ReFlex Gallery | `23/07/2018 11:10:18 UTC` aprox. | `access.log` | Peticiones a rutas del plugin, incluyendo `readme.txt` y recursos de `reflex-gallery`. |
| E-17 | Primera subida mediante FileUploader | `23/07/2018 11:20:26 UTC` | `access.log`, captura `exploit` | Petición `POST` a `FileUploader/php.php?Year=2018&Month=07` desde `94.242.54.22`. |
| E-18 | Ejecución de fichero PHP subido | `23/07/2018 11:20:28 UTC` | `access.log` | Acceso a `/wp-content/uploads/2018/07/PSMOfbPom.php`. |
| E-19 | Nuevas subidas y accesos a PHP | `23/07/2018 11:23:04` - `11:25:35 UTC` | `access.log`, CSV del directorio `07` | Aparición y ejecución de `yDdoSpsx.php`, `XLPYhlEtQOyiMKb.php` y `vmGAbaiewrSSuMs.php`. |
| E-20 | Ejecución de `PLoeJFOEVoc.php` | `23/07/2018 11:54:34 UTC` | `access.log`, CSV del directorio `07` | Petición `POST` al componente vulnerable y acceso posterior al PHP desde `88.0.112.115`. |
| E-21 | Verificación del resultado | `23/07/2018 12:00:25 UTC` | `access.log` | Acceso a `/` desde `88.0.112.115` con respuesta de `191819` bytes. |
| E-22 | Creación y modificación del defacement | `23/07/2018 14:00:15` - `14:00:18 CEST` | `wordpress-20260415064839.csv` | Creación y modificación de `/var/www/html/wordpress/index.html`. |
| E-23 | Acceso al `index.html` alterado | `23/07/2018 14:00:25 CEST` | `wordpress-20260415064839.csv` | Acceso al fichero tras su creación/modificación. |

Al comparar logs y metadatos se debe tener en cuenta que Apache registra las horas en UTC, mientras que los CSV de disco aparecen en CEST. Aun así, existe alguna diferencia temporal adicional en los ficheros PHP recuperados, especialmente en aquellos que figuran como `Unallocated`. Esta discrepancia puede explicarse por recuperación desde espacio no asignado, actualización posterior de metadatos, borrado de ficheros o desajuste temporal entre fuentes.

Lo importante es que la correlación de rutas, nombres de fichero y orden de eventos mantiene una secuencia coherente: reconocimiento, subida de PHP, ejecución del PHP subido y modificación de la portada.

## 10. Hipótesis del compromiso

La hipótesis más consistente es que el atacante identificó una instalación WordPress vulnerable y aprovechó el componente `FileUploader` del plugin ReFlex Gallery para subir ficheros PHP al directorio de `uploads`.

La causa raíz técnica parece estar en la falta de una validación eficaz del tipo de fichero subido por ese componente. En una instalación WordPress normal, el directorio `wp-content/uploads` debería servir contenido estático, no ejecutar scripts PHP. El hecho de que se hayan podido cargar e invocar ficheros `.php` en esa ruta apunta a una subida arbitraria de ficheros con ejecución posterior.

La cadena de compromiso reconstruida sería:

```text
Reconocimiento con WPScan desde 94.242.54.22
Identificación del plugin reflex-gallery
POST a FileUploader/php.php con Year=2018&Month=07
Subida de ficheros PHP a /wp-content/uploads/2018/07/
Ejecución de los PHP subidos mediante peticiones GET
Uso de la webshell para modificar /var/www/html/wordpress/index.html
Verificación pública del defacement
```

No se han encontrado indicios suficientes para afirmar que el atacante necesitara credenciales válidas de WordPress o acceso SSH al servidor. La actividad observada es compatible con ejecución a través del servidor web, previsiblemente bajo los privilegios del proceso Apache/PHP.

En un entorno Apache/PHP como el observado, ese contexto de ejecución suele corresponder al usuario del servicio web, normalmente `www-data`. Por tanto, con la evidencia disponible, el atacante no parece haber obtenido una shell SSH real, sino capacidad de ejecución a través de scripts PHP servidos por la aplicación web.

También se revisaron los registros `auth.log` y `auth.log.1`. En ellos aparecen accesos legítimos del usuario `ubuntu` desde `23.226.128.37` durante tareas de administración previas, pero no se ha localizado un inicio de sesión SSH exitoso desde `94.242.54.22` ni desde `88.0.112.115` durante la ventana del ataque.

Por tanto, el compromiso parece limitarse, con la evidencia disponible, al vector web. No se han localizado pruebas concluyentes de exfiltración de datos, aunque el acceso mediante PHP pudo haber permitido al atacante consultar otros ficheros sensibles del sitio, como `wp-config.php`. La finalidad observada apunta principalmente a notoriedad y alteración pública del sitio, ya que el resultado visible fue una página de defacement.

## 11. Conclusión

El análisis de disco confirma que el servidor `ganga.site` sufrió un defacement el 23 de julio de 2018. La evidencia más sólida apunta al abuso del componente `FileUploader/php.php` del plugin ReFlex Gallery para subir y ejecutar ficheros PHP dentro de:

```text
/var/www/html/wordpress/wp-content/uploads/2018/07/
```

Los principales elementos que sostienen esta conclusión son la actividad de reconocimiento con WPScan, las peticiones `POST` al componente vulnerable, los accesos posteriores a ficheros PHP en el directorio de subidas, la presencia de esos ficheros en los metadatos de disco y la creación/modificación de `index.html` con contenido de defacement.

La IP `94.242.54.22` aparece vinculada al reconocimiento y a las primeras fases de explotación. La IP `88.0.112.115` aparece en fases posteriores, incluyendo nuevas subidas, accesos a webshells y verificación de la página principal alterada. En cambio, la IP `23.226.128.37` queda asociada a administración legítima previa del servidor y no al compromiso web.

Como medidas correctivas, se recomienda eliminar o actualizar el plugin ReFlex Gallery, borrar los ficheros `.php` no esperados dentro de `wp-content/uploads`, impedir la ejecución de PHP en directorios destinados a contenido estático, revisar todos los ficheros modificados durante la ventana del incidente, rotar credenciales de WordPress y base de datos, auditar plugins abandonados o sin mantenimiento, y desplegar control de integridad sobre ficheros críticos como `index.php`, `index.html`, `.htaccess` y los directorios de plugins. Herramientas como `AIDE` o `Tripwire` podrían ayudar a detectar cambios no autorizados en futuras ocasiones.
