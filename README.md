# Sprint 7: Fundamentos de Base de Datos

## 🗄️ Objetivo del Proyecto
Dominar los fundamentos de bases de datos relacionales, SQL y 
técnicas de testing de bases de datos aplicadas a sistemas reales.

## 🛠️ Stack Tecnológico
- SGBD: PostgreSQL / MySQL
- Herramientas: pgAdmin, MySQL Workbench
- Lenguaje: SQL (DDL Definición de Datos, DML Manipulación de Datos, DQL Consulta de Datos)
- Modelado: drawSQL
- Testing: Casos de prueba manuales

📊 Conceptos Cubiertos
### Fundamentos:
- ✅ Modelo Relacional y normalización
- ✅ Tipos de datos y restricciones
- ✅ Claves primarias y foráneas
- ✅ Índices y optimización

### SQL Práctico:
- ✅ DDL: CREATE, ALTER, DROP
- ✅ DML: INSERT, UPDATE, DELETE
- ✅ DQL: SELECT con JOIN, GROUP BY, HAVING
- ✅ Funciones agregadas y subconsultas

### Testing de BD:
- ✅ Validación de integridad referencial
- ✅ **Pruebas de rendimiento

## 💻 Ejercicios Consola
 ### Ejercicio 1️⃣ 
 El equipo de desarrollo ha enviado una tarea: debes averiguar qué solicitudes han venido de una dirección IP. Una dirección IP consta de cuatro números separados por un punto.   
  Necesitas direcciones que comiencen con "233.201".
  Los logs están en un servidor remoto en logs/2019/12. No sabes qué día ocurrió el error.    
  Tu tarea es averiguar qué solicitudes fueron enviadas.
  Esto es lo que debes adjuntar en la respuesta:
      
  [El comando que usaste para obtener los logs necesarios](https://drive.google.com/file/d/1KU2QmqYnNBhTUVPZnLvSMlRtO2faUaSm/view?usp=sharing)

  ### Ejercicio 2️⃣
  Se ha detectado un error en el sistema. Estaba activo el 12.30.2019. En ese momento, había errores 400 y 500. Tu tarea consiste en guardar los logs que se registraron durante este periodo en un archivo independiente.  

Después, debes poner estos logs en archivos por separado con base en los errores. A continuación te explicamos cómo hacerlo:

En el directorio de inicio del servidor remoto, crea un directorio llamado bug1.
Pon todas las solicitudes que ocurrieron en el archivo main.txt en el directorio bug1.
Dentro del directorio bug1 , crea un directorio events.
Dentro del directorio events, crea archivos de error 400 y 500. Llama a estos archivos 400.txt y 500.txt, respectivamente. Identifica en ellos los logs utilizando el error correspondiente del archivo main.txt.
Esto es lo que debes adjuntar en la respuesta:

[1- Los comandos que crean los directorios bug1 y events.](https://drive.google.com/file/d/1_9k1SXbpKxbejjhRD-rpfjLayD1IRbp2/view?usp=sharing)

[2- Los comandos que utilizaste para seleccionar los registros especificados para el archivo main.txt.](https://drive.google.com/file/d/1_9k1SXbpKxbejjhRD-rpfjLayD1IRbp2/view?usp=sharing)

[3- Los comandos que usas para colocar los logs en los archivos 400.txt y 500.txt de main.txt.](https://drive.google.com/file/d/1_9k1SXbpKxbejjhRD-rpfjLayD1IRbp2/view?usp=sharing)

[4- Los archivos de texto 400.txt y 500.txt.](https://drive.google.com/file/d/1_9k1SXbpKxbejjhRD-rpfjLayD1IRbp2/view?usp=sharing)

## 🖥 Ejercicios Base de Datos
Descripción de los datos
Base de datos de los viajes en taxi de Chicago:

La tabla neighborhoods, con información sobre los barrios de la ciudad:

- neighborhood_id: código del vecindario.
- name: nombre del vecindario.
  
La tabla cabs, con información sobre los taxis:

- cab_id: código único del vehículo.
- vehicle_id: identificador técnico del vehículo.
- company_name: la compañía dueña del automóvil.
  
La tabla trips, con información sobre viajes:

- trip_id: código de viaje.
- cab_id: el código del automóvil usado para el viaje.
- start_ts: fecha y hora del inicio del viaje (tiempo redondeado a la hora más próxima).
- end_ts: fecha y hora del fin del viaje (tiempo redondeado a la hora más próxima).
- duration_seconds: la duración del viaje en segundos.
- distance_miles: la distancia del viaje en millas.
- pickup_location_id: el código del vecindario donde inició el viaje.
- dropoff_location_id: el código del vecindario donde terminó el viaje.
  
La tabla weather_records (registros meteorológicos), con información sobre el clima:

- record_id: código del registro de observación meteorológica.
- ts: fecha y hora de la observación (tiempo redondeado a la hora más próxima).
- temperature: temperatura a la hora de la observación.
- description: una breve descripción de las condiciones meteorológicas (p. ej., lluvia ligera o nubes dispersas).
  
Disposición de la tabla

  <img width="1071" height="586" alt="image" src="https://github.com/user-attachments/assets/b1694a02-4cee-4819-bd59-2e904e7f251c" />
  
### Ejercicio 1️⃣
Tienes una base de datos con los viajes en taxi. El plan era tener 10 550 vehículos disponibles, lo que cubre la demanda del usuario; sin embargo, el equipo recibió muchas quejas de que no había vehículos suficientes. ¿Cuántos taxis hay actualmente en las calles? La información sobre todos los automóviles suficientes está en la tabla cabs.

Esto es lo que debes adjuntar en la respuesta:

- [Número de automóviles.](https://drive.google.com/file/d/1jWxwWkYZkYiXtE2fcjX2rzim5TWm3Plq/view?usp=sharing)
- [La solicitud que usaste para resolver el problema.](https://drive.google.com/file/d/1jWxwWkYZkYiXtE2fcjX2rzim5TWm3Plq/view?usp=sharing)

### Ejercicio 2️⃣
En la tabla cabs, cuenta el número de automóviles de cada compañía. Ordena los valores en orden descendente. El equipo piensa que algunas compañías no tuvieron suficientes automóviles disponibles.

Devuelve las compañías con menos de 100 automóviles. Llama cnt (contados) al campo con el número de automóviles, y company_name al campo con el nombre de la compañía.

Para resolver el problema, utiliza el operador HAVING, una analogía de WHERE para las funciones agregadas.

Esto es lo que debes adjuntar en la respuesta:

- [Una lista de compañías con menos de 100 automóviles.](https://drive.google.com/file/d/1M2qlfC6b5F_jxf_IKbHseDqV34Q5QL_4/view?usp=sharing)
- [La solicitud que usaste para resolver el problema.](https://drive.google.com/file/d/1M2qlfC6b5F_jxf_IKbHseDqV34Q5QL_4/view?usp=sharing)

### Ejercicio 3️⃣
La aplicación de taxis calcula el coeficiente del costo del viaje. Si el clima es bueno, el valor del coeficiente es 1. Si llueve o hay tormentas en el exterior, el coeficiente aumenta a 2. El equipo tiene una hipótesis de que hay un error en el cálculo del coeficiente. Para revisar el cálculo del coeficiente, el equipo necesita una selección de datos: el área de desarrollo puede comparar el coeficiente con los datos en los logs y corregir el bug. Tu tarea es obtener una selección.

Para hacerlo:

1- Obtén una descripción de las condiciones meteorológicas de la tabla weather_records para cada hora.

2- Divide todas las horas en dos grupos a través del operador CASE: Está Bad ("mal") si el campo description contiene las palabras "rain" (lluvia) o       "storm" (tormenta); Good ("bien"), para todas las demás horas.

3- Pon el nombre weather_conditions al campo resultante.  

La tabla resultante debe tener dos campos: fecha y hora (ts) y weather_conditions.

Haz una selección para el periodo entre 11-05-2017 12:00 a. m. a 11-06-2017 12:00 a. m.

Esto es lo que debes adjuntar en la respuesta:

- [La tabla resultante con los datos para el periodo especificado.](https://drive.google.com/file/d/1yqbgoZzjzfVS4xyDz2vqy0dbftRULZF1/view?usp=sharing)
- [La solicitud que ayudó a resolver el problema.](https://drive.google.com/file/d/1yqbgoZzjzfVS4xyDz2vqy0dbftRULZF1/view?usp=sharing)

### Ejercicio 4️⃣
Tras actualizar el software, la compañía de taxis comienza a reportar que la ganancia que reciben no coincide con los datos que proporciona la aplicación. El equipo de desarrollo sugiere que el problema puede estar en los datos sobre el número de viajes.

Para determinar si hay un bug, debes obtener la selección del número de viajes de cada compañía de taxi para los días 15 y 16 de noviembre de 2017.

1- Devuelve el campo company_name. Nombra trips_amount (cantidad de viajes) al campo con el número de viajes y devuélvelo.

2- Organiza en orden descendente los resultados obtenidos en el campo trips_amount.

Pista: para resolver el problema, conecta las tablas de taxis y viajes.

Aplica funciones de agregación con agrupamiento. No olvides escribir la construcción con una condición.

Esto es lo que debes adjuntar en la respuesta:

- [La tabla resultante con los datos para el periodo especificado.](https://drive.google.com/file/d/18ZUPFtlx4gDW4J4VP-iYSV6ve167ATyD/view?usp=sharing)
  
- [La solicitud que ayudó a resolver el problema.](https://drive.google.com/file/d/1ftZDAA58XKm75v3NINvXUEsg-BVJxFq7/view?usp=sharing)


