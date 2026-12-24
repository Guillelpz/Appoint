# Guía de pruebas de Appoint

Vas a probar la app como dueña de una peluquería y como clienta, con más citas cada día.
Haz los días en orden, sin prisa. Usa el móvil siempre que puedas.

**Si algo falla**, mándame en el chat el número de la prueba, qué ha pasado y una captura.
Lo apunto al final de esta guía, lo arreglo y te digo qué repetir.

## Tus enlaces

| Qué es | Enlace |
|---|---|
| Página de reservas (clienta) | https://appoint-ruddy.vercel.app/pruebas |
| Panel (dueña) | https://appoint-ruddy.vercel.app/panel/login |

La página de reservas funcionará al terminar la preparación.

---

## Preparación (una sola vez, unos 30 min)

### A. Crear tu negocio de prueba en Supabase

1. Entra en https://supabase.com/dashboard y abre el proyecto de Appoint.
2. Ve a **Authentication → Users → Add user → Create new user**.
   - Email: `pruebas@appoint.example`
   - Contraseña: una tuya. Apúntala.
   - Marca **Auto Confirm User**.
3. Ve a **SQL Editor**, pega esto y pulsa **Run**. Debe responder "Negocio creado":

```sql
WITH cuenta AS (
  SELECT id::text AS id FROM auth.users WHERE email = 'pruebas@appoint.example'
), negocio AS (
  INSERT INTO public."Business" (id, slug, name, type, address, phone, "updatedAt")
  SELECT gen_random_uuid()::text, 'pruebas', 'Peluquería Pruebas', 'HAIR_SALON',
         'Calle Mayor 1, Madrid', '600111222', now()
  FROM cuenta
  RETURNING id
)
INSERT INTO public."Membership" (id, "userId", "businessId", role, "invitationCompletedAt")
SELECT gen_random_uuid()::text, cuenta.id, negocio.id, 'OWNER', now()
FROM cuenta, negocio
RETURNING 'Negocio creado' AS resultado;
```

Si no devuelve ninguna fila, el email del paso 2 no coincide. No se ha creado nada: corrígelo y repite.

### B. Quitar el acceso de administración con contraseña pública

En el mismo SQL Editor:

```sql
DELETE FROM public."PlatformAdmin"
WHERE "userId" IN (SELECT id::text FROM auth.users WHERE email = 'superadmin@appoint.example')
RETURNING 'Acceso eliminado' AS resultado;
```

Si no devuelve ninguna fila, esa cuenta ya no tenía acceso. También está bien.

### C. Configurar la peluquería

Entra en el panel con `pruebas@appoint.example` y tu contraseña.

1. **Servicios.** Crea estos tres. El precio se escribe **en céntimos**. El "buffer" es el descanso que se deja después de cada cita.

| Nombre | Duración | Precio (céntimos) | Buffer |
|---|---|---|---|
| Corte mujer | 45 | 2500 | 10 |
| Corte hombre | 30 | 1500 | 0 |
| Color | 90 | 5500 | 15 |

2. **Equipo.** Crea a **Lucía** (los tres servicios) y a **Marta** (los dos cortes).
3. Entra en la ficha de cada una y pon el horario con **+ Añadir tramo**. Pulsa **Guardar horario** al acabar.
   - Lucía: lunes a viernes, 09:00–14:00 y 16:00–20:00.
   - Marta: lunes a sábado, 10:00–18:00.
4. Abre la página de reservas. Deben salir los tres servicios y las dos profesionales.

---

## Reglas que conviene saber

- **Correos:** solo llegan al email de tu cuenta de Resend. En la guía lo llamo "tu email".
- **Reserva sin confirmar:** caduca a los 30 minutos. En la agenda sale "Pendiente" y sin botones: es normal.
- **Límite por clienta:** 2 citas activas con el mismo teléfono o email.
- **Límite por conexión:** 5 intentos de reserva por hora desde la misma wifi. Luego espera o pasa a datos móviles.
- **Citas manuales** (panel → **+ Cita manual**): no tienen esos dos límites y nacen confirmadas. Sirven para llenar la agenda.
- **Clientas inventadas:** Ana 600000001, Bea 600000002, Carla 600000003… Un teléfono distinto para cada una y el email vacío.

---

## Día 1 — Una reserva completa (1-3 citas)

- [ ] **1.1** Abre la página de reservas en el móvil. ¿Parece profesional? ¿Se entiende qué hacer?
- [ ] **1.2** Reserva **Corte mujer** con Lucía para un día laborable, con tu email.
- [ ] **1.3** Te llega "Confirma tu cita". Servicio, profesional, día y hora coinciden.
- [ ] **1.4** Confirma. Sale "¡Cita confirmada!". Pulsa **Añadir a mi calendario** y mira que la hora sea la correcta.
- [ ] **1.5** Abre otra vez el enlace del correo. Debe seguir saliendo confirmada, sin error.
- [ ] **1.6** En el panel, ve a ese día. La cita está en la columna de Lucía como "Confirmada".
- [ ] **1.7** Pulsa **Ver o cancelar mi cita** en la pantalla de confirmación y cancélala. En el panel sale "Cancelada" y la hora vuelve a ofrecerse.
- [ ] **1.8** Reserva otra vez y **no confirmes**. A los 35 minutos la hora vuelve a estar libre y el enlace dice que ha caducado.

## Día 2 — Un día normal (unas 10 citas)

