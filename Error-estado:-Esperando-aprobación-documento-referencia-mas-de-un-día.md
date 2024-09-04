# Error estado: Esperando aprobación documento referencia mas de un día

[[_TOC_]]

#Problema
El estado de la factura es: <span style="color:red">*"Esperando aprobacion documento referencia mas de un dia"*</span>

#Como se detecta el problema
El sistema siempre va a intentar solucionar automáticamente este problema, pero si por alguna razón no se soluciona en 3 días el sistema no lo sigue intentando.  El problema se presenta cuando el sistema detecta que existe un documento de referencia que aún no ha sido aprobado, suele pasar cuando se intenta enviar a Hacienda un NC y la factura de dicha NC aún no ha sido aprobada, cuando esto sucede el documento queda en un estado *"Esperando aprobacion documento referencia mas de un dia"*.  Si pasan más de 3 días el sistema deja de reenviar a Hacienda y se requiere solucionarlo manualmente como se indica en la solución.


#Solución al problema
- Verifique que la tarea programada de reenviar a hacienda este funcionando, puede consultar el kb [Error proceso calendarizado no se esta ejecutando](/Base-de-datos-de-conocimiento-de-Autofama/Procesos-calendarizados/Error-proceso-calendarizado-no-se-esta-ejecutando)
- Asegurarse que el documento de referencia ya fue aprobado.
- Proceder a Reenviar el documento electrónico a Hacienda siguiendo los siguientes pasos.

#Pasos para la solución

1. Ingresar al sistema Web, seleccionar del menú Facturación / Factura Electrónica:

   >![image.png](/.attachments/image-942441e9-8ada-4c2a-a724-1133e090f174.png =450x)

2. Seleccionar de la lista de facturas la que se encuentre en estado  *"Esperando aprobacion documento referencia mas de un dia"*:

   >![image.png](/.attachments/image-ee1921e1-4cc5-4651-bde3-23d36776f045.png =850x)

3. Dar clic en el botón **Reenviar**.
  
4. **NO** Seleccionar "Generar nuevo consecutivo", esto solo se hace cuando hay un rechazó con la indicación que el consecutivo ya existe
   >![image.png](/.attachments/image-58d97dce-3a61-48ed-bbbb-e0e8b171566c.png =550x)

6. Dar clic en el botón Aceptar, si todo sale bien Hacienda responde que se ha aceptado la factura
   >![image.png](/.attachments/image-336d776f-350e-4c3a-99eb-218b9350485a.png =550x)

7. Para salir dar clic en el botón Cancelar, si le vuelve a dar aceptar va volver a reenviar a Hacienda y le daría error porque ya fue aceptada.