Bienvenido/a a la wiki más pulenta del curso INF-323: grupo06's wiki!

# Hora y ntp
## Instalar ntpd
```
yum install ntp
```

## Iniciar y habilitar ntpd

```
sudo systemctl start ntpd
sudo systemctl enable ntpd
```

## Añadir ntp a las reglas del firewall

```
firewall-cmd --permanent --add-service=ntp
firewall-cmd --reload
```

## Agregar las zona horaria

```
vim /etc/ntp.conf
```

### Añadir al archivo lo siguiente:

```
server 3.cl.pool.ntp.org iburst
server 1.south-america.pool.ntp.org iburst
server 2.south-america.pool.ntp.org iburst
```

### Debería quedar algo así:

```
driftfile /var/lib/ntp/ntp.drift

restrict default nomodify notrap nopeer noquery kod limited

restrict 127.0.0.1
restrict ::1

server 3.cl.pool.ntp.org iburst
server 1.south-america.pool.ntp.org iburst
server 2.south-america.pool.ntp.org iburst
```

## Reiniciar ntpd

```
systemctl restart ntpd
```

# Configuración de direcciones IP

En el directorio `/etc/sysconfig/network-scripts` crear el archivo `ifcfg-eth1`

```
touch /etc/sysconfig/network-scripts/ifcfg-eth1
```

## eth0
Luego modificar el archivo `ifcfg-eth0` de tal manera que se vea así:

```
DEVICE="eth0"
ONBOOT=yes
BOOTPROTO=none
IPADDR=${IP_PRIVADA}
NETMASK=255.255.255.0
ONBOOT=yes
IPV6INIT=no
```

Para nuestro caso la `IP_PRIVADA` corresponde a `10.10.15.246`. Este archivo de configuración no tiene `GATEWAY` porque se encuentra en la red privada y no es necesario.

## eth1
Al igual que para `ifcfg-eth0`, modificamos el archivo `ifcfg-eth1` de manera que se vea:
```
DEVICE="eth1"
ONBOOT=yes
BOOTPROTO=none
IPADDR=${IP_PUBLICA}
NETMASK=255.255.255.248
GATEWAY=204.87.169.65
DNS1=200.1.19.129
DNS2=204.87.169.22
IPV6INIT=no
```

Para nuestro caso, la `IP_PUBLICA` es `204.87.169.124`, y ahora si ponemos el `GATEWAY` ya que es nuestra red publica.

# Configuración de repositorios 

En el directorio `/etc/yum.repos.d/` se comentó la línea de `mirrorlist` y se modificó la `baseurl` de `CentOS-Base.repo` por  por `http://ftp.inf.utfsm.cl/epel/7Server/x86_64/`, quedando:

```
baseurl=http://ftp.inf.utfsm.cl/centos/$releasever/os/$basearch/ 
```

Mientras que para el archivo `epel.repo` se comentó la línea de `mirrorlist` y se modificó la `baseurl` por `http://ftp.inf.utfsm.cl/epel/7Server/$basearch`, quedando:

```
baseurl=http://ftp.inf.utfsm.cl/epel/7Server/$basearch
```

Finalmente para actualizar los repos hay que ejecutar el comando:

```
yum clean all
```

# Configuración de OpenSSH server

## Modificar configuración

Para permitir el acceso unicamente mediante ssh se debe modificar el archivo `sshd_config`
```
vim /etc/ssh/sshd_config
```
Se debe modificar la línea `PasswordAuthentication yes` para que se vea así:
```
PasswordAuthentication no
```
## Recargar el servicio

Para aplicar los cambios se debe ejecutar el siguiente comando:

```
systemctl restart sshd.service
```

# Múltiples discos

## Reconocer el disco a manipular

Para saber que discos están conectados a nuestra máquina podemos utilizar el siguente comando:

```
lsblk
```

## Formatear el disco

En nuestro caso el disco a manipular es `/dev/sdb`, para darle formaso, nosotros elegimos `ext4`, usamos el siguiente comando:
```
mkfs.ext4 /dev/sdb
```

## Montar el disco

Para montar manualmente el dico se ejecuta este comando:
```
mount /dev/sdb /srv/
```
Aquí montamos la unidad /dev/sdb en el directorio /srv

## Configurar auto montado

