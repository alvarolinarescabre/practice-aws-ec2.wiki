# Prácticas de AWS EC2

## Para entrar en la instancia EC2 SIN llaves SSH, se debe colocar esto en el *user-data*:
```
#!/bin/bash
sed 's/PasswordAuthentication no/PasswordAuthentication yes/' -i /etc/ssh/sshd_config
systemctl restart sshd

echo "chamo123" | passwd --stdin ec2-user
```

-----

## 🟢 Nivel: Básico

### 1\. Servidor Web con User Data y Seguridad

**Descripción:** Debes desplegar una instancia EC2 que sirva una página web básica automáticamente al arrancar, sin intervención manual posterior, asegurando que solo el tráfico web sea permitido.

\<details\>
\<summary\>👉 Ver Solución Paso a Paso\</summary\>

1.  **Lanzar Instancia:** Ve a EC2 Dashboard \> Launch Instance.
2.  **AMI:** Selecciona Amazon Linux 2023.
3.  **Security Group:** Crea uno nuevo permitiendo el puerto 80 (HTTP) desde `0.0.0.0/0` y el puerto 22 (SSH) desde tu IP.
4.  **User Data:** En "Advanced Details", pega este script:
    ```bash
    #!/bin/bash
    yum update -y
    yum install -y httpd
    systemctl start httpd
    systemctl enable httpd
    echo "<h1>Hola desde EC2</h1>" > /var/www/html/index.html
    ```
5.  **Verificación:** Copia la Public IP en tu navegador.

\</details\>

-----

### 2\. Gestión de Almacenamiento: Expandiendo volúmenes EBS

**Descripción:** Tu servidor se ha quedado sin espacio en disco. Debes aumentar el tamaño de un volumen EBS de 8GB a 20GB sin apagar la instancia.

\<details\>
\<summary\>👉 Ver Solución Paso a Paso\</summary\>

1.  **Modificar Volumen:** En la consola de EC2 \> Elastic Block Store \> Volumes.
2.  Selecciona el volumen \> Actions \> Modify Volume. Cambia el tamaño a 20GiB.
3.  **Extender a nivel de OS:** Conéctate por SSH y ejecuta:
      * Identificar la partición: `lsblk`
      * Extender la partición: `sudo growpart /dev/xvda 1`
      * Extender el sistema de archivos (XFS): `sudo xfs_growfs -d /`

\</details\>

-----

### 3\. Recuperación de Desastres: Creación de AMIs y Snapshots

**Descripción:** Crea una imagen de respaldo (AMI) de un servidor configurado para poder clonarlo en otra Zona de Disponibilidad.

\<details\>
\<summary\>👉 Ver Solución Paso a Paso\</summary\>

1.  Selecciona tu instancia \> Actions \> Image and templates \> Create image.
2.  Ponle un nombre (ej. `Web-Server-Backup-V1`) y selecciona "No reboot" si no quieres downtime (aunque se recomienda reiniciar para integridad).
3.  Una vez creada, ve a la sección **AMIs**.
4.  Selecciona la AMI \> Launch instance from AMI para desplegarla en una AZ diferente.

\</details\>

-----

## 🟡 Nivel: Intermedio

### 4\. Alta Disponibilidad con Application Load Balancer (ALB)

**Descripción:** Configura un balanceador de carga que distribuya el tráfico entre dos instancias en diferentes subredes públicas.

\<details\>
\<summary\>👉 Ver Solución Paso a Paso\</summary\>

1.  **Target Group:** Crea un Target Group de tipo "Instances", protocolo HTTP:80. Registra tus dos instancias.
2.  **Load Balancer:** Crea un ALB. Selecciona al menos 2 Availability Zones.
3.  **Security Groups:** El SG del ALB debe permitir HTTP (80). El SG de las instancias debe permitir tráfico HTTP **solo** desde el SG del balanceador.
4.  **Prueba:** Accede mediante el DNS Name del ALB.

\</details\>

-----

### 5\. Auto Scaling por Consumo de CPU

**Descripción:** Configura un grupo que mantenga siempre 2 instancias, pero que escale a 4 si el uso promedio de CPU supera el 70%.

\<details\>
\<summary\>👉 Ver Solución Paso a Paso\</summary\>

1.  **Launch Template:** Crea una plantilla con la AMI y tipo de instancia deseado.
2.  **Auto Scaling Group (ASG):** Crea el grupo usando el template anterior. Deseado: 2, Mínimo: 2, Máximo: 4.
3.  **Scaling Policy:** Selecciona "Target Tracking Scaling Policy".
4.  **Métrica:** Average CPU Utilization = 70.

