# Una API sencilla con Django y Docker
## Motivación:
En mi trabajo actual (al menos al momento de escribir estas líneas), me encuentro usando, entre otras, las dos tecnologías que destaco en el título del documento. El no incluir las otras tecnologías no quiere decir que las mismas no me agraden, pero estas son hasta la fechas las que más me han convencido y también más suelo recomendar.
La idea de este pseudo-tutorial, si es que en algún momento logra convertirse en tutorial, no es enseñar nada exaustivamente, ni siquiera dar todas las nociones básica. Lo que quiero lograr, es mostrar la utilidad de Django Rest Framework para realizar apis REST y tal vez sirva como punto de partida para que alguien decida utilizarlo. El hecho de usar **docker** para el entorno, es no perder tiempo con el preparado del mismo, si bien hay que instalar **docker** y **docker-compose** para poder seguir el tutorial, no hace falta más que eso ya que las instrucciones para correrlo, detenerlo, etc, van a estar enunciadas. Igualmente al final del tutorial se recomendarán tutoriales más serios para aquellos que decidan utilizar alguna de estas tecnologías.

##Preparando el entorno:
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

##Pre-Código:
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

##Manos en el Código:
Ahora si llegamos finalmente a la parte que nos interesa. Antes que nada deberíamos tener el entorno corriendo, para verificarlo corremos:

    docker ps 

Deberíamos ver que se encuentran las imágenes simpleapitutorial_django_1 y simpleapitutorial_db_1, en caso de no ser asi dentro de la carpeta donde tenemos el archivo docker-compose.yml ejecutamos:
 
    docker-compose up -d

Notar que en lugar de ejecutar _docker-compose up_ podriamos haber usado _docker-compose start_, ya que los containers se encontraban construidos desde la primera sección y el up lo que va a hacer es reconstruirlos.
Buenos ahora vamos a crear nuestro proyecto django, para esto necesitmas ingresar al container django ejecuando:

    docker exec -it simpleapitutorial_django_1 bash

Esto debería dejarnos en la terminal bash del container dentro de la carpeta code y dentro de esta misma carpeta vamos a ejecutar la siguiente instrucción:

    django-admin.py startproject api_example

Lo cual debería generar la siguiente estructura de archivos

    api_example
    ├── api_example
    │   ├── __init__.py
    │   ├── settings.py
    │   ├── urls.py
    │   └── wsgi.py
    └── manage.py

> Nota: aca podría agregar algunas aclaraciones sobre algunos de estos archivos, por ejemplo el manage.py y el settings.py, pero quitaría un poco la idea de solo mostrar la versatilidad de drf.

Desde afuera del container docker, podemos ver que esta carpeta está creada en _simple_django_tutorial/django/_ dado que esta última está montada en el container dentro de la carpeta code. Consecuentemente todos lo que creamos en nuestra pc dentro de esta carpeta, estará visible para el container y viceversa. Ahora como estos archivos los creamos desde el container, con el usuario root del mismo, no van a ser escribibles hasta que desde una terminal de nuestra pc cambiemos su owner con:

    sudo chown -R $USER:$USER ./

Listo ahora para comprobar que todo esta funcionando y listo para conectarnos a la base de django e iniciar el código, dentro del container ingresamos a la carpeta api_example y ejecutamos
 
    python manage.py runserver 0.0.0.0:8000

Debería aparecer algo del siguiente tipo

    April 08, 2016 - 20:04:56
    Django version 1.8.4, using settings 'api_example.settings'
    Starting development server at http://0.0.0.0:8000/
    Quit the server with CONTROL-C.

Lo que indica que nuestro proyecto django esta corriendo y escuchando en el puerto 8000 del container el cual lo tenemos linkeado al 8000 de nuestro host, gracias a la configuración seteada en el archivo _docker-compose.yml_. Luego si en nuestro navegador ingresamos a http://localhost:8000/, debería aparecer el siguiente contenido

