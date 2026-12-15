## Práctica Servidores web 1º trimestre

**Instalación del servidor web apache. Usaremos dos dominios mediante el archivo hosts: centro.intranet y** **departamentos.centro.intranet. El primero servirá el contenido mediante wordpress y el segundo una aplicación en python**

<img width="1616" height="744" alt="image" src="https://github.com/user-attachments/assets/4aca5964-2af9-4769-9f82-aace745c56ae" />

Vamos a comenzar actualizando la máquina

<img width="1619" height="745" alt="image" src="https://github.com/user-attachments/assets/3b3689ab-68b5-4655-9a33-1a851a8ffaad" />

Y luego instalamos apache

<img width="1617" height="737" alt="image" src="https://github.com/user-attachments/assets/d6cfdf5a-c0a2-45e2-8a7c-e41967902633" />

Instalado, con el comando de la captura anterior, podemos ver todos los perfiles de aplicaciones ufw instalados

<img width="624" height="219" alt="image" src="https://github.com/user-attachments/assets/556707e2-c21a-4f0e-824b-e47c6bc9e649" />

Vamos a irnos solamente al puerto 80 (el de apache) para permitir el tráfico por ahi

<img width="1610" height="747" alt="image" src="https://github.com/user-attachments/assets/cbd30688-ea10-44d8-a05a-5b8fafbde7dc" />

He comprobado que mi servidor esta correctamente instalado accediendo a el desde el navegador localmente, puedo acceder correctamente al servidor desde mi firewall

<img width="708" height="334" alt="image" src="https://github.com/user-attachments/assets/69cc9975-afd9-4fdb-a41f-3002d47647d2" />

He instalado el comando curl, y he comprobado la IP publica de mi servidor

<img width="643" height="96" alt="image" src="https://github.com/user-attachments/assets/c2672486-36b6-4066-8890-4b8e9b2413ee" />

Vamos a empezar configurando el archivo /etc/hosts para meter los dominios.

<img width="922" height="227" alt="image" src="https://github.com/user-attachments/assets/6840cdf9-fbbd-43b7-974c-bba194a0b45d" />

Lo que he resaltado en amarillo son los dominios que he introducido nuevos (el último dominio es para la ultima parte del trabajo, lo he ido apuntando ya para ahorrarmelo).

<img width="911" height="577" alt="image" src="https://github.com/user-attachments/assets/079a6465-c273-4756-87d4-d28f86d948d3" />

Instalamos MySQL (yo ya lo tenia), con extensiones para wordpress, phpmyadmin y el modulo WSGI de apache.

**Activar los módulos necesarios para ejecutar php y acceder a mysql**

<img width="666" height="272" alt="image" src="https://github.com/user-attachments/assets/3a92beb2-3231-4429-8003-17b8cdb7533e" />

Activados, con el ultimo comando reinicio el servicio apache.

**Instala y configura wordpress**

<img width="910" height="218" alt="image" src="https://github.com/user-attachments/assets/9f52c3b1-dfe1-42e8-9e42-70a772862665" />

Antes de instalar wordpress vamos a crear la base de datos y el usuario de myqsli con sus privilegios.

<img width="918" height="196" alt="image" src="https://github.com/user-attachments/assets/90d9c8a6-0698-41bd-ac95-eb9fb4367b9c" />

Una vez creada la base de datos, descargamos y preparamos wordpress en /var/www/centros.intranet

<img width="794" height="165" alt="image" src="https://github.com/user-attachments/assets/e1abb9d2-ab60-400d-b6bf-ff4dc647fcdf" />

Asignamos permisos en www-data.

<img width="732" height="84" alt="image" src="https://github.com/user-attachments/assets/1f2a59c6-913f-4587-be52-7517fb911373" />

Vamos a meternos ahora en el wp-config para meter los datos de la base de datos sql creada al principio del ejercicio.

<img width="914" height="575" alt="image" src="https://github.com/user-attachments/assets/fefb8115-3d88-43b9-b16c-9a7d9a406be8" />

Tenemos que sustituir las 3 primeras cosas que están en amarillo por nuestros datos.

<img width="929" height="571" alt="image" src="https://github.com/user-attachments/assets/0f54b090-d00c-4bbf-8c96-094d5cd57c32" />

Listo, guardamos el archivo.

<img width="770" height="84" alt="image" src="https://github.com/user-attachments/assets/b48081f5-b861-44d1-958e-d05211d799ea" />

Y empezamos a crear el virtualhost.

<img width="917" height="574" alt="image" src="https://github.com/user-attachments/assets/c33630ea-8eb9-413c-af8f-ce95c1481139" />

Listo, guardamos el archivo.

**Activar el módulo “wsgi” para permitir la ejecución de aplicaciones Python**

<img width="738" height="96" alt="image" src="https://github.com/user-attachments/assets/6df7d17b-0c97-4f52-b84d-0ad7f4ae5ff0" />

Vamos a crear el directorio del dominio que usaremos de prueba.

<img width="821" height="92" alt="image" src="https://github.com/user-attachments/assets/f8343e26-d0c1-469f-9518-3e2b56cf447d" />

