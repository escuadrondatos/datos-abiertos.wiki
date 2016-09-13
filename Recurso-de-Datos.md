**1.** Conforme al estándar [DCAT](https://github.com/escuadrondatos/BoK-Datos-Abiertos/wiki/DCAT) un **Recurso de Datos** (dcat:Distribution) es una forma disponible de un [Conjunto de Datos](https://github.com/escuadrondatos/BoK-Datos-Abiertos/wiki/Conjunto-de-Datos) (dcat:Dataset). Cada **Conjunto de Datos** puede estar disponible en diferentes formas, tales como temporalidad, representación (tabular, geográfica, textual) o [Formato]  (e.g. un [CSV] descargable, un [API] o una fuente [RSS]).

**2.** La [Guía de Implementación](https://github.com/escuadrondatos/BoK/wiki/Gu%C3%ADa-de-Implementación-de-la-Pol%C3%ADtica-de-Datos-Abiertos) de la Política de Datos Abiertos, se refiere a los **Recursos de Datos** como "los archivos descargables en formatos abiertos y accesibles mediante diversos medios de distribución." (sic.)  

**3.** Conforme a la **Guía de Implementación**, los [Metadatos](https://github.com/escuadrondatos/BoK-datos-abiertos/wiki/Metadatos) de un **Recurso de Datos** son:

Descriptor|Definición
---|---
ds:identifier*|La clave que identifica al Conjunto de Datos al que pertenece (y bajo el que se agrupa) este Recurso (ver ds:identifier).
rs:title*|Título descriptivo del recurso o descargable (e.g. "Otorgamientos del 2013", "Otorgamientos del 2014", "Apoyos por municipio", "Apoyos por localidad").
rs:description|(ver ds:description) esta explicación es adicional a la que existe en el Conjunto de Datos.
rs:downloadURL*|Dirección electrónica (enlace) para la descarga del recurso.
rs:mediaType*|Formato de archivo del recurso a descargar (e.g. "text/csv", "application/rss+xml") conforme a la especificación [IANA]. Este campo permite al usuario buscar conjuntos de datos por formato en [datos.gob.mx](http://www.datos.gob.mx).
rs:byteSize|El tamaño en bytes del recurso o descargable (e.g. 3145728 B).
rs:temporal|La fecha o fechas que cubren los Datos en formato **ISO-8601** (e.g. "2013", "2010/2012", "2014-01/2014-04"). Si es un rango de fechas, deberán ordenarse ascendentemente.
rs:spatial|El espacio geográfico que cubre el conjunto de datos. Puede ser una región, el nombre de un lugar, una clave del [CMGN] de INEGI, un polígono o un cuadro delimitador de coordenadas geográficas (bounding-box) en [GML] (e.g. "Baja California", "002", http://www.geonames.org/4017700/baja-california.html, "estatal", o "32.71,-112.32 27.99, -118.45").
rs:codelists|Información y documentación sobre los códigos utilizados en el recurso de datos (e.g. Marco Geoestadístico Nacional o [ISO-8601]).
rs:codelistlink|Hipervínculos a las fuentes oficiales de los códigos y estándares utilizados.
rs:copyright|En caso de ser necesario, describir los derechos de copyright de los datos o información contenida dentro del recurso de datos (e.g. fotografías de un acervo).
rs:tools|Especificar las herramientas recomendadas para el us, visualización o análisis ligadas al recurso de datos (e.g. JsonView, Herramienta de Datos para Cambio Climático).

***
* **Guía de Implementación de la Política de Datos Abiertos** (2015-06-18) Diario Oficial de la Federación http://www.dof.gob.mx/nota_detalle.php?codigo=5397117&fecha=18/06/2015

* **Data Catalog Vocabulary DCAT** (2014-01-16) World Wide Web Consortium http://www.w3.org/TR/vocab-dcat