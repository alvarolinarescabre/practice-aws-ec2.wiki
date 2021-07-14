# Práctica No. 5

- Creé una instancia Amazon Linux 2 en la VPC default e instalé en el **user data** lo siguiente:

```
#!/bin/bash
yum -y update
yum -y install httpd
systemctl start httpd
systemctl enable httpd
```

En el Security Group abra los puertos SSH (22) y HTTP (80).

- Ahora revisé en él navegador que ve la página por defecto de HTTPD.
- Creé una AMI de esta instancia y guárdela con el nombre de **CICE-DEMO** y termine la instancia.
- Ahora creé una nueva instancia a partir de la AMI anteriormente creada utilizando el Security Group anteriormente creado y revisé el navegador que efectivamente esta la página por defecto de HTTPD.
- Eliminar todo.

