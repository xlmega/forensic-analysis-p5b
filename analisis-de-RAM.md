# Memoria de análisis de RAM

## 1. Alcance y metodología

Este documento resume el análisis del volcado `RAM.bin`. El objetivo es reconstruir la actividad relevante observada en memoria, identificar indicios de compromiso y dejar trazabilidad de las evidencias principales sin repetir todo el proceso operativo.

El análisis se ha realizado con Volatility 3, usando símbolos Linux locales en `~/.volatility3/symbols`, y con búsquedas de cadenas sobre la memoria. No se ha usado un perfil manual de Volatility 2.

## 2. Integridad de la evidencia

Se calcularon hashes sobre el volcado de memoria para identificar la evidencia analizada:

| Fichero | MD5 | SHA1 |
| --- | --- | --- |
| `RAM.bin` | `e063c257d2f41ddee65ea1fdabe64e95` | `bc2ebb435e75b3406280a2967b1c2696fc3e160a` |

Estos valores se han calculado para identificar de forma unívoca la evidencia utilizada durante el análisis y preservar su trazabilidad, y se puede comprobar que son coincidentes con las proporcionadas inicialmente. 

Evidencias generadas durante el trabajo:

```text
hallazgos/00-hashes-md5.txt
hallazgos/00-hashes-sha1.txt
```

## 3. Sistema analizado

El banner de memoria identifica un sistema Ubuntu en AWS:

```text
Linux version 4.4.0-1061-aws
Ubuntu 4.4.0-1061.70-aws
4.4.131
```
Volatility 3 necesitaba los símbolos del kernel específico para interpretar correctamente la memoria, por lo que en el anexo técnico se explica cómo se generó el fichero JSON de símbolos necesario para el análisis.

[Anexo técnico](/Anexo-tecnico-RAM.md)

La IP local del servidor era `172.31.47.60`, asociada a la interfaz `eth0`, que estaba activa en el momento de la captura.

![Dirección IP del servidor](hallazgos/RAM/capturas/04-direccion-ip-servidor.png)

## 4. Procesos y adquisición de memoria

La enumeración de procesos muestra un servidor Apache activo con un proceso maestro `apache2` PID `27428` y varios procesos hijo ejecutándose como `www-data`. También se observa una sesión SSH activa que termina en una shell `bash` y en la ejecución de `sudo` e `insmod`.

![Árbol de procesos Apache y SSH](hallazgos/RAM/capturas/01-arbol-procesos-apache-ssh.png)

Las líneas de comandos observadas confirman que `insmod` cargó el módulo LiME mediante:

```text
sudo insmod ./lime-4.4.0-1061-aws.ko path=memoria.bin format=lime
```

Esta actividad encaja con la adquisición de la memoria y no se interpreta como maliciosa por sí sola.

![Comandos de procesos y carga de LiME](hallazgos/RAM/capturas/02-comandos-procesos-lime.png)

También se localizó el módulo `lime` cargado en el sistema. Este punto es importante porque permite interpretar la adquisición del volcado como una actuación del administrador y no, por sí misma, como actividad maliciosa.

![Módulo LiME cargado](hallazgos/RAM/capturas/06-modulo-lime-cargado.png)


## 5. Servicios y red

La evidencia revisada muestra Apache escuchando en los puertos `80` y `443`, por lo que el servidor tenía expuestos servicios web HTTP/HTTPS. En la captura también aparece una conexión SSH establecida desde `23.226.128.37` hacia `172.31.47.60:22`.

![Conexiones de red](hallazgos/RAM/capturas/03-conexiones-red-sockstat.png)

La IP `23.226.128.37` aparece vinculada a la sesión SSH y a la adquisición de memoria, por lo que se mantiene separada de la actividad web sospechosa.

## 6. Contexto web recuperado

El historial de Bash confirma que el servidor estaba preparado como entorno Apache/PHP/WordPress para el dominio `ganga.site`. También aparecen comandos de instalación de WordPress, configuración de certificados y conexión a una base de datos RDS.

![Historial Bash de WordPress y LiME](hallazgos/RAM/capturas/07-historial-bash-wordpress-lime.png)

Entre los artefactos de memoria se localizaron elementos coherentes con ese entorno:

| Artefacto | Interpretación |
| --- | --- |
| `/home/ubuntu/wordpress-4.8.1.tar.gz` | Paquete de WordPress. |
| `/home/ubuntu/reflex-gallery.3.1.3.zip` | Plugin ReFlex Gallery. |
| `/var/log/apache2/access.log` | Log principal de peticiones web. |
| `/var/log/apache2/error.log` | Log de errores de Apache/PHP. |
| `/usr/lib/apache2/modules/libphp7.0.so` | Módulo PHP cargado en Apache. |