Para que la unidad se monte automaticamente se debe modificar el archivo `fstab`.
Primero necesitamos conocer la UUID de nuestra unidad, esto lo conseguimos mediante el siguiente comando:

```
blkid -o list
```
Tras esto modificamos el archivo `fstab`

```
vim /etc/fstab
```

Y añadimos al final la línea:

```
UUID=8231d0eb-6f56-40de-b38f-517987141182 /srv/         ext4    defaults        0 0
```

Donde `8231d0eb-6f56-40de-b38f-517987141182` es la UUID obtenida anteriormente.

# Instalación de nginx

## Repositorio

Primero que anda necesitamos agregar un nuevo .repo para que luego podamos instalar y actualizar nginx. En el directorio `/etc/yum.repos.d/` creamos el archivo `nginx.repo` y lo modificamos para que se vea de esta forma:

```
[nginx]
name=nginx repo
baseurl=http://nginx.org/packages/centos/$releasever/$basearch/
gpgcheck=0
enabled=1
```

## Instalación

Para instalar nginx ejecutamos el comando:

```
yum install nginx
```

## Iniciar y habilitar

Para iniciar y habilitar nginx ejecutamos:

```
systemctl start nginx
systemctl enable nginx
```

# Seguridad

## Instalación

Instalamos Firewalld:

```
yum install firewalld
```

## Iniciar y habilitar Firewalld

Ejecutamos los comandos:

```
systemctl start firewalld
systemctl enable firewalld
```

## Agregar los servicios http y https a los puertos

```
firewall-cmd --zone=public --permanent --add-service=http
firewall-cmd --zone=public --permanent --add-service=https
```

## Zona privada

Utilizaremos la zona `work` como zona privada, asi que le asignaremos la interfaz eth0:

```
firewall-cmd --zone=work --add-interface=eth0
```

Recargamos el demonio:

```
firewall-cmd --reload
```

# Configuración de un serverblock

## Crear directorio y cambiar permisos

Creamos el directorio en donde iran nuestros archivos:

```
mkdir -p /srv/www/test
```

Modificamos los permisos:

```
chown -R nginx:nginx /srv/www/test
chmod -R 750 /srv/www/test
```

En nuestro caso creamos un archivo html para que sirva como index:

```
touch /srv/www/test/index.html
```

## Configuración 

Creamos un archivo de configuración en `/etc/nginx/conf.d/` con el nombre `test.conf`:

```
mkdir /etc/nginx/conf.d/test.conf
```

y lo modificamos para que se vea así:

```
server {                                                                                                                    
   listen       80;                                                                                                        
   server_name  grupo06.mosorio.me;                                                                                                                                                                                                                                                                                                                                                                                                           
   location / {                                                                                                                                                                                                   
      root /srv/www/test;                                                                                                     
      index  index.html;                                                                                                  
   }                                                                                                                                                                                                                                                                                                                                                                       
   error_page   500 502 503 504  /50x.html;                                                                                
   location = /50x.html {                                                                                                      
      root   /usr/share/nginx/html;                                                                                       
   }                                                                                                                                                                                                                                           }  
```

## /etc/hosts

Para asociar la url con nuestra ip modificamos `/etc/hosts` y agregamos la línea:

```
10.10.15.246 grupo06.mosorio.me grupo06
```

# Seguridad Mandatory Access Control

## Enforcing

Para activar la seguridad de SELinux, utilizamos el comando:

```
setenforce 1
```

Lo que deja a SELinux en `Enforcing`

## Problemas

Al activar SELinux tuvimos problemas con nginx, para solucionarlo primero instalamos herramientas que nos ayudaron a hacer debug:

```
yum install setroubleshoot setools
```

Luego, utilizamos `sealert` para que nos muestre los problemas de permisos:

```
sealert -a /var/log/audit/audit.log
```

Finalmente creamos y habilitamos las politicas para que nginx funcione:

```
ausearch -c 'nginx' --raw | audit2allow -M my-nginx
semodule -i my-nginx.pp  
```

# Instalación de PHP-FPM

## Descarga del repositorio IUS
Lo primero que se debe hacer para instalar php-fpm es descagar el repositorio IUS.

```
wget https://centos7.iuscommunity.org/ius-release.rpm
```

## Instalación del repositorio IUS
Una vez descargado el repositorio es necesario instalarlo, lo cual se logra de la siguiente manera:

```
rpm -Uvh --nosignature ius-release.rpm
```

