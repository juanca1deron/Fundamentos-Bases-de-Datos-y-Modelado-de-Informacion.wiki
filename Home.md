<h2>Fundamentos Bases de Datos y Modelado de Información!</h2>

[Guia](https://www.markdownguide.org/cheat-sheet/)

Introducción

El proceso de diseño de bases de datos consiste en definir la estructura lógica y física de una o más bases de datos para responder a las necesidades de los usuarios con respecto a la información que necesita un sistema de información.

Mediante un proceso de diseño de bases de datos, se define qué información es necesaria para un sistema de información y cómo se relaciona esta información entre sí. Aparte de definir la información necesaria, también se debe tener en cuenta cómo almacenar dicha información para que los sistemas de información puedan funcionar eficientemente.

Por lo tanto, el diseño de una base de datos es el proceso en el que se define la estructura de los datos que debe tener la base de datos de un sistema de información determinado y cómo se deben almacenar y gestionar estos datos para permitir una explotación eficiente de los mismos por los sistemas de información.

![Esquema](http://reader.digitalbooks.pro/content/preview/books/35089/book/OEBPS/Images/IMG001.jpg)

En primer lugar, la recogida y análisis de requisitos. Esta etapa debe permitir obtener los requisitos y las restricciones de los datos del problema. Para obtener esta información, será necesario mantener conversaciones con los diferentes usuarios de la futura base de datos y de las aplicaciones que estén relacionadas con esta. Solo si se cruzan los requisitos de los diferentes perfiles de usuarios será posible establecer un marco completo de requisitos y restricciones de los datos relacionados con la futura base de datos.

A continuación, se inicia el diseño conceptual. En esta etapa se analizan los requisitos obtenidos en la etapa anterior para identificar la información necesaria para el sistema de información. Una vez detectada, se plasma en un esquema conceptual. El esquema conceptual es una especificación gráfica de los datos necesarios para un sistema de información y las restricciones asociadas a dichos datos.

Hasta esta etapa del diseño de bases de datos todavía no ha sido necesario escoger el tipo de base de datos (relacional, orientada a objetos, documental, etc...) ni el sistema gestor de bases de datos (SGBD) que se utilizará o el lenguaje concreto con el que se implementará la base de datos. Por tanto, el trabajo realizado hasta este punto será aprovechable sea cual sea el tipo de base de datos que se quiera crear.

En el momento en el que se inicia la tercera etapa del proceso de diseño, el diseño lógico, hay que determinar el tipo de base de datos que se utilizará. Algunos ejemplos de tipos de bases de datos que se podrían tener en cuenta son los siguientes: Relacional, Orientada a Objetos, Object-Relational, NoSQL, Geográfica, XML y Multidimensional. Es importante destacar que en este paso NO se está escogiendo un producto de base de datos concreto, como pueden ser Oracle, Sql Server, MySQL, PostgreSQL, VoldDB o MariaDB, sino un tipo de base de datos. En esta etapa el esquema conceptual se convierte en un esquema lógico adecuado al tipo de bases de datos que se pretende usar.

En este punto, y antes de iniciar la etapa de diseño físico, hay que elegir un SGBD concreto sobre el que se pretende implementar la base de datos. La etapa de diseño físico adapta el esquema lógico a las necesidades específicas de un SGBD concreto y, posteriormente, ajusta algunos parámetros para el correcto funcionamiento de la base de datos. Por base de datos concreta o SGDB concreto entendemos una aplicación concreta de bases de datos. En el caso de bases de datos relacionales, ejemplos de SGBD concretos son Oracle Database, Mysql, SQL Server o IBM Informix, entre otros. También se deberá tener en cuenta la arquitectura hardware que dará soporte a la base de datos y el uso esperado de la base de datos, ya que no es lo mismo implementar una base de datos en un ordenador personal que en un cloud de ordenadores con discos RAID, ni crear una base de datos de escritorio que una base de datos multiusuario con acceso 24/7.

Finalmente, la última etapa es la implementación y optimización de la base de datos. Esta etapa permite cargar los datos y posteriormente ajustar algunos parámetros del modelo físico para optimizar el rendimiento de la base de datos.