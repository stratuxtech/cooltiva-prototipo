# Especificación de Arquitectura de Información, User Flows y Prototipo (Fase 1 - Parte 1) — Cooltiva B2B

**Proyecto:** Reestructuración de Arquitectura de Información y User Flows — Plataforma Cooltiva
**Etapa:** Fase 1 / Parte 1
**Versión:** 5.3 · 30 de noviembre de 2026 (reemplaza a la v4; ver *Registro de actualizaciones* y la sección 16, *Cambios respecto a la v4*)
**Documento base de referencia:** *"Mapa Mental del Cliente y Flujo de Metadatos de Compra B2B — Cooltiva"*
**Prototipo navegable:** https://cooltiva-prototipo.vercel.app (una sola URL, responsive; la vista mobile se activa desde la pestaña **DEMO → Vista → Mobile**)

**Propósito del documento:** definir la Arquitectura de Información, los *User Flows* y la lógica de producto de las dos plataformas de Cooltiva:

- **Tienda (comprador):** registro, inicio de sesión, compra, Mi Cuenta (sucursales, recepcionistas, crédito, responsables).
- **Panel de vendedores (equipo comercial de Cooltiva):** alta y administración de cuentas de clientes, registro de cambios y equipo.

Sirve como instrucción para ingeniería y como referencia de la lógica que los wireframes no muestran por sí solos.

---

## Registro de actualizaciones

Cada cambio nuevo se agrega aquí con su fecha, de lo más reciente a lo más antiguo. La columna *Secciones* indica dónde leer el detalle.

| Fecha | Versión | Qué cambió | Secciones |
|---|---|---|---|
| 30 nov 2026 | 5.3 | **Crédito en cada pedido:** los pedidos pagados con crédito muestran disponible antes, este pedido y disponible después, con vencimiento. **Estado del crédito en mobile:** la barra fija "Tu pedido" muestra siempre el crédito disponible y se invierte si el pedido lo supera. **Navbar:** dentro de Mi Cuenta ya no hay botón "Mi cuenta" (solo el nombre de la empresa). **DEMO:** permite configurar estado, línea, usado y plazo del crédito. El detalle por pedido sale de la pantalla Crédito. | 1, 4.1, 9.2, 9.6, 11.4, 12 |
| 30 nov 2026 | 5.2 | **Saldo del crédito siempre visible** (información fija, sin clic) en el menú de Mi Cuenta y en el panel "Tu pedido" del wizard, con alerta si el pedido supera el disponible. **Entrega:** el cliente solo elige **Mañana (9:00 a 12:00)** o **Tarde (14:00 a 17:00)**, en lugar de Desde/Hasta. **Crédito vigente:** resumen (línea, usado, disponible, plazo), contrato con fecha de firma y descarga. | 4.2, 9.1, 9.2, 9.5, 9.6, 11.4 |
| 24 nov 2026 | 5.1 | **Crédito asistido:** el vendedor prepara los documentos (puede guardar a medias y enviar incompleta) y envía la solicitud al cliente por correo y WhatsApp; la firma, la autorización y el envío final son siempre del cliente desde su dispositivo. Nuevas fases: En preparación y Pendiente de firma. Sin avisos dentro de la tienda. | 8.3, 8.6, 8.7, 8.8, 11.5 |
| 24 nov 2026 | 5.0 | **Panel de vendedores sin aprobaciones:** los cambios se aplican al instante, quedan en el Registro de cambios con su valor anterior, avisan al equipo y otro vendedor puede revertirlos. Todo se agrega y edita en modales. "Agregar empleado" pasa a **"Agregar responsable"** (solo eliminar). El cliente solicita su crédito desde Mi Cuenta o el modal de cuenta. Nueva cuenta en 5 pasos. Se retira "Ver tienda del cliente". | 2.2, 2.4, 8, 10, 11, 13 |
| 18 nov 2026 | Prototipo | **Prototipo navegable** de la tienda (45 pantallas de la v4) y primera versión del **panel de vendedores**, en una sola URL responsive con vista mobile y pestaña DEMO. Ajustes de la tienda: ocupa todo el ancho, nueva tarjeta de producto, franja horaria por hora, modal de recepcionista sin toggle, mapa corregido. Panel simplificado: Empresas solo con sus usuarios, nueva cuenta sin paso de usuarios y aviso por WhatsApp al cliente. | 1, 4, 8, 9, 15 |

---

## Índice

1. Formato de entrega: prototipo navegable
2. Visión general del proyecto
3. Mapa de flujos
4. Cambios globales en la web
5. Roles de usuario
6. Flujo: Crear cuenta cliente
7. Flujo: Iniciar sesión cliente
8. Flujo: Panel de vendedores
9. Flujo: Proceso de compra (3 variantes por método de pago)
10. Flujo: Responsables
11. Mi Cuenta y modal de cuenta: creación, edición y eliminación de datos
12. Pedidos realizados
13. Resumen de lógica de producto (no visible en wireframes)
14. Puntos pendientes de definición
15. Comportamiento responsive y patrones mobile
16. Cambios respecto a la v4

