# Error en las transacciones al guardar un registro

#Problema
Error en las transacciones al guardar un registro

#Como se detecta el problema

Al realizar la acción guardar en cualquier pantalla que use transacciones (pueden probar con la pantalla de artículos) el sistema muestra el siguiente mensaje:

````
System.Transactions.TransactionManagerCommunicationException: Communication with the underlying transaction manager has failed
````


#Solución al problema
Habilitar y configurar el coordinador de transacciones distribuidas del sistema operativo, esto permite que las transacciones funcionen correctamente en el sistema, se debe iniciar el servicio del coordinador de transacciones, se debe configurar en la sección del servicio de componentes y se debe habilitar el firewall de windows.

#Pasos para la solución

1. Ingresar a: Panel de control / Herramientas administrativas / Servicios:

   >![image.png](/.attachments/image-2682218e-b5d7-4942-b4ca-6ff4b11a7ddd.png =450x)

   >![image.png](/.attachments/image-5c67b467-493e-460b-920b-53c425b8a4e0.png =950x) 

2. Buscar el servicio llamado coordinador de transacciones distribuidas, dar clic derecho,
propiedades:

   >![image.png](/.attachments/image-3791dbde-798b-4b25-80ed-48f55d103582.png =450x)

3. Seleccionar Automático y darle clic al boton Iniciar

4. Ingresar a Panel de control / Herramientas administrativas / Servicio de componentes

   >![image.png](/.attachments/image-ec35fa2e-3959-48c0-8e91-46c28a744956.png =450x)

   >![image.png](/.attachments/image-50957843-5e85-41e8-bc05-3f91cf2d93a0.png =650x)

5. Dar clic derecho a Local DTC y seleccionar propiedades

   >![image.png](/.attachments/image-3d4745ac-b870-416c-8e69-cf1199853df7.png =550x)

6. En la pestaña de seguridad dejar configuración como se muestra en la pantalla anterior.

7. Seleccionar ok y en la pantalla de confirmación seleccionar que si:

   >![image.png](/.attachments/image-64fcb108-73e0-4150-bfe0-7fc437020919.png =450x)

8. Ingresar a Panel de control / Herramientas administrativas / Firewall de windows con
seguridad avanzada:
   >![image.png](/.attachments/image-5dee8bc1-34f9-42d1-b47e-2d0f6cd82589.png =450x)

9. Seleccione reglas de entrada, seleccione todas las reglas que indican coordinar de
transacciones distribuidas y seleccione habilitar reglas:
   >![image.png](/.attachments/image-a62c5ed1-a938-4864-9f4e-53d0e41e4f49.png =850x)

10. Seleccione reglas de salida, seleccione todas las reglas que inidican coordinador de
transacciones distribuidas y seleccione habilitar
   >![image.png](/.attachments/image-00b6005d-aa40-4041-bf3f-f121b672269f.png =850x)

11. Instale el sistema y listo le va funcionar las transacciones.

