# **Proyecto: Agendamed**

Aplicacion que permita agendar, realizar tramites de salud y solicitar domicilio medicamentos.
 
## **Sección A: Evidencia de Campo (Discovery)**

### El Problema
**¿Que duele?:**
“Tuve que perder 2 horas de mi tiempo reclamando medicamentos, además de otras dos horas intentando conseguir un trámite con la EPS.”

Este testimonio evidencia que un usuario llego a perder hasta 4 horas en procesos relacionados con servicios de salud como reclamación de medicamentos y trámites administrativos con la EPS, generando frustración.

**Los principales dolores detectados fueron:**

1. Filas largas para reclamar medicamentos.

2. Procesos manuales para trámites con la EPS.

3. Falta de información clara sobre tiempos de atención.

4. Desplazamientos innecesarios.

5. Pérdida de tiempo laboral o académico.

**Frecuencia:** El promedio general de todas las respuestas, se obtuvo un valor de 3.2 / 5, lo que indica que sus problemas ocurren de manera medio recurrente entre los encuestados. Despues, al filtrar únicamente las respuestas correspondientes al área de Salud y Bienestar las cuales eran el 50%, el promedio fue de 3.6 / 5, evidenciando que el problema de perdida de tiempo en salud era un un poco frecuente.

**La solucion soñada:**
"Que funcionara el servicio domiciliario para el envío de medicamentos y que los trámites se pudieran hacer virtualmente"

Los usuarios desean que los procesos relacionados con la salud puedan realizarse de manera digital, incluyendo la gestión de trámites administrativos y la solicitud de medicamentos a domicilio, con el fin de evitar desplazamientos innecesarios y largas filas.

**Los usuarios desean:**

Poder realizar trámites de salud en línea.

Solicitar medicamentos a domicilio.

Evitar filas y desplazamientos.

Recibir notificaciones antes de su turno o entrega.

### Resultados de la Sonda
Enlace docs con pantallazos respuestas [Resultados pantallazos](https://docs.google.com/document/d/1Qi24EOJf6--hqHCv5IRai05uGMo0I-ZHWnVfVE38hVA/edit?usp=sharing)

Enlace excel con resultados [Resultados en .xlsx](https://docs.google.com/spreadsheets/d/1C6Ni2UtWorNPXrk38ANmI2e665ifiOjcWMXc1UjFGmc/edit?usp=sharing)


## **Sección B: Definición de Requisitos (Definition)**

### Historia de Usuario
Como paciente de una eps que pierde tiempo en sus tramites,
quiero agendar citas, realizar trámites administrativos y solicitar medicamentos a domicilio desde una aplicación,
para evitar filas, ahorrar tiempo y mejorar mi experiencia con los servicios de salud.


### Criterios de Aceptación
1. El sistema debe permitir agendar citas médicas en línea.

2. El usuario debe poder solicitar medicamentos a domicilio y si es necesario permitiendo adjuntar formula medica.

3. El sistema debe permitir realizar trámites sin necesidad de desplazarse físicamente.

4. El usuario debe recibir notificaciones sobre el estado de su trámite o entrega.

5. El tiempo de carga de la aplicación no debe superar los 4 segundos.

6. La aplicación debe ser responsiva y funcionar en dispositivos móviles.


### Requisitos Funcionales

**RF-01 (Autenticación):**
El sistema debe permitir el registro e inicio de sesión mediante correo electrónico y contraseña.

**RF-02 (Gestión de Citas):**
El sistema debe permitir consultar disponibilidad médica y reservar citas en tiempo real.

**RF-03 (Gestión de Trámites):**
El sistema debe permitir registrar solicitudes de trámites administrativos y hacer seguimiento a su estado.

**RF-04 (Domicilio de Medicamentos):**
El sistema debe permitir solicitar medicamentos a domicilio ingresando dirección y datos de contacto.

**RF-05 (Carga de Documentos):**
El sistema debe permitir adjuntar documentos como fórmulas médicas.

**RF-06 (Notificaciones):**
El sistema debe enviar notificaciones push o correos electrónicos sobre confirmación de citas, estado del trámite y envío de medicamentos.

**RF-07 (Base de Datos):**
El sistema debe almacenar información de usuarios, citas, trámites y solicitudes de medicamentos en una base de datos.