# Instalar Docker
Instalamos los paquetes necesarios para el proceso, agregamos el repo estable e instalamos docker.
```
yum install -y yum-utils device-mapper-persistent-data lvm2
yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
yum install docker-ce
```
Procedemos a iniciar y habilitar docker.
```
systemctl start docker
systemctl enable docker
```
### Storage driver
En la documentación de docker se recomienda utilizar `devicemapper` o `vfs` para Centos. Pero estos dos drivers no soportan el formato `ext4` que es el que utilizamos en el servidor. Por lo tanto, elegimos `overlay`, ya que soporta ext4 y además es de los más recomendados, ya que tiene de las mejores configuraciones.


# Levantar Jenkins utilizando Docker
Seguimos el tutorial de [Instalar Jenkins](https://www.katacoda.com/courses/jenkins/build-docker-images) hasta el paso 3:
Para nuestro caso armamos Jenkins usando:
```
docker run -d -u root --name jenkins -p 8080:8080 -p 50000:50000 -v /root/jenkins:/var/jenkins_home jenkins:1.651.1-alpine
```
Y ya armado, utilizamos el dashboard para realizar el paso 2 y paso 3.

Para el paso 3, primero se modificó el demonio de Docker. Se modificó el archivo: `/usr/lib/systemd/system/docker.service` cambiando la línea:
```
ExecStart=/usr/bin/dockerd -H tcp://172.17.0.1:2376 -H unix:///var/run/docker.sock
```
Además, se abrió el puerto `2376` para la comunicación de Jenkins con la Docker-API:
```
firewall-cmd --add-port=2376/tcp --permanent
```
Por otro lado, hubieron problemas porque se necesitaba abrir el puerto cada vez que se creaba un nuevo agente (puerto aleatorio). Por lo tanto, se fijó el puerto: `32736` y se abrió en el firewall:
```
firewall-cmd --add-port=32736\tcp --permanent
```

# Realizar proxypass a Jenkins
Para el proxypass se utilizó el siguiente código en el archivo `/etc/nginx/conf.d/jenkins.conf`:
```
upstream app {
    server 127.0.0.1:8081;
}
server {
    listen 80;
    server_name jenkins.grupo06.mosorio.me;

    location / {
        proxy_pass http://127.0.0.1:8081;
        proxy_redirect  default;
        proxy_http_version 1.1;

        proxy_set_header   Host              $host;
        proxy_set_header   X-Real-IP         $remote_addr;
        proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
        proxy_max_temp_file_size 0;
    }
}
```

# Construir imagen de Django
* Primeramente se inició un proyecto de django, y se agregó al repositorio.
* Luego, se utilizó como base el Dockerfile de [Dockerfile for Django](https://www.caktusgroup.com/blog/2017/03/14/production-ready-dockerfile-your-python-django-app/).
* Se asoció la cuenta de GitHub con la de DockerHub para habilitar la construcción automática.
* Para la construcción automática con Jenkins se siguió el paso 4 de [Construir container con Jenkins](https://www.katacoda.com/courses/jenkins/build-docker-images) y adicionalemente se siguió el tutorial [Run Jenkins Job On Git Push Event Automatically](http://bhargavamin.com/how-to-do/run-jenkins-job-git-push-event-automatically) comlementandolo con la documentación de jenkins [Building a software project](https://wiki.jenkins.io/display/JENKINS/Building+a+software+project) para poder crear un webhook en github de tal forma que este inicie la tarea de construcción en jenkins. La petición que envía el webhook es mediante la url:
```
http://jenkins.grupo06.mosorio.me/job/DjangoDocker/build
```

Los requisitos para el correcto funcionamiento de Django se encuentra en `requirements.txt` en el repositorio.

# Levantar la aplicación de Django

* Se realizar el proxypass de djando en `/etc/nginx/conf.d/django.conf`, con el código:
```
upstream django {
    server 127.0.0.1:8000;
}
server {
    listen 80;
    server_name django.grupo06.mosorio.me;

    location / {
        proxy_pass http://django;
        proxy_redirect  default;
        proxy_http_version 1.1;

        proxy_set_header   Host              $host;
        proxy_set_header   X-Real-IP         $remote_addr;
        proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
        proxy_max_temp_file_size 0;
    }
}
```
* Se instala `docker-compose` y se utiliza como base tanto el `docker-compose.yml` como el `docker-entrypoint.sh` de [Dockerfile for Django](https://www.caktusgroup.com/blog/2017/03/14/production-ready-dockerfile-your-python-django-app/) realizando las modificaciones pertinente. Los archivos utilizados se encuentran en el repositorio bajo el nombre de `docker-compose.yml` y `docker-entrypoint.yml`.

* Finalmente, se levanta la aplicación de django con el comando:
```
docker-compose up --build -d
```

### Consideraciones sobre Docker-compose - base de datos

En el Dockerfile, se agregó la línea:
```
&& apk add --no-cache --virtual .build-deps postgresql-client
```
Al final del primer `RUN`

### Consideraciones sobre integración Django - base de datos

Para lograr que la base de datos se integre con Django, se hicieron ciertas modificaciones.
* Primeramente se instaló `dj-database-url`:
```
pip install dj-database-url
```
* Se modificó el archivo `settings.py`, agregando:

```
import dj_database_url
DATABASE_URL=os.environ.get('DATABASE_URL')

...

#DATABASES = {
#    'default': {
#	'ENGINE': 'django.db.backends.sqlite3',
#        'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
#    }
#}
DATABASES=dict()
DATABASES["default"]=dj_database_url.parse(DATABASE_URL)

...
``` 
Y ya que la variable desde `docker-compose.yml` no era reconocida, se utilizó la de Dockerfile, modificando la línea:
```
RUN DATABASE_URL=postgres://app_user:changeme@db/app_db  /venv/bin/python manage.py collectstatic --noinput
```