![wellcome](https://github.com/andresramirezmiori/simple_api_tutorial/raw/master/tutorial_images/wellcome.png)

Configuraciones Django:
Vamos a configurar el acceso a la base de datos y django rest framework dentro de nuestro proyecto, yo particularmente como IDE utilizo PyCharm, pero cada uno puede usar su editor de preferencia. Desde el editor que se haya elegido abrimos el archivo _api_example/settings.py_, que es el archivos con las configuraciones del proyecto, dentro del mismo reemplazamos la sección donde dice:

```python 
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
    }
}
```

Por

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'postgres',
        'USER': 'postgres',
        'PASSWORD': 'mipassword',
        'HOST': 'db_1',
        'PORT': '',
    }
}
```
Con esto estaríamos en condiciones de conectarnos a la base de datos desde Django. Como particularidad Django usa un sistema de migrations para persistir los cambios en los modelos dentro de la base de datos y poder volverlos atrás en caso de ser necesario. Por defecto django crea modelos para el sistema de autenticación que trae, entre otras cosas, esto hace necesario correr unas migrations, que ya vienen creadas, en nuestra base de datos que acabamos de configurar. Si en ningún momento se interrumpio el servidor django que levantamos anteriormente corriendo la instruccion `python manage.py runserver 0.0.0.0:8000`, vamos a notar que al modificar el archivos setting.py automaticamente se vuelve a reiniciar y seguramente mostró el siguiente mensaje

    You have unapplied migrations; your app may not work properly until they are applied.
    Run 'python manage.py migrate' to apply them.

    April 08, 2016 - 22:28:17
    Django version 1.8.4, using settings 'api_example.settings'
    Starting development server at http://0.0.0.0:8000/
    Quit the server with CONTROL-C.

Se puede ver que está indicando que tenemos migrations sin aplicar, las cuales podemos ejecutar, interrumpiendo el  servidor django con `Ctrl+C` y ejecutando la instrucción:

    python manage.py migrate

Ya que se crearon las tablas del sistema de autenticación de django procedemos a crear un superusuario con la instrucción

    python manage.py createsuperuser

Esto nos va a pedir el nombre de usuario que queremos, un email y el password dos veces. Para probar solo hace falta volver a correr el servidor django con `python manage.py runserver 0.0.0.0:8000` y en nuestro navegador ingresamos al admin del proyecto (http://localhost:8000/admin), con el usuario y contraseña que acabamos de especificar, donde podemos crear grupos y usarios:

![admin](https://github.com/andresramirezmiori/simple_api_tutorial/raw/master/tutorial_images/admin.png)

##Código:
Ahora si, como no pienso ser original vamos a escribir el código correspondiente a un blog, que va a tener solo dos modelos **Post** y **Comentario**. La idea es que los usuarios puedan crear Post y hacer comentarios a los mismo. Algunas de las decisiones no van a ser las más acertadas  pero la idea no es venderle esto a nadie, y cada uno puedo modificar el código a su antojo. Antes de iniciar entonces crearemos dentro del proyecto el módulo (app) **Blog**. Para esto interrumpimos el servidor django con `Ctrl+C` dentro del container, y corremos:
 
    python manage.py startapp blog
 
Esto va a crear una carpeta llamada blog con la siguiente estructura de archivos

    blog
    ├── admin.py
    ├── __init__.py
    ├── migrations
    │   └── __init__.py
    ├── models.py
    ├── tests.py
    └── views.py

Otra vez, como corrimos este comando desde el container siendo root, desde una terminal fuera del container cambiamos el owner para poder modificar los archivos, para esto ingresamos a la carpeta blog y ejecutamos.

    sudo chown -R $USER:$USER ./

Al crear este nuevo módulo tenemos que habilitarlo y de paso también habilitamos django rest framework para que podamos utilizarlo desde nuestro proyecto django. Los módulos/aplicaciones habilitados en django se especifican dentro del archivo _settings.py_, que es el mismo archivo donde pusimos la configuración de la base de datos.

Reemplazamos:
```python
INSTALLED_APPS = (
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
)
```
Por
```python 
INSTALLED_APPS = (
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'rest_framework',
    'blog',
)
```
O más bien agregamos las líneas _rest_framework_ y _blog_ a la lista de _INSTALLED_APPS_. 

Ahora en el archivo _urls.py_ que se encuentra dentro de la carpeta api_example agregamos la linea 
```python
url(r'^blog/', include('blog.urls')),
``` 
al arreglo urlpatterns, debería quedar algo de la forma:
```python
urlpatterns = [
    url(r'^admin/', include(admin.site.urls)),
    url(r'^blog/', include('blog.urls')),
]
```
Esto le indica a django que dentro de un archivo urls que se encuentra en el módulo blog, va a encontrar a donde dirigir todas las peticiones que inicien en http://tu_hots/blog/
Claramente aún tenemos que crear este archivo 
###Version 1
####Modelos:
Dentro del archivo models.py que se encuentra en la carpeta blog, agregamos el siguiente código
```python
# -*- coding: utf-8 -*-
from django.contrib.auth.models import User
from django.core.exceptions import ValidationError
from django.db import models