\</details\>

-----

### 6\. Acceso Seguro sin Key Pairs (IAM Role & Session Manager)

**Descripción:** Por seguridad, la empresa prohíbe el uso de llaves SSH (.pem). Debes acceder a la terminal de una instancia privada usando AWS Systems Manager.

\<details\>
\<summary\>👉 Ver Solución Paso a Paso\</summary\>

1.  **IAM Role:** Crea un rol para EC2 con la política gestionada `AmazonSSMManagedInstanceCore`.
2.  **Asociar Rol:** Selecciona la instancia \> Actions \> Security \> Modify IAM Role. Elige el rol creado.
3.  **Conexión:** Ve a la consola de Systems Manager \> Session Manager \> Start Session. Selecciona tu instancia y entra sin SSH.

\</details\>

-----

### 7\. Optimización de Costes: Spot Instances con Diversificación

**Descripción:** Necesitas procesar datos por lotes de forma económica. Configura un ASG que use instancias Spot pero que vuelva a On-Demand si no hay capacidad Spot.

\<details\>
\<summary\>👉 Ver Solución Paso a Paso\</summary\>

1.  En la creación del ASG, en la sección de "Instance purchase options", selecciona **Combine purchase models**.
2.  Define un % de On-Demand (ej. 20%) y el resto Spot (80%).
3.  Selecciona múltiples tipos de instancia (t3.medium, t2.medium, m5.large) para aumentar las probabilidades de obtener capacidad Spot.

\</details\>

-----

## 🔴 Nivel: Avanzado (Pro Architect)

### 8. Observabilidad Avanzada: Métricas de Memoria con CloudWatch Agent
Descripción: Las métricas estándar de EC2 no incluyen el uso de RAM. Debes instalar y configurar el agente de CloudWatch en una instancia para enviar métricas de memoria a CloudWatch y así poder crear una alarma de escalado basada en el consumo real de RAM.

<details>
<summary>👉 Ver Solución Paso a Paso</summary>

IAM Role: Modifica el rol de la instancia (o crea uno nuevo) y adjunta la política gestionada CloudWatchAgentServerPolicy.

Instalación: Conéctate a la instancia (vía SSM o SSH) y descarga el agente:

```bash
sudo yum install amazon-cloudwatch-agent -y
```

Configuración: Ejecuta el asistente de configuración:

```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-config-wizard
```

> Nota: Asegúrate de seleccionar que quieres monitorear "Memory" y "Disk".

Iniciar el Agente:

```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -s -c default
```

Verificación: Ve a la consola de CloudWatch > Metrics > All metrics. Busca un nuevo Namespace llamado CWAgent.

Resultado: Ahora tienes visibilidad total del rendimiento interno para tomar decisiones de arquitectura (como cambiar el tipo de instancia si la RAM es el cuello de botella).

\</details>

-----

### 9\. Recuperación Automática (Auto-Recovery)

**Descripción:** Configura una instancia crítica para que, si el hardware subyacente de AWS falla (Status Check failed), la instancia se mueva automáticamente a un host sano manteniendo su IP.

\<details\>
\<summary\>👉 Ver Solución Paso a Paso\</summary\>

1.  Ve a la pestaña **Status Checks** de tu instancia.
2.  Haz click en **Actions \> Create Status Check Alarm**.
3.  Configura: Cuando "Status Check Failed (System)", enviar notificación a SNS.
4.  **Acción de EC2:** Selecciona "Recover this instance".
5.  Esto recreará la instancia en un nuevo hardware ante fallos físicos.

\</details\>

-----

### 10\. Arquitectura Serverless Proxy (EC2 + PrivateLink)

**Descripción:** Tienes una instancia en una subred privada sin salida a internet (sin NAT Gateway por costes). Necesitas que la instancia pueda subir archivos a S3 de forma segura.

\<details\>
\<summary\>👉 Ver Solución Paso a Paso\</summary\>

1.  **VPC Endpoint:** Ve a VPC \> Endpoints.
2.  Crea un Endpoint de tipo **Gateway** para el servicio `com.amazonaws.[region].s3`.
3.  Selecciona la tabla de rutas asociada a tu subred privada.
4.  **IAM:** Asegúrate de que la instancia tenga un rol con permisos `s3:PutObject`.
5.  **Prueba:** Ejecuta `aws s3 cp archivo.txt s3://tu-bucket` desde la instancia sin salida a internet.

\</details\>

-----