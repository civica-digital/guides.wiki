# MongoDB en instancia de Amazon EC2

Para crear una instancia de Amazon dedicada exclusivamente a correr una base de datos mongoDB de alto rendimiento, es necesario seguir estos pasos:

1. Crear una nueva instancia de EC2 mínimo de tamaño `m4.large`. Esto asegurará que la instancia sea `EBS-optimized`, es decir, que tenga mayor rendimiento al escribir datos a los volúmenes de almacenamiento.

  1. La instancia necesita tener 3 `Volumes` *adicionales* al de 8GB que Amazon configura en automático. Los volúmenes nuevos deben tener estas características:

    | Size | Volume type | IOPS | Mount point |
    |------|-------------|------|-------------|
    | 20GB | io1         | 1000 | /dev/xvdf   |
    | 8GB  | io1         | 250  | /dev/xvdg   |
    | 8GB  | io1         | 100  | /dev/xvdh   |

  2. Agregar un nuevo `IAM role` para la instancia.

  3. Agregar un nuevo `Security Group` para la instancia. Es necesario permitir el puerto de `TCP 27017` de entrada para aceptar conexiones de otros servidores en caso de ser necesario. Si esperamos conexiones de Heroku, es necesario dar de alta el plugin de [Proximo](https://devcenter.heroku.com/articles/proximo) para que el servidor tenga un IP estático que podamos agregar a la whitelist.

  4. Generar una nueva llave para conexiones por `SSH`.

2. Seguir esta [guía de `mongoDB`](https://docs.mongodb.com/ecosystem/platforms/amazon-ec2/) para instalar y configurar el servicio en la instancia de Amazon. Todos los comandos están listos para copiarse y pegarse en la terminal.

3. Finalmente, es necesario editar el archivo `/etc/mongod.conf` para que el campo de `bindIp` tenga el valor de `0.0.0.0`. Esto es necesario para aceptar conexiones de servidores externos.

    

