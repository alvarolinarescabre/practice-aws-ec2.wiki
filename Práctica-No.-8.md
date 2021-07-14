# Práctica No. 8

- Creé una balanceador ALB y dos target groups según las siguientes características:

### Para el ASG
1. Creé una ASG llamado **www-root** con 2 instancias que en el user data tenga lo siguiente:
```
#!/bin/bash
yum update
yum -y install httpd
systemctl start httpd
systemctl enable httpd
echo "<h1>Hello from $(hostname -f)</h1>" > /var/www/html/index.html
```

2. Creé una ASG llamado **www-test** con 1 instancia que en el user data tenga lo siguiente:
```
#!/bin/bash
mkdir -p /var/www/test
echo "<h1>This is from TEST</h1>" > /var/www/test/index.html
yum update
yum -y install httpd
echo '
<Directory /var/www/test>
   Require all granted
</Directory>

Alias /test  "/var/www/test"
' > /etc/httpd/conf.d/test.conf
systemctl start httpd
systemctl enable httpd
```

### Para el Balanceador ALB
1. Puerto HTTP (80)
2. Creé 2 Path, el **default** para el target group **www-root** y el **/test/** para el target group **www-test**
3. Creé una página de error 403 con el siguiente mensaje: `Error de página NO encontrada `

- Hacer pruebas de acceso y eliminar