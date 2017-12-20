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
      DJANGO_MANAGEPY_MIGRATE: "on"
    build:
      context: .
      dockerfile: ./Dockerfile
      args:
        - DATABASE_URL=postgres://app_user:changeme@<ip_privada_primera_maquina>:<puerto_db>/app_db
        - ACCESS_ID=<your_aws_access_key_id>
        - ACCESS_KEY=<your_aws_secret_access_key>
    ports:
      - "8000:8000"  
```


Finalmente, se abrió el puerto `5432` (base de datos) en el firewall de la máquina principal
```
firewall-cmd --add-port=5432/tcp --zone=work --permanent
```


# Balanceo de carga

Para el balanceo de carga se configuró nginx en la primera máquina, agregando al proxypass la segunda máquina:
* `/etc/nginx/conf.d/django.conf`
```
upstream django {
    ip_hash;
    server 127.0.0.1:8000;
    server 10.10.15.199:8000;
}
```
Esta configuración utiliza el método de balanceo ip_hash, para tener en consideración la persistencia de las conexiones.

## Métodos de balanceo de carga

### Round-Robin
Las requests a la aplicación son distribuidas en un estilo Round-Robin. Este método es el default. Este método toma en consideración los pesos designados.


### Least Connections
Al recibir una request esta se asigna al servidor que tenga menos conexiones activas en el momento. Este método toma en consideración los pesos designados.

Para utilizar este método se debe agregar la línea `least_conn` en la configuración. Ejemplo:
```
upstream myapp1 {
    least_conn;
    server srv1.example.com;
    server srv2.example.com;
    server srv3.example.com;
    }
```

### Hash
La request es enviada a un servidor determinado por una key definida por usuario que puede ser un texto, una variable, o una combinación. Por ejemplo: la IP y el puerto, o la URI. Las request serán igualmente distribuidas.

Para utilizar este método se debe agregar la línea `hash` en la configuración, junto con el tipo de key a utilizar. Ejemplo:
```
upstream myapp {
    hash $request_uri;

    server myapp1.example.com;
    server myapp2.example.com;
}
```

### IP-Hash
Se utiliza una función de Hash basada en la IP de los clientes para determinar qué servidor utilizar. 
Para el método de round-robin y de least-connected cada request de un cliente puede ser distribuida a distintos servidores. En caso de ser necesario prevenir dicho comportamiento se puede utilizar el método IP-hash. En caso de que un servidor tenga que ser removido temporalmente, se puede usar el parámetro `down` para mantener el hash del cliente.

Para utilizar este método se debe agregar la línea `ip_hash` en la configuración. Ejemplo:
```
upstream myapp1 {
    ip_hash;
    server srv1.example.com;
    server srv2.example.com;
    server srv3.example.com  down;
}
```

## Parámetros utilizados
* max_fails

Se dejó el valor por default: `max_fails=1`. Siendo este valor la cantidad de intentos de conexión al servidor fallidos que sucederán en el tiempo `fail_timeout` antes de considerar al servidor no disponible
* fail_timeout

Se dejó el valor por default: `fail_timeout=10s`. Es el valor en el cual los intentos de conexión fallidos de `max_fails` ocurren.
* slow_start

El parámetro `slow_start` setea el tiempo en el que el servidor repondrá su peso desde 0 hasta el valor de `weight` luego de que el servidor vuelve a estar disponible. Su valor por default es 0, lo que significa que está desactivado.
Para el caso del método de IP-Hash y de Hash, no se puede utilizar este parámetro.


