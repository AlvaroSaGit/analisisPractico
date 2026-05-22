
------------------

SENA

Introduccion al Backend

Instructor: John Freddy Becerra Castellano
Aprendiz: Alvaro Andres Salazar Herrera


Centro Industrial de Mantenimiento Integral

Programa: Analisis y desarrollo de software

Ficha: 3065369

-------------------


Proceso de Configuración: 

• ¿Qué pasos realizaste desde la creación de la carpeta hasta la ejecución del 
servidor? 

Respuesta: Primero realice la debida instalacion o actualizacion de Node.js, es decir el entorno de desarrollo, de alli, cuando cree la carpeta realice un "npm init -y" que es para la debida incializacion del proyecto, alli se empieza a crear archivos como package.json, luego ejecute el comando "npm install express", para las dependencias necesarias del framework

Despues de la instalacion e inicialización, creo el archivo de index.js y le pego el codigo que esta en la pagina oficial de "Express.js", luego me dirijo al package.json para añadir un script, con nombre de "dev" y que ejecute "node index.js"

Me dirijo a la consola y realizo el comando "npm run dev", que ejecuta el script, que realiza, "node index.js" que inicia el servidor

• ¿Qué función cumple el archivo package.json? 

Respuesta: Sirve para determinar el archivo main que seria "index.js", en este caso le añadimos dependencias al package.json para que corra el framework de "Express.js" con el comando "npm install express" luego de hacer "npm init -y" y poder usar las herramientas de express.js, luego editamos el archivo de package.json para añadirle un script que tenga de nombre "dev" y que ejecute "node index.js, esto para luego ser ejecutado en consola como "npm run dev".

• ¿Qué ocurre al ejecutar npm install?

Respuesta: Descarga e instala todas los archivos necesarios para en este caso "Node.js", como para mantenerlo actualizado

Comprensión del Servidor: 

• ¿Qué significa que el servidor esté “escuchando” en un puerto? 

Respuesta: Primero que todo, el servidor esta activo, en este caso de manera local, en el puerto donde esta escuchando podra ser accedido desde un navegador, mostrando todos los bloques de codigo que tengan app.get().

• ¿Qué sucede internamente cuando accedes a http://localhost:3000/? 

Respuesta: Se realiza una solicitud al "servidor" en el puerto 3000, mostrando todo el contenido que este endpoint "/". o algun otro mas especifico

Análisis de Rutas 

• ¿Qué diferencia existe entre cada ruta creada? 

Respuesta: Las rutas creadas son los endpoint, son como las tablas de una base de datos, es decir que se puede acceder mediante el navegador teniendo el servidor abierto, luego escribiendo localhost, el puerto y el endpoint.

• ¿Qué papel cumplen los parámetros request y response? 

Respuesta: Diria que son las peticiones que uno realiza en el navegador al escribir el puerto con su endpoint en concreto, al realizar esto, se espera una respuesta por parte del servidor, mostrando los datos del app.get

Reflexión Técnica 

• ¿Qué dificultades encontraste? 

Respuesta: Es complicado mantener el hilo de conocimiento, es decir, es bastantes datos que toca tener en cuenta solo para iniciar el servidor, por ejemplo, aparte de las instalaciones debidas, se debe realizar un comando que ejecute index.js, configurar el package.json, recordar como acceder desde el navegador todos los puertos con los endpoint correspondientes y comprender la sintaxis de este nuevo framework.

• ¿Qué aprendiste que no habías comprendido completamente en la parte teórica? 

Respuesta: Sobre como se debe realizar e iniciar el servidor, es algo confuso porque es la parte mas ignorada en mi opinion, ya que, se prioriza que el codigo tenga coherencia con el puerto, el endpoint y se nos pasa por ejemplo el comando para ejecutar localmente el servidor, tambien es algo complicado mantener el hilo de la comprension a la hora de leer la sintaxis del framework

• ¿Por qué es importante estructurar bien un proyecto desde el inicio? 

Respuesta: Las funciones que uno debe realizar son mas claras, el comportamiento ante ciertos eventos son intuitivos y entendibles, tiene almenos una trayectoria mas segura de lo que se debe realizar y como realizarlo, teniendo robustez desde el inicio el proyecto
