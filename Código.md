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
        fields = ('id', 'url', 'titulo', 'texto', 'fecha_creacion', 'usuario', 'comentarios')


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

![PostList2](https://github.com/andresramirezmiori/simple_api_tutorial/raw/master/tutorial_images/post_list2.png)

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