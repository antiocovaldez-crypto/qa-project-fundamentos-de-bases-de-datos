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

### Ejercicios Consola
  1️⃣ El equipo de desarrollo ha enviado una tarea: debes averiguar qué solicitudes han venido de una dirección IP. Una dirección IP consta de cuatro números separados por un punto.   
  Necesitas direcciones que comiencen con "233.201".
  Los logs están en un servidor remoto en logs/2019/12. No sabes qué día ocurrió el error.    
  Tu tarea es averiguar qué solicitudes fueron enviadas.
  Esto es lo que debes adjuntar en la respuesta:
      
  [El comando que usaste para obtener los logs necesarios](https://drive.google.com/file/d/1KU2QmqYnNBhTUVPZnLvSMlRtO2faUaSm/view?usp=sharing)

  2️⃣ Se ha detectado un error en el sistema. Estaba activo el 12.30.2019. En ese momento, había errores 400 y 500. Tu tarea consiste en guardar los logs que se registraron durante este periodo en un archivo independiente.  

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

### Ejercicios Bases de datos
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

  [<img width="1071" height="586" alt="image" src="https://github.com/user-attachments/assets/b1694a02-4cee-4819-bd59-2e904e7f251c" />]

