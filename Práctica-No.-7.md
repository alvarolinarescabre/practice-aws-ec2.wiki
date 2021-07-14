# Práctica No. 7

- Creé un AutoScaling Group con un balanceador clásico (ELB) con las siguientes características:
 
* Mínimo 1 instancia
* Deseadas 2 instancias
* Máximas 4 instancias
* Listener puerto HTTP (80)

- Subir las instancias deseadas a 3
- Entrar vía SSH por la consola y detener el servicio de HTTPD con el siguiente comando `sudo systemctl stop httpd`
- Revisar comportamiento
- Reducir las instancias deseadas a 1
- Eliminar todo.