## Instalación de php-fpm
Con el repositorio ya instalado se procede a instalar php-fpm.

```
yum install php56u-fpm
```

### Unix socket y TCP socket
`Unix socket` es como un socket local, es básicamente un archivo con permisos, es bastante rápido porque no pasa por la capa TCP. En cambio, el `TCP socket` son los que comúnmente se usan para comunicación hacia el exterior, o hacia otra maquina. El TCP socket es necesario para tener una conexión hacia otras redes.

### User y Group
`user` y `group` son los permisos de User y Group que tendrán los procesos hijos. `listen.user` y `listen.group` son los permisos de User y Group del unix socket.

### pm.max_children 
Es el número de procesos a ser creados al iniciar en el caso de que "pm='static'", o es el número máximo de procesos a ser creados en el caso de que "pm='dynamic'" o "pm='ondemand'". Entonces, dicho valor es el limite de request simultaneas.
Una forma de calcular este valor es: 
```
pm.max_children = <RAM dedicada al servidor web> / <memoria ocupada por un proceso>
```

### pm.start_servers
Es el número de procesos creados en un inicio. Solo se usa cuando "pm='dynamic'", su valor por defecto es:
Default Value: min_spare_servers + (max_spare_servers - min_spare_servers) / 2

### pm.min_spare_servers 
Es el número mínimo de procesos libres que se desean tener.

### pm.max_spare_servers
Es el número máximo de procesos libres que se desean tener.

### pm.max_requests.
El número de `request` que cada proceso hijo ejecutará antes de respawnear. Este respawn ayuda a prevenir y resolver `memory leaks`.

### slow_log
Utilizado para identificar scripts que demoran más que un tiempo definido previamente. Se puede utilizar para identificar qué ralentiza la página web.

# Configuración de un server block de nginx

Creamos una nueva configuración para el serverblock en `/etc/nginx/conf.d/opencart.conf`, quedando:

```
server {
    listen 80 ;
    listen [::]:80;
    server_name grupo06.mosorio.me;

    # Redirect all HTTP requests to HTTPS with a 301 Moved Permanently response.
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name grupo06.mosorio.me;

    # certs sent to the client in SERVER HELLO are concatenated in ssl_certificate
    ssl_certificate /srv/cert/fullchain.pem;
    ssl_certificate_key /srv/cert/privkey.pem;
    ssl_session_timeout 1d;
    ssl_session_cache shared:SSL:50m;
    ssl_session_tickets off;


    # modern configuration. tweak to your needs.
    ssl_protocols TLSv1.2;
    ssl_ciphers 'ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA256';
    ssl_prefer_server_ciphers on;

    # HSTS (ngx_http_headers_module is required) (15768000 seconds = 6 months)
    add_header Strict-Transport-Security max-age=15768000;

    # OCSP Stapling ---
    # fetch OCSP records from URL in ssl_certificate and cache them
    ssl_stapling on;
    ssl_stapling_verify on;

    ## verify chain of trust of OCSP response using Root CA and Intermediate certs
    ssl_trusted_certificate /srv/cert/chain.pem;

    #resolver <IP DNS resolver>;

    access_log  /var/log/nginx/host.access.log  main;

    root /srv/www/opencart;
    index index.php index.html;
    location / {
        #root   /usr/share/nginx/html;
        #root /srv/www/opencart;
        #index  index.php;
        try_files $uri $uri/    =404;
    }

    error_page 404 /404.html;
    error_page   500 502 503 504  /50x.html;
    location = /50x.html {
        root   /usr/share/nginx/html;
    }

    location ~ \.php$ {
        try_files $uri =404;
        fastcgi_pass 127.0.0.1:9000;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
   }

}
```
Esto además permite solo conexiones mediante HTTPS, ya que todas las conexiones de HTTP son redirigidas a HTTPS.

# Instalación de Percona Server

## Instalación del repositorio de Percona
Lo primero que se debe hacer es instalar el repositorio de Percona.

```
yum install http://www.percona.com/downloads/percona-release/redhat/0.1-4/percona-release-0.1-4.noarch.rpm
```

## Instalación de Percona
Con el repositorio ya instalado, se procede a instalar Percona.
```
yum install Percona-Server-server-57
```

## Inicio de Percona Server
Cuando haya terminado la instalación se debe iniciar el servicio y habilitarlo para que se inicie automáticamente tras reinicios.

