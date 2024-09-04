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

   ![image](https://github.com/user-attachments/assets/45311698-1384-4f6e-bb51-68d45dda0617)

2. Seleccionar de la lista de facturas la que se encuentre en estado *"Pendiente respuesta hacienda - estado de la factura en procesando según hacienda"*:

   ![image](https://github.com/user-attachments/assets/354cd23d-c96e-4103-906a-de140ae2fde1)

3. Dar clic en el botón **Consultar**.
  
4. Seleccionar **"Obligatoria consulta a Hacienda"** para hacer la consulta directamente a Hacienda.

   ![image](https://github.com/user-attachments/assets/4df8ae68-aae2-4c38-bf0e-d99705c9f54a)

5. Dar clic en el botón Aceptar, si todo sale bien Hacienda responde que se ha aceptado la factura.

   ![image](https://github.com/user-attachments/assets/60ee8dea-70df-444a-84bb-8984ed442450)

6. Para salir dar clic en el botón Cancelar, si le vuelve a dar aceptar va volver a consultar a Hacienda.
