# **ENTORNOS DE VIRTUALIZACIÓN PARA PRUEBAS Y DESARROLLO** 
![image](https://github.com/user-attachments/assets/d4bc4d4e-81e2-4916-8ef8-3d7f2a757366)
![image](https://github.com/user-attachments/assets/59b2b83e-d35a-4169-82ef-024831461fbc)


## * **CONCEPTO**
### consiste en la instalación de una máquina virtual en el ordenador del desarrollador, haciendo que nos sirva de plataforma de ejecución, en lugar de correr el código directamente en la máquina host, Esta situación permite que todos los desarrolladores del equipo de trabajo compartan una misma virtualización como plataforma de ejecución del proyecto que están desarrollando en local
## * **VENTAJAS**
### 1. gracias a la virtualización del entorno de desarrollo podemos conseguir que tengamos en local exactamente los mismos recursos que tendremos en el servidor en remoto, allí donde el código va a desplegarse en producción. Lo ideal es por tanto que las virtualizaciones de los entornos de desarrollo sean una copia exacta del servidor que se va a disponer en producción, de este modo estaremos seguros que, lo que funciona en local, funcionará también en remoto.
### 2. gracias a la virtualización podemos contar con herramientas adicionales, que solamente suelen estar disponibles en [servidores], como software para gestión de colas, programación de tareas recurrentes en Cron, etc.
## **COMO CONSEGUIMOS ESTA VIRTUALIZACIÓN?**
### Existen diversas alternativas interesantes para conseguir crear nuestro entorno de desarrollo virtualizados, las más destacables son: 
## 1. VAGRANT: Es un software que nos permite crear máquinas virtuales por medio de una declaración escrita en código. Por medio de un script podemos conseguir que se creen las máquinas virtuales en local, con unas especificaciones muy concretas. La gracia es que ese script se puede compartir entre todos los integrantes del equipo de desarrollo. Con ello conseguimos asegurarnos que todas las creaciones de máquinas sean idénticas en todos los desarrolladores.

## 2. DOCKER: Es un software que permite el despliegue de aplicaciones en contenedores, que son al fin y al cabo como máquinas virtuales. De un modo similar a Vagrant, se puede compartir la configuración de los contenedores donde se van a desplegar las aplicaciones, para que sean idénticas en todos los entornos de los desarrolladores, incluso en el servidor de producción.

BIBLIOGRAFIAS:https://www.arsys.es/blog/entornos-desarrollo-virtualizacion