# Create your models here.
class Post(models.Model):
    titulo = models.CharField(blank=False, null=False, max_length=255)
    texto = models.TextField(blank=False, null=False)
    fecha_creacion = models.DateTimeField(null=False, blank=False, auto_now_add=True)
    usuario = models.ForeignKey(User)

    def __unicode__(self):
        return self.titulo

class Comentario(models.Model):
    texto = models.TextField(blank=False, null=False)
    fecha_creacion = models.DateTimeField(null=False, blank=False, auto_now_add=True)
    usuario = models.ForeignKey(User)
    post = models.ForeignKey(Post, related_name="comentarios")

    def __unicode__(self):
        return str(self.pk)
```
Con esto tenemos especificados los dos modelos con los que se publicarían los Post. Como se dijo anteriormente Django usa un sistema de migrations para para crear los modelos en la base de datos, luego tenemos que crear las migrations y ejecutarlas. Para esto, primero detenemos el servidor django con `Ctrl+C` y ejecutamos

    python manage makemigrations blog
    python manage migrate

La primera instrucción crear un archivo de migrations (_0001_initial.py_), con las instrucciones para que luego al ejecutarla se creen los modelos en la base de datos, en la carpeta _blog/migrations/_, y la segunda instrucción corre estas migrations. Con esto los modelos ya deberían estar en la base de datos y podemos poner otra vez el servidor a correr con 
    
    python manage runserver 0.0.0.0:8000

Como único detalle el campo **post** de la clase **Comentario** tiene especificado un atributo **related_name**, esto especifica la relación inversa, lo que quiere decir que desde una instancia de post **a**, se puede acceder a todos sus comentarios haciendo **a.comentarios**

####Serializers:
Creamos un arhchivo serializers.py dentro de la carpeta blog con el siguiente contenido
```python
# -*- coding: utf-8 -*-
from django.contrib.auth.models import User
from rest_framework import serializers
from blog.models import Post, Comentario


class PostSerializer(serializers.HyperlinkedModelSerializer):
    usuario = serializers.PrimaryKeyRelatedField(queryset=User.objects.all())
    class Meta:
        model = Post
        fields = ('id', 'url', 'texto', 'fecha_creacion', 'usuario', 'comentarios')


class ComentarioSerializer(serializers.HyperlinkedModelSerializer):
    usuario = serializers.PrimaryKeyRelatedField(queryset=User.objects.all())

    class Meta:
        model = Comentario
        fields = ('id', 'url', 'texto', 'post', 'fecha_creacion', 'usuario')


