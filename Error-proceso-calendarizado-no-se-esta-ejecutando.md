# Error proceso calendarizado no se esta ejecutando

## Problema
Proceso calendarizados no se esta ejecutando

## Como se detecta el problema

1. Llega un correo electrónico indicando que alguno de los procesos calendarizados de Autofama no se esta ejecutando, el correo se ve como el siguiente:

   ![image](https://github.com/user-attachments/assets/ba3f7d2b-f392-42eb-96cd-db3915b8713d)

2. Otra forma de detectar el problema es ingresando al programador de tareas y revisar la columna "Last Run Result" de la tarea programada si el valor es "The operator or administrator has refused the request." significa que no esta funcionando la tarea programada.

   ![image](https://github.com/user-attachments/assets/81cab3a5-7fcb-41ab-b054-4b5a464f59da)

## Solución al problema
Detener y volver a ejecutar el proceso calendarizado que no se esta ejecutando.

## Pasos para la solución

1. Ingresar al servidor balder que corresponde al servidor de aplicación donde tenemos la mayoría de procesos calendarizados.

2. Abrir el programador de tareas

   ![image](https://github.com/user-attachments/assets/96bc9b89-0e9c-4ee2-b350-6ffa3459aa11)

3. Seleccionar el proceso calendarizado que no se esta ejecutando

   ![image](https://github.com/user-attachments/assets/2dcfc76a-2066-4f46-8320-737c13889755)

4. Dar click derecho sobre la tarea programada y seleccionar la opción "Finalizar" (End) 

   ![image](https://github.com/user-attachments/assets/f2005b92-e21a-45f9-81f7-6028ce0a6062)

5. Dar click derecho sobre la tarea programada y seleccionar la opción "Ejecutar" (Run) 

   ![image](https://github.com/user-attachments/assets/985cc361-155d-4597-9ae4-4d7c3e3be28e)