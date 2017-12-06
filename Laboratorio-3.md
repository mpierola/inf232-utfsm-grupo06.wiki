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