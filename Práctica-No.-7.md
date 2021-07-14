# Práctica No. 7

Creé un AutoScaling Group con un balanceador clásico (ELB) con las siguientes características:
 
1. Mínimo 1 instancia
2. Deseadas 2 instancias
3. Máximas 4 instancias
4. Listener puerto HTTP (80)

- Subir las instancias deseadas a 3
- Entrar vía SSH por la consola y detener el servicio de HTTPD con el siguiente comando `sudo systemctl stop httpd` a una de las instancias
- Revisar comportamiento
- Reducir las instancias deseadas a 1
- Eliminar todo
