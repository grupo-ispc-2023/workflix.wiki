# Especificación de requisitos de software Proyecto Workflix
## Introducción
* Este documento es una Especificación de Requisitos Software (ERS) para el Sistema de información para la gestión de procesos y control de inventarios.
Esta especificación se ha estructurado basándose en las directrices dadas por el estándar IEEE Práctica Recomendada para Especificaciones de Requisitos Software ANSI/IEEE 830, 1998.
## Propósito
* El presente documento tiene como propósito definir las especificaciones funcionales, para el desarrollo de un sistema de información web que permitirá que trabajadores de mantenimiento y servicios (plomeros, pintores, albañiles, etc) puedan ser contactados dentro de la plataforma y ser calificados por los clientes una vez terminados los trabajos, de esta manera se espera aumentar su visibilidad y transparentar su nivel de profesionalismo para adquirir más y mejores trabajos dentro de la plataforma a la hora de la búsqueda.

## Alcance
* Esta especificación de requisitos está dirigida a los desarrolladores de la aplicación. El objetivo principal es identificar qué herramientas se van a utilizar al momento de desarrollar este sistema de manera que tenga mayor eficiencia en un futuro. 
## Personal involucrado

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-a10c9ea1-7fff-ac64-444a-94e0ad95d4df"><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:decimal;font-size:13.999999999999998pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: 12.049999999999997pt;padding-left: 18pt;" aria-level="2"><br /></li></ol><br /><div dir="ltr" style="margin-left:0pt;" align="center">

Nombre | Marcelo Delgado
-- | --
Rol | Scrum Master / Desarrollador
Categoría Profesional | Estudiante
Responsabilidad | Diseño y programación del sistema
Información de contacto | marceloedelgado@gmail.com

</div><br /></b><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-6d19ba5d-7fff-2d5b-b0af-b1bcc760de67"><br /><br /><div dir="ltr" style="margin-left:0pt;" align="center">

Nombre | Mariela Beatriz Gómez
-- | --
Rol | Scrum Master / Desarrolladora
Categoría Profesional | Estudiante
Responsabilidad | Diseño y programación del sistema
Información de contacto | marielagomez_95@hotmail.com

</div></b><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-45b1e4c8-7fff-ba12-4498-b9b7d3699063"><br /><br /><div dir="ltr" style="margin-left:0pt;" align="center">

Nombre | Erick López
-- | --
Rol | Desarrollador
Categoría Profesional | Estudiante
Responsabilidad | Diseño y programación del sistema
Información de contacto | erick.keyer@gmail.com

</div></b><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-8c52cfde-7fff-3cee-e825-15c09f5abb21"><br /><br /><div dir="ltr" style="margin-left:0pt;" align="center">

Nombre | Valentino Lorenti
-- | --
Rol | Desarrollador
Categoría Profesional | Estudiante
Responsabilidad | Diseño y programación del sistema
Información de contacto | lorentivalentino@gmail.com

</div></b><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-e923746d-7fff-1a45-2de2-62c77b5a02cc"><br /><br /><div dir="ltr" style="margin-left:0pt;" align="center">

Nombre | Yandira, Díaz
-- | --
Rol | Desarrolladora
Categoría Profesional | Estudiante
Responsabilidad | Diseño y programación del sistema
Información de contacto | yandiradiaz1@gmail.com

</div></b><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-41abc5e8-7fff-8cd0-9a5b-67b98f7a97f7"><br /><br /><div dir="ltr" style="margin-left:0pt;" align="center">

Nombre | Diego Giménez
-- | --
Rol | Desarrollador
Categoría Profesional | Estudiante
Responsabilidad | Diseño y programación del sistema
Información de contacto | fabian.diego@gmailcom

</div></b><!--EndFragment-->
</body>
</html>

## Definiciones, acrónimos y abreviaturas

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-90476e07-7fff-8a90-dc1c-a3932c7af61c"><div dir="ltr" style="margin-left:0pt;" align="center">

