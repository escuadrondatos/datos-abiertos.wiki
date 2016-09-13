El **DCAT** (Data Catalog Vocabulary) es un marco de referencia de [Metadatos](https://github.com/escuadrondatos/BoK-datos-abiertos/wiki/Metadatos) para facilitar la interoperabilidad entre [Catálogos de Datos](https://github.com/escuadrondatos/BoK-datos-abiertos/wiki/Cat%C3%A1logo-de-Datos) publicados en Internet. Este es mantenido por el [World Wide Web Consortium](http://www.w3.org) y se compone principalmente del: Catálogo de Datos (dcat:Catalog), Conjunto de Datos (dcat:Dataset) y Recurso de Datos (dcat:Distribution).

**Catálogo de Datos (dcat:Catalog)**: Colección curada de [Metadatos](https://github.com/escuadrondatos/BoK-datos-abiertos/wiki/Metadatos) sobre [Conjuntos de Datos](https://github.com/escuadrondatos/BoK-datos-abiertos/wiki/Conjunto-de-Datos) (Datasets).

Propiedad|Identificador|Descripción
---|---|---
Título|dct:title|Nombre asignado al Catálogo
Descripción|dct:description|Texto con la descripción del Catálogo
Fecha de Publicación|dct:issued|Fecha de publicación formal del Catálogo conforme a [ISO-8601]
Fecha de Actualización|dct:modified|Fecha más reciente de cambio, actualización o modificación del Catálogo conforme a [ISO-8601]
Lenguaje|dct:language|Lenguaje usado en los textos del Catálogo conforme a [ISO-639]
Página Web|foaf:homepage|Página web del Catálogo
Publicador|dct:publisher|Entidad responsable de mantener el Catálogo en línea
Espacial|dct:spatial|Área geográfica cubierta por el Catálogo conforme a [CMGN]
Taxonomía|dcat:themeTaxonomy|Sistema de organización del conocimiento (KOS) utilizado para clasificar los Conjuntos de Datos del Catálogo
Licencia|dct:license|Liga al documento de [Términos Libre de Uso](https://github.com/escuadrondatos/BoK/wiki/Términos-de-Libre-Uso) bajo el cual el Catálogo es publicado
Derechos|dct:rights|Descripción de los derechos bajo los cuáles el Catálogo puede ser usado o reusado
Conjunto de Datos|dcat:dataset|Conjunto de Datos que forma parte del Catálogo

**Conjunto de Datos (dcat:Dataset)**: Colección de [Datos](https://github.com/escuadrondatos/BoK/wiki/Dato) publicados y curados por un solo responsable, disponibles para su acceso o descarga en uno o más formatos (Recursos de Datos).

Propiedad|Identificador|Descripción
---|---|---
Título|dct:title|Nombre asignado al Conjunto
Descripción|dct:description|Texto con la descripción del Conjunto
Fecha de Publicación|dct:issued|Fecha de publicación formal del Conjunto conforme a [ISO-8601]
Fecha de Actualización|dct:modified|Fecha más reciente de cambio, actualización o modificación del Conjunto conforme a [ISO-8601]
Lenguaje|dct:language|Lenguaje usado en los textos del Conjunto conforme a [ISO-639]
Publicador|dct:publisher|Entidad responsable de mantener el Conjunto disponible
Frecuencia|dct:accrualPeriodicity|Frecuencia con la que el Conjunto es publicado
Identificador|dct:identifier|Identificador único del Conjunto
Espacial|dct:spatial|Área geográfica cubierta por el Conjunto conforme a [CMGN]
Temporal|dct:temporal|Periodo temporal cubierto por el Conjunto conforme a [ISO-639]
Tema|dcat:theme|Categoría principal del Conjunto (puede asociarse a más de un tema)
Palabra Clave|dcat:keyword|Palabra clave o etiqueta (tag) que describe el Conjunto
Contacto|dcat:contactPoint|Liga a la información de contacto conforme a [VCard]
Recurso de Datos|dcat:distribution|Relación entre el Conjunto y sus Recursos disponibles
Página Web|dcat:landingPage|Página web donde puede accesarse el Conjunto y sus Recursos

**Recurso de Datos (dcat:Distribution)**: Representa una forma disponible de un **Conjunto de Datos** (Dataset). Cada **Conjunto de Datos** puede estar disponible en diferentes formas, estos pueden ser diferentes [Formatos]() o [Servicios de Datos]() (e.g. un [CSV] descargable, un [API] o una fuente [RSS]).  

Propiedad|Identificador|Descripción
---|---|---
Título|dct:title|Nombre asignado al Recurso
Descripción|dct:description|Texto con la descripción del Recurso
Fecha de Publicación|dct:issued|Fecha de publicación formal del Recurso conforme a [ISO-8601]
Fecha de Actualización|dct:modified|Fecha más reciente de cambio, actualización o modificación del Recurso conforme a [ISO-8601]
Licencia|dct:license|Liga al documento de **Términos de Libre Uso** bajo el cual el Recurso es publicado
Derechos|dct:rights|Descripción de los derechos que se tienen sobre el Recurso
URL de Acceso|dcat:accessURL|Página web, fuente, Servicio de Datos u otro tipo de Recurso que da acceso al Conjunto
URL de Descarga|dcat:downloadURL|Archivo que contiene el Recurso de un Conjunto en un formato específico
Tamaño|dcat:byteSize|Tamaño del Recurso en bytes [B]
Medio|dcat:mediaType|Tipo de medio del Recurso conforme a [IANA]
Formato|dct:format|Formato del archivo del Recurso

***
* **Data Catalog Vocabulary DCAT** (2014-01-16) World Wide Web Consortium http://www.w3.org/TR/vocab-dcat