---

## 1. Formato de entrega: prototipo navegable

Desde la v5 la referencia ya no son pantallas planas sino un **prototipo navegable en HTML/CSS/JS, sin backend**:

- **Fidelidad:** wireframes de mediana fidelidad, en blanco y negro con Arial. El único color es el logo real de Cooltiva.
- **Navbar:** replica la estructura de staging.cooltiva.market (Inicio · Tienda · Nosotros · Contacto), sin buscador ni carrito.
- **Pestaña DEMO:** pestaña fija a la derecha para cambiar la vista (escritorio o mobile), saltar a cualquier pantalla, cambiar de perfil y reiniciar los datos. También permite **configurar el crédito de la cuenta**: estado (Aprobado, En revisión, Sin crédito) y, si está aprobado, **línea total, usado y plazo**, con el disponible calculado.
- **Mapa de flujos:** `#/mapa` lista todas las pantallas por flujo (1a…8r).
- **Restricciones que se mantienen:**
  - No se agregan ni se quitan inputs fuera de lo que define este documento.
  - Se usan datos de ejemplo realistas.
  - Se evita la "listitis": se priorizan tarjetas, chips y opciones grandes.

---

## 2. Visión general del proyecto (*Big Picture*)

Se reestructura la experiencia del **registro**, el **inicio de sesión**, la **compra**, la **gestión de la cuenta** y la **operación del equipo comercial**, para que el cliente compre en segundos y el vendedor trabaje sin fricción.

### 2.1. Registro de clientes: autogestión y vendedores
1. **Autogestión:** el cliente crea su cuenta solo, con un *wizard* (sección 6).
2. **Vendedores (Fabiana Paz, Jorge Llorenti):** crean la cuenta completa del cliente desde el **Panel de vendedores** (sección 8). El cliente recibe su acceso por correo y WhatsApp y entra a comprar con todo configurado.

### 2.2. Modificación de información
- **El cliente** edita su información desde **Mi Cuenta** o, durante la compra, desde el **modal de cuenta** (sección 11).
- **El vendedor** puede editar **todos los aspectos** de la cuenta de un cliente desde el panel, con una salvedad en **el crédito**: el vendedor prepara los documentos, pero la firma electrónica y el envío final son siempre del cliente, desde su dispositivo (sección 8.6).

### 2.3. Principio "0 clicks first"
Se eliminan las pantallas que no aportan una decisión. Ejemplo: al terminar el onboarding no hay pantalla de confirmación; el usuario entra directo a la Tienda.

### 2.4. Principio "confianza con trazabilidad" (Panel de vendedores)
- El vendedor guarda y **el cambio se aplica al instante**: se da por bueno hasta que alguien diga lo contrario.
- Cada cambio queda en el **Registro de cambios** con el valor anterior, y se **avisa al resto del equipo**.
- Cualquier otro vendedor puede **revertirlo**.
- No hay aprobaciones previas, para no frenar el trabajo ágil del vendedor.

---

## 3. Mapa de flujos

| # | Flujo | Plataforma | Estado |
|---|---|---|---|
| 1 | Crear cuenta cliente | Tienda | Diseñado |
| 2 | Iniciar sesión cliente | Tienda | Diseñado |
| 3 | Proceso de compra (Pago con QR, Contraentrega y Crédito Cooltiva) | Tienda | Diseñado |
| 4 | Responsables (antes "Empleados") | Tienda · Mi Cuenta | Diseñado |
| 5 | Sucursales | Tienda · Mi Cuenta | Diseñado |
| 6 | Recepcionistas | Tienda · Mi Cuenta | Diseñado |
| 7 | Crédito (aprobado, solicitar, solicitud en revisión) | Tienda · Mi Cuenta | Diseñado |
| 8 | Panel de vendedores | Panel | Diseñado |

El proceso de compra es un solo recorrido que **se bifurca en el paso Pago**. *Tienda*, *Producto*, *Sucursal* y *Entrega* son comunes.

---

## 4. Cambios globales en la web

### 4.1. Inicio y Navbar
- El Inicio de la web lleva directamente a la **Tienda**.
- La página de inicio original se mantiene como enlace **Inicio** en el Navbar.
- **Sin sesión:** "Iniciar sesión" y "Registrarse". **Con sesión:** el botón "Mi cuenta", que lleva a la Tienda.
- **Dentro de Mi Cuenta no hay botón "Mi cuenta"** (no haría nada y parecería que abre algo). En su lugar, la barra muestra solo el nombre de la empresa con sesión, como texto. El botón reaparece fuera de Mi Cuenta (Inicio, Nosotros, Contacto). En el menú hamburguesa tampoco se muestra dentro de Mi Cuenta.
- En mobile, menú hamburguesa con un panel lateral.
- El pie de página incluye el enlace **Panel de vendedores**, de uso interno.

