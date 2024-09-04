## Problema
Servicio de base de datos SQL Server(MSSQLSERVER) está detenido

## Como se detecta el problema

La columna estado(status) del servicio SQL Server no muestra el valor corriendo (running), se muestra en blanco:

![image](https://github.com/user-attachments/assets/60b46701-0ca9-4963-860f-4689a8a35f86)

Cuando el servicio de SQL esta detenido el sistema windows muestra el mensaje "Error al abrir la base de datos..."

![image](https://github.com/user-attachments/assets/76965182-6b62-4d66-b245-a8033a3a68ef)

## Solución al problema
Iniciar el servicio SQL Server(MSSQLSERVER) 

## Pasos para la solución

1. Ingresar al servidor de base de datos llamado skadi(10.1.1.7) 

   ![image](https://github.com/user-attachments/assets/0683ac55-10a3-4a42-a653-4f751a43897c)

2. Ingresar a los servicios de windows, para esto digite "services" en el buscador o lupa de la parte inferior y seleccione el primer resultado de búsqueda llamado "Services"

   ![image](https://github.com/user-attachments/assets/56d631b5-d6ce-4bc0-b092-ea04e688ca6a)

3. Seleccionar el servicio llamado SQL Server (MSSQLSERVER), dar clic derecho y seleccionar "Start" (Iniciar)

   ![image](https://github.com/user-attachments/assets/2579ef9a-b1dd-4f45-ad4e-fa9b6421faf4)

4. Verificar que el estado del servicio sea "Ejecutando"(Running)

  ![image](https://github.com/user-attachments/assets/61a3a9b3-d19a-4c9e-bdb7-4c7fd3039067)