```
systemctl start mysql
systemctl enable mysql
```

## Creación de la base de datos
Lo primero es conocer la contraseña del usuario root de mysql.
```
head /var/log/mysqld.log
```

Luego se entra a la shell de mysql.
```
mysql -u root -p
```

Para continuar se debe cambiar la clave del usuario root.
```
ALTER USER 'root'@'localhost' IDENTIFIED BY 'new_password';
```

Luego se crea la base de datos.
```
CREATE DATABASE database_name;
```

## Creación del usuario para la base de datos.
Como root se crea el usuario.
```
CREATE USER 'newuser'@'localhost' IDENTIFIED BY 'password';
```

Se le dan los permisos sobre la base de datos.
```
GRANT ALL PRIVILEGES ON database_name . * TO 'newuser'@'localhost';
```

Y se recargan los privilegios de las bases de datos.
```
FLUSH PRIVILEGES;
```

# Instalación Opencart
Seguimos las instrucciones de instalación:

### Step 0
Instalamos los modulos de php que se necesitarán más adelante.

```
yum install php56u-gd
yum install php56u-mysqlnd.x86_64
```

### Step 1
Bajamos todos los archivos de "Upload" desde el Git hacia nuestro Document Root: `/srv/www/opencart`.

```
cd /srv/www/opencart
git init
git remote add -f origin https://github.com/opencart/opencart
git config core.sparseCheckout true
echo "upload/" >> .git/info/sparse-checkout
git pull origin master
mv upload/* .
rm -rf upload/
```

### Step 2
Renombramos el archivo `config-dist.php` a `config.php` y `admin/config-dist.php` a `admin/config.php`.

### Step 3
Modificamos los archivos y directorios para que tengan los permisos de escritura correctos.

### Step 4
Accedemos desde el navegador a nuestra página y seguimos las instrucciones que aparecen.

### Step 5
Al finalizar los pasos de instalación/configuración que aparecen en la página web eliminamos el directorio `install/`

# Automatización
Para realizar la automatización de ciertas tareas se pueden usar diversas plataformas de software, en este caso se utiliza Ansible.

## Instalación de Ansible

```
yum install ansible
```
## Configuración de hosts de ansible
Es necesario configurar los hosts sobre los cuales actuará ansible, para esto se debe realizar lo siguiente con permisos de superusuario:

```
vim /etc/ansible/hosts
```

Debe quedar algo así:
```
[servers]
host1 ansible_ssh_host=192.0.2.1
host2 ansible_ssh_host=192.0.2.2
host3 ansible_ssh_host=192.0.2.3
```

Donde servers es el nombre del grupo, el cual se puede poner a elección, host1, host2 y host3 son los alias utilizados para los servidores y las ip 192.0.2.1, 192.0.2.2 y 192.0.2.3 son las ip correspondientes a cada servidor.
Se asume que el servidor tiene acceso a las máquinas mediante ssh y sin necesidad de contraseña.

Para nuestro caso, `/etc/ansible/hosts` quedó de la siguiente manera:
```
[servers]
slave ansible_ssh_host=10.10.15.199
master ansible_ssh_host=10.10.15.246
```

# Nueva Máquina
En la nueva máquina se realizaron los procedimientos antes descritos y se realizaron de forma automática mediante Ansible los siguientes procedimientos:
- Instalación de NGINX
- Instalación de PHP-FPM
- Configuración del serverblock
- Configuración TLS

Para permitir la conexión por el puerto 3306, se configuró el firewall en la máquina antigua:

```
firewall-cmd --zone=work --permanent --add-port=3306/tcp
firewall-cmd --reload
```
Y en la nueva máquina:
```
firewall-cmd --zone=public --permanent --add-port=3306/tcp
firewall-cmd --reload
```

# Reparando la configuración anterior

### worker_processes
El número de procesos a crear y que se ligan a la IP y el puerto. Es común utilizar un proceso por cada core del sistema. Un comando que se puede utilizar para calcular dicho numero es:
```
grep processor /proc/cpuinfo | wc -l
```

### worker_conections
Este número le dice a nuestros procesos cuantas conexiones pueden ser servidas simultáneamente por nginx. Podemos saber este límite utilizando el siguiente comando:

```
ulimit -n
```

