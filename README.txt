1. Contexto elegido
Álvaro y yo hemos elegido como contexto la gestión de un centro educativo.

2. Estructura del XML
El archivo datos.xml usa <centroEducativo> como raíz.
Dentro hay varias clases, cada una tiene un atributo id distinto.
Cada clase contiene el curso, su tutor y alumnos , en este caso son 5 en cada clase.
Cada alumno tiene nombre, edad y un id del número 1 al 5.

3. Qué valida el DTD
El DTD representa el orden de los elementos, en nuestro caso hemos puesto 
que haya al menos una clase, que cada clase tenga curso, tutor y alumnos,
y que los atributos id sean obligatorios.

4. Qué valida el XSD
Por otra parte el XSD representa la estructura del XML e incluye tipos de datos ya sean
numericos o de texto , por ejemplo hemos puesto "integer" para mostrar que la edad 
es un número entero.

5. Dificultades encontradas
Lo más complicado ha sido escribir bien sin fallos y sobretodo en el orden correcto , 
esto ha sido un poco complicado en los 3 lenguajes ; XML, DTD y XSD.