Welcome to the inf232-utfsm-grupo06 wiki!
# Hora y ntp
## Instalar ntpd
`yum install ntp`

## Iniciar y habilitar ntpd

```sudo systemctl start ntpd
sudo systemctl enable ntpd
```

## Añadir ntp a las reglas del firewall

```firewall-cmd --permanent --add-service=ntp
firewall-cmd --reload
```

## Agregar las zona horaria

`vim /etc/ntp.conf`

### Añadir al archivo lo siguiente:

```server 3.cl.pool.ntp.org iburst
server 1.south-america.pool.ntp.org iburst
server 2.south-america.pool.ntp.org iburst
```

### Debería quedar algo así:

```driftfile /var/lib/ntp/ntp.drift

restrict default nomodify notrap nopeer noquery kod limited

restrict 127.0.0.1
restrict ::1

server 3.cl.pool.ntp.org iburst
server 1.south-america.pool.ntp.org iburst
server 2.south-america.pool.ntp.org iburst
```

## Reiniciar ntpd

`systemctl restart ntpd`

# Configuración de direcciones IP
En el directorio `/etc/yum.repos.d/` se comentó la línea de `mirrorlist` y se cambió la `baseurl` de `CentOS-Base.repo` por  por `http://ftp.inf.utfsm.cl/epel/7Server/x86_64/`, quedando:
`baseurl=http://ftp.inf.utfsm.cl/centos/$releasever/os/$basearch/ `
Mientras que para el archivo `epel.repo` se comentó la línea de `mirrorlist` y se cambió la `baseurl` por `http://ftp.inf.utfsm.cl/epel/7Server/$basearch`, quedando:
 `baseurl=http://ftp.inf.utfsm.cl/epel/7Server/$basearch `
Finalmente para actualizar los repos hay que ejecutar el comando:
`yum clean all`

# Configuración de repositorios
# Configuración de OpenSSH server
# Múltiples discos
# Instalación de nginx
# Seguridad(Incompleto)
# Configuración de un serverblock
# Seguridad Mandatory Access Control