### server_tokens
Activa o desactiva el entregar la versión de nginx en mensajes de errores y en el header de las respuestas. Su valor por defecto es:
```
server_tokens on
```

### listen
Le dice a nginx el hostname/IP y el puerto TCP que debería utilizarse para las conexiones. 
Ejemplo de aceptar conexiones HTTP de cualquier IP:
```
listen 80;
```

### logs
Se utilizó un `error_log` general para las conexiones de nginx, y se utilizó un `access_log` para las conexiones HTTPS del servidor.
```
...

error_log /var/log/nginx/error.log warn;

...

server {
...

access_log /var/log/nginx/host.access.log main;

...
}

...
```

# TLS

### uso diffie-hellman
El algoritmo de Diffie-Hellman permite establecer comunicación segura con clave simetrica para dos o más entidades anonimas que no han tenido contacto previo y que utilizan un canal inseguro. Su seguridad radica en la extrema dificultad teorica de calcular logaritmos discretos.

Su funcionamiento se basa en el uso de dos números públicos y un número secreto por cada entidad en la comunicación.

En conexiones de TLS/SSL se utiliza "ephemeral Diffie-Hellman" (DHE).

### ssl_stapling
`ssl_stapling` se refiere al uso de OCSP stapling, el cual permite al servidor enviar querys de OCSP para validar certificados SSL y guardar la respuesta en cache. Esto permite al servidor revisar la validez de sus certificados y eliminar la necesidad del cliente de contactar una autoridad certificadora.

### ssl_protocols
Son los protocolos de SSL y TLS que se permiten. Esto permite limitar y utilizar sólo los protocolos más seguros.

### beneficios http2
La multiplexación permite aumentar la velocidad de múltiples request al realizar todas esas request en una sola conexión, en lugar de realizar una request por conexión. Esto soluciona el problema de congestión causado por "Head-of-line blocking".

Permite cargar los archivos como CSS, JS, etc. necesarios antes de que el cliente los pida, aumentando la velocidad de las respuestas. Esto debido a que algunos archivos al ser procesados pedían otros archivos, y estos posteriormente podían pedir muchos más, ralentizando la obtención y el procesamiento de la página. Con `http2` se envían todos los archivos necesarios desde el inicio.

# Optimización base de datos (Master y Slave)

Se utilizó el Wizard de Percona para generar una configuración con buenas prácticas, para el caso del server Slave se generaron un par de configuraciones adicionales.

### innodb_buffer_pool_size
Sirve para tener en cache la data y los índices de las tablas, con objetivo de disminuir el I/O en el disco. Se uso el valor dado por el Wizard, el cual corresponde al valor máximo de memoria posible sin entorpecer el resto de procesos. 
```
innodb-buffer-pool-size        = 592M
```

### innodb_buffer_file_size
En la versión utilizada (MySQL 5.7.19), el parámetro `innodb_buffer_file_size` ya no se utiliza. Por lo menos desde la versión MySQL 5.5 ya no se utiliza.

### max_connections
El máximo número de conexiones de clientes simultaneas. El valor por defecto es de 151, debido a que utilizamos Linux, deberíamos ser capaces de soportar al menos entre 500 y 1000 conexiones simultaneas, por lo tanto, se utilizó el valor entregado por el Wizard:
```
max-connections                = 500
```

### innodb_file_per_table
Este parámetro indica que innodb guarda la data y los index de las nuevas tablas creadas en archivos `.idb` diferentes. Esto permite que al eliminar/truncar tablas, el archivo es eliminado, dejando ese espacio libre de disco. El valor por defecto desde la versión MySQL 5.6 es 1 (enable). Como no utilizamos un servidor dedicado a la base de datos, este valor debería encontrarse habilitado.
```
innodb-file-per-table          = 1
```

### innodb_flush_log_at_trx_commit
Este valor controla el balance entre tener un sistema estrictamente ACID y un sistema con alto rendimiento. Utilizamos el valor por defecto: 1. Esto debido a que la base de datos contiene datos de usuarios.
```
innodb-flush-log-at-trx-commit = 1
```

### innodb_flush_method
Es el método utilizado para escribir la data desde la memoria al disco, i.e. los archivos de datos y logs de innodb. Ocupamos `O_DIRECT` porque nuestra aplicación tiene su propio cache, lo que asegura que no utilizamos más memoria de la necesaria.
```
innodb-flush-method            = O_DIRECT
```