Nombre | Descripción
-- | --
Usuario | Persona que usará el sistema para gestionar procesos
SIS-I | Sistema de Información Web para la Gestión de Procesos Administrativos y Académicos
ERS | Especificación de Requisitos Software
RF | Requerimiento Funcional
RNF | Requerimiento No Funcional
FTP | Protocolo de Transferencia de Archivos
Moodle | Aula Virtual

</div></b><!--EndFragment-->
</body>
</html>

## Referencias
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-8145dbe2-7fff-63f7-ca37-1cbb25022d38"><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:decimal;font-size:13.999999999999998pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: 12.049999999999997pt;padding-left: 18pt;" aria-level="2"><br /></li></ol><br /><div dir="ltr" style="margin-left:0pt;" align="center">

Titulo del Documento | Referencia
-- | --
Standard IEEE 830 - 1998 | IEEE

</div></b><!--EndFragment-->
</body>
</html>

## Resumen
El presente documento IEEE 830 describe los requisitos del sistema para el desarrollo de un e-commerce de servicios. El sistema tiene como objetivo principal facilitar la contratación de servicios por parte de los usuarios clientes y brindar la funcionalidad de suscripción a los clientes vendedores que deseen ofrecer sus servicios en la plataforma.
El e-commerce de servicios proporcionará una interfaz de usuario intuitiva y fácil de usar, permitiendo a los usuarios clientes buscar servicios, visualizar detalles, realizar pagos seguros y recibir confirmaciones de compra. Además, los clientes vendedores podrán crear perfiles, listar sus servicios, establecer precios y recibir pagos por sus servicios.
Entre los requisitos específicos se incluyen interfaces externas como la interfaz de usuario y la interfaz de pago, que deberán ser integradas con proveedores confiables de servicios de pago en línea. Asimismo, se establecen requisitos funcionales como el registro de usuario, la búsqueda y compra de servicios, y la funcionalidad de suscripción para clientes vendedores.
Este documento servirá como base para el desarrollo del e-commerce de servicios, brindando una visión clara de los requisitos que deberán ser cumplidos. Con ello, se busca proporcionar una experiencia de usuario satisfactoria, tanto para los clientes que compran servicios como para los clientes vendedores que desean comercializar sus servicios en la plataforma.

## Descripción general
1. Perspectiva del producto
El sistema será un producto diseñado para trabajar en entornos WEB, lo que permitirá su utilización de forma rápida y eficaz.
2. Características de los usuarios

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-9323c005-7fff-7504-6608-adfd2106dd40"><div dir="ltr" style="margin-left:37.05pt;" align="left">

Tipo de usuario | Usuario que contrata servicios
-- | --
Formación | Manejo de entornos web
Actividades | Observar servicios disponibles. Poder crear su usuario, loguearse en la web y ponerse en contacto con usuarios proveedores de servicios. Puede editar o eliminar su cuenta, hacer comentarios y dar puntajes.

</div><br /><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:10pt;font-family:Arial;color:#ff0000;background-color:transparent;font-weight:400;font-style:italic;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">.</span></p></b><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-4a170f2e-7fff-75e5-ab93-96201f8b8319"><br /><br /><div dir="ltr" style="margin-left:34.8pt;" align="left">

Tipo de usuario | Usuario que brinda servicios
-- | --
Formación | Manejo de entornos web
Actividades | Poder crear su usuario, loguearse en la web y ponerse en contacto usuarios finales. Crea su perfil especificando el servicio que brinda, carga fotos de sus trabajos y descripción de los servicios que ofrece.  Puede editar o eliminar su cuenta.

</div></b><!--EndFragment-->
</body>
</html>

## Restricciones
* Interfaz para ser usada con internet (solamente).
Lenguajes y tecnologías en uso: HTML, CSS, Bootstrap, JavaScript, MySQL, Django, Angular,Python
Los servidores deben ser capaces de atender consultas concurrentemente.
El sistema deberá tener un diseño e implementación sencilla, intuitiva y funcional, independiente de la plataforma o del lenguaje de programación.
## Requisitos específicos
* Product Backlog / Historias de Usuarios