```
Notar que en ambas clases definidas se declaró la lista de campos (**fileds**) que deseamos mostrar, y el **model** con el que machea el serializer dado que heredan de Hyperlinked**Model**Serializer, la parte de **Hyperlinked** hace que nuestra api sea navegable, haciendo que las relaciones a otros modelos se muestren como urls a sus apis. Ahora como no tenía ganas de crear una api (viewset, serializer, url) para usuario, se especificó que explícitamente se use el id del mismo para mostrar.

####ViewSets:
Creamos un archivo api.py dentro de la carpeta models y dentro del mismo ponemos el siguiente código:
```python
# -*- coding: utf-8 -*-
from rest_framework import viewsets, status, filters
from blog.models import Post, Comentario
from blog.serializers import PostSerializer, ComentarioSerializer


class PostViewSet(viewsets.ModelViewSet):
    model = Post
    serializer_class = PostSerializer
    queryset = Post.objects.all()


class ComentarioViewSet(viewsets.ModelViewSet):
    model = Comentario
    serializer_class = ComentarioSerializer
    queryset = Comentario.objects.all()
```
Acá no tenemos demasiado para decir. Para cada ViewSet, que es el lugar donde ya contamos con un list, retrive, create y update por defecto, le indicamos para que recurso/modelo lo estamos creando, que serializer queremos que use para serializar los datos y un queryset, que serian los recursos por defecto a mostrar (aca podriamos prefiltrar si quisieramos)

Urls:

Bueno como último paso solo nos falta indicar como se resuelven las urls, para esto creamos un archivo llamado _urls.py_ dentro de la carpeta blog y dentro del mismo definimos:

```python
# -*- coding: utf-8 -*-
from django.conf.urls import patterns, url, include
from rest_framework import routers

from blog.api import PostViewSet, ComentarioViewSet

router = routers.DefaultRouter()
router.register(r'posts', PostViewSet)
router.register(r'comentarios', ComentarioViewSet)