### 4.2. Mi Cuenta
Reemplaza a la barra lateral de categorías. Tiene estos únicos tabs:
1. **Tienda**
2. **Pedidos**
3. **Sucursales**
4. **Recepcionistas**
5. **Crédito**
6. **Agregar responsable** (antes "Agregar empleado")
7. **Configuración**
8. *(Más abajo)* **Cerrar sesión**

- **Saldo del crédito siempre visible:** con crédito vigente, debajo de los tabs aparece una tarjeta informativa (no es un botón) con **Disponible Bs X de Bs Y**, una barra de uso y "Usado · Plazo". Se ve en todas las pantallas de Mi Cuenta, y en mobile arriba del contenido. No se repite en el tab Crédito, donde va el detalle completo (11.4). Si la solicitud está en revisión, la tarjeta dice "En revisión"; sin crédito no aparece.

### 4.3. Wizards
- Al abrir un *wizard* desaparecen el Navbar y el Footer.
- Los tabs muestran solo el nombre, sin número. El activo va resaltado, los anteriores en negro y los siguientes en gris.
- La barra Atrás / Siguiente queda **fija abajo**.
- Cada paso lleva un título que formula la decisión.

---

## 5. Roles de usuario

- **Roles del cliente:** Dueño, Administrador, Encargado de compra, Recepcionista. **Son solo informativos**: no hay permisos por rol.
- **Única excepción:** si quien crea la cuenta elige **Recepcionista**, la tarjeta "Yo soy el recepcionista" se marca sola. En el Panel, el contacto con ese rol se propone como recepcionista de su primera sucursal.
- **Roles internos de Cooltiva (panel):**
  - Vendedor: Fabiana Paz y Jorge Llorenti.
  - Supervisor comercial: rol por definir.
  - Todos tienen las mismas capacidades en el panel.

---

## 6. Flujo: Crear cuenta cliente (autogestión)

**Secuencia:** Registro → Forma jurídica → Sucursales → Recepcionista → Crédito Cooltiva → Tienda.

Sin cambios funcionales respecto a la v4:
- **Registro:** Google, rol, nombre, apellido, contraseña y términos. La barra del wizard todavía no aparece.
- **Forma jurídica:**
  - Persona natural: CI.
  - Empresa unipersonal y Sociedad: razón social, NIT y matrícula de comercio.
- **Sucursales:** mapa, Dirección y Ciudad (texto). Tocar el mapa precarga la dirección.
- **Recepcionista:** tarjeta "Yo soy el recepcionista". Si está desmarcada, se piden sucursal, nombre y teléfono.
- **Crédito Cooltiva (opcional):** tarjetas explicativas y la casilla "Quiero solicitar". Si se marca, se suben los 6 documentos (ver 11.5).
- **Fin:** sin pantalla de confirmación, entra directo a la Tienda.

---

## 7. Flujo: Iniciar sesión cliente

Toggle Registrar / Iniciar sesión, correo, contraseña y botón **Iniciar sesión**. Al ingresar llega a la **Tienda**.

---

## 8. Flujo: Panel de vendedores

**Ruta:** `#/panel`. Es un panel **administrativo**: admite más densidad que la Tienda, pero prioriza la **velocidad** del vendedor.

### 8.1. Acceso y estructura
- **Login:** correo de Cooltiva y contraseña.
- **Navegación:**
  - Escritorio: barra lateral.
  - Mobile: barra inferior con **Empresas · Nueva cuenta · Registro de cambios · Equipo**.
- **Barra superior:** logo, "Panel de vendedores", la **campana de novedades** (cantidad de cambios nuevos de otros vendedores) y el perfil.
- Se quitó "Ver tienda del cliente": el panel es independiente de la tienda.

### 8.2. Empresas
- Lista **mínima**: cada tarjeta muestra **el nombre de la empresa** y debajo **sus usuarios** (nombre, rol, correo, WhatsApp; el principal marcado como "Principal").
- La marca **"Cambios nuevos"** aparece si otro vendedor editó la cuenta y aún no lo viste.
- Buscador por empresa o usuario.
- Tocar la empresa abre su **ficha**. Tocar un usuario abre la ficha con el **modal de edición de ese usuario**.
- Botón **+ Nueva cuenta**. Si hay un alta a medio crear, aparece "Continuar".

### 8.3. Ficha de empresa (todo editable)
- **Encabezado:** nombre de la empresa y el botón **Hacer pedido**.
- **Tabs:**

