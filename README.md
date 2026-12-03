# ZOLKO × VYBRA Sound & Light — Landing de cotizaciones

Landing page de **VYBRA Sound & Light** ("Tu evento, otra vibra"), renta de sonido e iluminación para eventos en Guadalajara, Jalisco. Desarrollada por **ZOLKO INTEGRATIONS**.

## Página

**https://zolko-integrations.github.io/zolko-vybra-sound-light/**

## Cómo funciona el formulario (desde el 19 nov 2026)

1. El cliente llena el formulario y toca **Enviar solicitud y abrir WhatsApp**. Tiene que aceptar el aviso de privacidad.
2. La página manda los datos al script de Google (`apps-script/Code.gs`, publicado como aplicación web).
3. El script guarda una fila en la hoja **VYBRA — Solicitudes de cotización**, con fecha y hora de llegada y estatus "Nuevo".
4. El script crea un evento amarillo, **POR CONFIRMAR**, en el calendario **VYBRA Eventos**, en la fecha y hora del evento y con 5 horas de duración.
5. Al mismo tiempo se abre WhatsApp con el mensaje armado, para que el cliente lo envíe.
6. Cuando cambia el **Estatus** en la hoja:
   - **Apartado, Pagado o Realizado:** el evento se pone verde y dice **CONFIRMADO**.
   - **Perdido:** el evento se borra del calendario.
   - Si cambia la fecha o la hora en la hoja, el evento se mueve.

La hoja, el script y el calendario están en la cuenta de Google de Ricardo, en la carpeta **ZOLKO — VYBRA**.

Pendiente: completar el aviso de privacidad con el nombre legal del responsable y un correo de contacto.

## Estructura

```
index.html          Landing (conectada a Google Sheets y Calendar)
img/                Flyers de los 3 paquetes y del carrito navideño
apps-script/Code.gs Copia del script de Google (la versión que corre está en script.google.com)
```

## Paquetes (de los flyers del 19 nov 2026)

Essential $2,990, Party $3,990 y Experience $4,990 (MXN), los tres de 5 horas.

Promo de temporada (3 dic 2026): **Carrito de shots navideño**. Santa Claus en persona sirviendo los shots, 100 shots, 3 sabores, se aparta con $500. Servicio con alcohol solo para mayores de edad. Flyer en `img/carrito-navideno.jpg`.

- **Promo $2,500:** solo al contratarlo junto con Essential, Party o Experience, y solo para 10 fechas. En el formulario es la casilla "Agregar Carrito de shots navideño a mi paquete"; en la hoja llega como `Paquete ... + Carrito navideño (promo $2,500)`.
- **Precio regular $4,200:** si se contrata solo (opción "Carrito de shots navideño").
- En la pestaña **Resumen** de la hoja: solicitudes con promo, promos apartadas/pagadas/realizadas y lugares disponibles (de 10). Los conteos por paquete incluyen los que llevan el carrito. Cualquier cambio de precios o de lo que incluye cada paquete necesita aprobación.

---
ZOLKO INTEGRATIONS — Primero entendemos. Después integramos.