![Ficheros abiertos de Apache](hallazgos/RAM/capturas/05-ficheros-abiertos-logs-apache.png)

![Artefactos web en page cache](hallazgos/RAM/capturas/08-pagecache-wordpress-reflex-php.png)


## 7. Indicios en procesos Apache

En los procesos de Apache `malfind` detectó regiones anónimas con permisos `rwx` en procesos Apache, concretamente en los PID `5573`, `6262` y `6266`.

![Regiones sospechosas en Apache](hallazgos/RAM/capturas/09-malfind-apache-rwx.png)

Este hallazgo es relevante porque aparece en procesos del servidor web, pero no confirma malware por sí solo. En entornos PHP pueden existir regiones dinámicas legítimas, por lo que el valor del hallazgo está en su correlación con el resto de evidencias.

## 8. Actividad web sospechosa

Las búsquedas de cadenas en RAM aportan la evidencia más fuerte del compromiso. Se observó actividad de reconocimiento con `WPScan v2.9.5-dev` desde la IP `94.242.54.22`, incluyendo búsquedas de ficheros sensibles como:

```text
database.sql
backup.sql
wp-content/debug.log
wp-config.php.save
wp-config.php.bak
```

![Reconocimiento con WPScan desde 94.242.54.22](hallazgos/RAM/capturas/12-wpscan-ficheros-sensibles-94.png)

Además, se localizaron cadenas relacionadas con el plugin ReFlex Gallery y su componente de subida:

```text
/wp-content/plugins/reflex-gallery/admin/scripts/FileUploader/php.php?Year=2018&Month=07
/var/www/html/wordpress/wp-content/uploads/2018/07/
```

![Cadenas de ReFlex Gallery](hallazgos/RAM/capturas/10-strings-reflex-gallery.png)

En los filtrados aparecen peticiones `POST` hacia `FileUploader/php.php` y accesos posteriores a ficheros PHP en el directorio de subidas de WordPress. Entre los nombres observados están:

```text
PSMOfbPom.php
XLPYhlEtQOyiMKb.php
yDdoSpsx.php
PLoeJFOEVoc.php
vmGAbaiewrSSuMs.php
```

También aparecen respuestas de subida correcta, por ejemplo:

```text
{"success":true,"fileName":"\/2018\/07\/XLPYhlEtQOyiMKb.php"}
{"success":true,"fileName":"\/2018\/07\/PSMOfbPom.php"}
```

![Peticiones POST a FileUploader y accesos a PHP subidos](hallazgos/RAM/capturas/13-post-fileuploader-uploads-php.png)

![Subida de PHP mediante FileUploader](hallazgos/RAM/capturas/11-strings-subida-php-fileuploader.png)

Tomados en conjunto, estos artefactos son compatibles con el uso del componente `FileUploader` para subir ficheros PHP al directorio de subidas de WordPress y acceder a ellos después.

## 9. Trazas de ejecución de payload

En memoria se localizaron cadenas asociadas a ejecución PHP evaluada y funciones `stdapi_*` vinculadas a:

```text
/var/www/html/wordpress/wp-content/uploads/2018/07/vmGAbaiewrSSuMs.php
```

Entre las cadenas relevantes aparecen capacidades de sistema, procesos, ficheros y red, como:

```text
stdapi_fs_delete
stdapi_fs_search
stdapi_sys_process_execute
channel_create_stdapi_net_tcp_client
tcp://94.242.54.22:443
```

A partir de estos hallazgos, puede sostenerse que en memoria quedaron trazas compatibles con un payload PHP con capacidades posteriores a la subida del fichero. La referencia `tcp://94.242.54.22:443` refuerza la relación entre la IP sospechosa y la actividad posterior al compromiso.

![Funciones stdapi asociadas al PHP subido](hallazgos/RAM/capturas/14-stdapi-payload-php-red.png)

![Detalle de stdapi y comunicación hacia 94.242.54.22:443](hallazgos/RAM/capturas/15-stdapi-payload-php-detalle.png)

## 10. Comprobación de logs en memoria

Se revisaron páginas de memoria asociadas al análisis de `pagecache.InodePages`, asociadas a `/var/log/apache2/access.log`. Se observaron 28 páginas con `DumpSafe=True`, aunque la ejecución no generó un fichero textual adicional porque la columna `Output File` aparece como `N/A`.

