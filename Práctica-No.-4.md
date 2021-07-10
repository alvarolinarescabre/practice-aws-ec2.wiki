# Práctica No. 4

- Creé una instancia Amazon Linux 2 en la VPC default y con un segundo disco duro GP3 SSD de 15 GB.
- Dentro de la instancia haga el montaje del segundo disco duro en el directorio **/mnt** y cree un fichero de texto con el siguiente comando:
`echo "Hola CICE" > /mnt/saludo.txt`
- Luego desmonte el disco duro anteriormente montado y termine la instancia.
- Ahora creé una nueva instancia Ubuntu y agregué cómo segundo disco duro el anterior disco y haga el montaje en el directorio **/mnt**.
- Ahora revisé el contenido del punto de montaje con el comando `ls -l /mnt` y después revise el contenido del fichero de **saludo.txt** de la siguiente manera `cat /mnt/saludo.txt`
- Para terminar elimine la instancia y el disco duro.