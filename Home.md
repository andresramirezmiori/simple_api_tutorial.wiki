# Una API sencilla con Django y Docker
## [Motivación](Motivacion):
En mi trabajo actual (al menos al momento de escribir estas líneas), me encuentro usando, entre otras, las dos tecnologías que destaco en el título del documento. El no incluir las otras tecnologías no quiere decir que las mismas no me agraden, pero estas son hasta la fechas las que más me han convencido y también más suelo recomendar.
La idea de este pseudo-tutorial, si es que en algún momento logra convertirse en tutorial, no es enseñar nada exaustivamente, ni siquiera dar todas las nociones básica. Lo que quiero lograr, es mostrar la utilidad de Django Rest Framework para realizar apis REST y tal vez sirva como punto de partida para que alguien decida utilizarlo. El hecho de usar **docker** para el entorno, es no perder tiempo con el preparado del mismo, si bien hay que instalar **docker** y **docker-compose** para poder seguir el tutorial, no hace falta más que eso ya que las instrucciones para correrlo, detenerlo, etc, van a estar enunciadas. Igualmente al final del tutorial se recomendarán tutoriales más serios para aquellos que decidan utilizar alguna de estas tecnologías.

##[Preparando el entorno](Entorno):
Para preparar el entorno lo único necesario es instalar **docker** y **docker-compose**, para esto se puden seguir las instrucciones de la siguiente página:  https://docs.docker.com/compose/install/. Al momento de realizar este tutorial se probó con las siguientes versiones de los mismos

    docker --version
    Docker version 1.10.3, build 20f81dd
    docker-compose --version
    docker-compose version 1.6.0, build d99cad6
 
Luego para correr el entorno y empezar a programar nuestra api alcanza con bajar la configuracion del mismo desde el repositorio git y ejecutarlo:
Dentro de la carpeta deseada

    git clone https://github.com/andresramirezmiori/simple_api_tutorial.git

Esto bajará una carpeta llamada **simple_api_tutorial** con la siguiente estructura de archivos

    ├── django
    │   ├── Dockerfile
    │   ├── requirements.txt
    │   ├── supervisord.conf
    │   └── supervisord.log
    ├── docker-compose.yml
    ├── postgres
    │   ├── database.env
    └── README.md
 
A grandes rasgos y sin entrar en mucho detalle tenemos:
* Carpeta django: Contiene las configuraciones para crear el container docker correspondiente al entorno django que es donde se va a correr el código de la api.
* Carpeta postgres: Configuraciones para correr el entorno postgres que es la base de datos a utilizar para persistir nuestros modelos.
* Archivo docker-compose.yml: Con este archivo se indica como correr todo el entorno y linkear los diferentes containers.

Entramos en la carpeta creada y corremos el entorno:

    cd simple_api_tutorial
    docker-compose up -d

Con este último comando debería bajarse el container correspondiente a **postgres**, crearse el correspondiente a **django**, y quedar ambos linkeados y corriendo en background, para corroborar que todo haya funcionado correctamente corremos

    docker ps 
    CONTAINER ID        IMAGE                      COMMAND                  CREATED             STATUS              PORTS                     NAMES
    06e6364efcb3        simpleapitutorial_django   "/usr/bin/supervisord"   2 minutes ago       Up 2 minutes        0.0.0.0:32780->8000/tcp   simpleapitutorial_django_1
    90a94e1acb28        postgres:9.4               "/docker-entrypoint.s"   4 minutes ago       Up 4 minutes        5432/tcp                  simpleapitutorial_db_1

Obteniendo al menos las imagenes simpleapitutorial_django_1 y simpleapitutorial_db_1 en la lista de imagenes que estan corriendo. Con esto ya tenemos **postgres**, **django**, **python**, **django rest framework** y otras dependencias, que utilizaremos al momento de construir la api, corriendo en nuestra pc y listo iniciar nuestro proyecto.