### innodb_log_buffer_size
Indica el tamaño del buffer que utiliza innodb para escribir los logs en el disco. Desde la versión MySQL 5.7.6 se utiliza un buffer del doble de tamño (16MB). El Wizard de Percona no indicó ningún valor en específico, por lo que utilizamos el valor por defecto: 16MB. 

### query_cache
El query_cache es un cache cuyo objetivo es ahorrar el realizar múltiples operaciones a la base de datos cuando el resultado es constante. Para el query cache se utilizan los parámetros `query_cache_type` y `query_cache_size`, pero en general query_cache ya no es utilizado (es deprecado en la versión 5.7.20). Por lo mismo, se utilizan los valores por defecto `query_cache_size 0` y `query_cache_type 0`
```
query-cache-type               = 0
query-cache-size               = 0
```

### logging
Los parámetros en logging indican los parámetros utilizados para el sistema de logs. Ocupamos los parámetros `log_error`, `log_queries_not_using_indexes`, `slow_query_log` y `slow_query_log_file`. Para el caso de las ubicaciones de los logs, decidimos dejarlos junto a todos los logs del sistema (/var/log/).  `log_queries_not_using_indexes 1` habilita el uso de log para querys que no usan index para buscar filas. `slow_query_log 1` activa el uso de logs para querys que toman más tiempo en ejectutarse.
```
log-error                      = /var/log/mysqld.log
log-queries-not-using-indexes  = 1
slow-query-log                 = 1
slow-query-log-file            = /var/log/mysql-slow.log
``` 

# Replicación 
Se siguieron los pasos de la documentación oficial para realizar la replicación.

### Step 0: Preparación previa
Se abrió el puerto 3306 en las interfaces privadas de ambos servidores. Se habilitó los binlogs y se les seteo `server-id 1` al Master y `server-id 2` al Slave.

### Step 1: Hacer backup en Master

Se seteo el nombre del user y la password en el archivo de configuración `/etc/percona-server.conf.d/mysqld.cnf`.
Primeramente, hacemos una copia de la data de la base de datos:
```
innobackupex --user="$db_user" --password="$user_password" /root/backup
```
Luego, preparamos el snapshot activando los logs:
```
innobackupex --user="$db_user" --password="$user_password" --apply-log /root/backup/$TIMESTAMP
```

### Step 2: Copiar el backup al Slave

Traspasamos el backup del Master al Slave:
```
rsync -avpP -e ssh /root/backup/$TIMESTAMP 10.10.15.199:/root/mysql_master/
```

Luego, guardamos la base de datos actual en el Slave, y la reemplazamos con la proveniente del Master.
```
mv /var/lib/mysql /var/lib/mysql.backup
mv /root/mysql_master /var/lib/mysql
```

Finalmente, cambiamos los permisos
```
chown -R mysql:mysql /var/lib/mysql
```

### Step 3: Configurar el Master
En la base de datos entregamos los permisos correspondientes al Slave para conectarse
```
mysql> GRANT REPLICATION SLAVE ON *.* TO slave_user@10.10.15.199 IDENTIFIED BY "$slave_password";
```

### Step 4: Configuración del Slave
Configuramos MySQL con lo indicado en el issue 19.

### Step 5: Comenzamos la replicación
Miramos el contenido de `xtrabackup_binlog_info` y ejecutamos en MySQL en el Slave:
```
mysql> CHANGE MASTER TO MASTER_HOST=10.10.15.246, MASTER_USER=slave_user, MASTER_PASSWORD="$slave_password", MASTER_LOG_FILE="$binlog_file", MASTER_LOG_POS="$binlog_pos";
```

Finalmente, iniciamos la replicación:
```
mysql> START SLAVE;
```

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
* Para la construcción automática con Jenkins se siguió el paso 4 de [Construir container con Jenkins](https://www.katacoda.com/courses/jenkins/build-docker-images) y adicionalemente se siguió el tutorial [Run Jenkins Job On Git Push Event Automatically](http://bhargavamin.com/how-to-do/run-jenkins-job-git-push-event-automatically) comlementandolo con la documentación de jenkins [Building a software project](https://wiki.jenkins.io/display/JENKINS/Building+a+software+project) para poder crear un webhook en github de tal forma que este inicie la tarea de construcción en jenkins.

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