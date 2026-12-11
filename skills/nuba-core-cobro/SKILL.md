---
name: "nuba-core-cobro"
description: "Crear un cobro o un reembolso a cliente en NUBA Core (core.nuba.com) en un expediente de Mariana Medina. Usar cuando Mariana o Luis pidan registrar un cobro, anticipo, pago de cliente o reembolso a cliente en NUBA Core."
---

# Cobro en NUBA Core

Los expedientes y cobros son a nombre de **Mariana Medina**. En cada caso, pedir a Mariana los datos que falten, agrupados en forma de formulario. Ir describiendo en el chat cada paso que se hace.

**El correo con la solicitud de cobro lo manda Core en automático al guardar el cobro**, al **Email** de los datos de factura. No se reenvía desde Outlook. Guardar = enviar.

**Regla fija:** todas las órdenes de cobro salen a **mariana.medina@nuba.com**. No hace falta preguntar ni confirmar el email: si el que se llena solo es otro, reemplazarlo por mariana.medina@nuba.com. Solo usar otro correo si Luis o Mariana lo indican expresamente para ese cobro (es una excepción).

## Acceso
- Navegador integrado → https://core.nuba.com. Si pide login, usar el botón "Microsoft" (SSO, con la sesión abierta); nunca escribir usuario/contraseña.
- Si el expediente aún no existe, crearlo primero con la skill `nuba-core-expediente`.
- La vista estrecha oculta columnas: emular viewport 1440x900 mientras se trabaja y volver a "desktop" al terminar.
- Leer opciones de listas con JS (`mat-option` + `getBoundingClientRect`) y hacer clic convirtiendo a la escala de la captura (ancho de captura / 1440). Algunos desplegables solo abren con clic en la flecha del campo.

## Pasos
1. Búsqueda de expedientes → escribir el número en "Expediente" → BUSCAR. Abrir el expediente con el ícono de lápiz al final de la fila (o ir a `https://core.nuba.com/booking/details/<número>`). Si el expediente ya está abierto, no hace falta buscarlo.
2. Verificar jurisdicción: el expediente debe ser de Mariana Medina (Agencia MEX_MARIANA MEDINA / Travel Advisor Mariana Medina) y el ID cliente del cliente correcto (CACMX… en clientes de México). Si no coincide, detenerse y reportar.
3. Pestaña **Cobros** (abajo: Pasajeros · Servicios / Pagos · Cobros · Gastos · Ingresos comisiones · Transferencias): revisar los cobros que ya existen y listarlos en el chat (importe, concepto, estado).
   - Varios cobros del **mismo monto no son un error**: hay clientes que pagan en parcialidades (por ejemplo, un total de 1,000,000 en 5 cobros de 200,000). No detenerse por eso.
   - Solo es un duplicado si el cobro que se va a crear ya existe para la misma parcialidad (mismo concepto, importe y fecha que Mariana pidió una sola vez). Si hay duda, preguntar si es una parcialidad nueva antes de crearlo.
   - Conviene que el Concepto indique la parcialidad (por ejemplo "Anticipo 2 de 5") para distinguirlos.
4. Botón **"+"** a la derecha de las pestañas → **Nuevo cobro** (la otra opción es Reembolso). Abre `/charge-creation/<número>`.
5. Llenar los campos **en este orden**:
   1. **Administrar expediente en:** Nuba Exp de México / Nuba USA INC. Hasta elegirlo no aparecen Destino ni Requiere factura.
   2. **Destino del viaje:** NACIONAL / INTERNACIONAL.
   (Si el expediente ya tiene cobros, estos dos campos no aparecen: el formulario empieza en Requiere factura.)
   3. **Requiere factura:** viene en "No". No todos los clientes requieren factura, así que **siempre preguntar** a quien pide el cobro (Mariana o Luis) si el cobro va con factura o sin factura; nunca dejar el "No" por defecto sin confirmarlo. Si es "Sí", exige adjuntar constancia de situación fiscal (≤ 3 meses); si no la tienen, preguntar si se deja en "No" y se factura después (solo en el mes en que se recibe el pago). Cambiarla vacía Cliente.
   4. **Método de pago:** Tarjeta de crédito / Transferencia MXN / Transferencia EUR / Transferencia USD. La divisa se ajusta sola.
   5. **Cliente:** escribir parte del nombre, esperar las opciones y hacer clic físico en la opción (no seleccionarla por JS). Si la lista es larga, escribir más letras hasta que quede una sola opción. Si hay varios registros, usar el que tenga la información más completa (correo, nombre completo); si no hay diferencia clara, preguntar a Mariana. Confirmar que "ID Cliente" coincide con el del expediente. Al elegirlo se llenan solos en Datos de la factura: Nombre y Apellido/Empresa, **Email**, Documento, Dirección y Código Postal.
   6. **Email:** debe ser **mariana.medina@nuba.com** (regla fija, sin preguntar). Si se llenó otro, reemplazarlo, salvo que Luis o Mariana pidan otro correo para ese cobro.
   7. **Concepto** (obligatorio).
   8. **Importe:** el campo tiene máscara. Clic, End, Backspace ×15 hasta vaciar; luego teclear dígito por dígito (key "1", "0"…) y salir con Tab. Verificar con JS que diga p. ej. 1,000.00.
   9. **Fecha de vencimiento:** viene con la fecha de hoy; cambiarla solo si Mariana lo indica.