#US01: Como usuario quisiera poder buscar en la plataforma a los diferentes profesionales que ofrecen sus servicios y poder contratarlos pagando online.

#US02: Como usuario quiero poder registrarme y loguearme con mail y contraseña para poder realizar la contratación de servicios y así resolver los problemas que tengo en mi casa u oficina.

#US03: Como usuario quiero poder ver el detalle o descripción de los profesionales registrados para conocer qué experiencia tiene y cuáles son sus datos personales.

#US04: Como usuario quiero poder navegar por la web como visitante (sin loguearme o registrarme) para poder ver qué servicios puedo encontrar en la web.

#US05: Como usuario registrado y logueado quiero poder contactarme con el profesional de manera directa (mail o teléfono) para pedir una cotización.

#US06: Como usuario quiero tener la posibilidad de que la plataforma guarde mi usuario y contraseña para poder acceder de forma sencilla.

#US07: Como profesional quiero poder armar un perfil con mis datos profesionales y de contacto para que los usuarios cliente final puedan conocer mi historial profesional y ponerse en contacto.

#US08: Como usuario con visibilidad reducida quiero una página accesible e intuitiva para poder navegar fácilmente por la misma.
 
#US09: Como usuario quiero poder dar una calificación para que otros usuarios tengan una referencia de mi experiencia.

#US10: Como usuario, quiero poder agregar contratación de servicios a un carrito de compras.

#US11: Como usuario, quiero pagar con diferentes formas de pago como mercado pago.

#US12:Como usuario, quiero poder ver el historial de mis contrataciones para poder rastrear mis pedidos y volver a contratar servicios que ya he realizado anteriormente.

#US13: Como usuario profesional, quiero poder cobrar lo abonado por mis servicios y ver el histórico de contrataciones.

#US14: Como usuario profesional, quiero poder realizar promociones y descuentos para mis clientes.  

#US15: Como usuario profesional, quiero poder leer los comentarios y acceder a mis calificaciones, por parte de los clientes.

#US16: Como usuario profesional, quiero poder editar mis datos de contacto para mantenerlos actualizados.

#US17: Como profesional, quiero poder acceder a una descripción y detalles del trabajo para analizar y confirmar la oferta.

#US18: Como usuario, quiero acceder a un reembolso o compensación en caso de no estar satisfecho con el trabajo realizado.

**TAREAS**

TK#01 Determinar cuáles serán las secciones y subsecciones que deberá incluir la página (Registro, Login, Dashboard, Inicio, Acerca de, Contacto, Preguntas frecuentes, Políticas de privacidad).

TK#02 Diseño de Prototipo mobile first para 3 dispositivos (mobile, tablet, notebook) en Figma. Diseñar la landing page, pensar menúes, botones (login, cerrar sesión), y demás elementos visuales a incluir. Añadir diseño de Dashboard usuario Profesional, Dashboard usuario final, pantallas de proceso de contratación. Diseño Menu Perfil, Diseño menu nav superior en pantallas de Dashboard.

TK#03 Elegir imágenes, paletas de colores y fuentes a usar para crear la identidad de la web.

TK#04 En base al diseño del prototipo diseñar en Figma la interfaz del usuario Ui/Ux mobile first en las 3 plataforma (mobile, tablet, notebook). --- valentino

TK#05 Codificar la estructura de la landing page en HTML. 

TK#06 Crear la hoja de estilos CSS para la landing page basados en el diseño Ui/Ux desarrollado en Figma.

TK#07 Crear un menú de categorías para que el usuario pueda elegir la especialidad que necesita.

TK#08 Crear formulario de registro en html.

TK#09 Implementar un diseño responsive para que el usuario pueda acceder desde cualquier dispositivo manteniéndose el diseño y la legibilidad del sitio.

TK#10  Crear link en la página de contacto que redirija a la web institucional de nuestra empresa en Wordpress.

TK#11 Generar una base de datos de usuarios registrados. 

