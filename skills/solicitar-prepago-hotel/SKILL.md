---
name: "solicitar-prepago-hotel"
description: "Pide a uno o varios hoteles el invoice (o link de pago) para prepagar habitaciones reservadas por GDS, con el correo modelo de Luis en Outlook. Úsala cuando pidan solicitar prepago a un hotel."
---

# Solicitar prepago a hotel

Sirve para pedirle a cada hotel su invoice con datos bancarios (o un link de pago seguro) para prepagar una reserva hecha por GDS (Sabre), descontando nuestra comisión.

## Datos que se necesitan
- **Reserva:** el itinerario o la reserva de Sabre en PDF (ej. «Reserva de viaje … para CLIENTE»). De ahí salen, por hotel: nombre, fechas de entrada y salida, número de confirmación y número de habitaciones.
- **Correos del hotel:** Luis los da. Si no, se buscan en hilos anteriores de Outlook con ese hotel o en la intranet/convenios. Si no aparecen, se preguntan; nunca se inventan.
- **Huésped de cada habitación:** por defecto el titular. Si Luis indica otro nombre para alguna habitación (ej. «la 2da hab. a nombre de ELISA GONZALEZ GOMEZ»), se usa ese. Los nombres en mayúsculas se escriben con mayúscula inicial (Elisa Gonzalez Gomez).
- **CC:** siempre mariana.medina@nuba.com.
- **País del expediente (MX o US):** el invoice y los datos de facturación se piden según el país donde está registrado el expediente en NUBA Core. Se ve en el encabezado del detalle del expediente (`core.nuba.com/booking/details/<número>`), junto al número (ej. «Expediente 009443NC2026 · USA»). Si no se sabe el expediente o el país, se pregunta antes de mandar el correo.
  - **US** → facturar a:
    ```
    NUBA USA INC
    2950 SW 27th Ave, Suite 208
    Miami, FL 33133, USA
    ```
  - **MX** → facturar a:
    ```
    NUBA EXPEDICIONES DE MEXICO S DE RL DE CV
    Goldsmith 60, Colonia Polanco
    Ciudad de México, México, 11540
    RFC: NEM-190208-F75
    ```

## Un correo por hotel
- **Para:** los correos del hotel. **CC:** mariana.medina@nuba.com.
- **Asunto:** `<Hotel> / <Cliente> / Prepayment request` (ej. «Bvlgari Hotel Paris / Felipe Lopez-Negrete / Prepayment request»).
- **Cuerpo (en inglés, texto del modelo):**

```
Dear <Hotel> Team,

Greetings from Nuba Mexico,

I hope this message finds you well.

We have a reservation made through our GDS under the name of Mr. <Cliente>. The client would like to prepay the stay, so we kindly request your assistance in providing the invoice along with your bank details in order to proceed with the prepayment. Alternatively, you may share a secure payment link if preferred.

Please find the reservation details below:

Guest Name: <Nombre completo del huésped>
Dates: <DD Mon AAAA> – <DD Mon AAAA>
Confirmation Number: <confirmación>

Additionally, we would appreciate it if our commission could be deducted from the total amount.

Our IATA number: 86534361

Kindly issue the invoice with the following billing details:

<Datos de facturación US o MX, completos, según el país del expediente>

Thank you very much for your assistance. We look forward to your kind response.

Best regards,
```

- **Varias habitaciones en el mismo hotel:** un solo correo con «two reservations», «invoices» en plural y un bloque por habitación («Room 1», «Room 2», cada uno con Guest Name, Dates y Confirmation Number).
- Saludo sin artículo: «Dear Peninsula Istanbul Team», no «Dear The Peninsula Istanbul Team».
- La firma de Luis la pone Outlook sola. No se agrega a mano.

## Cómo se hace en Outlook web (navegador integrado)
1. Abrir `https://outlook.cloud.microsoft/mail/deeplink/compose`, emulando 1440x900 con `resize_window` para que se vea toda la barra.
2. **Destinatarios:** escribir cada correo y presionar **Enter**, uno por uno, hasta que salga como «chip». Si se escriben separados por «;», se quedan como texto y el botón Enviar queda deshabilitado.
3. Escribir el asunto. Dar clic en el cuerpo, arriba de la firma, presionar Ctrl+Home y escribir el texto.
4. Revisar con JS (Para, CC, asunto y cuerpo) antes de enviar, incluidos los datos de facturación correctos para el país del expediente.
5. **Enviar** solo si Luis pidió enviar. Si pidió «preparar», dejarlo como borrador y avisar. La pestaña de redacción se cierra sola al enviar.
6. Confirmar en **Elementos enviados**.
7. **Mover los enviados a la subcarpeta del viaje.** El destino es la subcarpeta del viaje dentro de la carpeta del cliente, no solo la carpeta del cliente.
   - Formato de la carpeta: `\<Cliente>\<AA-MM>, <Destino>, <Mes> <Año>`. Ejemplo: `\Felipe Lopez Negrete\27-01, Europa, Egipto & Turquia, Jan 2027`.
   - Cómo moverlos: en Elementos enviados, seleccionar los correos (Ctrl+clic), clic derecho › Mover y escribir el prefijo de fecha del viaje (ej. «27-01»). Elegir la que coincide con el viaje.
   - Hay varios clientes con viajes en el mismo mes, así que se confirma el nombre completo de la carpeta.
   - Si no existe la subcarpeta del viaje, preguntar a Luis antes de crearla o de usar la carpeta del cliente.
8. Regresar el viewport a `desktop`.

## Seguimiento
- Cuando el hotel conteste, se responde en el mismo hilo.
- Con el invoice en mano, el pago se programa en NUBA Core (skill `nuba-core-expediente`) y el invoice se sube al portal TSL: viaje › Pagos › «Facturas y comprobantes».

## Al terminar
Reportar a qué hotel se mandó cada correo, con qué confirmaciones, con qué datos de facturación (US o MX) y a qué subcarpeta del viaje se movió.