6. Revisar con JS que ningún campo esté inválido y dar **GUARDAR** (al guardar sale el correo a mariana.medina@nuba.com).
   - Si al guardar no pasa nada, revisar si abrió un diálogo (`.cdk-overlay-pane`). Core no deja guardar si la suma de los cobros del expediente supera el **Valor aproximado del viaje**, y el diálogo pide un nuevo valor aproximado (en USD). No subirlo sin preguntar: decir a Luis cuánto suman los cobros no cancelados (incluidos los pendientes) más el nuevo, y qué valor propone. Una vez confirmado, teclear el nuevo valor dígito por dígito en el campo del diálogo (End, Backspace ×15, Delete ×15) y dar GUARDAR del diálogo: guarda el valor y el cobro.
7. Al guardar sale "Cobro guardado correctamente", regresa al expediente y éste pasa a estado **PENDIENTE BC**. En la pestaña Cobros reportar: ID, ID externo, RCC, importe, método, concepto, estado y el email al que se envió.
   - El **ID externo (BO_FV…)** y el **RCC** los asigna Business Central después; al principio salen vacíos. Avisarlo, no es un error.
8. Regresar el viewport a "desktop".

## Iconos del renglón del cobro
- **Reenviar** (ícono de flecha saliendo de un cuadro): reprocesa el cobro hacia Business Central ("El servicio fue reprocesado. Pero aún no ha sido resuelto."). **No** manda correo. No usarlo salvo que Mariana lo pida.
- **ⓘ**: muestra quién creó el cobro y cuándo.

## Reembolso a cliente
Proceso validado con Luis en dic 2026 (expediente 008566NC2025, reembolso 11573240).

**Requisito fundamental:** los datos de la cuenta del cliente a donde se hará el reembolso, con **nombre del titular** y **CLABE**, normalmente en una carátula bancaria en PDF proporcionada por el cliente. Sin esa información no se registra el reembolso.
- La CLABE nunca la escribe Claude: la capturan Luis o Mariana. Tampoco se guarda en memoria ni se copia completa en el chat (solo los últimos 4 dígitos).
- Al revisar: los dos datos deben venir; la CLABE debe tener 18 dígitos. El titular puede ser distinto del cliente del expediente si el cliente lo proporcionó; en ese caso, preguntar antes de dar nada por error.

**Pasos**
1. Abrir el expediente y revisar la pestaña **Cobros**, para no duplicar un reembolso.
2. Botón **"+"** a la derecha de las pestañas → **Reembolso**. Llenar el formulario y **adjuntar la carátula bancaria** (Core la guarda como CARÁTULA BANCARIA-<ID>-….pdf). El selector de archivos lo maneja quien tiene la sesión. Los campos exactos del formulario están por documentar: la próxima vez, leerlos y anotarlos aquí.
3. Guardar. El reembolso aparece en **Cobros** con importe negativo (ej. -530.00 USD) y estado **SOLICITADO**. El ID externo y el RCC llegan después desde Business Central; al principio salen vacíos y no es un error.
4. Correo desde Outlook a **Ingresos NUBA Americas** (Christian / Lesly), con copia a **Mariana Medina**:
   - Asunto: `<expediente> / <cliente> / Reembolso a cliente` (ej. `008566NC2025 / Alejandro Uribe / Reembolso a cliente`).
   - Cuerpo: "Hola Christian/Lesly, Un favor, ¿Me podrían ayudar con este reembolso al cliente? Ya está registrado en Core." con una captura del renglón del reembolso en Core.
   - Adjuntar la carátula bancaria del cliente.
   - Antes de enviar, mostrar el borrador a Luis o Mariana.
5. Después de enviarlo, mover el correo de **Elementos enviados** a la subcarpeta del viaje dentro de la carpeta del cliente (ej. `Cotizaciones/Mariana Medina…/Alejandro Uribe/26-10, Honeymoon, Oct 2026`). En Outlook web: Mover a → Seleccionar una carpeta diferente → buscar por el prefijo del viaje (ej. `26-10`) y verificar en la ruta que sea la del cliente correcto.
6. Reportar: ID del reembolso, importe, estado, adjunto y carpeta donde quedó el correo.
- **Menú ⋮**: Editar, Solicitar factura, Ver notas, Adjuntar comprobante cobro, Cancelar cobro, Corrección importe.