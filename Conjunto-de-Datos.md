**1.** Conforme al estándar [DCAT](https://github.com/escuadrondatos/BoK-datos-abiertos/wiki/DCAT) el **Conjunto de Datos** (dcat:Dataset) es **una colección de [Datos](https://github.com/escuadrondatos/BoK/wiki/Dato) publicados y curados por un solo responsable, disponibles para su acceso o descarga en uno o más formatos** (dcat:Distribution).

**2.** La [Regulación en Materia de Datos Abiertos](https://github.com/escuadrondatos/BoK-datos-abiertos/wiki/Regulaci%C3%B3n-en-Materia-de-Datos-Abiertos) se refiere al **Conjunto de Datos** como "la serie de datos estructurados, vinculados entre sí y agrupados dentro de una misma unidad temática y física, de forma que puedan ser procesados apropiadamente para obtener información." (sic.) 

**3.** La [Guía de Implementación](https://github.com/escuadrondatos/BoK/wiki/Gu%C3%ADa-de-Implementación-de-la-Pol%C3%ADtica-de-Datos-Abiertos) de la [Política de Datos Abiertos](https://github.com/escuadrondatos/BoK-Datos-Abiertos/wiki/Pol%C3%ADtica-de-Datos-Abiertos), establece que los [Metadatos](https://github.com/escuadrondatos/BoK-datos-abiertos/wiki/Metadatos) de un **Conjunto de Datos** son:

Descriptor|Definición
---|---
ds:identifier*|Identificador único del **Conjunto de Datos**, utilizado para agrupar recursos dentro de este (e.g. "rezago-social", "unidades_medicas", "adquisiciones". Utilizar caracteres [ASCII] (i.a. sin acentos).
ds:title*|Título descriptivo del **Conjunto de Datos**, (e.g. "Programa de fomento a la agricultura", "Vuelos comerciales").
ds:description*|Una explicación de los [Datos](https://github.com/escuadrondatos/BoK/wiki/Dato), con suficiente detalle para que los usuarios puedan entender si es de su interés (e.g. "Apoyos otorgados a través del programa Opciones Productivas, desglosado a nivel localidad").
ds:keyword|Lista de términos clave separados por coma, que facilitarán al usuario la búsqueda del **Conjunto de Datos**. Es importante considerar el uso de términos no técnicos (e.g. "salud, medicinas, compras, agricultura").
ds:modified*|Fecha y hora de la última modificación del Conjunto de Datos en formato [ISO-8601] (e.g. "2014-05-27T01:42:05-06:00").
ds:contactPoint*|Nombre de la persona de contacto que atenderá dudas y comentarios sobre el **Conjunto de Datos**.
ds:mbox*|Correo electrónico de contacto para atender dudas y comentarios sobre el Conjunto de Datos.
ds:temporal|La fecha o fechas que cubren los [Datos](https://github.com/escuadrondatos/BoK/wiki/Dato) en formato [ISO-8601] (e.g. "2014-05-27T01:42:05-06:00") (e.g. "2013", "2010/2012", "2014-01/2014-04"). Si es un rango de fechas, deberán ordenarse ascendentemente.
ds:spatial|El espacio geográfico que cubre el **Conjunto de Datos**. Puede ser una región, el nombre de un lugar, una clave del [CMGN] de INEGI, un polígono o un cuadro delimitador de coordenadas geográficas (bounding-box) en [GML] (e.g. "Baja California", "002", http://www.geonames.org/4017700/baja-california.html, "estatal", o "32.71,-112.32 27.99, -118.45").
ds:landingPage*|Dirección electrónica para obtener mayor documentación o información sobre el **Conjunto de Datos**, como lo puede ser un manual, un sitio web, o un [Diccionario de Datos](https://github.com/escuadrondatos/datos-abiertos/wiki/Elaborando-un-Diccionario-de-Datos). Este documento sirve como guía adicional para que el usuario entienda con mayor detalle los [Datos](https://github.com/escuadrondatos/BoK/wiki/Dato).
ds:accrualPeriodicity*|Frecuencia con la cual el **Conjunto de Datos** será publicado o actualizado (e.g. "irregular", "diario", "mensual", "anual").
ds:quality|Información adicional sobre la calidad y procesos de control de calidad de los **Conjuntos de Datos** de los procesos de control de calidad del **Conjunto de Datos**.

***
* **DECRETO por el que se establece la regulación en materia de Datos Abiertos** (2015-02-20) Diario Oficial de la Federación http://www.dof.gob.mx/nota_detalle.php?codigo=5382838&fecha=20/02/2015

* **Guía de Implementación de la Política de Datos Abiertos** (2015-06-18) Diario Oficial de la Federación http://www.dof.gob.mx/nota_detalle.php?codigo=5397117&fecha=18/06/2015

* **Data Catalog Vocabulary DCAT** (en línea) World Wide Web Consortium http://www.w3.org/TR/vocab-dcat