##Entendiendo como funciona:
Antes de iniciar con el código un par de cosas que me gustaría aclarar (el que quiera puede ir directo a la parte del código). Django Rest Framework corre dentro de Django que es un framework MVC de python. Dentro de Django, la práctica normal es crear un proyecto y dentro del mismo crear los módulos correspondientes al mismo, y como en la mayoria de los frameworks posee: 
* Un ORM para abstraer las consultas con la base de datos, sin que el lenguaje de las mismas dependa del motor de base de datos que se está utilizando, 
* Una forma de escribir vistas y un lenguaje para extender html pasando variables y realizando condiciones/bucles dentro del mismo 
* Una forma de enrutar las peticiones a las distintas vistas a retornar
* Un sistema de autenticación y permisos
* etc 
Ahora antes de ir a los bifes, me gustaría intentar explicar como entiendo yo que funciona Django Rest Framework o como es la forma en que nos agiliza la construcción de una API. La idea es llegar a obtener un conjunto de recursos del tipo:

`http://mi_dominio/mi_recurso/<PK>` 

dentro del cual podamos realizar las siguientes operaciones http

`GET a http://mi_dominio/mi_recurso/` : esperando obtener un lista de objetos del tipo mi_recurso

`GET a http://mi_dominio/mi_recurso/Id` : esperando obtener el objeto del tipo mi_recurso con id = Id 

`POST a http://mi_dominio/mi_recurso/` : esperando construir un nuevo objeto del tipo mi_recurso y como respuesta obtener esta nueva instancia

`UPDATE a http://mi_dominio/mi_recurso/Id` : esperando actualizar los datos del recurso con id = Id 


Dentro de la mayoría de los casos, estos recursos van a estar persistidos en la base de datos y lo que se va a obtener y enviar a la api, es una representación de los mismo en formato json. Como mi idea es dar un muy breve introducción a DRF voy a mantenerme en esta mayoria de casos. Vamos a armar un par de recursos, persistirlos en la base de datos y armar una api para los mismos.
Hasta el momento se podría entender lo que tenemos como algo parecido a la siguiente imagen

![DRF](https://github.com/andresramirezmiori/simple_api_tutorial/raw/master/tutorial_images/simple_api.png)

Hay un grupo de clientes los cuales van a realizar peticiones **GET**, **POST** y **UPDATE**, mediante algún navegador, o **CURL**, o algún lenguaje de programación. También tenemos una Base de Datos donde se persisten los recurso y en el medio **Django**. Dentro de Django contamos con un router que se encarga de direccionar las peticiones que llegan, al encargado de manejarlas, el **ORM** que se encarga de la comunicación, creación y obtención de los recursos en la base de datos como objetos **python**, y en el medio de esto es donde interviene **DRF** dándonos las herramientas para que a partir de la peticiones recibidas podamos retornar representaciones json de los recursos requeridos. Para esta tarea final necesitamos escribir dos clases:
* Una clase Serializer que es la que se va a encargar de transformar objetos obtenidos por el **ORM**, de la base de datos, a la representación json. Y también desde la representación a objetos del modelo especificado. Otra cosa que hace el serializer es indicar que campos del objeto se van a publicar y/o requerir.
* La segunda clase es la que se llama un **ViewSet**, esta clase agrupa las funcionalidades list, create, update, retrive, destroy y partial_update. Usando el serializer anterior puede a partir del tipo de petición que se le hace retornar la lista de todos los objetos, uno solo, crear un objeto, etc.
Entonces resumiendo lo que sucede es que llega una petición para un recurso, como el recurso esta asociado al viewset definido en el item 2, según el tipo de petición esto se deriva a alguna de las funciones que el viewset tiene definidas (list, create, retive, etc). Finalmente el viewset utilizando la clase serializer, serializa o deserializa, los objectos obtenidos o a persistir según corresponda.

***
**continua leyendo la sección [[Código]]**