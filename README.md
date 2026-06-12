# Informe forense


## Índice

- [Informe forense](#informe-forense)
	- [Índice](#índice)
	- [Glosario](#glosario)
	- [1. Introducción](#1-introducción)
		- [1.1 Resumen ejecutivo](#11-resumen-ejecutivo)
		- [1.2. Origen de la solicitud](#12-origen-de-la-solicitud)
		- [1.3 Presentación de los firmantes](#13-presentación-de-los-firmantes)
		- [1.4 Juramento](#14-juramento)
			- [1.4.1 Fundamentos del análisis](#141-fundamentos-del-análisis)
	- [2. Objetivos](#2-objetivos)
	- [3. Evidencias](#3-evidencias)
		- [3.1 Evidencia 1: Imagen de disco](#31-evidencia-1-imagen-de-disco)
		- [3.2 Evidencia 2: Imagen de RAM](#32-evidencia-2-imagen-de-ram)
		- [3.3 Hallazgos por evidencia](#33-hallazgos-por-evidencia)
			- [3.3.1 Hallazgos de la evidencia de disco](#331-hallazgos-de-la-evidencia-de-disco)
			- [3.3.2 Hallazgos de la evidencia de ram](#332-hallazgos-de-la-evidencia-de-ram)
	- [4. Análisis](#4-análisis)
		- [4.1 Herramientas utilizadas](#41-herramientas-utilizadas)
		- [4.2 Análisis de hallazgos](#42-análisis-de-hallazgos)
			- [4.2.1 Análisis de memoria RAM](#421-análisis-de-memoria-ram)
			- [4.2.2 Identificación del vector de ataque](#422-identificación-del-vector-de-ataque)
			- [4.2.3 Identificación del origen del ataque](#423-identificación-del-origen-del-ataque)
			- [4.2.4 Lectura y exposición de información sensible](#424-lectura-y-exposición-de-información-sensible)
			- [4.2.5 Actividad SSH asociada](#425-actividad-ssh-asociada)
			- [4.2.6 Análisis de disco: registros de Apache](#426-análisis-de-disco-registros-de-apache)
			- [4.2.7 Análisis de disco: código vulnerable](#427-análisis-de-disco-código-vulnerable)
			- [4.2.8 Correlación entre memoria y disco](#428-correlación-entre-memoria-y-disco)
			- [4.2.9 Alcance e impacto del incidente](#429-alcance-e-impacto-del-incidente)
		- [4.3 Línea temporal](#43-línea-temporal)
			- [Línea temporal del incidente](#línea-temporal-del-incidente)
		- [4.4 Representación gráfica del incidente](#44-representación-gráfica-del-incidente)
			- [4.4.1 Tabla de actores](#441-tabla-de-actores)
	- [5. Conclusiones](#5-conclusiones)
		- [5.1 Conclusiones](#51-conclusiones)
		- [5.2 Firma de los peritos](#52-firma-de-los-peritos)


## Glosario

- **Análisis forense digital:** actuación técnica consistente en la identificación, preservación, examen e interpretación de evidencias digitales, con el fin de esclarecer hechos relevantes y documentarlos de forma válida desde el punto de vista probatorio.

- **Ataque de defacement:** alteración no autorizada de la apariencia o del contenido visible de un sitio web, de forma que la información legítima es sustituida por otra distinta, normalmente con finalidad reivindicativa, intimidatoria o meramente disruptiva.

- **Aplicación web:** sistema informático accesible a través de un navegador de Internet, alojado en un servidor, que permite prestar servicios o mostrar contenidos a los usuarios.

- **Compromiso del sistema:** situación en la que un sistema informático ha sido accedido, alterado o utilizado sin autorización, total o parcialmente, por un tercero.

- **Dirección IP:** identificador numérico asignado a un dispositivo conectado a una red, que permite asociar técnicamente determinadas comunicaciones o conexiones con un origen o destino concreto.

- **Ejecución remota de código:** capacidad de un tercero para conseguir que un sistema ejecute instrucciones o archivos no autorizados, pudiendo con ello alterar su funcionamiento o tomar control de determinadas funciones.

- **Evidencia digital:** cualquier dato o información en formato electrónico susceptible de ser analizado y utilizado para acreditar, reconstruir o contextualizar unos hechos.

- **Exfiltración de datos:** extracción, transferencia o sustracción no autorizada de información desde un sistema hacia un destino externo.

- **Fichero malicioso:** archivo introducido o utilizado con finalidad ilícita o no autorizada, capaz de ejecutar acciones contrarias a la seguridad, integridad o disponibilidad del sistema.

- **Integridad de la evidencia:** cualidad que garantiza que una evidencia digital no ha sido alterada desde su obtención, manteniendo su contenido original de forma verificable.

- **Log o registro:** archivo generado automáticamente por un sistema o servicio informático en el que quedan anotadas actividades, eventos, accesos o errores ocurridos durante su funcionamiento.

- **Memoria RAM:** memoria volátil del sistema en la que se almacenan temporalmente procesos, conexiones y datos en uso en el momento de la adquisición, siendo de especial relevancia para reconstruir actividad en ejecución.

- **Plugin:** componente adicional de software que amplía funcionalidades de una aplicación principal, pudiendo introducir riesgos de seguridad si presenta vulnerabilidades o configuraciones inadecuadas.

- **Servidor web:** equipo o sistema que aloja páginas, aplicaciones o servicios accesibles a través de Internet o de una red interna.

- **Subida arbitraria de archivos:** vulnerabilidad que permite cargar ficheros al servidor sin los controles de seguridad adecuados, posibilitando la introducción de contenido ejecutable o no autorizado.

- **Vector de entrada:** mecanismo, vulnerabilidad o vía técnica empleada por el atacante para acceder inicialmente al sistema comprometido.

- **Webshell:** archivo o script malicioso, normalmente accesible mediante navegador, que permite al atacante ejecutar órdenes o gestionar acciones sobre el servidor comprometido.

- **WordPress:** sistema de gestión de contenidos ampliamente utilizado para la publicación y administración de sitios web, susceptible de incorporar componentes adicionales como temas y plugins.


## 1. Introducción
    
### 1.1 Resumen ejecutivo

Del examen técnico-forense practicado sobre la imagen de disco y el volcado de memoria RAM correspondiente al servidor analizado, se desprende la existencia de un incidente de seguridad consistente en el acceso no autorizado al entorno web corporativo y la posterior alteración ilegítima de su contenido visible. Los indicios técnicos observados permiten concluir, con suficiente solidez pericial, que el sitio web alojado sobre WordPress fue objeto de un ataque de tipo defacement, materializado mediante la modificación del fichero `index.html`, con la consiguiente sustitución de la presentación ordinaria de la página principal.

La causa inmediata del compromiso se vincula a la explotación de una vulnerabilidad presente en el plugin ReFlex Gallery, concretamente en su componente `FileUploader`, cuya deficiente validación de archivos permitió la subida de ficheros PHP ejecutables a una ruta destinada, por su naturaleza, al almacenamiento de contenidos estáticos. Tal circunstancia posibilitó la introducción de archivos maliciosos en el directorio `/wp-content/uploads/2018/07/`, así  como su posterior ejecución  desde el propio servidor web bajo el contexto del servicio Apache. 

La correlación de artefactos de memoria, registros de Apache y metadatos del sistema de archivos permite reconstruir una secuencia fáctica técnicamente coherente, integrada por una fase de reconocimiento previo del entorno WordPress, una fase de explotación del componente vulnerable, la subida de ficheros PHP, su ejecución remota y, finalmente, la alteración visible del contenido del portal. Asimismo, el origen técnico de la actividad maliciosa se asocia de forma consistente con la dirección IP **94.242.54.22**, se observa tanto en acciones de reconocimiento automatizado como en peticiones directamente vinculadas con la explotación del vector identificado.

En lo relativo al alcance del incidente, no se han obtenido evidencias concluyentes que permitan afirmar, con el grado de certeza exigible en sede pericial, la existencia de exfiltración efectiva de información, compromiso de credenciales administrativas del sistema base o persistencia avanzada a nivel de sistema operativo. No obstante, sí queda acreditada la ejecución no autorizada de código en la capa de aplicación web, con capacidad potencial de acceso a información sensible del entorno WordPress, por lo que el riesgo técnico derivado del incidente no puede considerarse irrelevante.

Desde la perspectiva del perjuicio causado, el impacto principal recae sobre la integridad del servicio, la confianza de terceros y la imagen pública de la entidad titular del sitio, al haberse producido una modificación no consentida del contenido accesible a clientes y usuarios. En términos periciales, los hallazgos obtenidos resultan compatibles con una intrusión externa circunscrita principalmente al entorno de la aplicación web, sin que, a la fecha del análisis, conste prueba bastante de una afectación más extensa del sistema comprometido.

En consecuencia, procede recomendar la inmediata retirada o actualización del componente vulnerable, la erradicación de los ficheros maliciosos detectados, la revisión íntegra de la instalación WordPress y la implantación de medidas de contención, monitorización y endurecimiento orientadas a impedir nuevas ejecuciones de código en directorios de subida y a preservar futuras evidencias digitales conforme a cadena de custodia.

### 1.2. Origen de la solicitud      

La presente actuación pericial trae causa de la comunicación efectuada por la entidad afectada, tras tener conocimiento de una alteración no autorizada en el contenido visible de su sitio web corporativo. Dicha circunstancia fue advertida inicialmente a través de las manifestaciones de varios clientes, quienes pusieron en conocimiento de la mercantil que, al acceder a la página oficial, esta mostraba un contenido distinto del legítimamente dispuesto por su titular.

Ante tales hechos, y siendo los mismos compatibles, en una primera valoración, con un incidente de seguridad de naturaleza intencional susceptible de encuadrarse en un ataque de tipo defacement, la entidad interesada acordó recabar la intervención de este equipo pericial a fin de proceder al examen técnico de las evidencias digitales disponibles y a la reconstrucción objetiva de lo sucedido.

En consecuencia, la empresa encomendó a este equipo pericial la emisión del correspondiente dictamen técnico-forense con las finalidades siguientes:

- Identificar y validar, desde una perspectiva técnico-pericial, el vector de entrada empleado para el acceso no autorizado al entorno web.

- Determinar el alcance material del incidente, valorando la afectación producida sobre los activos digitales comprometidos y la eventual exposición o acceso indebido a información alojada en el sistema.

- Reconstruir la secuencia cronológica de los hechos investigados, a fin de delimitar las actuaciones atribuidas al tercero interviniente, comprobar la posible subsistencia de mecanismos de persistencia y verificar la existencia de accesos no autorizados.

La presente intervención se desarrolla, por tanto, en el marco de una investigación técnico-forense orientada a la constatación objetiva de los hechos, al análisis de su relevancia desde la perspectiva de la seguridad de la información y a la documentación de aquellos hallazgos que pudieran revestir interés probatorio en sede judicial.

### 1.3 Presentación de los firmantes

El equipo de peritos informáticos encargado del análisis y la redacción del presente dictamen está compuesto por los siguientes profesionales, especialistas en respuesta ante incidentes y análisis forense digital:

- **Nerea Candón Ramos**: Perita Informática especializada en preservación de evidencias y análisis de sistemas de archivos.
- **Asier González**:  Perito Informático especializado en análisis de memoria volátil y reconstrucción de artefactos en red.
- **Adrián Sánchez Torrejón**:  Perito Informático especializado en análisis forense de sistemas Linux y auditoría de código fuente.
- **Inca Vico Prieto**:  Perita Informática especializada en inteligencia de amenazas y análisis de líneas temporales.    

### 1.4 Juramento

En cumplimiento de lo dispuesto en el artículo 335 de la Ley de Enjuiciamiento Civil, los peritos que suscriben declaran bajo juramento o promesa de decir verdad que han actuado y actuarán con la mayor objetividad posible, teniendo en cuenta tanto lo que pueda favorecer como lo que pueda perjudicar a las partes, siendo conscientes de las responsabilidades legales y penales en las que podrían incurrir en caso de incumplimiento de sus deberes como peritos.

Asimismo, declaran individualmente que no concurre en ninguno de ellos causa de abstención o recusación que pudiera comprometer su imparcialidad, independencia o la validez de su intervención en el presente informe, no manteniendo relación personal, profesional ni de cualquier otra índole con las partes implicadas en el procedimiento que pudiera afectar a la objetividad del dictamen.

Y para que así conste, firman la presente declaración en el lugar y fecha indicados.

#### 1.4.1 Fundamentos del análisis

El presente análisis se fundamenta en los principios de la informática forense digital, garantizando en todo momento la integridad, autenticidad y trazabilidad de las evidencias examinadas.

Se ha trabajado exclusivamente sobre copias forenses del sistema, evitando la manipulación de las evidencias originales, lo que asegura la validez del proceso de análisis. Asimismo, se ha mantenido un enfoque objetivo e imparcial durante toda la investigación.

El estudio se ha basado en la correlación de múltiples fuentes de información, incluyendo el análisis de memoria volátil, imagen de disco y artefactos del sistema operativo, con el objetivo de reconstruir los hechos y detectar posibles actividades maliciosas.

Para ello, se han aplicado técnicas orientadas a la identificación de ejecución de procesos, mecanismos de persistencia, actividad en memoria e indicadores de compromiso, siguiendo metodologías reconocidas en el ámbito de la informática forense.

## 2. Objetivos

El presente informe de análisis forense digital tiene como finalidad la investigación técnica de un incidente de seguridad detectado en un servidor Linux, presuntamente comprometido mediante la explotación de una vulnerabilidad en una aplicación web.

En este contexto, a partir de la solicitud recibida por la entidad afectada se establecen los siguientes objetivos específicos:

1. **Determinar la vulnerabilidad explotada**, identificando el fallo de seguridad presente en la aplicación web que permitió al atacante obtener acceso no autorizado al sistema.
2. **Identificar el origen del ataque**, mediante el análisis de las evidencias disponibles, con el fin de determinar la dirección IP de procedencia, el cliente utilizado y el sistema operativo del atacante.
3. **Analizar la posible exfiltración de información**, con el propósito de identificar los datos que pudieron haber sido sustraídos del servidor comprometido, así como evaluar su naturaleza y alcance.
4. **Examinar la ausencia de actividad en el archivo original**, evaluando las posibles causas técnicas que expliquen la falta de registros o evidencias durante el periodo del incidente.
5. **Proponer medidas correctivas y preventivas**, orientadas a subsanar la vulnerabilidad identificada y reforzar la seguridad del sistema, minimizando el riesgo de futuros compromisos.

El cumplimiento de estos objetivos permitirá establecer las causas del incidente, su alcance y el impacto derivado del mismo, proporcionando una base sólida para la toma de decisiones en materia de seguridad.

## 3. Evidencias

En esta fase se analizaron dos evidencias digitales: una imagen forense de disco y un volcado de memoria RAM. Ambas fueron preservadas y verificadas mediante hash para asegurar su integridad, permitiendo posteriormente su examen técnico y la correlación de los hallazgos obtenidos.

### 3.1 Evidencia 1: Imagen de disco

| Campo                      | Valor                                                                                                    |
| -------------------------- | -------------------------------------------------------------------------------------------------------- |
| Identificador de evidencia | EVD-001                                                                                                  |
| Tipo de evidencia          | Imagen forense de disco                                                                                  |
| Nombre del archivo         | Disc.E01                                                                                                 |
| Formato asociado           | Disc.E01 (EWF)                                                                                           |
| Hash MD5                   | bac5561328b477f0508fab7c5d9ee0a6                                                                         |
| Hash SHA1                  | 5b0a9cc8ff4ebd5aa3e1e36d8713e3b24b072e79                                                                 |
| Función en el caso         | Evidencia principal para el análisis de registros, sistema de archivos y posible actividad del atacante. |
| Observaciones              | La integridad de la imagen se verificó mediante hash antes del examen forense.                           |

### 3.2 Evidencia 2: Imagen de RAM

| Campo                      | Valor                                                                                          |
| -------------------------- | ---------------------------------------------------------------------------------------------- |
| Identificador de evidencia | EVD-002                                                                                        |
| Tipo de evidencia          | Volcado de memoria RAM                                                                         |
| Nombre del archivo         | RAM.bin                                                                                        |
| Formato asociado           | LiME (lime-4.4.0-1061-aws.ko)                                                                  |
| Hash MD5                   | e063c257d2f41ddee65ea1fdabe64e95                                                               |
| Hash SHA1                  | bc2ebb435e75b3406280a2967b1c2696fc3e160a                                                       |
| Función en el caso         | Evidencia orientada al análisis de procesos, conexiones, comandos y artefactos en memoria.     |
| Observaciones              | Su análisis permitió correlacionar procesos, peticiones web y posibles trazas de exfiltración. |

### 3.3 Hallazgos por evidencia

Cada hallazgo relevante se presenta en una tabla individual. Los detalles técnicos de los archivos y artefactos se encuentran en el anexo técnico.

#### 3.3.1 Hallazgos de la evidencia de disco

**Instalación WordPress**

| Campo                       | Descripción                                                                 |
| --------------------------- | --------------------------------------------------------------------------- |
| Identificador               | H-001                                                                       |
| Evidencia                   | Instalación WordPress                                                       |
| Hallazgo principal          | Presencia de una instalación WordPress funcional en el sistema.             |
| Indicador de compromiso     | Estructura completa de WordPress, incluyendo archivos y directorios clave.  |
| Técnica observada           | Revisión de metadatos y estructura de archivos.                             |
| Archivo o recurso implicado | /img_Disc.E01/var/www/html/wordpress/                                       |
| Evidencia del ataque        | La instalación fue objetivo del defacement y subida de archivos maliciosos. |
| Resultado del análisis      | Se confirma que el sistema alojaba una web WordPress operativa.             |
| Impacto forense             | Alta relevancia, ya que es el entorno comprometido.                         |

**Archivos PHP anómalos en uploads**

| Campo                       | Descripción                                                                    |
| --------------------------- | ------------------------------------------------------------------------------ |
| Identificador               | H-002                                                                          |
| Evidencia                   | Archivos PHP en uploads                                                        |
| Hallazgo principal          | Presencia de archivos .php con nombres aleatorios en el directorio de subidas. |
| Indicador de compromiso     | Ficheros PHP en una ruta destinada a recursos estáticos.                       |
| Técnica observada           | Análisis de directorios y revisión de metadatos.                               |
| Archivo o recurso implicado | /img_Disc.E01/var/www/html/wordpress/wp-content/uploads/2018/07/               |
| Evidencia del ataque        | Subida y posterior ejecución de archivos PHP maliciosos.                       |
| Resultado del análisis      | Se confirma el vector de ataque mediante subida de ficheros.                   |
| Impacto forense             | Muy alta relevancia, por tratarse del mecanismo de explotación.                |

**Modificación de index.html**

| Campo                       | Descripción                                                              |
| --------------------------- | ------------------------------------------------------------------------ |
| Identificador               | H-003                                                                    |
| Evidencia                   | Modificación de index.html                                               |
| Hallazgo principal          | Creación y modificación del archivo index.html en la raíz de WordPress.  |
| Indicador de compromiso     | Alteración de la portada del sitio web (defacement).                     |
| Técnica observada           | Revisión de marcas temporales y contenido del archivo.                   |
| Archivo o recurso implicado | /img_Disc.E01/var/www/html/wordpress/index.html                          |
| Evidencia del ataque        | El archivo fue creado y modificado en la ventana temporal del incidente. |
| Resultado del análisis      | Se confirma el defacement del sitio web.                                 |
| Impacto forense             | Alta relevancia, por ser la evidencia visible del ataque.                |

**Registros de Apache**

| Campo                       | Descripción                                                                       |
| --------------------------- | --------------------------------------------------------------------------------- |
| Identificador               | H-004                                                                             |
| Evidencia                   | Registros de Apache                                                               |
| Hallazgo principal          | Actividad relevante en los logs de Apache durante el incidente.                   |
| Indicador de compromiso     | Peticiones sospechosas y acceso a recursos comprometidos.                         |
| Técnica observada           | Análisis de logs y correlación temporal.                                          |
| Archivo o recurso implicado | /img_Disc.E01/var/log/apache2/access.log, /img_Disc.E01/var/log/apache2/error.log |
| Evidencia del ataque        | Los registros muestran la secuencia de acceso y explotación.                      |
| Resultado del análisis      | Permite reconstruir la cronología y acciones del atacante.                        |
| Impacto forense             | Alta relevancia, por su valor para la reconstrucción de hechos.                   |



#### 3.3.2 Hallazgos de la evidencia de ram

**Procesos y servicios**

| Campo                       | Descripción                                                                    |
| --------------------------- | ------------------------------------------------------------------------------ |
| Identificador               | H-005                                                                          |
| Evidencia                   | Procesos y servicios en memoria                                                |
| Hallazgo principal          | Servidor Apache activo, procesos hijos www-data y sesión SSH desde IP externa. |
| Indicador de compromiso     | Sesión SSH y procesos web activos durante el incidente.                        |
| Técnica observada           | Análisis de procesos y conexiones en RAM.                                      |
| Archivo o recurso implicado | RAM.bin                                                                        |
| Evidencia del ataque        | Correlación de actividad entre Apache y sesión SSH.                            |
| Resultado del análisis      | Se confirma la actividad relevante en memoria durante el incidente.            |
| Impacto forense             | Media-alta, por su valor en la reconstrucción de la actividad.                 |

**Contexto web y artefactos**

| Campo                       | Descripción                                                              |
| --------------------------- | ------------------------------------------------------------------------ |
| Identificador               | H-006                                                                    |
| Evidencia                   | Artefactos web y comandos en memoria                                     |
| Hallazgo principal          | Confirmación de entorno WordPress y presencia del plugin ReFlex Gallery. |
| Indicador de compromiso     | Artefactos y comandos relacionados con la preparación del entorno web.   |
| Técnica observada           | Análisis de cadenas y artefactos en RAM.                                 |
| Archivo o recurso implicado | RAM.bin                                                                  |
| Evidencia del ataque        | Comandos de instalación y configuración de WordPress y plugins.          |
| Resultado del análisis      | Se confirma la preparación del entorno comprometido.                     |
| Impacto forense             | Media, por su valor contextual.                                          |

**Actividad sospechosa (WPScan)**

| Campo                       | Descripción                                                                |
| --------------------------- | -------------------------------------------------------------------------- |
| Identificador               | H-007                                                                      |
| Evidencia                   | Actividad de reconocimiento WPScan                                         |
| Hallazgo principal          | Detección de actividad de reconocimiento con WPScan desde IP 94.242.54.22. |
| Indicador de compromiso     | Búsquedas de ficheros sensibles y rutas asociadas al plugin vulnerable.    |
| Técnica observada           | Análisis de cadenas y logs en RAM.                                         |
| Archivo o recurso implicado | RAM.bin                                                                    |
| Evidencia del ataque        | Presencia de comandos y rutas de escaneo en memoria.                       |
| Resultado del análisis      | Se confirma la fase de reconocimiento previa al ataque.                    |
| Impacto forense             | Alta, por su relación directa con la explotación.                          |

**Regiones de memoria anómalas**

| Campo                       | Descripción                                                                        |
| --------------------------- | ---------------------------------------------------------------------------------- |
| Identificador               | H-008                                                                              |
| Evidencia                   | Regiones de memoria rwx en Apache                                                  |
| Hallazgo principal          | Detección de regiones de memoria con permisos rwx en procesos Apache.              |
| Indicador de compromiso     | Regiones anómalas en procesos web, potencialmente asociadas a ejecución de código. |
| Técnica observada           | Análisis de memoria con malfind.                                                   |
| Archivo o recurso implicado | RAM.bin                                                                            |
| Evidencia del ataque        | Coincidencia con procesos web activos durante el incidente.                        |
| Resultado del análisis      | No se confirma malware, pero se considera relevante por el contexto.               |
| Impacto forense             | Media, por su valor de alerta y correlación.                                       |


## 4. Análisis

El presente análisis se realiza en el contexto de un incidente de seguridad asociado a un compromiso de un servidor web WordPress, en el que se observan indicios claros de reconocimiento previo, subida de ficheros PHP a un directorio de carga y posterior modificación visible del sitio. Para esta fase se ha trabajado sobre dos fuentes de evidencia complementarias: el volcado de memoria RAM y la imagen de disco del sistema comprometido, lo que permite correlacionar actividad volátil con evidencia persistente y reconstruir con mayor precisión la secuencia de los hechos. Las marcas temporales de los artefactos de disco aparecen en CEST, mientras que los registros de Apache se encuentran en UTC, por lo que ha sido necesario normalizar temporalmente la información para poder relacionar correctamente los eventos observados.

### 4.1 Herramientas utilizadas


Para el análisis forense y la obtención de los hallazgos, se han empleado las siguientes herramientas y utilidades especializadas:

- **Autopsy/Sleuth Kit**: Para el análisis de la imagen de disco, recuperación de archivos, revisión de metadatos y extracción de logs del sistema.
- **Volatility**: Para el análisis de la memoria RAM, identificación de procesos activos, conexiones de red, módulos cargados y regiones de memoria anómalas.
- **Log2Timeline/Plaso**: Para la generación y correlación de líneas temporales a partir de artefactos de disco y registros de sistema.
- **WPScan**: Para la detección de vulnerabilidades y análisis de actividad sospechosa en la instalación de WordPress.
- **Herramientas de análisis de logs**: Utilidades como grep, awk y scripts personalizados para la revisión y filtrado de registros de Apache, autenticación y sistema.
- **Hashdeep y md5sum/sha1sum**: Para la verificación de la integridad de los archivos analizados mediante el cálculo y comparación de sumas hash.

Estas herramientas han permitido realizar un análisis exhaustivo y documentado, garantizando la trazabilidad y reproducibilidad de los hallazgos presentados en los apartados siguientes.


### 4.2 Análisis de hallazgos


#### 4.2.1 Análisis de memoria RAM

El análisis de memoria RAM permitió identificar la actividad del sistema en tiempo real durante la adquisición de la evidencia. Se observó un servidor Apache activo con múltiples procesos hijos bajo el usuario www-data, así como una sesión SSH activa desde una dirección IP externa legítima asociada a tareas de administración del sistema.

![Árbol de procesos Apache y SSH](hallazgos/RAM/capturas/01-arbol-procesos-apache-ssh.png)

También se observó la carga del módulo LiME utilizado para la adquisición forense de memoria, lo que permite validar la legitimidad del volcado.

![Comandos de procesos y carga de LiME](hallazgos/RAM/capturas/02-comandos-procesos-lime.png)

![Módulo LiME cargado](hallazgos/RAM/capturas/06-modulo-lime-cargado.png)

Asimismo, se identificaron artefactos del entorno web como Apache, PHP y WordPress, confirmando que el sistema estaba en producción como servidor web.

![Historial Bash de WordPress y LiME](hallazgos/RAM/capturas/07-historial-bash-wordpress-lime.png)

![Ficheros abiertos de Apache](hallazgos/RAM/capturas/05-ficheros-abiertos-logs-apache.png)


#### 4.2.2 Identificación del vector de ataque

El vector de ataque corresponde a la explotación del plugin ReFlex Gallery, específicamente su componente FileUploader, el cual permitía la subida de archivos sin validación adecuada.

Esto posibilitó la carga de ficheros PHP en el directorio:

```text
/wp-content/uploads/2018/07/
```

![Cadenas de ReFlex Gallery](hallazgos/RAM/capturas/10-strings-reflex-gallery.png)


#### 4.2.3 Identificación del origen del ataque

El origen del ataque se asocia a la dirección IP:

```text
94.242.54.22
```

Desde esta IP se realizó reconocimiento mediante WPScan, identificando ficheros sensibles y rutas internas del sistema WordPress.

![Reconocimiento con WPScan desde 94.242.54.22](hallazgos/RAM/capturas/12-wpscan-ficheros-sensibles-94.png)


Esta misma IP aparece posteriormente vinculada a peticiones de explotación del componente vulnerable.

#### 4.2.4 Lectura y exposición de información sensible

No se han encontrado evidencias concluyentes de exfiltración de información fuera del sistema.

Sin embargo, la ejecución de ficheros PHP subidos al servidor habría permitido potencialmente el acceso a información sensible del entorno WordPress, incluyendo:

```text
wp-config.php
archivos de backup
logs de depuración
```

Este acceso sería posible debido a los permisos del proceso web.


#### 4.2.5 Actividad SSH asociada

No se ha identificado actividad SSH asociada al atacante.

La única sesión SSH observada corresponde a una conexión legítima de administración desde:

```text
23.226.128.37
```

![Conexiones de red](hallazgos/RAM/capturas/03-conexiones-red-sockstat.png)

Esta sesión no está relacionada con el vector de ataque web.


#### 4.2.6 Análisis de disco: registros de Apache

El análisis de los registros del servidor web Apache, ubicados en /var/log/apache2/access.log y /var/log/apache2/error.log, ha permitido reconstruir la actividad HTTP asociada al incidente, identificando una secuencia coherente de reconocimiento, explotación y ejecución de código remoto.

Se identifica actividad proveniente de la dirección IP 94.242.54.22, asociada a la fase inicial de reconocimiento del entorno WordPress mediante herramientas automatizadas de escaneo.

![Reconocimiento con WPScan desde 94.242.54.22](hallazgos/RAM/capturas/12-wpscan-ficheros-sensibles-94.png)

Posteriormente, los registros muestran peticiones dirigidas al componente vulnerable del plugin ReFlex Gallery, concretamente al módulo FileUploader, lo que coincide con el vector de explotación identificado en memoria.

```text
/wp-content/plugins/reflex-gallery/admin/scripts/FileUploader/php.php?Year=2018&Month=07
/var/www/html/wordpress/wp-content/uploads/2018/07/
```

![Cadenas de ReFlex Gallery](hallazgos/RAM/capturas/10-strings-reflex-gallery.png)

A continuación, se observan peticiones HTTP de tipo POST asociadas a la subida de archivos al servidor, con destino al directorio de cargas de WordPress:

```text
/wp-content/uploads/2018/07/
```

También aparecen respuestas de subida correcta, por ejemplo:

```text
{"success":true,"fileName":"\/2018\/07\/XLPYhlEtQOyiMKb.php"}
{"success":true,"fileName":"\/2018\/07\/PSMOfbPom.php"}
```

![Peticiones POST a FileUploader y accesos a PHP subidos](hallazgos/RAM/capturas/13-post-fileuploader-uploads-php.png)


![Subida de PHP mediante FileUploader](hallazgos/RAM/capturas/11-strings-subida-php-fileuploader.png)

En los registros se identifican múltiples ficheros con extensión .php y nombres aleatorios, lo que es incompatible con el funcionamiento legítimo del sistema WordPress:

```text
PLoeJFOEVoc.php
XLPYhlEtQOyiMKb.php
vmGAbaiewrSSuMs.php
```

Estos hallazgos confirman la fase de persistencia mediante webshells.

Finalmente, los logs reflejan accesos posteriores a dichos ficheros, lo que sugiere su ejecución en el servidor web bajo el contexto del usuario www-data.

El análisis de los logs de Apache permite establecer con alto grado de certeza la cadena de ataque completa:

- Reconocimiento automatizado (WPScan)
- Identificación de vulnerabilidad en ReFlex Gallery
- Explotación mediante FileUploader
- Subida de ficheros PHP maliciosos
- Ejecución posterior desde el servidor web


#### 4.2.7 Análisis de disco: código vulnerable

La revisión del sistema de archivos permite identificar la presencia de un plugin asociado a la funcionalidad de subida de ficheros en la instalación WordPress, concretamente el componente ReFlex Gallery y su módulo FileUploader.

Este componente presenta una deficiencia de seguridad crítica, consistente en la ausencia de validación estricta sobre el tipo de archivo permitido en el proceso de subida. Como consecuencia, se permitió la incorporación de ficheros con extensión .php en un directorio que, por diseño funcional, debería estar destinado exclusivamente al almacenamiento de recursos estáticos.

El directorio afectado corresponde a:

```text
/wp-content/uploads/2018/07/
```

La presencia de ficheros ejecutables en esta ubicación constituye un indicador claro de explotación de la funcionalidad de carga de archivos.

![archivos_subidos](hallazgos/Disco/capturas/archivos_subidos.png)

El análisis de los metadatos del sistema de archivos revela además la existencia de múltiples ficheros con nombres aleatorios, tales como PLoeJFOEVoc.php, XLPYhlEtQOyiMKb.php o vmGAbaiewrSSuMs.php, cuya nomenclatura no se corresponde con patrones de generación legítimos de WordPress ni de procesos administrativos del sistema.

Este comportamiento es compatible con la utilización de herramientas automatizadas o webshells desplegadas tras la fase de explotación, lo que refuerza la hipótesis de compromiso activo del entorno web.

#### 4.2.8 Correlación entre memoria y disco

La correlación entre los artefactos obtenidos de la memoria RAM y los hallazgos persistentes en la imagen de disco permite reconstruir de forma consistente la cadena de ataque.

En memoria se identifican cadenas relacionadas con capacidades avanzadas de ejecución de comandos y manipulación del sistema, incluyendo referencias a funciones stdapi_*, mecanismos de interacción con el sistema operativo y comunicaciones de red dirigidas a la dirección:

```text
94.242.54.22:443
```

Estos hallazgos son compatibles con la ejecución de un payload tras la fase de explotación inicial.

![Funciones stdapi asociadas al PHP subido](hallazgos/RAM/capturas/14-stdapi-payload-php-red.png)

![Detalle de stdapi y comunicación hacia 94.242.54.22:443](hallazgos/RAM/capturas/15-stdapi-payload-php-detalle.png)

Por su parte, el análisis del disco confirma la persistencia de los ficheros PHP subidos al directorio de uploads, así como su posterior ejecución mediante peticiones HTTP registradas en los logs de Apache.

La combinación de ambas fuentes permite establecer la siguiente secuencia técnica:

Subida de ficheros PHP mediante explotación del componente vulnerable.
Ejecución de dichos ficheros desde el servidor web.
Establecimiento de comunicación con infraestructura externa.
Ejecución de comandos con capacidades de control remoto sobre el sistema.

Esta correlación entre memoria y disco constituye un elemento probatorio relevante, al demostrar coherencia entre ejecución en tiempo real y persistencia en el sistema de archivos.


#### 4.2.9 Alcance e impacto del incidente

El alcance del incidente se circunscribe al entorno de la aplicación web WordPress desplegada en el sistema analizado, sin evidencias de compromiso directo del sistema operativo a nivel de autenticación o acceso privilegiado fuera del contexto del servicio web.

El impacto principal identificado corresponde a la modificación del contenido del sitio web, materializada en un proceso de defacement, mediante la sustitución del fichero de entrada principal:

```text
index.html
```

![remplazo_index](hallazgos/Disco/capturas/remplazo_index.png)

![pagina_modificada](hallazgos/Disco/capturas/pagina_modificada.png)

El análisis de marcas temporales confirma que este fichero fue creado y modificado dentro de la misma ventana temporal asociada a la fase final del ataque, lo que permite vincularlo directamente con la explotación previa del sistema.

Desde el punto de vista técnico-forense, el impacto del incidente puede clasificarse como alto en términos de integridad del servicio, al haberse alterado la presentación pública del sistema comprometido. No obstante, no se han identificado hallazgos concluyentes de:

- Exfiltración de información fuera del sistema.
- Persistencia avanzada a nivel de sistema operativo.
- Compromiso de credenciales administrativas del sistema base.

En consecuencia, el incidente se limita principalmente a la capa de aplicación web, aunque con capacidad potencial de escalado debido a la ejecución de código PHP en el servidor.

### 4.3 Línea temporal

A continuación se presenta la reconstrucción cronológica de los hechos relacionados con el incidente de seguridad. La línea temporal se ha elaborado mediante la correlación de los registros de Apache (UTC), artefactos del sistema de archivos (CEST) y evidencias obtenidas del análisis de memoria RAM. Esta correlación ha permitido establecer una secuencia coherente de las fases del ataque: reconocimiento, explotación, ejecución y modificación del sistema.

#### Línea temporal del incidente

La siguiente línea temporal integra los hallazgos obtenidos en el análisis de memoria RAM y en el análisis de disco. Para unificar la lectura, se utiliza como referencia principal la hora UTC, ya que los registros de Apache aparecen en dicho formato. Cuando la fuente procede de metadatos de disco exportados en CEST, se indica expresamente.

| Nº ev. | Fecha y hora | Fuente | Evento | Interpretación forense |
| --- | --- | --- | --- | --- |
| LT-01 | `20/07/2018 09:16:45 UTC` | `auth.log.1` | Acceso SSH legítimo del usuario `ubuntu` desde `23.226.128.37`. | Inicio de tareas administrativas previas al incidente. Esta IP queda asociada a administración y adquisición, no al ataque web. |
| LT-02 | `20/07/2018 09:18:35 UTC` - `10:04:03 UTC` | `auth.log.1`, historial Bash en RAM | Instalación y configuración de Apache, PHP, WordPress, certificados y reinicios del servicio web. | El servidor queda preparado como entorno WordPress sobre Apache/PHP para el dominio `ganga.site`. |
| LT-03 | Momento de la adquisición de RAM | RAM: `pstree`, `psaux`, `lsmod`, `sockstat` | Apache se encuentra activo en los puertos `80` y `443`; existe una sesión SSH desde `23.226.128.37`; se carga el módulo LiME. | Estado del sistema durante la captura: servicio web expuesto y adquisición de memoria realizada por el administrador. |
| LT-04 | `23/07/2018 10:26:45 UTC` | `access.log`, cadenas en RAM | Primeras visitas relevantes desde `94.242.54.22` al sitio y a recursos del plugin ReFlex Gallery. | Reconocimiento manual o navegación previa sobre la web y sus componentes. |
| LT-05 | `23/07/2018 11:08:40` - `11:08:43 UTC` | RAM: cadenas `WPScan`; `access.log` | Escaneo automatizado con `WPScan v2.9.5-dev` desde `94.242.54.22`, buscando ficheros sensibles como `database.sql`, `backup.sql`, `wp-content/debug.log` y copias de `wp-config.php`. | Fase clara de reconocimiento orientada a identificar información sensible y superficie de ataque WordPress. |
| LT-06 | `23/07/2018 11:10:18` - `11:10:19 UTC` | `access.log`, RAM | Peticiones a `wp-content/plugins/reflex-gallery/readme.txt` y rutas del plugin ReFlex Gallery. | Identificación del plugin vulnerable y validación de su presencia en el sitio. |
| LT-07 | `23/07/2018 11:20:26 UTC` | `access.log`, captura `exploit.png` | Petición `POST` desde `94.242.54.22` a `/wp-content/plugins/reflex-gallery/admin/scripts/FileUploader/php.php?Year=2018&Month=07`. | Inicio de explotación del componente de subida de ReFlex Gallery. |
| LT-08 | `23/07/2018 11:20:28 UTC` | `access.log`, cadenas en RAM | Acceso a `/wp-content/uploads/2018/07/PSMOfbPom.php`. | Comprobación o ejecución de un fichero PHP subido al directorio de cargas de WordPress. |
| LT-09 | `23/07/2018 11:23:04` - `11:23:57 UTC` | `access.log`, RAM | Nuevos `POST` al `FileUploader` desde `94.242.54.22` y accesos a `yDdoSpsx.php` y `XLPYhlEtQOyiMKb.php`. | Continuación de la fase de subida y ejecución de PHP en `uploads/2018/07/`. |
| LT-10 | `23/07/2018 11:25:35 UTC` | `access.log`, RAM | Petición `POST` desde `88.0.112.115` al `FileUploader` y acceso a `vmGAbaiewrSSuMs.php`. | Segunda IP implicada en la explotación. En RAM este fichero aparece vinculado a ejecución PHP evaluada y funciones `stdapi_*`. |
| LT-11 | Persistente en memoria al capturar RAM | RAM: `16-strings-stdapi.txt`, capturas `14` y `15` | Cadenas `eval()'d code`, `stdapi_fs_*`, `stdapi_sys_process_*`, `channel_create_stdapi_net_tcp_client` y `tcp://94.242.54.22:443` asociadas a `vmGAbaiewrSSuMs.php`. | Indicios sólidos de payload PHP con capacidades de sistema, ficheros, procesos y comunicación de red. |
| LT-12 | `23/07/2018 11:54:34 UTC` | `access.log`, CSV del directorio `07` | `POST` desde `88.0.112.115` al `FileUploader` y acceso posterior a `PLoeJFOEVoc.php`. | Ejecución de otro PHP subido, compatible con uso de webshell o script de actuación posterior. |
| LT-13 | `23/07/2018 12:00:25 UTC` | `access.log` | Acceso a `/` desde `88.0.112.115` con respuesta de `191819` bytes. | Verificación del estado de la página principal tras la explotación. |
| LT-14 | `23/07/2018 14:00:15` - `14:00:18 CEST` | `wordpress 20260415064839.csv` | Creación y modificación de `/var/www/html/wordpress/index.html`, con tamaño lógico de `259510` bytes. | Incorporación del fichero asociado al defacement en la raíz de WordPress. |
| LT-15 | `23/07/2018 14:00:25 CEST` | `wordpress 20260415064839.csv` | Acceso a `index.html` tras su creación/modificación. | Comprobación local o acceso inmediato al fichero alterado. |
| LT-16 | `23/07/2018 14:07:36 UTC` | `access.log` | Petición `GET /` con respuesta de `259510` bytes. | Confirmación de que el contenido alterado quedó servido públicamente con el mismo tamaño que el `index.html` recuperado en disco. |
| LT-17 | `24/07/2018 05:18:49 UTC` | `access.log`, RAM | Acceso posterior a `/` desde `23.226.128.37` con respuesta de `191819` bytes. | Revisión posterior desde la IP asociada a administración; no se interpreta como origen del compromiso. |

La secuencia reconstruida muestra una progresión coherente: preparación legítima del servidor, reconocimiento de WordPress, identificación de ReFlex Gallery, explotación del componente `FileUploader`, subida y ejecución de ficheros PHP en `wp-content/uploads/2018/07/`, ejecución de payload con capacidades posteriores y modificación de la página principal mediante `index.html`.

Debe tenerse en cuenta que existe una diferencia de formato temporal entre fuentes: los logs de Apache se encuentran en UTC, mientras que los metadatos del sistema de ficheros exportados en CSV aparecen en CEST. Además, varios ficheros PHP recuperados del directorio `uploads/2018/07/` figuran como `Unallocated`, por lo que sus marcas temporales deben interpretarse con cautela y siempre correlacionadas con los logs y la memoria.

No se han localizado evidencias de un acceso SSH malicioso durante la ventana de explotación. Los accesos SSH identificados desde `23.226.128.37` se asocian a administración previa y a la adquisición de memoria. Por tanto, la línea temporal respalda que el compromiso se produjo por el vector web y no por una intrusión interactiva mediante SSH.

### 4.4 Representación gráfica del incidente

```mermaid
flowchart TD
    A["94.242.54.22<br/>Reconocimiento<br/>WPScan v2.9.5-dev"]
    B["88.0.112.115<br/>Explotación posterior"]
    Admin["23.226.128.37<br/>Administración legítima<br/>SSH / LiME"]

    W["Servidor ganga.site<br/>172.31.47.60<br/>Ubuntu AWS<br/>Apache/PHP/WordPress"]
    P["Plugin ReFlex Gallery 3.1.3<br/>FileUploader/php.php"]
    U["uploads/2018/07<br/>PHP subidos"]
    Payload["Payload PHP compatible<br/>eval()'d code<br/>stdapi_*<br/>94.242.54.22:443"]
    D["Defacement<br/>index.html<br/>259510 bytes"]
    Net["Servicios expuestos<br/>HTTP 80 / HTTPS 443"]

    A -->|"Escaneo WordPress"| W
    A -->|"POST FileUploader"| P
    B -->|"POST y GET a PHP"| P
    Admin -.->|"Actividad no maliciosa"| W

    W -->|"WordPress vulnerable"| P
    W -->|"Escucha en red"| Net
    P -->|"Subida arbitraria"| U
    U -->|"Ejecución Apache/PHP"| Payload
    Payload -->|"Modifica portada"| D

    classDef attacker fill:#ffe7e0,stroke:#d45532,color:#222;
    classDef server fill:#e8f1ff,stroke:#2f6fbd,color:#222;
    classDef evidence fill:#eef8ea,stroke:#4f8f3a,color:#222;
    classDef admin fill:#f5f5f5,stroke:#777,color:#222;

    class A,B attacker;
    class W,P,Net server;
    class U,Payload,D evidence;
    class Admin admin;
```

#### 4.4.1 Tabla de actores

| Actor o elemento | Identificador | Rol en el incidente |
| --- | --- | --- |
| Servidor comprometido | `172.31.47.60` | Servidor Ubuntu/AWS con Apache, PHP y WordPress. |
| IP atacante principal | `94.242.54.22` | Reconocimiento WPScan y peticiones asociadas a explotacion. |
| IP de actividad posterior | `88.0.112.115` | Accesos posteriores a recursos subidos y verificacion. |
| IP administrativa legitima | `23.226.128.37` | Conexion SSH asociada a administracion/adquisicion, no al ataque. |
| Aplicacion afectada | WordPress | Sitio web comprometido. |
| Plugin vulnerable | ReFlex Gallery `3.1.3` / FileUploader | Vector de subida de PHP. |
| Artefacto de defacement | `index.html` | Pagina modificada visible para usuarios. |

## 5. Conclusiones
        
### 5.1 Conclusiones

Tras el examen metódico de las evidencias digitales aportadas y de las actuaciones analíticas descritas en el cuerpo del presente informe, se procede a exponer las conclusiones técnico-forenses que se derivan de las mismas.

**Primera:** El servidor analizado alojaba una instalación WordPress operativa para el dominio `ganga.site`, desplegada sobre Apache/PHP en un sistema Linux Ubuntu en AWS. La IP interna identificada en memoria era `172.31.47.60`, y el servicio web se encontraba expuesto en los puertos `80` y `443`.

**Segunda:** La evidencia principal del incidente se encuentra correlacionada entre memoria RAM y disco. La RAM conserva cadenas de reconocimiento, peticiones HTTP, rutas del plugin ReFlex Gallery, nombres de ficheros PHP subidos y trazas de ejecución de payload. El disco confirma la existencia de logs persistentes, metadatos de WordPress, ficheros PHP en `wp-content/uploads/2018/07/` y modificación del fichero `index.html`.

**Tercera:** La causa técnica más probable del compromiso fue el abuso del componente:

```text
/wp-content/plugins/reflex-gallery/admin/scripts/FileUploader/php.php?Year=2018&Month=07
```

Este componente permitió la subida de ficheros PHP al directorio de cargas de WordPress. Dicha ubicación debería contener contenido estático, por lo que la presencia y posterior ejecución de scripts `.php` en `wp-content/uploads/2018/07/` constituye un indicio claro de explotación web.

**Cuarta:** La IP `94.242.54.22` aparece vinculada a la fase de reconocimiento y a las primeras peticiones de explotación. Desde ella se observan búsquedas con `WPScan v2.9.5-dev`, enumeración de ficheros sensibles y acceso a recursos del plugin ReFlex Gallery. También queda asociada en memoria a la referencia `tcp://94.242.54.22:443`, relacionada con cadenas de payload PHP.

**Quinta:** La IP `88.0.112.115` aparece vinculada a fases posteriores de explotación y verificación. En los logs de Apache se observan peticiones `POST` al componente vulnerable, accesos a ficheros PHP subidos y una comprobación posterior de la página principal del sitio.

**Sexta:** Los ficheros `PSMOfbPom.php`, `yDdoSpsx.php`, `XLPYhlEtQOyiMKb.php`, `vmGAbaiewrSSuMs.php` y `PLoeJFOEVoc.php` aparecen relacionados con la subida y ejecución de PHP en `uploads/2018/07/`. En disco se recuperaron metadatos de varios de ellos como elementos `Unallocated`, lo que es compatible con borrado posterior, limpieza o recuperación desde espacio no asignado. En RAM, `vmGAbaiewrSSuMs.php` aparece asociado a `eval()'d code`, funciones `stdapi_*` y capacidades de sistema, ficheros, procesos y red.

**Séptima:** El defacement queda confirmado por la creación y modificación de:

```text
/var/www/html/wordpress/index.html
```

**El fichero presenta un tamaño lógico de `259510` bytes y contiene una página alterada con el texto `- This Website Was Hacked -` y una imagen incrustada en Base64. Las peticiones posteriores a `/` con tamaños de respuesta compatibles confirman que el contenido modificado fue servido públicamente.

**Octava:** No se han encontrado indicios suficientes de que el atacante obtuviera acceso SSH al servidor durante la ventana del ataque. Los accesos SSH desde `23.226.128.37` se corresponden con tareas administrativas legítimas y con el contexto de adquisición de memoria mediante LiME. El compromiso, con la evidencia disponible, se limita al vector web y a ejecución mediante Apache/PHP, previsiblemente bajo el contexto del usuario del servicio web `www-data`.

**Novena:** No se han localizado evidencias concluyentes de exfiltración de datos. No obstante, la ejecución de PHP en el servidor pudo haber permitido acceso potencial a ficheros sensibles del sitio, como `wp-config.php`, y por tanto a credenciales o parámetros de conexión de WordPress. La finalidad observada del ataque fue principalmente la alteración pública de la web y la obtención de notoriedad mediante defacement.

**Décima:** Se recomienda retirar o actualizar el plugin ReFlex Gallery, revisar todos los ficheros PHP no esperados en rutas de contenido, eliminar los scripts subidos, impedir la ejecución de PHP en `wp-content/uploads`, rotar credenciales de WordPress y base de datos, auditar plugins y temas instalados, y desplegar controles de integridad sobre ficheros críticos como `index.php`, `index.html`, `.htaccess` y directorios de plugins. Herramientas como `AIDE` o `Tripwire` permitirían detectar modificaciones no autorizadas en futuras ocasiones.

En consecuencia, este equipo concluye que `ganga.site` sufrió una intrusión web exitosa el 23 de julio de 2018, originada por una subida arbitraria de ficheros PHP a través del plugin ReFlex Gallery, que permitió ejecutar código en el servidor y culminó en la modificación no autorizada de la página principal.

### 5.2 Firma de los peritos

El presente informe forense ha sido confeccionado únicamente para las finalidades expuestas en el punto 2 del presente documento, por lo que su comunicación, cesión o puesta a disposición deberá circunscribirse a los órganos jurisdiccionales competentes, a las partes personadas en el procedimiento y a sus correspondientes representantes o asesores jurídicos. 

Por ello, este informe no podrá destinarse a propósitos diferentes de los expresamente señalados. Del mismo modo, no se contrae responsabilidad profesional alguna respecto de terceros ajenos a los destinatarios anteriormente mencionados que, en su caso, accedan al contenido del presente documento sin la previa autorización expresa y escrita de la parte emisora. 

Firmado en Cádiz, 21 de abril de 2026

---

**Nerea Candón Ramos**

**Asier González**

**Adrián Sánchez Torrejón**

**Inca Vico Prieto**

---

## Anexo técnico: Detalles de archivos y artefactos forenses

Este anexo complementa el apartado 3.3 del informe, proporcionando para cada hallazgo los detalles técnicos de los archivos y artefactos relevantes, incluyendo:

- Identificador de hallazgo (H-XXX)
- Ruta completa
- Nombre de archivo
- MAC times (Modified, Access, Change, Created)
- Tamaño lógico
- Hash

---

## Tabla de artefactos por hallazgo

| Identificador | Ruta completa | Nombre de archivo | Modified | Access | Change | Created | Tamaño (bytes) | Hash MD5 | Hash SHA-256 |
|--------------|--------------|-------------------|----------|--------|--------|---------|---------------|----------|--------------|
| H-001 | /img_Disc.E01/var/www/html/wordpress/ | index.html | 2018-07-23 14:00:18 | 2018-07-23 14:00:25 | 2018-07-23 14:00:18 | 2018-07-23 14:00:15 | 259510 | 1D8E30A23711CD224F9524449F1F38BC | 9D5BE287B0D0E7D518819492854B982226809B71CDD72B58F151DB188373B6A2 |
| H-002 | /img_Disc.E01/var/www/html/wordpress/wp-content/uploads/2018/07/ | PLoeJFOEVoc.php | 2018-07-23 16:22:37 | 2018-07-23 16:22:37 | 2018-07-23 16:22:37 | 2018-07-23 16:22:37 | 102 | A5AB4C164C7D5C7DCA783A3464714097 | D2F8D547F46CABC23A3A35682A0EDE73458B9B46F74B927598C67AD5632C7B7C |
| H-002 | /img_Disc.E01/var/www/html/wordpress/wp-content/uploads/2018/07/ | vmGAbaiewrSSuMs.php | 2018-07-24 01:59:00 | 2018-07-24 02:46:56 | 2018-07-24 02:46:56 | 2018-07-24 02:46:54 | 106824 | 59D30B3DA40B07317E8A27176322F0F6 | A5C72B3B2F3FB6FD398993C9BA9C0D3913B758A70BB6A66EFB7E260143D5B6B2 |
| H-002 | /img_Disc.E01/var/www/html/wordpress/wp-content/uploads/2018/07/ | XLPYhlEtQOyiMKb.php | 2018-07-23 20:34:03 | 2018-07-24 02:46:56 | 2018-07-24 02:46:56 | 2018-07-24 02:46:55 | 4257532 | B669B71F518E244991B8FDC34E9F2A73 | 4CDFC74308AA1E98882EB8DC1DAA7ECCED152031105E681B6F66CA2A94A6B6B7 |
| H-002 | /img_Disc.E01/var/www/html/wordpress/wp-content/uploads/2018/07/ | yDdoSpsx.php | 2018-07-24 01:59:00 | 2018-07-24 02:46:56 | 2018-07-24 02:46:56 | 2018-07-24 02:46:54 | 109196 | F9178FEFA3557802E4F729C58AC73B13 | 97B2156E6BBD541E10F274B66FF83449C70B63FB1E72D43D9D69A8073049B6B7 |
| H-003 | /img_Disc.E01/var/www/html/wordpress/ | index.html | 2018-07-23 14:00:18 | 2018-07-23 14:00:25 | 2018-07-23 14:00:18 | 2018-07-23 14:00:15 | 259510 | 1D8E30A23711CD224F9524449F1F38BC | 9D5BE287B0D0E7D518819492854B982226809B71CDD72B58F151DB188373B6A2 |
| H-004 | /img_Disc.E01/var/log/apache2/ | access.log | 2018-07-24 07:19:11 | 2018-07-23 08:25:01 | 2018-07-24 07:19:11 | 2018-07-23 08:25:01 | 111514 | E24A012B36EFDAF5124AF89D61AFCC44 | DC6058D6A76A76534E2CA80B6A894C3288F9345F6FAFF1EEE905590047F0B6B7 |
| H-004 | /img_Disc.E01/var/log/apache2/ | error.log | 2018-07-23 13:10:16 | 2018-07-23 08:25:01 | 2018-07-23 13:10:16 | 2018-07-23 08:25:01 | 1369 | 11B055A0154FF2DE0CD78A9E3D8CDAD7 | 58AC30942CD219761C4FF7CA2AF316997C477790E5A1CD2BC944B774582CB6B7 |


---