| Tab | Qué muestra | Acciones del vendedor |
|---|---|---|
| Usuarios | Usuarios de la empresa (rol, correo, WhatsApp) | **+ Agregar usuario**; **Editar** (incluido el contacto principal); **Eliminar** (no el principal) |
| Datos legales | Nombre comercial, forma jurídica, CI o razón social / NIT / matrícula | **Editar** |
| Sucursales | Tarjetas con mapa, dirección y ciudad | **+ Agregar sucursal**; **Editar**; **Eliminar** (con sus recepcionistas) |
| Recepcionistas | Agrupados por sucursal | **+ Agregar recepcionista** (general o "+ Agregar aquí" por sucursal); **Editar**; **Eliminar** |
| Crédito | Estado de la solicitud y documentos cargados | **Cargar documentos**; **Enviar al cliente para firmar**; **Reenviar aviso**; o **Pedir que lo haga él** (8.6) |
| Pedidos | Pedidos de la empresa (los hechos por un vendedor llevan la marca "Vendedor") | **Hacer pedido para el cliente** (8.8) |
| Historial | Movimientos del registro de esa empresa | **Revertir** (8.5) |

### 8.4. Agregar y editar: siempre en modal
- Todo alta o edición se hace en un **modal**: usuario, datos legales, sucursal (con mapa), recepcionista, vendedor y la invitación de crédito.
  - En escritorio es una ventana centrada. En mobile, una **hoja inferior** con Cancelar / Guardar fijos.
  - Al editar, el modal ofrece **Eliminar** a la izquierda del pie.
- **Eliminar** siempre pide confirmación. Eliminar una sucursal también elimina sus recepcionistas, y el aviso lo indica.
- **Guardar aplica el cambio al instante.** Aparece el aviso "Guardado · avisamos a Jorge y Supervisor".

### 8.5. Registro de cambios (reemplaza a las aprobaciones)
- **Lógica:** el vendedor que cambia algo no espera aprobación. El cambio se aplica, queda registrado y **se notifica al resto del equipo**.
- **Novedades:**
  - La campana y el tab "Registro de cambios" muestran cuántos cambios de otros vendedores no viste.
  - Al abrir el registro quedan vistos, y las tarjetas nuevas se marcan **"Nuevo"**.
- **Cada movimiento muestra:**
  - Quién lo hizo, en qué empresa y cuándo.
  - Qué cambió, en lista simple: "Dirección ~~antes~~ → **después**"; para un alta, los datos agregados; para una baja, "Se quitó de la cuenta".
- **Revertir:**
  - Cualquier vendedor puede revertir un cambio o el alta de una cuenta (si es suyo, el botón dice "Deshacer").
  - Pide confirmación y devuelve los datos exactamente a como estaban, incluso una sucursal eliminada con sus recepcionistas.
  - La reversión también queda registrada y se avisa al autor.
  - Revertir un alta saca la cuenta de Empresas.
  - **No se revierten** las acciones del cliente (autoregistro, solicitud de crédito).
- **Filtros:** por empresa y por persona.

### 8.6. Crédito: el vendedor prepara, el cliente firma
- **Regla:** el vendedor puede **ayudar a armar la solicitud** (subir los documentos), pero la **firma electrónica y la autorización las hace siempre el cliente desde su celular o PC**, porque el registro de la firma digital tiene que salir de su dispositivo. El vendedor **no firma, no autoriza ni envía la solicitud por el cliente**, y no crea ni edita el contrato.
- **Fases de la solicitud** (la ve el vendedor en la pestaña Crédito de la ficha):

| Fase | Qué pasa | Acciones del vendedor |
|---|---|---|
| **Sin crédito** | El cliente no ha iniciado nada | **Cargar sus documentos**, o **Pedir que lo haga él** (correo y WhatsApp) |
| **En preparación** | El vendedor ya cargó documentos (ej. "4 de 6") | **Editar documentos**; **Enviar al cliente para firmar** |
| **Pendiente de firma** | Se envió al cliente; falta que firme y envíe | **Editar documentos**; **Reenviar aviso** |
| **Solicitado · en revisión** | El cliente firmó y envió | Solo lectura: quién cargó cada documento y la fecha de la firma |
| **Aprobado** | Crédito vigente | Solo lectura: condiciones y contrato firmado |

- **Cargar documentos (modal):** las 6 ranuras (NIT, SEPREC, Formularios 200/400, Poder, Carnet anverso y reverso). Se puede **guardar a medias** y continuar otro día: lo que falte lo puede subir el cliente. Cada archivo queda marcado como **"cargado por [vendedor]"**. Es un cambio como cualquier otro: se aplica al instante, queda en el Registro con el antes y después, avisa al equipo y otro vendedor puede **revertirlo**, mientras el cliente no haya firmado.
- **Enviar al cliente para firmar (modal):** muestra destinatario (nombre, correo, WhatsApp) y, si faltan, qué documentos faltan ("El cliente los sube antes de firmar"). **Se puede enviar incompleta.** Al enviar, el cliente recibe **un correo y un WhatsApp** con el enlace. Queda en el Registro ("Envió el crédito para firmar").
- **Sin notificaciones dentro de la tienda:** el aviso al cliente es **solo por correo y WhatsApp**. La tienda no muestra banners ni avisos de "crédito listo para firmar", para no sumar carga cognitiva.
- **Lo que ve el cliente al entrar:** Mi Cuenta → Crédito (o la opción Crédito del pago) muestra la misma solicitud, con los documentos ya cargados y la marca "Cargado por [vendedor]". Puede reemplazar cualquiera, subir los que falten, **firmar**, marcar la **autorización** y **Enviar solicitud** (11.5).
- **Aprobado y en revisión:** el vendedor solo lee; el contrato lo firma el cliente.