Este resultado confirma que parte del `access.log` estaba residente en memoria, pero la reconstrucción de la actividad web se apoya principalmente en las cadenas extraídas y filtradas.


## 11. Cronología de RAM

A partir de las evidencias observadas en memoria, se puede reconstruir la siguiente secuencia:

| Nº ev. | Evento | Cuándo ocurrió | Artefacto / fuente | Interpretación |
| --- | --- | --- | --- | --- |
| E-01 | Entorno WordPress y Apache presente en memoria | Momento de la adquisición | Historial Bash, artefactos en memoria | El servidor mantenía un entorno web activo y configurado. |
| E-02 | Carga del módulo LiME | Momento previo a la adquisición | Comando `insmod`, módulo `lime` | Adquisición de memoria realizada por el administrador. |
| E-03 | Reconocimiento con WPScan desde `94.242.54.22` | 23/07/2018 11:08:40-11:08:42 +0000 | Cadenas recuperadas en memoria | Enumeración de ficheros sensibles sobre `ganga.site`. |
| E-04 | Peticiones `POST` a `FileUploader/php.php` | 23/07/2018 11:23:04-11:54:34 +0000 | Filtrado de peticiones HTTP en memoria | Actividad compatible con subidas de archivos. |
| E-05 | Accesos a PHP en `uploads/2018/07/` | Misma ventana temporal | Filtrado de peticiones HTTP en memoria | Ejecución o comprobación posterior de ficheros subidos. |
| E-06 | Trazas de `eval()'d code` y `stdapi_*` sobre `vmGAbaiewrSSuMs.php` | Persistente en memoria al capturarla | Cadenas `stdapi` y rutas recuperadas | Indicios de ejecución de un payload PHP. |
| E-07 | Referencia a `tcp://94.242.54.22:443` | Persistente en memoria al capturarla | Cadenas recuperadas | Posible comunicación de red asociada al payload. |

Esta cronología no pretende cerrar el incidente completo. Su función es ordenar la actividad que puede sostenerse a partir de la memoria RAM analizada.

## 12. Pruebas realizadas y resultados negativos

Además de los hallazgos positivos, también conviene dejar constancia de varias comprobaciones cuyo resultado fue limitado o no concluyente:

- La existencia de regiones `rwx` en procesos `apache2` no permite afirmar por sí sola la presencia de malware.
- El resultado conservado de `pagecache.InodePages` no generó un fichero adicional de salida, ya que `Output File` aparece como `N/A`.
- A partir exclusivamente de la RAM no puede confirmarse de forma definitiva el defacement visible del sitio web.
- La memoria permite sostener la subida y posible ejecución de PHP en `uploads`, pero no reconstruye por sí sola todo el contenido final alterado del sitio.
- La atribución completa del incidente requiere correlacionar esta fase con el análisis de disco y con el informe forense global.

Incluir estos resultados negativos ayuda a delimitar el alcance real de la memoria y evita atribuir a la evidencia volátil una capacidad probatoria mayor de la que realmente tiene.

## 13. Hipótesis del vector de compromiso

La hipótesis más consistente es el abuso del componente `FileUploader/php.php` del plugin ReFlex Gallery para subir ficheros PHP al directorio de subidas de WordPress y ejecutarlos después.

Secuencia reconstruida a partir de RAM:

```text
WPScan desde 94.242.54.22
POST a FileUploader/php.php
Subida de PHP a /wp-content/uploads/2018/07/
GET posterior a los PHP subidos
Ejecución con trazas eval()'d code, stdapi_* y tcp://94.242.54.22:443
```

No se afirma defacement únicamente con la RAM. Para confirmarlo sería necesario analizar disco, contenido web y logs completos.

## 14. Conclusión

El análisis de RAM permite sostener que el servidor era un WordPress sobre Apache/PHP y que sufrió actividad web sospechosa desde `94.242.54.22`. La evidencia más relevante es la combinación de reconocimiento con WPScan, uso de `FileUploader/php.php`, subida de ficheros PHP en `uploads/2018/07`, accesos posteriores a esos ficheros y trazas de ejecución con funciones `stdapi_*`.

La IP `23.226.128.37` aparece ligada a la sesión SSH y a la adquisición de memoria mediante LiME, por lo que no se considera el origen principal del compromiso web con la evidencia disponible.

La fase de RAM queda cerrada con indicios sólidos de explotación web. El siguiente análisis debería centrarse en disco para recuperar los PHP subidos, validar su contenido y revisar los logs completos de Apache.