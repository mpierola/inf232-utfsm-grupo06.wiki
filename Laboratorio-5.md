# Configuración Django con S3
Para configurar Django con S3 primero se deben conseguir las credenciales para acceder a S3. Se omititen dichos pasos, pero están bien explicados en [Django con S3](https://simpleisbetterthancomplex.com/tutorial/2017/08/01/how-to-setup-amazon-s3-in-a-django-project.html). Así mismo, se utiliza la misma guía para realizar la configuración.

### Paquetes necesarios
Se instalan  los paquetes necesarios para la conexión con AWS:
```
pip install boto3
pip install django-storages
```
Estos además se agregan al `requirements.txt` y se agrega la app al `settings.py`:
```
INSTALLED_APPS = [
    ...
    'storages',
]
```


### Configuración para archivos `static`
Se agrega la siguiente configuración a `setings.py`:
```
...
AWS_ACCESS_KEY_ID = os.environ.get('AWS_ACCESS_KEY_ID')
AWS_SECRET_ACCESS_KEY = os.environ.get('AWS_SECRET_ACCESS_KEY')
AWS_S3_REGION_NAME = 'us-east-2'
AWS_STORAGE_BUCKET_NAME = 'grupo06.mosorio.me'
AWS_S3_CUSTOM_DOMAIN = '%s.s3.amazonaws.com' % AWS_STORAGE_BUCKET_NAME
AWS_S3_OBJECT_PARAMETERS = {
'CacheControl': 'max-age=86400',
}
AWS_LOCATION = 'static'
AWS_S3_SECURE_URLS = False
STATICFILES_DIRS = [
os.path.join(BASE_DIR, 'mysite/static'),
]
STATIC_URL = 'https://%s/%s/' % (AWS_S3_CUSTOM_DOMAIN, AWS_LOCATION)
STATICFILES_STORAGE = 'storages.backends.s3boto3.S3Boto3Storage'
```
Notar que `AWS_ACCESS_KEY_ID` y `AWS_SECRET_ACCESS_KEY` son variables de entorno.

### Consideraciones
Al momento de utilizar variables de entorno Docker no carga las variables de entorno de `docker-compose` hasta después de realizados todos los steps. Por lo tanto, para utilizar variables de entorno en medio de la ejecución es mejor utilizar `ARG` en `docker-compose` y cambiarlas a variables de entorno `ENV` dentro del Dockerfile. Ejemplo:

* docker-compose
```
    build:
      context: .
      dockerfile: ./Dockerfile
      args:
        - ACCESS_ID=<your_aws_access_key_id>
        - ACCESS_KEY=<your_aws_secret_access_key>
```

* Dockerfile
```
...
ARG ACCESS_ID
ENV AWS_ACCESS_KEY_ID=${ACCESS_ID}
ARG ACCESS_KEY
ENV AWS_SECRET_ACCESS_KEY=${ACCESS_KEY}
...
```

# Django máquina secundaria
Para instalar Django en la máquina secundaria primero se instaló Docker siguiendo los pasos descritos en [Instalar Docker](https://github.com/mpierola/inf232-utfsm-grupo06/wiki/Laboratorio-4#instalar-docker). Los archivos de Django se dejaron en el mismo path que en la máquina principal `/srv/www/project/inf232-utfsm-grupo06/`.
Se configuró Docker para que la imagen de Django acceda a la base de datos de la primera máquina, por lo que el `docker-compose.yml` queda:
```
version: '2'
services:
  app:
    environment:
      DATABASE_URL: "postgres://app_user:changeme@<ip_privada_primera_maquina>:<puerto_db>/app_db"
      DJANGO_MANAGEPY_MIGRATE: "on"
    build:
      context: .
      dockerfile: ./Dockerfile
      args:
        - ACCESS_ID=<your_aws_access_key_id>
        - ACCESS_KEY=<your_aws_secret_access_key>
    ports:
      - "8000:8000"  
```
Por otro lado, se modifica la línea del Dockerfile:
```
RUN DATABASE_URL=postgres://app_user:changeme@<ip_privada_primera_máquina>:<puerto_db>/app_db  /venv/bin/python manage.py collectstatic --noinput
```

Finalmente, se configu´ró el proxypass con nginx:
* `/etc/nginx/conf.d/django-conf`
```
upstream django {
    server 127.0.0.1:8000;
}
server {
    listen 80;
    server_name django2.grupo06.mosorio.me;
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

# Balanceo de carga

Para el balanceo de carga se configuró nginx en la primera máquina, agregando al proxypass la segunda máquina:
* `/etc/nginx/conf.d/django.conf`
```
upstream django {
    server 127.0.0.1:8000;
    server 10.10.15.199:8000;
}
```
Esta configuración utiliza el método de balanceo Round-Robin.

## Métodos de balanceo de carga

### Round-Robin
Las requests a la aplicación son distribuidas en un estilo Round-Robin


### Least Connections
Al recibir una request esta se asigna al servidor que tenga menos conexiones activas en el momento.


### Hash

### IP-Hash
Se utiliza una función de Hash basada en la IP de los clientes para determinar qué servidor utilizar.