### 8.7. Nueva cuenta (wizard de 5 pasos)
**Secuencia:** Contacto → Forma jurídica → Sucursales y recepcionistas → Crédito → Revisar y crear.

1. **Contacto:** nombre comercial de la empresa, nombre, apellido, rol (tarjetas), correo y WhatsApp. **Un solo contacto**: los demás usuarios se agregan después, desde la ficha.
2. **Forma jurídica:** igual que en la autogestión.
3. **Sucursales y recepcionistas:** en un solo paso, porque los recepcionistas están atados a la sucursal.
   - Cada sucursal es una tarjeta con su mapa, dirección y ciudad (Editar · Quitar) y, debajo, sus recepcionistas (Editar · Quitar).
   - Cada tarjeta tiene **"+ Agregar recepcionista"**, y al final siempre está **"+ Agregar sucursal / otra sucursal"**. Todo en modales.
   - Al guardar una sucursal nueva se abre directamente **"Nuevo recepcionista"** para ella. Si el contacto es Recepcionista, se asigna solo.
   - Si a una sucursal le falta recepcionista, la tarjeta se marca y ofrece "El contacto principal recibe aquí".
   - **Siguiente** exige al menos una sucursal, y cada sucursal con al menos un recepcionista.
4. **Crédito (opcional):** "Sin crédito por ahora" (por defecto) o "Pedirle que solicite crédito" (le llega el enlace por correo y WhatsApp). Si quiere ayudarle con los documentos, lo hace después de crear la cuenta, desde su ficha → Crédito (8.6).
5. **Revisar y crear:**
   - Resumen por sección, con "Editar" en cada una.
   - Casilla "Enviar el acceso al cliente por correo y WhatsApp", marcada por defecto.
   - **Crear cuenta:** la cuenta **queda activa al instante**, se registra y se avisa al equipo.
   - Al crearla, el vendedor llega a la ficha con el aviso "Cuenta creada. Enviamos el acceso a…".
- **Guardar y salir:** el alta queda guardada y se continúa luego desde Empresas.

### 8.8. Hacer pedido para el cliente (modo vendedor)
- Abre la **tienda real** con la cuenta del cliente y un **banner negro**: "Modo vendedor · compras para [empresa]", con el botón **Volver al panel**.
- En este modo solo se accede a **Tienda, Pedidos y el wizard de compra**. Los datos de la cuenta se editan desde el panel.
- **El vendedor no puede firmar ni solicitar el crédito desde la tienda del cliente**: la firma es del cliente, desde su dispositivo. La preparación de la solicitud se hace en el panel (8.6).
- El pedido queda a nombre del vendedor (marca "Vendedor") y en el registro.

### 8.9. Equipo
- Lista de personas de Cooltiva con acceso: nombre, cargo, correo y WhatsApp.
- **+ Agregar vendedor** y **Editar**, en modal. El cambio se aplica y queda en el registro.

---

## 9. Flujo: Proceso de compra

**Secuencia común:** Tienda → Producto → Sucursal → Entrega → Pago → Confirmar → Pedido realizado → Pedidos realizados.
- **Lógica:** todo viene precargado. Si hay una sola sucursal, o un solo recepcionista en la sucursal elegida, quedan elegidos.

### 9.1. Tienda
- Solo **Papa** y **Café**, como tarjetas con foto, nombre y casilla; se pueden elegir uno o ambos.
- Junto a **Comprar** se indica cuántos productos van seleccionados.
- La tienda ocupa todo el ancho del contenido. En mobile, la barra Comprar queda fija abajo.
- **Saldo del crédito visible** en el menú de Mi Cuenta (ver 4.2), para que el cliente sepa cuánto puede comprar antes de elegir sus productos.

### 9.2. Reglas del wizard de compra
- **Tabs:** Producto, Sucursal, Entrega, Pago, Confirmar.
- **"Tu pedido":**
  - Escritorio: panel lateral fijo con el **estado de tu crédito** arriba, los productos, Sucursal / Entrega / Pago ("Por elegir" hasta completarse) y el Total.
  - Mobile: barra fija sobre los botones, **siempre con el estado del crédito**, que abre una hoja inferior con el mismo contenido:
    - Primera línea: "Tu pedido · N productos" y el total.
    - Segunda línea (con crédito vigente): "Crédito disponible Bs X · te quedarían Bs Y" y una barra de uso. Se actualiza en vivo al cambiar cantidades, en los 4 pasos.
    - **Si el pedido supera el crédito**, toda la barra se invierte (fondo negro, texto blanco) con "Supera tu crédito por Bs Z", para que el cliente lo vea antes de llegar a Pago.
    - En solicitud en revisión dice "Crédito: solicitud en revisión"; sin crédito no aparece.
  - **Bloque "Tu crédito"** (siempre visible, sin clic; solo con crédito vigente): Línea total, **Disponible** y una barra de uso. Si Pago = Crédito, suma **Después de este pedido**.
  - **Si el total supera el disponible**, el bloque se marca con una alerta: "El total supera tu crédito disponible en Bs X". Con Pago = Crédito, además se pide elegir otro método o reducir el pedido y no se puede continuar. Con otro método de pago solo informa.
  - En solicitud en revisión muestra "Solicitud en revisión"; sin crédito no aparece.
  - No aparece en Confirmar.