TK#12 Crear un dashboard para los usuarios registrados con sus respectivos permisos.

TK#13 Agregar la funcionalidad de eliminar cuenta, en el perfil de usuario registrado.

TK#14 Agregar sección términos y condiciones.

TK#15 Elegir nombre del dominio y registrarlo.

TK#16 Elegir hosting.

TK#17 Crear DER final con modelado y relaciones de tablas en WorkBench de MySQL  

TK#18 Generar el script con MySQL. 

TK#19 Llevar registro en la wiki de las ceremonias

TK#20 Crear formulario para recuperar contraseña

TK#21 Aplicar CSS a formularios de login

TK#22 Aplicar CSS a formularios de recuperar contraseña.

TK#23 Aplicar CSS a formulario de contacto

TK#24 Implementar Bootstrap en Landing Page 

TK#25 Crear página de Preguntas Frecuentes en html

TK#26 Implementar Bootstrap y CSS en página de Preguntas frecuentes

TK#27 Crear Footer en la Landing Page implementando Bootstrap

TK#28 Agregar el header y footer en cada vista de la plataforma.

TK#29 Agregar interactividad con JavaScript al menú de categorías.

TK#30 Crear diagrama de Modelo Vista Controlador 

TK#31 Crear estructura del MVC en Visual Studio Code

TK#32 Crear diagrama de modelado de Base de datos (DER) 

TK#33 Diseñar el logo de la plataforma WorkFlix

TK#34 Diseñar banner para el header de la portada

TK#35 Agregar logo de Workflix en el readme 

TK#36 Crear el Diagrama de Clases (modelo de objetos).

TK#37 Construir las clases utilizando el lenguaje de programación Python.

TK#38 Agregar funcionalidad con JavaScript en formularios.

TK#39 Consultas: Insert - Select - Update - JOIN-

TK#40 Modelo de Caso de Uso de cada modularización.

TK#41 Hostear el proyecto.

TK#42 Armar video demo del producto.

TK#43 Crear Wordpress y linkearlo al proyecto.

TK#44 Revisar y mejorar la descripción y detalles de los servicios en el sitio web para que sean claros y comprensibles para los usuarios.

TK#45 Optimizar el rendimiento del sitio web, incluyendo la velocidad de carga de las páginas de servicios y los procesos de reserva y pago.

TK#46 Agregar una opción de chat en vivo o contacto con el soporte para que los usuarios puedan hacer consultas o solicitar información adicional de manera rápida y fácil.

TK#47 Implementar un sistema de recomendación de servicios relacionados para ofrecer a los compradores diferentes alternativas similares.

TK#48 Asegurarse de que las contrataciones  agregadas al carrito se mantengan cuando los compradores naveguen por otras páginas del sitio.

TK#49 Permitir a los compradores ver información sobre sus pedidos anteriores, como la fecha de compra, el número de seguimiento y el estado del pedido.

TK#50 Agregar un carrusel al menú de categorías para hacer que la navegación por el contenido sea más fácil y eficiente en los dispositivos mobile.

TK#51 Crear los módulos y componentes necesarios para la aplicación e-commerce.

TK#52 Configurar el sistema de ruteo de los módulos y componentes creados para definir las diferentes rutas de las secciones de la aplicación e-commerce.

TK#53 Agregar un sistema de pago para pagar al profesional, mediante la API de Mercado Pago.
TK#54 Agregar una breve descripción si el profesional no se encuentra disponible en los filtros de búsqueda. Por ejemplo “Este profesional no se encuentra disponible en estos momentos disculpe” y agregar Página 404

TK#55 Agregar una sección de carga de servicios con precios pre-establecidos para cada Usuario Profesional tipo unidades de servicios.

TK#56 Agregar una sección comentario para el Usuario Profesional cuando finalice el trabajo y deje asentado los trabajos realizados (vista usuario contratante - usuario profesional)

TK#57 Agregar la posibilidad de que el Usuario Final comente que reparaciones precisa en su domicilio.

TK#58 Agregar la opción de notificaciones para el Dashboard del Usuario Profesional donde reciba los pedidos de trabajos y pueda responder los mismos.

