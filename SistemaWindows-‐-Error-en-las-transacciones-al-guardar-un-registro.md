# Error en las transacciones al guardar un registro

## Problema
Error en las transacciones al guardar un registro

## Como se detecta el problema

Al realizar la acción guardar en cualquier pantalla que use transacciones (pueden probar con la pantalla de artículos) el sistema muestra el siguiente mensaje:

````
System.Transactions.TransactionManagerCommunicationException: Communication with the underlying transaction manager has failed
````


## Solución al problema
Habilitar y configurar el coordinador de transacciones distribuidas del sistema operativo, esto permite que las transacciones funcionen correctamente en el sistema, se debe iniciar el servicio del coordinador de transacciones, se debe configurar en la sección del servicio de componentes y se debe habilitar el firewall de windows.

## Pasos para la solución

1. Ingresar a: Panel de control / Herramientas administrativas / Servicios:

   ![image](https://github.com/user-attachments/assets/b8224f1f-c7bd-472c-bedb-6961a3f778d6)

   ![image](https://github.com/user-attachments/assets/a121b26f-f9e8-4a57-a431-16209400e277)

2. Buscar el servicio llamado coordinador de transacciones distribuidas, dar clic derecho,
propiedades:

   ![image](https://github.com/user-attachments/assets/212bdd28-023a-4543-8014-b20fe29ea43b)

3. Seleccionar Automático y darle clic al boton Iniciar

4. Ingresar a Panel de control / Herramientas administrativas / Servicio de componentes

   ![image](https://github.com/user-attachments/assets/a8472f33-9e28-4f5b-8365-a0349854ce32)

5. Dar clic derecho a Local DTC y seleccionar propiedades

   ![image](https://github.com/user-attachments/assets/f7e24426-679c-404c-b2e7-3c39c947d3c7)

6. En la pestaña de seguridad dejar configuración como se muestra en la pantalla anterior.

7. Seleccionar ok y en la pantalla de confirmación seleccionar que si:

   ![image](https://github.com/user-attachments/assets/313c9dc7-99ce-4d5a-a4ac-8abd3f26225e)

8. Ingresar a Panel de control / Herramientas administrativas / Firewall de windows con
seguridad avanzada:
   ![image](https://github.com/user-attachments/assets/6ec9e06a-8160-484b-bd4b-d37b4a173ba4)

9. Seleccione reglas de entrada, seleccione todas las reglas que indican coordinar de
transacciones distribuidas y seleccione habilitar reglas:
   ![image](https://github.com/user-attachments/assets/85b5a285-8bb8-4ed9-aea2-5a1e0a5f5252)

10. Seleccione reglas de salida, seleccione todas las reglas que inidican coordinador de
transacciones distribuidas y seleccione habilitar
   ![image](https://github.com/user-attachments/assets/fd3e8289-e3d4-41be-9d29-b0fe1dc6f3d5)

11. Instale el sistema y listo le va funcionar las transacciones.