- **Edición de datos de la cuenta durante la compra:** se hace en el modal de cuenta (11.2).

### 9.3. Tab 1: Producto
- Un **acordeón** por producto. Cada tarjeta abierta muestra en la cabecera la foto, la categoría, "Producto 1 de 2", el nombre, el precio por kg y el progreso ("2 de 4 elegidos" o "Listo").
- **Cada decisión es un bloque** con título, una explicación corta y una marca de completado:
  1. **Tamaño comercial** (Papines, Cuarta, Tercera, Segunda, Primera, Chapara, Super), con la referencia del tamaño elegido: diámetro, peso, unidades por kg y comparación.
  2. **Cantidad:** número + **@ / kg** (1 @ = 11,5 kg; muestra la equivalencia).
  3. **Servicio de planta:** Natural / Lavada, con su recargo y su explicación.
  4. **Garantía de reposición:** Con / Sin, con su recargo. Con reposición muestra sus beneficios.
- **Pie:** desglose del precio por kg (base + lavada + reposición = precio × kg), el **subtotal** y "Falta elegir…".
- **Siguiente** valida el producto abierto y pasa al siguiente sin configurar.

### 9.4. Tab 2: Sucursal
- Tarjetas con mapa, dirección y ciudad, cada una con **Editar**, que abre el modal de cuenta.
- **+ Crear sucursal**: abre el modal vacío, y la sucursal nueva queda elegida.

### 9.5. Tab 3: Entrega
1. **Día de entrega:** carrusel de fechas hábiles.
2. **Franja de entrega:** el cliente solo elige entre dos opciones: **Mañana (9:00 a 12:00)** o **Tarde (14:00 a 17:00)**. Es obligatoria. Los pedidos muestran "Mañana · 9:00 a 12:00" o "Tarde · 14:00 a 17:00".
3. **Recepción:** recepcionistas **de la sucursal elegida** (con su sucursal, para reiterarla) y **Editar**. **+ Agregar recepcionista** abre el modal.
4. **Instrucciones de preparación y entrega (opcional).**

### 9.6. Tab 4: Pago (bifurcación)
Selector: **Crédito Cooltiva**, **Pago con QR**, **Contraentrega**.
- **Crédito Cooltiva según el estado:**
  - **Aprobado:** la opción muestra "Disponible Bs X" (o "Supera tu disponible (Bs X)" si el pedido lo excede) y el enlace "Ver crédito" (abre el detalle, 11.4). Muestra el contrato con scroll; las tarjetas Plazo, Disponible antes y Disponible después; **Firmar con mouse / Firmar con el dedo** o **Cargar firma**; y "Leí el contrato" / "Firmo digitalmente".
  - **Sin crédito:** la opción aparece deshabilitada con el enlace **"Solicitar crédito"**, que abre el modal de solicitud (11.5).
  - **Solicitado:** deshabilitada, con la nota "Solicitud en revisión".
- **Pago con QR:** código QR con el monto.
- **Contraentrega:** "Prepara el monto exacto en efectivo, o ten tu tarjeta lista si el repartidor lleva POS".

### 9.7. Tab 5: Confirmar
- Tarjetas por área con **Editar** y el total.
- Solo en la rama Crédito: la tarjeta del contrato (con la firma) y **Descargar contrato**.
- Botón **Confirmar pedido**.

### 9.8. Pedido realizado
Confirmación centrada con el número de pedido y **Ver pedidos realizados**.

---

## 10. Flujo: Responsables (antes "Empleados")

**Ubicación:** Mi Cuenta → tab **Agregar responsable**. En el modal de cuenta: sección **Responsables**.
- **Invitar:** únicos inputs **Correo electrónico** y **WhatsApp**. **Enviar invitación** se habilita al completarlos.
- **Pantalla de éxito:** "Invitación enviada", con el correo y el WhatsApp. Acciones: Invitar a otra persona / Ver responsables.
- **Lista:** cada responsable muestra su correo y WhatsApp con **Eliminar** (con confirmación). **Ya no se editan.**
- **Lógica:** el invitado entra a la cuenta de la empresa con todo precargado.

---

## 11. Mi Cuenta y modal de cuenta

### 11.1. Mi Cuenta
- **Sucursales:** listado con mapa, Editar y Eliminar; **+ Nueva sucursal**.
- **Recepcionistas:**
  - Listado con su sucursal, Editar y Eliminar.
  - **+ Agregar recepcionista:** se elige la sucursal y luego *Crear nuevo* o *Elegir existente* (de otra sucursal).
