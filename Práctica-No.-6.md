# Práctica No. 6

- Creé un AutoScaling Group con una Launch Template con las siguientes características:

* AMI Amazon Linux 2
* t2.micro
* Security Group con SSH (22) abierto
* Mínimo 1 instancia, Deseada 2 instancias y Máxima 4 instancias
* y en el user-data lo siguiente:
```
#!/bin/bash
amazon-linux-extras install epel -y
yum -y update
yum -y install stress
```

- Ahora creé una política de ** Simple Scaling** con una alarma de CloudWatch que escalé una sola instancia cuando el CPU alcancé mas de 2% de utilización.

 - Una vez arriba las dos instancias entrar a una de ellas y utilizar el siguiente comando para forzar el Auto Escalado:

`stress --cpu 50`

- Revisé que efectivamente ha escalado la instancia.

- Eliminé el Auto Scaling Group y la alarma de CloudWatch.