TK#59 Agregar notificaciones para el Dashboard del Usuario Final donde reciba las respuestas del Usuario Profesional.

TK#60 Agregar posibilidad de aplicar favoritos a las tarjetas de los profesionales para el Usuario Final.

TK#61 Crear boilerplate en Angular


## Sprint 0
Fecha Inicio = 10/04/2023 -  Fecha de Fin = 21/04/2023

--> revisar las Notas del Proyecto Final https://acceso.ispc.edu.ar/mod/book/view.php?id=47053

Se les solicitará el proyecto que han trabajado y aplicado todos los contenidos dados en el módulo de la cursada previa (HTML5, CSS3, BOOTSTRAP, JAVASCRIPT) para extraer recursos necesarios y asi continuar desde ese punto con las nuevas solicitudes.

La “consultora ISPC”, solicita  en esta oportunidad, incorporar un módulo de e-commerce para comercializar sus productos y/o servicios online.

Antes de comenzar
Definir Scrum Master inicial y registrarse cada integrante faltante dentro del repositorio a trabajar. 
Revisar documentación IEEE830 si está completa y retomar desde allí para esta nueva etapa seguir documentando los avances.
Revisar la estructura web Semántica, responsive (RWD)
Pasos a seguir de acuerdo a las Fases del Ciclo de Vida de un Software:

ANÁLISIS
Definir requerimientos para el nuevo módulo a desarrollar e-commerce (colocarlos en el Product Backlog del Project), a su vez revisar si han cumplimentado todos los requerimientos previos, realizando mejoras del mismo
Plantear Historias de Usuarios y Tareas dependientes de las US para incorporarlas en el repositorio remoto GitHub. (Issues y Milestones) - Tener en cuenta la redacción adecuada para las US y nomenclatura, ej “#US01 Como usuario quiero ingresar al carrito para poder comprar”  
Definir tareas dentro de las Historias de Usuario (GITHUB) ej dentro de las ISSUES  #TK01 revisar IEEE830.
NOTA ACLARATORIA: El documento a enviar con lo solicitado en el modelo, además ya ir trabajando en el repo con los puntos del Análisis para que podamos avanzar con tiempo comodos.

## SPRINT 1
Fecha Inicio = 24/04/2023 -  Fecha de Fin = 07/05/2023 

Crear SPA con módulos,  componentes y sistema de ruteo (routing) en Angular (HOME, REGISTRO, LOGIN, DASHBOARD, PRODUCTO o SERVICIOS, entre otros)

## SPRINT 2
Fecha Inicio = 08/05/2023 -  Fecha de Fin = 21/05/2023 

Aplicar en el frontend servicios a los componentes que lo requieran. Se sugiere con simulación consumir servicios mediante json, MVC en Django con conexión a base de datos(Django-Admin- CRUD).

## SPRINT 3 
Fecha Inicio = 22/05/2023 -  Fecha de Fin = 04/06/2023 

Formularios reactivos. Tablero de control (Gestión) o Dashboard con módulos planteados en la maquetación del FrontEnd. Conexión con backend para recuperar los datos de los productos/servicios y detalles de producto/servicios. Conexión con el backend para el registro e inicio de sesión. Agregar rutas protegidas a la navegación en base al usuario autenticado/autorizado. 

## SPRINT 4
Fecha Inicio = 05/06/2023 -  Fecha de Fin = 18/06/2023 

Definición de la Api Rest y los endpoints necesarios para las funcionalidades. Token validación del login con JWT

## Principales inconvenientes
Desvinculaciones de integrantes de equipos, tiempo de entrega acotado, escaso tiempo para resolver bugs, materiales de apoyo a destiempo, curva de aprendizaje distintas. 

## Novedades del grupo

* Comunicación oficial de bajas de integrantes: ACUÑA, Natalin, CALIGIURI Andrea. Participan sólo hasta Sprint 1
* Sin participación en ningún Sprint: Ceballos Elías Rey.