- **Crédito:** ver 11.4 a 11.6.
- **Responsables:** ver sección 10.

### 11.2. Modal de cuenta (desde la compra)
- Ventana con el **menú contextual** a la izquierda (*Sucursales, Recepcionistas, Crédito, Responsables, Configuración*) y el bloque de edición a la derecha. En mobile ocupa toda la pantalla.
- Se abre **en la sección exacta** que se quiere cambiar.
- **Agregar recepcionista en el modal:** sucursal + nombre + teléfono, siempre crea uno nuevo (sin el toggle de Mi Cuenta).
- **Crédito en el modal:**
  - Si está aprobado, muestra el estado de success.
  - Si no hay crédito, muestra la **solicitud** (11.5) con Cancelar / **Enviar solicitud**.

### 11.3. Separación de flujos de Mi Cuenta
- **Sucursales:** listado → crear → editar → eliminar.
- **Recepcionistas:** listado → agregar (crear nuevo / elegir existente) → editar → eliminar.
- **Crédito:** aprobado / solicitar / solicitud enviada.
- **Responsables:** invitar → invitación enviada → eliminar.

### 11.4. Crédito aprobado
Es el mismo contenido en **Mi Cuenta → Crédito** y en el **modal de cuenta → Crédito**; no hay un lugar nuevo. No se edita.
- **Encabezado:** "Tu crédito está aprobado" y la fecha de aprobación.
- **Resumen:** **Línea total**, **Usado**, **Disponible** (destacado), **Plazo**, y una barra de uso.
- **Contrato:** con los datos de la empresa y de la línea, con scroll, la fecha en que se firmó y el botón **Descargar contrato**.
- El detalle por pedido **no va aquí**: vive en cada pedido de Mi Cuenta → Pedidos (sección 12).
- En el modal las tarjetas y el contrato se apilan en una columna.

### 11.5. Solicitar crédito (nuevo)
Se muestra en Mi Cuenta → Crédito y en el modal de cuenta cuando el cliente **no tiene crédito aprobado ni solicitado**. El cliente lo hace **desde su propio dispositivo**. Si un vendedor ya cargó documentos (8.6), el formulario llega con ellos y el texto introductorio dice: "Tu asesor de Cooltiva ya cargó tus documentos. Revísalos, sube lo que falte, firma y envía".
- **Tarjetas explicativas:** qué es y sus beneficios.
- **Documentos** (el cliente puede reemplazar cualquiera, incluso los que cargó el vendedor):
  - NIT (archivo único).
  - SEPREC (archivo único).
  - Formularios 200/400 (hasta 6).
  - Poder del representante (varios).
  - Carnet en dos ranuras: anverso y reverso.
- **Firma electrónica:** se dibuja con el dedo en mobile o con el mouse en escritorio, con la opción "Borrar firma".
- **Autorización:** casilla "Autorizo a Cooltiva a revisar mis documentos para evaluar mi crédito".
- **Enviar solicitud:** exige los 6 documentos, la firma y la autorización. El crédito pasa a **"Solicitado"** y el Panel lo ve en el registro ("El cliente firmó y envió la solicitud de Crédito Cooltiva desde su dispositivo", con "documentos cargados por [vendedor]" cuando hubo ayuda).

### 11.6. Solicitud enviada (nuevo)
"Solicitud enviada", con la fecha y los documentos recibidos, y el mensaje: "Te avisaremos por correo y WhatsApp cuando tu crédito esté aprobado".

---

## 12. Pedidos realizados

- Mi Cuenta → Pedidos, **agrupados por mes**, en **tarjetas horizontales** y sin estado.
- **Cada tarjeta:** número, fecha y hora, productos (nombre, configuración, cantidad y precio), entrega, sucursal, recepcionista, método de pago y total.
- El pedido recién hecho aparece marcado como "Nuevo".
- **Pedidos pagados con crédito** llevan dentro de su tarjeta el bloque **"Crédito en este pedido"**, con tres tarjetas:
  - **Disponible antes** del pedido.
  - **Este pedido** (el monto descontado).
  - **Disponible después** (lo que sobra del crédito, destacado).
  - Más una barra de uso, la **línea total** y el **vencimiento** (entrega + plazo).
  - Cada pedido conserva los valores del momento en que se hizo, aunque después cambie el crédito. Los pedidos con QR o contraentrega no llevan este bloque porque no usan el crédito.

---

## 13. Resumen de lógica de producto (no visible en wireframes)