- [ ] **2.1** Crea 10 citas manuales con clientas distintas, repartidas en 3 días entre Lucía y Marta.
- [ ] **2.2** Mira la agenda en **Día** y en **Semana**, en móvil y en ordenador. ¿Se ve rápido quién está ocupada?
- [ ] **2.3** Las horas ocupadas ya no se ofrecen en la página de reservas con esa profesional.
- [ ] **2.4** Marca una cita como **Completada**, otra como **No presentado** y **Cancela** otra. ¿Se distinguen bien?
- [ ] **2.5** En **Clientes** están todas, sin repetidas. Abre una y revisa su historial.
- [ ] **2.6** Reserva como clienta con **Cualquier profesional** a una hora en que las dos estén libres. Se la lleva la que tenga menos citas ese día.
- [ ] **2.7** En **Ajustes**, activa **Requiere aprobación manual de citas** y guarda. Reserva con tu email y confirma. En la agenda sale "Pendiente de aprobación".
- [ ] **2.8** Pulsa **Aprobar**: te llega un correo de cita confirmada. Repite con otra y pulsa **Rechazar**: te llega un correo avisando. Desactiva la opción al terminar.

Si te sale que tienes el máximo de citas activas, cancela alguna de las tuyas.

## Día 3 — Intentar romperla

- [ ] **3.1** Con 2 citas activas tuyas, intenta una tercera. Te frena con un mensaje claro.
- [ ] **3.2** Con una sola cita activa, intenta otra a la misma hora con la otra profesional. Te frena.
- [ ] **3.3** Intenta reservar sin nombre, con un email mal escrito y con letras en el teléfono.
- [ ] **3.4** Haz más de 5 intentos en una hora. Te pide esperar.
- [ ] **3.5** En **Clientes**, abre tu ficha y pulsa **Bloquear**. Intenta reservar: no te deja. Quítate de la lista negra. *(Hazlo con otra conexión o una hora después de 3.4.)*
- [ ] **3.6** Crea una cita manual de Corte mujer con Lucía a las 10:00. No se ofrecen con ella horas entre las 10:00 y las 10:45: son 45 minutos más 10 de descanso.
- [ ] **3.7** En la ficha de Marta, añade una **ausencia** de una mañana. Esas horas desaparecen de la página de reservas.
- [ ] **3.8** Desactiva el servicio Color. Desaparece de la página de reservas. Actívalo de nuevo.
- [ ] **3.9** En **Ajustes**, pon la antelación mínima en 1440 (24 horas). No se ofrece nada dentro de las próximas 24 horas. Vuelve a 60.
- [ ] **3.10** Con dos móviles, elige la misma hora y profesional y reserva a la vez, con teléfonos y emails distintos. Solo entra una.
- [ ] **3.11** Abre https://appoint-ruddy.vercel.app/no-existe. Sale un aviso amable.

## Día 4 — Salón lleno (25 clientas o más)

- [ ] **4.1** Añade citas manuales hasta pasar de 25 clientas. Llena un día entero de Lucía.
- [ ] **4.2** Reserva como clienta con Lucía ese día. Dice que no hay huecos y propone el siguiente día disponible.
- [ ] **4.3** Mira la vista **Semana** en el móvil. ¿Sigue siendo cómoda?
- [ ] **4.4** En **Clientes** salen 20 por página. Pasa de página. ¿Echas en falta un buscador?
- [ ] **4.5** Apunta cualquier pantalla que tarde más de 3 segundos. La primera carga tras un rato sin uso puede ser más lenta.

## Día 5 — Imagen y prueba real

- [ ] **5.1** En **Ajustes**, prueba los 3 temas con un color claro y otro oscuro. ¿Se lee todo bien en la página de reservas?
- [ ] **5.2** Descarga el **QR** y escanéalo con otro móvil. Abre tu página de reservas.
- [ ] **5.3** Pide a alguien que reserve desde su móvil **sin explicarle nada**. Mira dónde duda. A esa persona no le llegará el correo.
- [ ] **5.4** Repite las pruebas 1.2 a 1.7 en un móvil de otra marca (iPhone o Android).

---

## ¿Cuándo está lista para clientes?

- [ ] Dos vueltas completas a la guía sin fallos importantes.
- [ ] Dominio propio, para que los correos lleguen a cualquiera.
- [ ] Recordatorios automáticos y copias de seguridad funcionando.
- [ ] Aviso de privacidad en el formulario de reserva.
- [ ] Portada propia en lugar de la plantilla de Next.js.
- [ ] Cuentas y datos de prueba borrados.

## Ya lo sabemos (no hace falta avisar)

- No se pueden subir el logo ni fotos.
- No se puede deshacer "Completada" o "No presentado".
- Si la reserva da error, al volver se borran los datos escritos.
- Una ausencia no avisa si ya había citas en esas horas.
- El QR solo se descarga en formato SVG.
- No hay "he olvidado mi contraseña".

## Registro de fallos

| Nº | Prueba | Qué pasa | Importancia | Estado |
|---|---|---|---|---|
| 1 | Revisión de código | Las citas pasadas que siguen en "Confirmada" cuentan para el límite de 2. Si la dueña no las marca como completadas, una clienta habitual no puede volver a reservar | Alta | Pendiente |
| 2 | Revisión de código | La "Política de cancelación" se guarda en Ajustes, pero la clienta no la ve en ningún sitio | Media | Pendiente |
