# Práctica No. 3

- Creé una instancia con Amazon Linux 2, del tipo free-tier en la VPC default.
- Permita la conexión al puerto HTTP (80) en la instancia.
- En el User Data colocar lo siguiente:

```
#!/bin/bash

yum -y update
yum -y install httpd
systemctl start httpd
systemctl enable httpd

echo "<h1>Hola desde $(hostname -f)</h1>" > /var/www/html/index.html
```

- Accede a la instancia creada mediante el navegador.
- Eliminar todo.