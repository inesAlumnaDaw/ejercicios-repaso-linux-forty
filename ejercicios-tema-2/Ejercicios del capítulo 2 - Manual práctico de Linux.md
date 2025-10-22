# Ejercicios del capítulo 2 - Manual práctico de Linux

> *Realizado por: **Inés***

1. ¿En qué directorio se encuentran los ficheros de configuración del sistema? 

   En el directorio `/etc`

2. Para entrar en un sistema Linux hace falta 

   a) nombre de usuario, contraseña y dirección IP, 

   b) nombre de usuario y contraseña o 

   c) únicamente una contraseña

   > :pushpin: **Solución**: nombre de usuario y contraseña

3. Muestra el contenido del directorio actual. 

   ```bash
   ls
   ```

   ![image-20201105175306825](Ejercicios%20del%20cap%C3%ADtulo%202%20-%20Manual%20pr%C3%A1ctico%20de%20Linux.assets/image-20201105175306825.png)

4. Muestra el contenido del directorio que está justo a un nivel superior. 

   ```bash
   ls ..	
   ```

   ![image-20201105175451933](Ejercicios%20del%20cap%C3%ADtulo%202%20-%20Manual%20pr%C3%A1ctico%20de%20Linux.assets/image-20201105175451933.png)

   

5. ¿En qué día de la semana naciste?, utiliza la instrucción `cal` para averiguarlo. 

   ```bash
   cal febrero 2000
   ```

   - Al ejecutar este comando nos dice que no se ha encontrado, entonces lo instalamos:

     ```shell
     sudo apt install ncal
     ```

     <img src="Ejercicios del capítulo 2 - Manual práctico de Linux.assets/image-20231011182618308.png" alt="image-20231011182618308" style="zoom:67%;" />

   - Ahora ya podemos ejecutar el comando `cal`... Si mi fecha de nacimiento es el 5 de febrero del 2000, entonces nací un sábado

     <img src="Ejercicios del capítulo 2 - Manual práctico de Linux.assets/image-20231011182745797.png" alt="image-20231011182745797" style="zoom:43%;" />

     

6. Muestra los archivos del directorio `/bin` 

   - *Estaríamos usando una ruta absoluta, pues comienza por el carácter `/ `*

   ```bash
   ls /bin
   ```

   <img src="Ejercicios del capítulo 2 - Manual práctico de Linux.assets/image-20231011182844465.png" alt="image-20231011182844465" style="zoom:50%;" />

7. Suponiendo que te encuentras en tu directorio personal (`/home/nombre`), muestra un listado del contenido de `/usr/bin` 

   > Comprobamos con el comando `pwd`que nos encontramos en nuestra carpeta personal:
   >
   > <img src="Ejercicios del capítulo 2 - Manual práctico de Linux.assets/image-20231011182951923.png" alt="image-20231011182951923" style="zoom:57%;" />

   - con una sola línea de comando

     ```bash
     ls /usr/bin
     ```

     <img src="Ejercicios del capítulo 2 - Manual práctico de Linux.assets/image-20231011183054945.png" alt="image-20231011183054945" style="zoom:57%;" />

   - moviéndote paso a paso por los directorios

     ```shell
     cd ..
     cd..
     cd usr
     cd bin
     ls
     ```

     <img src="Ejercicios del capítulo 2 - Manual práctico de Linux.assets/image-20231011183200686.png" alt="image-20231011183200686" style="zoom:43%;" />

   - con dos líneas de comandos.

     ```bash
     cd /usr/bin
     ls
     ```

     <img src="Ejercicios del capítulo 2 - Manual práctico de Linux.assets/image-20231011183328847.png" alt="image-20231011183328847" style="zoom:50%;" />

> Y así se continuaría resolviendo los ejercicios y documentando...
