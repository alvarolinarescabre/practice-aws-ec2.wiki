# Prácticas de AWS EC2 del Master de MMC CICE


* [Práctica No. 1](https://github.com/alvarolinarescabre/cice-aws-ec2/wiki/Pr%C3%A1ctica-No.-1)
* [Práctica No. 2](https://github.com/alvarolinarescabre/cice-aws-ec2/wiki/Pr%C3%A1ctica-No.-2)
* [Práctica No. 3](https://github.com/alvarolinarescabre/cice-aws-ec2/wiki/Pr%C3%A1ctica-No.-3)
* [Práctica No. 4](https://github.com/alvarolinarescabre/cice-aws-ec2/wiki/Pr%C3%A1ctica-No.-4)
* [Práctica No. 5](https://github.com/alvarolinarescabre/cice-aws-ec2/wiki/Pr%C3%A1ctica-No.-5)
* [Práctica No. 6](https://github.com/alvarolinarescabre/cice-aws-ec2/wiki/Pr%C3%A1ctica-No.-6)
* [Práctica No. 7](https://github.com/alvarolinarescabre/cice-aws-ec2/wiki/Pr%C3%A1ctica-No.-7)
* [Práctica No. 8](https://github.com/alvarolinarescabre/cice-aws-ec2/wiki/Pr%C3%A1ctica-No.-8)

## Para entrar en la instancia EC2 SIN llaves SSH, se debe colocar esto en el *user-data*:
```
#!/bin/bash
sed 's/PasswordAuthentication no/PasswordAuthentication yes/' -i /etc/ssh/sshd_config
systemctl restart sshd
service sshd restart

echo "password123" | passwd --stdin ec2-user
```


