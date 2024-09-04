# Configurar Guía de Precios para que se actualice automáticamente archivo de inventario (desde cero)

## Instalación
Configurar Guía de Precios para que actualice automáticamente el archivo de inventario aunque no se ejecute la aplicación, esta guía indica todos los pasos para hacer la configuración desde cero, existe otra guía para importar esta configuración.
#Objetivo de la guía

La Guía de precios actualiza el archivo de inventario cada vez que se ejecuta o se abre la aplicación, con esta configuración no es necesario que la estén abriendo, se actualiza automáticamente según la periodicidad indicada en la siguiente configuración.  Esta configuración es requerida en cada máquina que se desea tener este comportamiento de actualización automática del archivo de inventario de la Guía de Precios, es útil pensando en contingencia o escenarios críticos, no se considera necesario aplicarla a todos los equipos que la utilicen, si no a los que estén en el plan de contingencia de Autofama.  Esta configuración es soportada por la versión 4.6 de la Guía de precios o versiones superiores, si se esta ejecutando una versión inferior esta configuración no es soportada.

## Pasos para la instalación

1. Ingresar al programador de tareas 

   ![image](https://github.com/user-attachments/assets/60eadf1f-894f-4c02-a68e-ac4eaf5592f3)

2. Dar clic derecho sobre el programador de tareas y seleccionar "Crear tarea básica"

   ![image](https://github.com/user-attachments/assets/28d6be9a-9987-4618-ad1d-bd7509f82a86)

3. Indicar nombre y descripción.
- En el nombre puede indicar "Actualizar inventario para la Guía de Precios".
- La descripción es opcional, puede indicar "La Guía de precios se actualiza cada vez que se ejecuta o se abre la aplicación, con esta configuración no es necesario que la estén abriendo, se actualiza automáticamente según la periodicidad indicada en la siguiente configuración.  Esta configuración es requerida en cada máquina que se desea tener este comportamiento de actualización automática de la Guía de Precios."
- Darle siguiente.

   ![image](https://github.com/user-attachments/assets/65a18830-9a06-4c62-ac1a-17aa7c8de184)

4. Seleccionar que se desencadene diariamente, darle siguiente:

   ![image](https://github.com/user-attachments/assets/b07aab52-bea4-4469-8ccd-003e23a9c164)

5. Indicar que se repita cada día, darle siguiente:

   ![image](https://github.com/user-attachments/assets/dbc9975c-4ec2-479f-a91b-e7cd4353960f)

6. Seleccionar "Iniciar un programa", darle siguiente:

   ![image](https://github.com/user-attachments/assets/ef8e5948-7c36-402f-8898-885aae735320)

7. Seleccionar el botón "Examinar" para buscar el programa "Autofama.GuiadePrecios.exe".  

   ![image](https://github.com/user-attachments/assets/674a06e0-39e4-4b50-9694-fd9afa00458f)

8. Por defecto el programa queda instalado en "C:\Autofama.GuiadePrecios", si no debe buscarlo en el directorio donde instaló el programa, debe buscar el archivo con nombre "Autofama.GuiadePrecios.exe" y dar clic en "abrir"

   ![image](https://github.com/user-attachments/assets/c58c0ba7-7f68-4897-8bac-38d7ef1ef960)

9. IMPORTANTE: en el campo "Agregar argumentos" debe indicar el directorio donde esta instalada la guía de precios, por defecto debería ser "C:\Autofama.GuiadePrecios"

   ![image](https://github.com/user-attachments/assets/4b851810-d5c2-4836-9e0d-7d43d1751894)

10. Dar clic en finalizar, ya con esto queda configurada la tarea programada para que todos los días se actualicen los archivos de inventario que utiliza la Guía de Precios, aunque el programa no se abra o ejecute.

    ![image](https://github.com/user-attachments/assets/6670217e-5b83-4a84-99bc-2de04e393690)

11. Ir a "C:\Autofama.GuiadePrecios" que es donde se suele instalar la aplicación y eliminar todos los archivos de la carpeta a excepción de "Autofama.GuiadePrecios.exe", en la carpeta solo debe quedar el ejecutable o .exe, vamos a borrar los otros archivos para probar que la tarea programada funciona correctamente.

    ![image](https://github.com/user-attachments/assets/3b2efa54-eab1-49ab-b4a5-b73ecbff631c)

12. Ir al programador de tareas, seleccionar la tarea recién creada, dar clic derecho y seleccionar "Ejecutar".

    ![image](https://github.com/user-attachments/assets/1c3908d8-6377-4eaf-ae45-73feb8db7755)

13. En la carpeta  "C:\Autofama.GuiadePrecios" deberían aparecer los archivos utilizados por la guía de precios actualizados, aunque no se ha abierto la aplicación

    ![image](https://github.com/user-attachments/assets/dc4a6abb-01bc-42e7-8582-11cd3854de8b)
