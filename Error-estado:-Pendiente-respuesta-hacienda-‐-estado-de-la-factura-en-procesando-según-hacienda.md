# Error estado: Pendiente respuesta hacienda - estado de la factura en procesando según hacienda

## Problema
El estado de la factura es: <span style="color:red">*"Pendiente respuesta hacienda - estado de la factura en procesando según hacienda"*</span>


## Como se detecta el problema
El sistema siempre va a intentar solucionar automáticamente este problema, pero si por alguna razón no se soluciona en 3 días el sistema no lo sigue intentando.  El problema se presenta cuando Hacienda no logra responder si el documento electrónico se aprobó o se rechazó, cuando esto sucede el documento queda en un estado *"Pendiente respuesta hacienda - estado de la factura en procesando según hacienda"*.  Si pasan más de 3 días el sistema deja de consultar a Hacienda y se requiere solucionarlo manualmente como se indica en la solución.


## Solución al problema
- Verifique que la tarea programada de **Consultar** a hacienda este funcionando, puede consultar el kb [Error proceso calendarizado no se esta ejecutando](/Base-de-datos-de-conocimiento-de-Autofama/Procesos-calendarizados/Error-proceso-calendarizado-no-se-esta-ejecutando)
- Proceder a consultar el documento electrónico a Hacienda siguiendo los siguientes pasos.

## Pasos para la solución

1. Ingresar al sistema Web, seleccionar del menú Facturación / Factura Electrónica:

   >![image.png](/.attachments/image-942441e9-8ada-4c2a-a724-1133e090f174.png =450x)

2. Seleccionar de la lista de facturas la que se encuentre en estado *"Pendiente respuesta hacienda - estado de la factura en procesando según hacienda"*:

   >![image.png](/.attachments/image-2e50f4ac-05a5-4f71-82a3-d86bf105ea90.png =850x)

3. Dar clic en el botón **Consultar**.
  
4. Seleccionar **"Obligatoria consulta a Hacienda"** para hacer la consulta directamente a Hacienda.
   >![image.png](/.attachments/image-26609c56-d371-47c9-ba8b-29dd7962a287.png =550x)

6. Dar clic en el botón Aceptar, si todo sale bien Hacienda responde que se ha aceptado la factura.
   >![image.png](/.attachments/image-297fdb2a-4be6-49b9-8573-85c5ead02338.png =550x)

7. Para salir dar clic en el botón Cancelar, si le vuelve a dar aceptar va volver a consultar a Hacienda.