1. **Roles sin permisos:** el rol es informativo.
2. **Recepcionista automático:** el rol Recepcionista marca "Yo soy el recepcionista". En el panel, se asigna a la primera sucursal.
3. **Recepcionistas atados a sucursales:** en la compra solo se ofrecen los de la sucursal elegida.
4. **Instrucciones por pedido:** se escriben en cada compra, no en el perfil del recepcionista.
5. **Forma jurídica:** define los datos legales que se piden.
6. **Todo precargado:** con una sola sucursal o un solo recepcionista, quedan elegidos.
7. **Crédito: el vendedor prepara, el cliente firma:** el vendedor sube documentos y envía la solicitud a firmar; la firma, la autorización y el envío final son del cliente desde su dispositivo. El aviso es solo por correo y WhatsApp.
8. **Crédito listo:** no se edita; se muestra un estado de success.
9. **Responsables:** se invitan con correo y WhatsApp, y solo se eliminan (no se editan).
10. **0 clicks first:** sin confirmación final en el onboarding del cliente.
11. **Panel · confianza con trazabilidad:** los cambios del vendedor se aplican al instante, se registran con su valor anterior y se notifica al equipo. Otro vendedor puede revertirlos.
12. **Panel · alta inmediata:** la cuenta creada por un vendedor queda activa y el cliente recibe su acceso por correo y WhatsApp.
13. **Modo vendedor:** el vendedor puede comprar por el cliente, pero no editar sus datos ni firmar el crédito desde la tienda.

---

## 14. Puntos pendientes de definición

- **Configuración:** contenido del tab en Mi Cuenta.
- **Evaluación del crédito:**
  - Quién aprueba la solicitud (Cooltiva o la financiera) y cómo fija la línea y el plazo.
  - Qué ve el cliente si su solicitud se rechaza.
- **Firma del contrato en cada pedido con crédito:** hoy el cliente firma el contrato en Pago en cada pedido, además de la firma de la solicitud. Ahora que el contrato vive en su cuenta (firmado y descargable), evaluar si la segunda firma es redundante. No se modificó.
- **Supervisor comercial:** quién ocupa el rol.
- **Correos y WhatsApp:** contenido de los mensajes de acceso, de la invitación de crédito y de los avisos al equipo.
- **Medio de acceso del cliente autogestionado:** el registro pide nombre, apellido, rol y contraseña; Iniciar sesión usa correo.

---

## 15. Comportamiento responsive y patrones mobile

**Principio:** una sola web, responsive. No hay versiones separadas para escritorio y mobile.

**Elementos fijos:**
- Navbar.
- Barra Atrás / Siguiente de los wizards.
- "Tu pedido": lateral en escritorio; barra con hoja inferior en mobile.
- Barra Comprar en mobile.
- Menú de Mi Cuenta: lateral en escritorio; tabs deslizables en mobile.
- Navegación inferior del panel en mobile.

**Modales:**
- Modal de cuenta: pantalla completa en mobile.
- Modal del panel: hoja inferior en mobile.

**Patrones de uso:**
- **Campos de 16 px** en mobile, para evitar el zoom de iOS.
- **Áreas táctiles de al menos 44 px.**
- Tablas convertidas en tarjetas.
- Sin desbordes horizontales (verificado en 360 y 390 px).

**Firma:** "Firmar con mouse" en escritorio y "Firmar con el dedo" en mobile.

---

## 16. Cambios respecto a la v4

| Área | v4 | v5 |
|---|---|---|
| Formato | Wireframes planos (PNG) | Prototipo navegable responsive, con vista mobile en la misma URL |
| Vendedores | Panel pendiente de arquitectura | Panel de vendedores completo (sección 8) |
| Gobierno de cambios | — | Sin aprobaciones previas: aplicar al instante, registrar, avisar al equipo y revertir |
| Empleados | "Agregar empleado", con editar | "**Agregar responsable**"; solo eliminar |
| Crédito sin aprobar | Pendiente de definición | El cliente **lo solicita** (documentos + firma electrónica) desde Mi Cuenta o el modal. El vendedor puede **preparar los documentos** y **enviarla a firmar** (correo y WhatsApp); la firma es siempre del cliente |
| Pago con crédito sin aprobar | Pendiente | Enlace "Solicitar crédito" o nota "Solicitud en revisión" |
| Producto | Cabecera + dos columnas | Bloques por decisión, con progreso y subtotal |
| Franja horaria | Input de texto | Solo **Mañana (9 a 12)** o **Tarde (14 a 17)** |
| Saldo del crédito | No se mostraba | Siempre visible en el menú de Mi Cuenta, en el panel "Tu pedido" del wizard y, en mobile, en la barra fija (que se invierte si el pedido lo supera) |
| Navbar en Mi Cuenta | Botón "Mi cuenta" | Sin botón dentro de Mi Cuenta: solo el nombre de la empresa |
| Pedidos | Sin información de crédito | Cada pedido a crédito muestra disponible antes, este pedido y disponible después |
| Crédito vigente | Línea, plazo y disponible | Resumen con usado, pedidos con vencimiento, contrato y descarga |
| Modal · agregar recepcionista | Toggle crear / elegir existente | Siempre crea uno nuevo (el toggle queda solo en Mi Cuenta) |
| Tienda | Contenido acotado | Ocupa todo el ancho del contenido |
