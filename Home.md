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