Empezamos creando el virtualhost.

<img width="770" height="351" alt="image" src="https://github.com/user-attachments/assets/cde6da71-01bb-48bf-b2ee-7c168e52e040" />

Listo.


**Crea y despliega una pequeña aplicación python para comprobar que funciona correctamente.**

<img width="762" height="149" alt="image" src="https://github.com/user-attachments/assets/c6c973d6-b3a2-4a56-8e2c-4a7958594fd4" />

Nos metemos dentro del directorio y creamos el archivo del script de prueba (los comandos en amarillo son los buenos, los demas que no estan resaltados son pruebas y equivocaciones).

<img width="770" height="198" alt="image" src="https://github.com/user-attachments/assets/740a02b6-484d-47ee-9bf7-5a791a76f687" />

Creamos un script de python, y guardamos el archivo.

**Adicionalmente protegeremos el acceso a la aplicación python mediante autenticación**

<img width="771" height="158" alt="image" src="https://github.com/user-attachments/assets/75ac71dc-11ac-4eba-a801-79def77c85f6" />

Creamos el archivo de contraseñas htpasswd para la autenticación básica, y asignamos los permisos.

**Instala y configura awstat.**

<img width="921" height="578" alt="image" src="https://github.com/user-attachments/assets/9ac03e11-5a0f-4ad6-8398-c78d126ec7c3" />

Instalamos AWStats y habilitamos el módulo CGI en apache para los informes dinámicos

<img width="920" height="110" alt="image" src="https://github.com/user-attachments/assets/76a29e9d-5f80-42fc-9d5b-c8cfae603339" />

Copiamos la plantilla usada en el ejercicio anterior para la configuración de AWStats

<img width="656" height="21" alt="image" src="https://github.com/user-attachments/assets/fa49e3ec-b099-4615-9568-50cf41340b21" />

Y nos volvemos a meter para ajustar algunas lineas.

<img width="917" height="574" alt="image" src="https://github.com/user-attachments/assets/0a41460b-5638-4058-88df-cf571082e953" />

Donde veamos LogFile, introducimos lo siguiente.

<img width="912" height="573" alt="image" src="https://github.com/user-attachments/assets/53750730-8a4e-44c2-a456-37c35f2643c4" />

Donde veamos LogFormat, introducimos un 1

<img width="913" height="575" alt="image" src="https://github.com/user-attachments/assets/35f49d94-ef67-4deb-aa2b-1dda50189804" />

Donde veamos SiteDomain, ponemos el nombre de nuestro dominio

<img width="916" height="575" alt="image" src="https://github.com/user-attachments/assets/1dca28e2-4577-405a-83c2-ed45efafd470" />

 Y donde veamos HostAliases, ponemos el dominio en local, y guardamos el archivo.

 <img width="780" height="251" alt="image" src="https://github.com/user-attachments/assets/b068af46-5f96-46e7-947b-4b73675ca13b" />

Generamos nuestro primer analisis de Losg, y una vez generado, conviene reiniciar apache

**Instala un segundo servidor de tu elección (nginx, lighttpd) bajo el dominio “servidor2.centro.intranet”. Debes configurarlo para que sirva en el puerto 8080 y haz los cambios necesarios para ejecutar php. Instala phpmyadmin**.

<img width="913" height="569" alt="image" src="https://github.com/user-attachments/assets/7dedc6a8-25dc-480d-b383-1f0ada66e4b8" />

He instalado nginx con el comando que aparece arriba redondeado ("sudo apt install -y nginx phpmyadmin"), cuando nos salga esta pantalla, desmarcamos todo con barra espaciadora y aceptamos

<img width="916" height="573" alt="image" src="https://github.com/user-attachments/assets/f9645070-ad83-4675-98e0-c5d6a836d832" />

Si, aceptamos dbconfig-common

<img width="916" height="575" alt="image" src="https://github.com/user-attachments/assets/ffa4e3a6-d8c6-4b75-acbc-da980548eb2e" />

Asignamos una contraseña

<img width="918" height="575" alt="image" src="https://github.com/user-attachments/assets/29839c25-201c-4f88-9af3-181ade1b64cb" />

Ignorar

<img width="772" height="88" alt="image" src="https://github.com/user-attachments/assets/64e762ad-c560-48f4-ae0e-0e866fafaa13" />

Una vez instalado creamos el siguiente bloque de servidor

<img width="916" height="576" alt="image" src="https://github.com/user-attachments/assets/d62fed8f-c599-4fce-b1eb-f2f9167bc314" />

Y ponemos lo siguiente, escuchando el puerto 8080, con soporte PHP-FPM y acceso a /usr/share/phpmyadmin

<img width="917" height="131" alt="image" src="https://github.com/user-attachments/assets/b1d9fd25-f088-4330-80ca-f7f33ce59e42" />

Creamos el directorio y archivo de prueba

<img width="915" height="158" alt="image" src="https://github.com/user-attachments/assets/75d7b60d-0527-47c4-a06a-dfc5aa2b22d4" />

Y activamos el sitio nginx, aunque no se me ha reiniciado correctamente
