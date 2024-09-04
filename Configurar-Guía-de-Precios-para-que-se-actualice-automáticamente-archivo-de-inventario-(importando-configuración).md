# Configurar Guía de Precios para que se actualice automáticamente archivo de inventario (importando configuración)

## Instalación
Configurar Guía de Precios para que actualice automáticamente el archivo de inventario aunque no se ejecute la aplicación, esta guía indica los pasos para importar la configuración y no tener que realizar todos los pasos manualmente, puede ser útil si se instala la guía de precios en la ubicación por defecto al momento de instalar.  

## Objetivo de la guía

La Guía de precios actualiza el archivo de inventario cada vez que se ejecuta o se abre la aplicación, con esta configuración no es necesario que la estén abriendo, se actualiza automáticamente según la periodicidad indicada en la siguiente configuración.  Esta configuración es requerida en cada máquina que se desea tener este comportamiento de actualización automática del archivo de inventario de la Guía de Precios, es útil pensando en contingencia o escenarios críticos, no se considera necesario aplicarla a todos los equipos que la utilicen, si no a los que estén en el plan de contingencia de Autofama.  Esta configuración es soportada por la versión 4.6 de la Guía de precios o versiones superiores, si se esta ejecutando una versión inferior esta configuración no es soportada.

## Pasos para la instalación

1. Descargar el archivo de configuración de la guía de precios ingresando a: https://sistema.autofamacr.com/Archivos/Autofama.GuiadePrecios.TareaProgramada/Actualizar_inventario_para_la_Guía_de_Precios.xml

2. Si no se descarga el archivo dar clic derecho sobre el contenido del archivo y seleccionar descargar o "guardar como" y guardarlo en el escritorio o algún lugar del equipo, recordar donde queda guardado porque se requiere en el paso 5.

3. Ingresar al programador de tareas 

   ![image](https://github.com/user-attachments/assets/2f42a444-3a61-4b1f-b351-6e9013c0d0d3)

4. Dar clic derecho sobre el programador de tareas y seleccionar "Importar tarea"

   ![image](https://github.com/user-attachments/assets/4b517fd4-e3aa-4b57-9712-9c9b90929a46)

5. Buscar el archivo descargado en el paso 2
   
   ![image](https://github.com/user-attachments/assets/6cccd072-62e2-4ab5-aecb-3d93e6bc443f)

6. Se mostrará la tarea programada, dar clic en aceptar, ya con esto queda configurada la tarea programada para que todos los días se actualicen los archivos de inventario que utiliza la Guía de Precios, aunque el programa no se abra o ejecute.
  
   ![image](https://github.com/user-attachments/assets/20312d16-14db-4312-821c-0dfca1b7fce3)

7. Ir a "C:\Autofama.GuiadePrecios" que es donde se suele instalar la aplicación y eliminar todos los archivos de la carpeta a excepción de "Autofama.GuiadePrecios.exe", en la carpeta solo debe quedar el ejecutable o .exe, vamos a borrar los otros archivos para probar que la tarea programada funciona correctamente.

   ![image](https://github.com/user-attachments/assets/d7b0dd54-7d17-4766-9acb-1a2fd5c81f84)

8. Ir al programador de tareas, seleccionar la tarea recién creada, dar clic derecho y seleccionar "Ejecutar".

   ![image](https://github.com/user-attachments/assets/e303ae81-7b70-443b-b04b-95c2a20be08a)

9. En la carpeta  "C:\Autofama.GuiadePrecios" deberían aparecer los archivos utilizados por la guía de precios actualizados, aunque no se ha abierto la aplicación

   ![image](https://github.com/user-attachments/assets/ed4656fb-186e-4c3b-ae58-146d44b645f0)