urlpatterns = patterns('',
    url(r'^api/v1/', include(router.urls)),
)
```

Como habiamos comentado antes en el archivo _urls.py_ que se encuentra dentro de la carpeta _api_example_, le indicamos que todo lo que inicie con _/blog/_ lo busque a partir de este archivo que estamos definiendo y en este archivo indicamos que si continua con _api/v1/posts/_ use **PostViewSet** y en el caso de _api/v1/comentarios/_ **ComentarioViewSet**. A partir de este momento si no cometimos ningún error en el código y el servidor django sigue corriendo, podemos en nuestro navegador escribir http://localhost:8000/blog/api/v1/ y veriamos el api_root donde estan los links a las dos apis que acabamos de definir

![apiRoot](https://github.com/andresramirezmiori/simple_api_tutorial/raw/master/tutorial_images/api_root.png)



Si ingresamos a **posts** por ejemplo vamos a acceder a una página como la siguiente en la cual ya podemos crear nuevos post, ver todos los post listados o ingresar uno nuevo.

![PostList](https://github.com/andresramirezmiori/simple_api_tutorial/raw/master/tutorial_images/post_list.png)

Bueno con esto a grandes rasgos tenemos todo lo necesario para manejar mediante una api **Post** y **Comentarios**.

###Version 2
Ahora un par de cosas que me gustaría agregar, para mostrar un poco más la versatilidad de **DRF**, ya que al día de hoy me parecen de suma ayuda

1. Hacer que la api nos pida autenticación

2. Crear los comentarios a partir de un post, haciendo un http post a la dirección _blog/api/v1/post/<id_post>/comentarios/_. De esta forma en lugar de crear comentarios libres indicandoles a los mismo cual es el post para el cual se realizan, vamos a hacer que la API **Comentarios** sea ReadOnly y estos solo puedan ser creados a partir de un post existente

3. Hacer que el usuario que crea el comentario y/o el post se asigne automáticamente al recurso, y no tengamos que seleccionarlo

Para el item 1, lo único que tenemos que hacer es indicarle a **DRF** el/los métedos de autenticación que queremos que utilice por defecto. Abrimos el archivo _settings.py_ que se encuentra en la carpeta _api_example_ y agregamos las siguientes lineas

```python
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': (
        'rest_framework.authentication.SessionAuthentication',
        'rest_framework.authentication.BasicAuthentication',
    ),
    'DEFAULT_PERMISSION_CLASSES': (
        'rest_framework.permissions.IsAuthenticated',
    ),
}
```

Con esto le indicamos los métodos de autenticación que se pueden utilizar y que por defecto requiera estar autenticado. Ahora para poder autenticarnos agregamos al archivo _urls.py_ que se encuentra dentro de la carpeta _api_example_, un redireccionamiento al view de autenticacion de **DRF**, agregando la linea
`url(r'^api-auth/', include('rest_framework.urls', namespace='rest_framework'))`, al arreglo `urlpatterns` dejándolo de la forma

```python
urlpatterns = [
    url(r'^admin/', include(admin.site.urls)),
    url(r'^blog/', include('blog.urls')),
    url(r'^api-auth/', include('rest_framework.urls',
                               namespace='rest_framework')),
]
```

Ahora ingresando al api_root deberíamos ver algo de la forma

![apiRootLogin](https://github.com/andresramirezmiori/simple_api_tutorial/raw/master/tutorial_images/root_login.png)

Donde se puede notar tanto que se requiere una autenticación como que apareció un botón **Log in** arriba a la derecha.

Bueno ahora el código con las modificaciones para cumplir con los otros dos items….

##Colaboradores:
Los siguientes son los que pretendo que sean mis principales colaboradores y críticos en esta tarea, además de ya ser las personas que siempre consulto cada vez que tengo dudas en algunas de las áreas donde se destacan.

* [Gastón Sas](https://ar.linkedin.com/in/gastón-sas-9167215): Gastón es un gran programador que además de haber estudiado junto a él y tener infinidad de proyectos independientes inconclusos juntos, tuve y aún tengo la suerte de cada tanto poder trabajar juntos, ya me da la tranquilidad de saber que siempre cumple con lo que se compromete y de excelente forma.

* [Juan Manuel Schillaci](https://ar.linkedin.com/in/jmschillaci): Actualmente trabajo con Juan y es mi referente en cuanto a las tecnologías que intento mostrar en este documento. Juan es un fanático de **Python**, buenas prácticas de programación, automatización, etc. Fundó una cooperativa de desarrollo ([devecoop](http://devecoop.com/)), la cual aún conserva y siempre está buscando nuevas tecnologías para automatizar y mejorar el flujo de trabajo.

* [Julian Dondero](https://ar.linkedin.com/in/julian-dondero-587b8531/en): Con Julián también trabajo actualmente y es el correcaminos de la programación. Le encanta la programación web y siempre está un paso adelante en el código. Pareciera que el piensa directamente en HTML porque maqueta al tiempo que uno dibuja en papel y cuando tiene un minuto libre aprende una nueva tecnología. Tiene un montón de proyectos independientes y su [página](http://juliandondero.com/#/) refleja mucho lo que es él. Licenciado en Cs. de la computación le gusta **Ruby**, **Angular**, etc

##Proximamente:
* Oauth configuración y uso


##Tutoriales recomendados
* **Django**: https://docs.djangoproject.com/es/1.9/intro/tutorial01/ Tutorial oficial en español, de Django
* **Django Rest Framework**: http://www.django-rest-framework.org/#quickstart Tutorial official de django rest framework, la verdad que es muy completo y leer provee muchas herramientas a la hora de realizar apis, más que nada cuando uno se quiere desviar un poco del curso normal 
* **Docker**: https://github.com/docker/docker-birthday-3 tutorial que saco docker por su tercer aniversario, da una idea muy clara de como docker puede agilisar el desarrollo mostrando un entorno que utiliza 4 lenguajes distintos y una base de datos
* **Docker-compose**: https://docs.docker.com/compose/gettingstarted/ al final trae un par de quick start con ejemplos de **Django**, **Rails** y **WordPress**