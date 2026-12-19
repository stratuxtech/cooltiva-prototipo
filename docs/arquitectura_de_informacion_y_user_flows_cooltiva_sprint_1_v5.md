# Especificación de Arquitectura de Información, User Flows y Prototipo (Fase 1 - Parte 1) — Cooltiva B2B

**Proyecto:** Reestructuración de Arquitectura de Información y User Flows — Plataforma Cooltiva
**Etapa:** Fase 1 / Parte 1
**Versión:** 5.11 · 19 de diciembre de 2026 (reemplaza a la v4; ver *Registro de actualizaciones* y la sección 16, *Cambios respecto a la v4*)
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
| 19 dic 2026 | 5.11 | **Revisión del documento contra la web** (recorrido de Tienda, wizard, Confirmar, Pedido realizado, Pedidos, Mi cuenta, Panel y DEMO): se completan el botón DEMO **"Volver a mostrar la publicidad"**; el **menú de Mi cuenta fijo** de alto completo en escritorio; el **espacio reservado para las barras fijas** del wizard en mobile; cómo se ve el **café por unidades** en "Tu pedido", Confirmar y Pedidos ("20 unid.", sin servicio ni garantía); y el **Total en grande** de la barra mobile en el resumen por área y en 17.3. Sin cambios de diseño. | 1, 4.2, 4.3, 9.2, 9.7, 12, 17.3 |
| 19 dic 2026 | 5.10 | **Tienda:** en web la navegación local va **centrada** (título, pestañas Papa \| Café y ayuda); en mobile el título va **a la izquierda** y las pestañas **a todo el ancho**. La barra "N productos elegidos" pasa a decir **Siguiente** (no Comprar) y queda **fija al pie de la pantalla** también en web, en el ancho de la columna central. **Mi cuenta en escritorio:** el menú lateral y la publicidad **no se mueven al llegar al final** (el banderín © · Términos pasa al pie del menú lateral; ya no queda un hueco abajo). **Café por unidades:** se vende por unidad (precio por unidad) y **no lleva servicio de planta ni garantía de reposición**; eso queda solo para la papa. **Producto (wizard) más simple:** se quitan "N calibres · Cambiar calibres", "Cantidad en", las ayudas "Vale para los N calibres" y "Qué pasa si algo no cumple el estándar", los subtotales por familia y el aviso "Falta…"; **Arrobas \| Kilos** va al lado del título Papa (también en mobile). **Mobile:** el contenido reserva el alto real de "Tu pedido" + Atrás/Siguiente, así nada queda tapado al final; el **total** de la barra "Tu pedido" se muestra **grande**. | 4.1, 9.1, 9.2, 9.3, 12, 14, 15, 16 |
| 18 dic 2026 | 5.9 | **Tienda: solo se elige qué se quiere.** Cada calibre o tipo es una **tarjeta-casilla** (tocar marca o desmarca); se quitan de la Tienda la cantidad (− n +), el selector **@ \| kg** y la bajada "Elige calibres y cantidades…". Papa muestra **solo el nombre** ("Papines"), el **tamaño en imagen** y la medida ("Mínima · 2 a 3 cm"), sin "Aprox. como…" ni precio; Café conserva descripción y precio por kg. **Hasta 4 tarjetas por fila** en web, 2 en mobile. Título "Tienda" **a la izquierda**; se mantienen las pestañas Papa \| Café. Barra: "N productos elegidos" y **Comprar**. **Producto (wizard):** aquí se pone la **cantidad de cada línea** y la unidad (**Arrobas \| Kilos**, por familia); Siguiente exige cantidad en cada línea. **Publicidad "Por WhatsApp te sale más caro" con X para cerrarla** (card de acceso, columna de la Tienda y franja mobile); cerrada, queda cerrada en toda la web y la Tienda usa el ancho libre. | 9.1, 9.2, 9.3, 12, 15, 16, 17.3 |
| 18 dic 2026 | 5.8 | **Tienda por calibre y tipo de café:** pestañas **Papa \| Café**; Papa muestra los **7 calibres** y Café se agrupa **por marca y después por tipo**. Cada tarjeta tiene su cantidad (− n +): poner cantidad ya es agregarlo, así el cliente puede pedir **varios calibres y varios cafés** en una sola pantalla. Contenido de la Tienda **centrado**. **Producto (wizard):** una tarjeta por familia con sus líneas y cantidades; **servicio de planta y garantía se eligen una vez por familia** y valen para todos sus calibres o tipos. El regalo suma las arrobas de **todos** los calibres. **Panel:** el mensaje de bienvenida deja "Solo pidiendo en la web" y usa "Por WhatsApp te sale más caro". **Revisión completa del documento** contra la web (recorrido de todas las pantallas) y resumen del día por área. | 1, 2.5, 6, 7, 8.1, 8.7, 9.1–9.3, 9.7, 9.8, 12–17 |
| 18 dic 2026 | 5.7 | **El mensaje se adapta a cada pantalla y solo dice "más caro por WhatsApp" cuando es verdad para ese pedido.** Resumen "Tu pedido": franja "Por WhatsApp te saldría Bs X más caro" (o, sin diferencia, "Envío gratis incluido" / "Te faltan Bs X para envío gratis") y **sin foto de producto**. **Confirmar:** cuánto **ahorras** (envío), cuánto **ganas** (regalo) y los dos totales: "En la web pagas Bs X. Por WhatsApp pagarías Bs Y". **Pedido realizado:** siempre informa: con diferencia, "Pidiendo en la web te ahorraste Bs X" con desglose; sin diferencia, "Tu envío va gratis" y los umbrales para los próximos pedidos; y lo **ahorrado en total**. **Pedidos:** arriba, "Por WhatsApp, tus pedidos te habrían costado Bs X más"; en cada tarjeta, "Por WhatsApp, este pedido te salía Bs X más caro" con el detalle. Escenarios DEMO 9j y 9k. | 9, 17.2, 17.3 |
| 18 dic 2026 | 5.6 | **La publicidad se rediseña como sección de landing:** bloque **negro** con titular "Por WhatsApp te sale más caro. En la web gastas menos." y frases cortas con negrita; **sin tablas ni bordes punteados**. En la **Tienda** de escritorio es la **tercera columna**, con cifras grandes (Bs 300 con Bs 1.000 tachado, +1 kg) y un ejemplo por beneficio. Pedido realizado muestra el ahorro en un bloque negro. En el wizard, el bloque de beneficios lleva borde continuo y **franja negra** con el ahorro. **Footer oculto** en toda la web (no eliminado): queda un **microfooter tipo banderín** (© 2026 Cooltiva · Términos). | 4.1, 4.3, 17.2, 17.3 |
| 18 dic 2026 | 5.5 | **El mensaje pasa a ser "Por WhatsApp te sale más caro":** la publicidad compara **Web contra WhatsApp, llamada o correo** en dos filas (envío gratis desde Bs 300 contra Bs 1.000; regalo de papa en el primer pedido: sí contra no). En **Registrar e Iniciar sesión** es una card **fija abajo** que acompaña el scroll; en la **Tienda**, un **panel propio a la derecha** (escritorio) o una **franja fija arriba** (mobile). El wizard, Confirmar, Pedido realizado y Pedidos muestran **cuánto ahorra ese pedido frente a WhatsApp** (envío + regalo valorizado); en Confirmar lo que costaría por otro canal va tachado y Pedido realizado lo muestra en grande. **Mobile:** el menú pasa a la **derecha del navbar** y trae las secciones de Mi cuenta (se quita la fila de pestañas). **Producto:** se quitan las marcas de check junto a cada paso. **Panel:** **Notificaciones** pasa al menú izquierdo como sección propia (sin campana arriba). | 2.5, 4.1, 4.2, 6, 7, 8.1, 8.5, 9.1–9.3, 9.7, 9.8, 12, 13, 14, 15, 16, 17 |
| 18 dic 2026 | 5.4 | **Beneficios por pedir en la web:** componente fijo **"Solo en la web"** (envío gratis desde Bs 300 en la web contra Bs 1.000 por WhatsApp, llamada o correo; 1 kg de papa de tercera por arroba en el primer pedido web) en inicio, tienda, resumen del wizard, barra mobile, confirmar, pedido realizado y pedidos. Debajo de Bs 300 el total suma Bs 35 de envío. La tienda achica los productos y muestra el beneficio a la derecha. **Panel:** se quita **"Hacer pedido"**: el vendedor ya no hace pedidos por el cliente. La ficha muestra el regalo del primer pedido y cada pedido su envío y regalo. | 1, 2.5, 3, 8.3, 8.7, 8.8, 9, 12, 13, 14, 15, 17 |
| 30 nov 2026 | 5.3 | **Crédito en cada pedido:** los pedidos pagados con crédito muestran disponible antes, este pedido y disponible después, con vencimiento. **Estado del crédito en mobile:** la barra fija "Tu pedido" muestra siempre el crédito disponible y se invierte si el pedido lo supera. **Navbar:** dentro de Mi Cuenta ya no hay botón "Mi cuenta" (solo el nombre de la empresa). **DEMO:** permite configurar estado, línea, usado y plazo del crédito. El detalle por pedido sale de la pantalla Crédito. | 1, 4.1, 9.2, 9.6, 11.4, 12 |
| 30 nov 2026 | 5.2 | **Saldo del crédito siempre visible** (información fija, sin clic) en el menú de Mi Cuenta y en el panel "Tu pedido" del wizard, con alerta si el pedido supera el disponible. **Entrega:** el cliente solo elige **Mañana (9:00 a 12:00)** o **Tarde (14:00 a 17:00)**, en lugar de Desde/Hasta. **Crédito vigente:** resumen (línea, usado, disponible, plazo), contrato con fecha de firma y descarga. | 4.2, 9.1, 9.2, 9.5, 9.6, 11.4 |
| 24 nov 2026 | 5.1 | **Crédito asistido:** el vendedor prepara los documentos (puede guardar a medias y enviar incompleta) y envía la solicitud al cliente por correo y WhatsApp; la firma, la autorización y el envío final son siempre del cliente desde su dispositivo. Nuevas fases: En preparación y Pendiente de firma. Sin avisos dentro de la tienda. | 8.3, 8.6, 8.7, 8.8, 11.5 |
| 24 nov 2026 | 5.0 | **Panel de vendedores sin aprobaciones:** los cambios se aplican al instante, quedan en el Registro de cambios con su valor anterior, avisan al equipo y otro vendedor puede revertirlos. Todo se agrega y edita en modales. "Agregar empleado" pasa a **"Agregar responsable"** (solo eliminar). El cliente solicita su crédito desde Mi Cuenta o el modal de cuenta. Nueva cuenta en 5 pasos. Se retira "Ver tienda del cliente". | 2.2, 2.4, 8, 10, 11, 13 |
| 18 nov 2026 | Prototipo | **Prototipo navegable** de la tienda (45 pantallas de la v4) y primera versión del **panel de vendedores**, en una sola URL responsive con vista mobile y pestaña DEMO. Ajustes de la tienda: ocupa todo el ancho, nueva tarjeta de producto, franja horaria por hora, modal de recepcionista sin toggle, mapa corregido. Panel simplificado: Empresas solo con sus usuarios, nueva cuenta sin paso de usuarios y aviso por WhatsApp al cliente. | 1, 4, 8, 9, 15 |

### Resumen de los cambios del 18 y 19 de diciembre de 2026 (v5.4 a v5.11), por área

| Área | Qué cambió |
|---|---|
| **Tienda** | Catálogo para elegir: pestañas Papa (7 calibres) y Café (por marca y tipo, por unidad), tarjetas-casilla, hasta 4 por fila; varios calibres y cafés en el mismo pedido; sin cantidad ni unidad; navegación local centrada en web y a la izquierda en mobile; barra "N productos elegidos · Siguiente" fija al pie (9.1). Tres columnas en escritorio: Mi cuenta, productos y la publicidad, que se puede cerrar con X (17.3) |
| **Wizard · Producto** | Lo mínimo: tarjeta por familia con la cantidad de cada línea; solo la papa lleva Arrobas \| Kilos (al lado del título), servicio de planta y garantía; el café va por unidades; sin ayudas, subtotales ni avisos "Falta…" (9.3) |
| **Wizard · "Tu pedido"** | Una fila por calibre o tipo, sin fotos (papa con su cantidad, servicio y garantía; café en unidades); el crédito sigue arriba; bloque de beneficios con franja negra según el pedido; Total con envío. En mobile, el Total va en grande en la barra y el contenido nunca queda tapado (9.2) |
| **Confirmar** | Cuánto ahorra (envío), cuánto gana (regalo) y el total web contra WhatsApp (9.7) |
| **Pedido realizado y Pedidos** | Siempre informan lo ganado por pedir en la web; ahorro acumulado; frase por pedido (9.8, 12) |
| **Registrar e Iniciar sesión** | Card negra fija abajo con la publicidad, con X para cerrarla (6, 7) |
| **Navegación** | Mobile: un solo menú a la derecha del navbar con las secciones de Mi cuenta; sin fila de pestañas. Footer oculto y microfooter tipo banderín (en Mi cuenta de escritorio, al pie del menú lateral, para que los laterales no se muevan) (4.1, 4.2) |
| **Estilo de wireframe** | Sin bordes punteados en la parte comercial, en los botones "+ Agregar" ni en estados vacíos (quedan solo en carga de archivos, firma y "Pendiente de definición"); sin tablas en la comunicación (15, 17.2) |
| **Beneficios web (campaña)** | Envío gratis desde Bs 300 en la web contra Bs 1.000 por otros canales, regalo de papa en el primer pedido, mensaje "Por WhatsApp te sale más caro" dicho según cada pantalla y solo cuando es cierto para ese pedido (17) |
| **Panel de vendedores** | El vendedor ya no hace pedidos por el cliente (8.8); Notificaciones como sección del menú izquierdo, sin campana (8.5); regalo en la ficha y envío/regalo en sus pedidos (8.3); mensaje de bienvenida con el mensaje nuevo (8.7) |
| **DEMO** | Regalo disponible o usado, cobro por otros canales y "Volver a mostrar la publicidad" si se cerró; escenarios 3a2, 3a3 (tienda con varias líneas) y 9a a 9k (beneficios) (1) |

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
17. Beneficios por pedir en la web

---

## 1. Formato de entrega: prototipo navegable

Desde la v5 la referencia ya no son pantallas planas sino un **prototipo navegable en HTML/CSS/JS, sin backend**:

- **Fidelidad:** wireframes de mediana fidelidad, en blanco y negro con Arial. El único color es el logo real de Cooltiva.
- **Navbar:** replica la estructura de staging.cooltiva.market (Inicio · Tienda · Nosotros · Contacto), sin buscador ni carrito.
- **Pestaña DEMO:** pestaña fija a la derecha para cambiar la vista (escritorio o mobile), saltar a cualquier pantalla, cambiar de perfil y reiniciar los datos. También permite **configurar el crédito de la cuenta**: estado (Aprobado, En revisión, Sin crédito) y, si está aprobado, **línea total, usado y plazo**, con el disponible calculado.
- **Mapa de flujos:** `#/mapa` lista todas las pantallas por flujo (1a…9k, con 3a2 y 3a3 para la Tienda con varios calibres y café).
- **DEMO · Beneficios web:** marcar el regalo del primer pedido como disponible o ya usado, y si ya rige el cobro de envío por WhatsApp, llamada o correo (desde enero). Con "Todavía no", la publicidad deja de mencionar el envío por otros canales. Si se cerró la publicidad con su X, el botón **"Volver a mostrar la publicidad"** la recupera para la presentación.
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

### 2.5. Principio "la web conviene más que WhatsApp"
- La meta comercial es que el cliente HORECA **deje de pedir por WhatsApp, llamada o correo** y pida solo por la web, aunque al principio le cueste.
- El **beneficio** (envío gratis desde un monto menor y regalo en el primer pedido) compensa el esfuerzo de aprender la interfaz. En cada iteración con Clarity se mide cuánto **reconoce** (o, en el peor caso, recuerda) la interfaz.
- **El mensaje de fondo es uno: "Por WhatsApp te sale más caro. En la web gastas menos."** No se vende "solo en la web" como exclusividad, sino la diferencia de costo.
- **Se dice según la pantalla** y lo que el cliente mira en ese momento: la promesa en la entrada y la Tienda, lo que falta o lo que ahorra en el wizard, el detalle en Confirmar, lo ganado en Pedido realizado y el acumulado en Pedidos. **Solo se afirma "más caro por WhatsApp" cuando es cierto para ese pedido** (17.2).
- La **firma visual es siempre la misma** (bloque o franja negra) para que se reconozca, y se ve también donde la web cuesta (el wizard), no solo en la entrada (sección 17).
- **Todo pedido web lo hace el cliente desde su cuenta:** el vendedor no hace pedidos por él (8.8).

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
| 9 | Beneficios por pedir en la web (transversal) | Tienda · Panel | Diseñado |

El proceso de compra es un solo recorrido que **se bifurca en el paso Pago**. *Tienda*, *Producto*, *Sucursal* y *Entrega* son comunes.

---

## 4. Cambios globales en la web

### 4.1. Inicio y Navbar
- El Inicio de la web lleva directamente a la **Tienda**.
- La página de inicio original se mantiene como enlace **Inicio** en el Navbar.
- **Sin sesión:** "Iniciar sesión" y "Registrarse". **Con sesión:** el botón "Mi cuenta", que lleva a la Tienda.
- **Dentro de Mi Cuenta no hay botón "Mi cuenta"** (no haría nada y parecería que abre algo). En su lugar, la barra muestra solo el nombre de la empresa con sesión, como texto. El botón reaparece fuera de Mi Cuenta (Inicio, Nosotros, Contacto). En el menú hamburguesa tampoco se muestra dentro de Mi Cuenta.
- **En mobile hay un solo menú, a la derecha del navbar** (v5.5). Con sesión iniciada trae primero las secciones de **Mi cuenta** (Tienda, Pedidos, Sucursales, Recepcionistas, Crédito, Agregar responsable, Configuración), después Inicio, Nosotros y Contacto, y abajo Cerrar sesión. Sin sesión trae las páginas públicas e Iniciar sesión / Registrarse.
- **Footer oculto (v5.6):** el pie de página completo queda en el código pero no se muestra. En su lugar va un **microfooter tipo banderín**, muy chico: "© 2026 Cooltiva · Términos". En **Mi cuenta de escritorio** (v5.10) el banderín va al pie del menú lateral, así la página termina en la grilla y el menú y la publicidad quedan fijos al llegar abajo. El Panel de vendedores se abre con su URL (`#/panel`).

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

- **En escritorio el menú es lateral, del alto de la pantalla, y no se mueve al hacer scroll** (tampoco al llegar al final; v5.10). Al pie lleva Cerrar sesión y el banderín "© 2026 Cooltiva · Términos".
- **En mobile no hay fila de pestañas arriba del contenido:** las secciones viven en el menú de la derecha del navbar (4.1). Eso libera el espacio de arriba para la publicidad fija de la Tienda (17.3).
- **Saldo del crédito siempre visible:** con crédito vigente, debajo de los tabs aparece una tarjeta informativa (no es un botón) con **Disponible Bs X de Bs Y**, una barra de uso y "Usado · Plazo". Se ve en todas las pantallas de Mi Cuenta, y en mobile arriba del contenido. No se repite en el tab Crédito, donde va el detalle completo (11.4). Si la solicitud está en revisión, la tarjeta dice "En revisión"; sin crédito no aparece.

### 4.3. Wizards
- Al abrir un *wizard* desaparecen el Navbar y el Footer.
- Los tabs muestran solo el nombre, sin número. El activo va resaltado, los anteriores en negro y los siguientes en gris.
- La barra Atrás / Siguiente queda **fija abajo**. En mobile, junto con la barra "Tu pedido", y el contenido reserva su alto real: el final de cada paso nunca queda tapado (v5.10).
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
- **Beneficio web:** la pantalla de Registro lleva la **card negra** de la publicidad ("Por WhatsApp te sale más caro. En la web gastas menos.", con el envío y el regalo), **fija abajo** y visible mientras el cliente llena el formulario (17.3). Los pasos del onboarding no la muestran, para no sumar ruido mientras se llenan datos.

---

## 7. Flujo: Iniciar sesión cliente

Toggle Registrar / Iniciar sesión, correo, contraseña y botón **Iniciar sesión**. Al ingresar llega a la **Tienda**.

Lleva la misma **card negra fija abajo**: "Por WhatsApp te sale más caro. En la web gastas menos.", con "**Envío gratis desde Bs 300.** Por WhatsApp, llamada o correo, desde Bs 1.000" y "**+1 kg de papa de regalo** por cada arroba de tu primer pedido" (17.3).

---

## 8. Flujo: Panel de vendedores

**Ruta:** `#/panel`. Es un panel **administrativo**: admite más densidad que la Tienda, pero prioriza la **velocidad** del vendedor.

### 8.1. Acceso y estructura
- **Login:** correo de Cooltiva y contraseña.
- **Navegación:**
  - Escritorio: barra lateral con **Empresas · Notificaciones · Nueva cuenta · Registro de cambios · Equipo**.
  - Mobile: barra inferior con **Empresas · Avisos · Nueva · Registro · Equipo**.
- **Barra superior:** logo, "Panel de vendedores" y el perfil. **Sin campana** (v5.5): las notificaciones son una sección del menú izquierdo, con su contador (8.5).
- Se quitó "Ver tienda del cliente": el panel es independiente de la tienda.
- **El vendedor no hace pedidos por el cliente** (8.8).

### 8.2. Empresas
- Lista **mínima**: cada tarjeta muestra **el nombre de la empresa** y debajo **sus usuarios** (nombre, rol, correo, WhatsApp; el principal marcado como "Principal").
- La marca **"Cambios nuevos"** aparece si otro vendedor editó la cuenta y aún no lo viste.
- Buscador por empresa o usuario.
- Tocar la empresa abre su **ficha**. Tocar un usuario abre la ficha con el **modal de edición de ese usuario**.
- Botón **+ Nueva cuenta**. Si hay un alta a medio crear, aparece "Continuar".

### 8.3. Ficha de empresa (todo editable)
- **Encabezado:** nombre de la empresa y el dato **"Regalo primer pedido web: Disponible"** o **"Usado · pedido #N, fecha"**, para que el vendedor sepa si el cliente todavía lo tiene cuando lo acompaña en su primer pedido.
- **Tabs:**

| Tab | Qué muestra | Acciones del vendedor |
|---|---|---|
| Usuarios | Usuarios de la empresa (rol, correo, WhatsApp) | **+ Agregar usuario**; **Editar** (incluido el contacto principal); **Eliminar** (no el principal) |
| Datos legales | Nombre comercial, forma jurídica, CI o razón social / NIT / matrícula | **Editar** |
| Sucursales | Tarjetas con mapa, dirección y ciudad | **+ Agregar sucursal**; **Editar**; **Eliminar** (con sus recepcionistas) |
| Recepcionistas | Agrupados por sucursal | **+ Agregar recepcionista** (general o "+ Agregar aquí" por sucursal); **Editar**; **Eliminar** |
| Crédito | Estado de la solicitud y documentos cargados | **Cargar documentos**; **Enviar al cliente para firmar**; **Reenviar aviso**; o **Pedir que lo haga él** (8.6) |
| Pedidos | Pedidos de la empresa, hechos por el cliente desde la web, con una línea por calibre o tipo de café, su **envío** ("Envío gratis · pedido web" o "Envío Bs 35") y su **regalo** (kg de papa de tercera) para que logística cargue la yapa | Solo lectura |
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
  - **Notificaciones** (sección del menú izquierdo, v5.5) muestra con un contador cuántos cambios de otros vendedores y de los clientes no viste.
  - Al abrirla se listan primero las **nuevas** (marcadas "Nuevo", con **Revertir**) y debajo las **anteriores** (las últimas 10). Quedan vistas al abrirla. Si no hay nuevas, lo dice: "No tienes notificaciones nuevas".
  - El **Registro de cambios** sigue siendo el historial completo con filtros por empresa y persona.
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
   - Casilla "Enviar el acceso al cliente por correo y WhatsApp", marcada por defecto. Debajo se ve el **mensaje que recibe**: el enlace de acceso y los beneficios con el mismo mensaje de la tienda ("**Por WhatsApp te sale más caro.** Pidiendo en la web, el envío es gratis desde Bs 300 y en tu primer pedido te regalamos 1 kg de papa por cada arroba. Por WhatsApp, llamada o correo, el envío es gratis recién desde Bs 1.000 y sin regalo"). Sin el cobro vigente, solo nombra los beneficios de la web.
   - **Crear cuenta:** la cuenta **queda activa al instante**, se registra y se avisa al equipo.
   - Al crearla, el vendedor llega a la ficha con el aviso "Cuenta creada. Enviamos el acceso a…".
- **Guardar y salir:** el alta queda guardada y se continúa luego desde Empresas.

### 8.8. El vendedor no hace pedidos por el cliente (cambio de la v5.4)
- Se quitaron el botón **Hacer pedido** del encabezado de la ficha y **Hacer pedido para el cliente** del tab Pedidos, junto con el "modo vendedor" que abría la tienda con la cuenta del cliente.
- **Por qué:** los beneficios son solo para el pedido que hace el cliente en la web. Si el vendedor pudiera cargar pedidos, el cliente seguiría pidiendo por WhatsApp y el vendedor se los cargaría con el beneficio.
- **Primer pedido acompañado:** Fabiana o Jorge pueden estar al lado del cliente, pero quien confirma es el cliente desde su cuenta.
- Los pedidos del cliente se ven en el tab Pedidos, en solo lectura (8.3).

### 8.9. Equipo
- Lista de personas de Cooltiva con acceso: nombre, cargo, correo y WhatsApp.
- **+ Agregar vendedor** y **Editar**, en modal. El cambio se aplica y queda en el registro.

---

## 9. Flujo: Proceso de compra

**Secuencia común:** Tienda → Producto → Sucursal → Entrega → Pago → Confirmar → Pedido realizado → Pedidos realizados.
- **Lógica:** todo viene precargado. Si hay una sola sucursal, o un solo recepcionista en la sucursal elegida, quedan elegidos.

### 9.1. Tienda
Patrón de **catálogo para elegir**: en la Tienda el cliente solo marca **qué** quiere (varios calibres y varios cafés en una sola pantalla); la cantidad y la unidad se ponen en el paso Producto (9.3). Así la Tienda queda liviana y las decisiones de cantidad se toman con el precio a la vista.
- **Navegación local:** título **"Tienda"**, sin bajada, las **pestañas Papa | Café** (cada una con un contador de cuántos productos lleva elegidos) y una ayuda corta ("7 calibres, de menor a mayor" o "Por marca y tipo"). En **web va centrada**; en **mobile** el título va **a la izquierda**, las pestañas **a todo el ancho** y la ayuda no se muestra.
- **Cada producto es una tarjeta-casilla:** tocar la tarjeta la marca (borde negro y casilla con ✓) y volver a tocarla la desmarca. No hay cantidad (− n +) ni selector @ | kg en la Tienda.
- **Papa:** las **7 tarjetas de calibre**, de menor a mayor (Papines, Cuarta, Tercera, Segunda, Primera, Chapara, Super). Cada una muestra **solo el nombre** ("Papines", sin "Papa"), el **tamaño en imagen** (círculo a escala) y la medida ("Mínima · 2 a 3 cm"). Sin referencia "Aprox. como…" ni precio (el precio por kg aparece en Producto).
- **Café:** agrupado **por marca** (título de la marca) y dentro, una tarjeta **por tipo** con su descripción corta y el **precio por unidad** (el café se vende por unidades). *Las marcas y tipos del prototipo son de ejemplo* (14).
- **Grilla:** hasta **4 tarjetas por fila** en web (menos si la columna es angosta) y **2 por fila** en mobile.
- **Barra inferior fija al pie de la pantalla** (también en web, en el ancho de la columna central, entre Mi cuenta y la publicidad): "N productos elegidos" y **Siguiente**, deshabilitado hasta elegir al menos uno. El contenido reserva su alto, así el último producto nunca queda tapado.
- **Laterales fijos (escritorio):** el menú de Mi cuenta y la publicidad ocupan el alto de la pantalla y no se mueven al llegar al final del scroll.
- La publicidad **"Por WhatsApp te sale más caro"** va en la **columna derecha**, de alto completo y fija al hacer scroll (escritorio). En mobile y tablet es una **franja fija arriba**, bajo el navbar, porque abajo ya está la barra Siguiente. **Tiene una X para cerrarla**; cerrada, la Tienda usa el ancho libre (17.3).
- **Saldo del crédito visible** en el menú de Mi Cuenta (ver 4.2), para que el cliente sepa cuánto puede comprar antes de elegir sus productos.

### 9.2. Reglas del wizard de compra
- **Tabs:** Producto, Sucursal, Entrega, Pago, Confirmar.
- **"Tu pedido":**
  - Escritorio: panel lateral fijo con el **estado de tu crédito** arriba, **una fila por calibre o tipo de café** (nombre, cantidad —o "Falta la cantidad"—, y en la papa también servicio y garantía; el café en unidades, "20 unid."; precio; **sin foto**), Sucursal / Entrega / Pago ("Por elegir" hasta completarse) y el Total.
  - Mobile: barra fija sobre los botones, **siempre con el estado del crédito**, que abre una hoja inferior con el mismo contenido:
    - Primera línea: "Tu pedido" y "N productos" a la izquierda; a la derecha el **Total en grande** (26 px), porque en mobile es el único lugar donde se ve.
    - Segunda línea (con crédito vigente): "Crédito disponible Bs X · te quedarían Bs Y" y una barra de uso. Se actualiza en vivo al cambiar cantidades, en los 4 pasos.
    - **Si el pedido supera el crédito**, toda la barra se invierte (fondo negro, texto blanco) con "Supera tu crédito por Bs Z", para que el cliente lo vea antes de llegar a Pago.
    - En solicitud en revisión dice "Crédito: solicitud en revisión"; sin crédito no aparece.
  - **Bloque "Tu crédito"** (siempre visible, sin clic; solo con crédito vigente): Línea total, **Disponible** y una barra de uso. Si Pago = Crédito, suma **Después de este pedido**.
  - **Si el total supera el disponible**, el bloque se marca con una alerta: "El total supera tu crédito disponible en Bs X". Con Pago = Crédito, además se pide elegir otro método o reducir el pedido y no se puede continuar. Con otro método de pago solo informa.
  - En solicitud en revisión muestra "Solicitud en revisión"; sin crédito no aparece.
  - No aparece en Confirmar.
  - **Bloque de beneficio (estado):** va pegado al Total, porque el envío cambia ese monto. Arriba, una **franja negra** que dice lo que es verdad para ese pedido: "Por WhatsApp te saldría **Bs X más caro**", o, si no hay diferencia, "Te faltan Bs X para envío gratis" / "Envío gratis incluido" (17.2). Muestra **Envío** (Bs 35 o "Gratis ✓"), una barra hacia los Bs 300 con su ayuda, y **Papa de regalo** ("50 kg gratis", sumando todos los calibres; "Pide papa: +1 kg por arroba" si el pedido es solo café). Se actualiza en vivo al cambiar cantidades (17.3).
  - **Total:** suma el envío cuando corresponde, con la nota "incluye envío". El disponible del crédito se compara contra este total.
  - **Barra mobile:** suma una tercera línea fina: "Web · Por WhatsApp, **Bs 18 más caro** · Faltan Bs 90 para envío gratis". La hoja que abre la barra muestra el mismo bloque del escritorio.
- **Mobile:** el contenido reserva el alto real de "Tu pedido" + Atrás/Siguiente, así el final de cada paso nunca queda tapado.
- **Edición de datos de la cuenta durante la compra:** se hace en el modal de cuenta (11.2).

### 9.3. Tab 1: Producto
En la Tienda se eligieron los productos. Este paso pide **lo mínimo**: la cantidad de cada uno y, solo para la papa, la unidad, el servicio de planta y la garantía.
- **Una tarjeta por familia** (Papa, Café) con su nombre. En **Papa**, al lado del título (también en mobile), **Arrobas | Kilos** (1 @ = 11,5 kg), sin rótulo.
- **Líneas:** cada calibre o tipo con su precio (papa por kg, café por unidad) y la **cantidad (− n +)**, que también se puede escribir. Empieza vacía. El café se pide **por unidades**.
- **Solo la papa** tiene dos bloques, con título y sus opciones, sin textos de ayuda:
  1. **Servicio de planta:** Natural / Lavada, con su recargo y su explicación. Vale para todos los calibres.
  2. **Garantía de reposición:** Con / Sin, con su recargo (porcentaje sobre la base de cada calibre). Con reposición muestra sus beneficios como viñetas.
- **El café no lleva servicio de planta ni garantía.**
- Sin subtotales por familia ni avisos "Falta…": el total está en "Tu pedido" (9.2).
- **Siguiente** exige cantidad en cada línea y, si hay papa, servicio y garantía; si falta, marca la línea ("Escribe la cantidad") o el bloque.
- Para cambiar productos se vuelve a la Tienda con **Atrás**.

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
- **Producto:** una fila por calibre o tipo ("Papa · Cuarta · Lavada · Con reposición — 30 @ · Bs 2.801"; "Café · Marca A · Grano tostado — 20 unid. · Bs 1.400").
- **Antes del total, el bloque de beneficio** (es la pantalla con más datos, así que dice todo): franja "Por WhatsApp te saldría **Bs 96 más caro**"; Subtotal; Envío "Gratis" con "**Ahorras Bs 35**: por WhatsApp se cobra"; Papa de regalo "10 kg · Bs 0" con "**Ganas Bs 61**: por WhatsApp no hay regalo"; y el cierre "En la web pagas **Bs 673** y te llevas 10 kg de papa. Por WhatsApp pagarías **Bs 708**, sin regalo." Sin diferencia con WhatsApp: "Envío gratis incluido" y los umbrales para los próximos pedidos (17.3).
- Solo en la rama Crédito: la tarjeta del contrato (con la firma) y **Descargar contrato**.
- Botón **Confirmar pedido**.

### 9.8. Pedido realizado
Confirmación centrada con el número de pedido, un **bloque negro que siempre informa** y **Ver pedidos realizados**:
- **Con diferencia:** "Pidiendo en la web te ahorraste" **Bs 96** en grande; "Envío gratis · Por WhatsApp lo pagabas — Bs 35" y "10 kg de papa de regalo · Llegan con este pedido — Bs 61"; "Por WhatsApp, este pedido te salía **Bs 96 más caro**".
- **Sin diferencia:** "Tu envío va gratis" (o "Tu próximo envío puede ser gratis") y los umbrales: en la web desde Bs 300, por WhatsApp desde Bs 1.000.
- **En ambos:** "Pidiendo en la web ya llevas **Bs X** ahorrados" cuando hubo pedidos web anteriores con ahorro.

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
- **Arriba de la lista** (si hay ahorro): bloque negro "Por WhatsApp, tus pedidos te habrían costado **Bs X más**. Es lo que llevas ahorrado pidiendo en la web, entre envíos gratis y papa de regalo."
- **Cada tarjeta:** número, fecha y hora, productos (**una línea por calibre o tipo**, con configuración, cantidad —papa en @ o kg, café en unidades— y precio), entrega, sucursal, recepcionista, método de pago y total.
- El pedido recién hecho aparece marcado como "Nuevo".
- **Pedidos pagados con crédito** llevan dentro de su tarjeta el bloque **"Crédito en este pedido"**, con tres tarjetas:
  - **Disponible antes** del pedido.
  - **Este pedido** (el monto descontado).
  - **Disponible después** (lo que sobra del crédito, destacado).
  - Más una barra de uso, la **línea total** y el **vencimiento** (entrega + plazo).
  - Cada pedido conserva los valores del momento en que se hizo, aunque después cambie el crédito. Los pedidos con QR o contraentrega no llevan este bloque porque no usan el crédito.
- **Lo ganado en ese pedido:** "Por WhatsApp, este pedido te salía **Bs 96 más caro**" y el detalle "Envío gratis (Bs 35) y 10 kg de papa de regalo (Bs 61) por pedirlo en la web". Sin diferencia, solo "Envío gratis" o "Envío Bs 35". El ahorro se guarda al confirmar el pedido. Los pedidos anteriores al programa no llevan este bloque.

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
13. **Pedidos solo del cliente:** el vendedor no hace pedidos por el cliente; todo pedido web lo confirma el cliente desde su cuenta.
14. **Beneficios web:** envío gratis desde Bs 300 de subtotal (debajo, Bs 35 que se suman al total y al crédito); regalo de 1 kg de papa de tercera por arroba completa de papa, **sumando todos los calibres**, en el primer pedido web que lleva papa, una vez por empresa (17.1).
15. **Ahorro frente a WhatsApp:** envío (Bs 35 cuando la web lo da gratis y por otro canal se cobraría: subtotal de Bs 300 a Bs 999, con el cobro vigente) + regalo valorizado al precio base de la papa de tercera por kg. Se calcula por pedido y se guarda con el pedido; Pedidos y Pedido realizado suman el acumulado (17.1).
16. **Pedido por líneas:** cada calibre de papa y cada tipo de café elegido en la Tienda es una línea; su cantidad se pone en Producto. **Papa:** en arrobas o kilos; servicio de planta y garantía se eligen una vez y se aplican a todos sus calibres; precio de la línea = kg × (base del calibre + servicio + garantía, porcentaje sobre su base). **Café:** por unidades, sin servicio ni garantía; precio = unidades × precio por unidad.

---

## 14. Puntos pendientes de definición

- **Configuración:** contenido del tab en Mi Cuenta.
- **Evaluación del crédito:**
  - Quién aprueba la solicitud (Cooltiva o la financiera) y cómo fija la línea y el plazo.
  - Qué ve el cliente si su solicitud se rechaza.
- **Firma del contrato en cada pedido con crédito:** hoy el cliente firma el contrato en Pago en cada pedido, además de la firma de la solicitud. Ahora que el contrato vive en su cuenta (firmado y descargable), evaluar si la segunda firma es redundante. No se modificó.
- **Supervisor comercial:** quién ocupa el rol.
- **Correos y WhatsApp:** contenido de los mensajes de acceso, de la invitación de crédito y de los avisos al equipo.
- **Beneficios web (pendientes de la propuesta comercial):**
  - Compensación por entrega fuera de la franja: la propuesta da envío gratis en el siguiente pedido, que casi no vale desde Bs 300. Evaluar un monto a favor. No se diseñó.
  - Zonas de Santa Cruz y sus días de entrega: hoy la Entrega ofrece cualquier día menos domingo.
  - Ofertas de rotación (lotes PEPS) solo en la web: chocan con "mismo precio en web y WhatsApp" y requieren lotes en el catálogo. Fase posterior.
  - Fecha de inicio: el cobro por WhatsApp rige desde enero; antes de esa fecha la publicidad no menciona el envío por otros canales.
  - Costo real de la yapa contra un descuento, con los precios reales.
  - **Valor del regalo en el ahorro:** el prototipo valoriza el kg de regalo al precio base de la papa de tercera (Bs 6,10). Confirmar con comercial si se comunica así o solo en kg.
- **Catálogo de café:** la lista real de **marcas y tipos** con sus precios **por unidad** y qué es una unidad (presentación: bolsa de 1 kg, 500 g…). El prototipo usa Marca A, B y C con tipos y precios de ejemplo.
- **Servicio y garantía por calibre:** hoy se eligen una vez para toda la papa. Confirmar si algún cliente necesita, por ejemplo, un calibre lavado y otro natural en el mismo pedido.
- **Medio de acceso del cliente autogestionado:** el registro pide nombre, apellido, rol y contraseña; Iniciar sesión usa correo.

---

## 15. Comportamiento responsive y patrones mobile

**Principio:** una sola web, responsive. No hay versiones separadas para escritorio y mobile.

**Elementos fijos:**
- Navbar.
- Barra Atrás / Siguiente de los wizards.
- "Tu pedido": lateral en escritorio; barra con hoja inferior en mobile.
- Barra "N productos elegidos · Siguiente" de la Tienda, fija al pie de la pantalla en mobile y en web.
- Menú de Mi Cuenta: lateral en escritorio; dentro del menú de la derecha del navbar en mobile.
- Navegación inferior del panel en mobile.
- Publicidad "Por WhatsApp te sale más caro": card negra fija abajo en Registrar e Iniciar sesión; en la Tienda, columna negra a la derecha en escritorio y franja negra fija arriba en mobile y tablet; tercera línea de la barra "Tu pedido".
- Microfooter tipo banderín al final de las páginas con navbar (el footer completo está oculto); en Mi cuenta de escritorio, al pie del menú lateral.
- La barra "Tu pedido" del wizard muestra el Total en grande y el contenido reserva el alto de las barras fijas.

**Modales:**
- Modal de cuenta: pantalla completa en mobile.
- Modal del panel: hoja inferior en mobile.

**Patrones de uso:**
- **Campos de 16 px** en mobile, para evitar el zoom de iOS.
- **Áreas táctiles de al menos 44 px.**
- Tablas convertidas en tarjetas.
- Sin desbordes horizontales (verificado en 390, 900 y 1.366 px en todas las pantallas del mapa).
- En la Tienda mobile las tarjetas-casilla van de a dos por fila y las pestañas Papa | Café ocupan todo el ancho.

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
| Tienda · selección | Papa o Café, con casilla (un calibre por producto) | Pestañas Papa (7 calibres) y Café (por marca y tipo), con una casilla por calibre o tipo: varios calibres y cafés por pedido. La cantidad se pone en Producto |
| Producto | Cabecera + dos columnas | Lo mínimo: una tarjeta por familia con la cantidad de cada línea; papa con Arrobas \| Kilos, servicio y garantía; café por unidades, sin servicio ni garantía |
| Franja horaria | Input de texto | Solo **Mañana (9 a 12)** o **Tarde (14 a 17)** |
| Saldo del crédito | No se mostraba | Siempre visible en el menú de Mi Cuenta, en el panel "Tu pedido" del wizard y, en mobile, en la barra fija (que se invierte si el pedido lo supera) |
| Navbar en Mi Cuenta | Botón "Mi cuenta" | Sin botón dentro de Mi Cuenta: solo el nombre de la empresa |
| Pedidos | Sin información de crédito | Cada pedido a crédito muestra disponible antes, este pedido y disponible después |
| Crédito vigente | Línea, plazo y disponible | Resumen con usado, pedidos con vencimiento, contrato y descarga |
| Modal · agregar recepcionista | Toggle crear / elegir existente | Siempre crea uno nuevo (el toggle queda solo en Mi Cuenta) |
| Tienda · composición | Contenido acotado | Tres columnas en escritorio (Mi cuenta, catálogo centrado, publicidad negra); franja negra fija arriba en mobile |
| Footer | Footer completo | Oculto (se conserva en el código); microfooter tipo banderín |
| Menú mobile | Hamburguesa a la izquierda y tabs de Mi Cuenta deslizables | Un solo menú a la derecha del navbar, con las secciones de Mi cuenta |
| Notificaciones del panel | — | Sección propia en el menú izquierdo, con contador, nuevas y anteriores |
| Beneficios web | No existían | Publicidad negra "Por WhatsApp te sale más caro" en acceso y tienda; mensaje según la pantalla en wizard, Confirmar, Pedido realizado y Pedidos, con ahorro por pedido y acumulado; envío de Bs 35 bajo Bs 300 (sección 17) |
| Pedido por el vendedor | — | No existe: el vendedor no hace pedidos por el cliente (8.8) |

---

## 17. Beneficios por pedir en la web

**Objetivo:** que el cliente HORECA deje de pedir por WhatsApp, llamada o correo y use la web, aunque al principio le cueste. El beneficio compensa el esfuerzo de aprender la interfaz (2.5). **Fuente:** propuesta interna "Incentivos para pedir por la web" (15 de diciembre de 2026).

### 17.1. Reglas

| Beneficio | Pidiendo en la web | Por WhatsApp, llamada o correo |
|---|---|---|
| Envío gratis | Desde **Bs 300** de subtotal. Debajo, Bs 35 | Desde **Bs 1.000**. Debajo, Bs 35 (desde enero) |
| Regalo en el primer pedido | **1 kg de papa de tercera por cada arroba de papa**, una vez por empresa | No aplica |

- **Pedido web** es el que confirma el cliente desde su cuenta. Como el vendedor no hace pedidos por el cliente (8.8), no hace falta explicarlo en pantalla.
- **Bs 300** se mide sobre el subtotal de productos. Los **Bs 35** se suman al total y, si paga con crédito, descuentan del disponible.
- **Regalo:** se cuentan arrobas completas **sumando todos los calibres de papa** (30 @ de Cuarta + 20 @ de Segunda son 50 @ y llevan 50 kg; 40 kg son 3 @ y llevan 3 kg). Se usa con el primer pedido web que lleva papa: un pedido solo de café no lo consume. El café no tiene premio propio.
- **Ahorro frente a WhatsApp** de un pedido = envío que se cobraría por otro canal (Bs 35 si el subtotal va de Bs 300 a Bs 999 y el cobro ya rige) + kg de regalo × precio base de la papa de tercera. Debajo de Bs 300 ambos canales pagan Bs 35, y desde Bs 1.000 ambos son gratis: ahí el ahorro es solo el regalo.
- Los pedidos anteriores al programa no muestran envío ni regalo.

### 17.2. El mensaje y sus piezas

- **Mensaje de fondo: "Por WhatsApp te sale más caro. En la web gastas menos."** La palabra clave no es "solo en la web" sino la diferencia de costo. Se dice con cifras, sin párrafos ni prohibiciones.
- **Contextual:** cada pantalla lo dice según lo que el cliente mira (17.3). Frases sueltas como "Ahorraste Bs X frente a WhatsApp" sin contexto no se entienden; se reemplazan por frases completas ("Por WhatsApp, este pedido te salía Bs X más caro").
- **Identificador estable** en todas las piezas (`data-clarity="beneficio-web"`) para comparar sus clics en Clarity de una iteración a otra.
- **Firma visual (v5.6): bloque negro con letra blanca**, escrito como una sección de landing: titular y frases cortas con la negrita en la cifra. Sin tablas ni bordes punteados. En el wizard la firma es una franja negra arriba del bloque de beneficios; el fondo negro de **toda** la barra "Tu pedido" sigue significando "supera tu crédito".
- **Cuatro piezas:**

| Pieza | Dónde | Contenido |
|---|---|---|
| Publicidad | Registrar, Iniciar sesión y Tienda | Titular **"Por WhatsApp te sale más caro. En la web gastas menos."** y dos frases: "**Envío gratis desde Bs 300.** Por WhatsApp, llamada o correo, desde Bs 1.000." · "**+1 kg de papa de regalo** por cada arroba de tu primer pedido." En la Tienda de escritorio, además, cifras grandes (**Bs 300** con ~~Bs 1.000~~, **+1 kg**) y un ejemplo por beneficio |
| Estado | Resumen "Tu pedido" del wizard y su hoja en mobile (sin foto de producto) | Franja negra según el pedido: "Por WhatsApp te saldría **Bs X más caro**"; si no hay diferencia, "En la web, envío gratis desde Bs 300" (vacío), "Te faltan Bs X para envío gratis" o "Envío gratis incluido". Debajo: Envío, barra hacia Bs 300 con su ayuda ("Por WhatsApp pagarías Bs 35 de envío" / "Faltan Bs X") y "Papa de regalo: N kg gratis" |
| Línea | Barra "Tu pedido" en mobile | "Web · Por WhatsApp, Bs X más caro · Faltan Bs Y para envío gratis" |
| Ahorro | Confirmar, Pedido realizado y Pedidos | Cuánto ahorra y gana **ese** pedido frente a WhatsApp, dicho según la pantalla (17.3). Pedido realizado y Pedidos suman además **lo ahorrado en total** en pedidos web |

- **Estados:**
  - Regalo disponible o ya usado: si ya se usó, el regalo deja de mencionarse.
  - Subtotal debajo o encima de Bs 300: barra con lo que falta, o "Gratis ✓".
  - Cobro por otros canales vigente o no: antes de enero el envío no se compara (por otro canal también sería gratis). Si además el regalo ya se usó, no hay publicidad.
  - Pedido sin diferencia con WhatsApp (por ejemplo, Bs 1.000 o más con el regalo ya usado): **nunca se dice "más caro por WhatsApp"**, porque para ese pedido no es cierto. Se habla del envío ("Envío gratis incluido") y se recuerdan los umbrales para los próximos pedidos.

### 17.3. Por pantalla

| Pantalla | Dónde va | Qué muestra |
|---|---|---|
| Registrar | **Card negra fija abajo**, que acompaña el scroll mientras llena el formulario (escritorio y mobile), **con X para cerrarla** | Publicidad |
| Iniciar sesión | Igual | Publicidad |
| Onboarding | — | No se muestra |
| Tienda | Escritorio: **tres columnas**: Mi cuenta y crédito a la izquierda, el catálogo centrado y la **columna negra** de la publicidad a la derecha, de alto completo y fija al hacer scroll. Mobile y tablet: **franja negra fija arriba**, bajo el navbar (abajo está la barra Siguiente). **Con X para cerrarla**: cerrada, queda cerrada en toda la web (no es invasiva) | Publicidad con cifras grandes y ejemplos (escritorio) o en dos frases (mobile); sin el regalo si ya se usó |
| Wizard (Producto a Pago) | Resumen "Tu pedido", pegado al Total | Estado. El Total incluye el envío |
| Wizard · barra mobile | Tercera línea de la barra, debajo del Total en grande y del crédito | Línea |
| Wizard · hoja "Tu pedido" (mobile) | Igual que el resumen de escritorio | Estado |
| Confirmar | Antes del Total (la pantalla con más datos) | Franja "Por WhatsApp te saldría **Bs X más caro**"; Subtotal; Envío "Gratis" con "**Ahorras Bs 35**: por WhatsApp se cobra"; Papa de regalo "N kg · Bs 0" con "**Ganas Bs 61**: por WhatsApp no hay regalo"; cierre "En la web pagas **Bs X** y te llevas N kg de papa. Por WhatsApp pagarías **Bs Y**, sin regalo." Sin diferencia: "Envío gratis incluido" y "Tus próximos pedidos: en la web, envío gratis desde Bs 300; por WhatsApp, llamada o correo, recién desde Bs 1.000" |
| Pedido realizado | Debajo del número de pedido, bloque negro, **siempre** | Con diferencia: "Pidiendo en la web te ahorraste" **Bs X** en grande; "Envío gratis · Por WhatsApp lo pagabas" y "N kg de papa de regalo · Llegan con este pedido"; "Por WhatsApp, este pedido te salía **Bs X más caro**". Sin diferencia: "Tu envío va gratis" (o "Tu próximo envío puede ser gratis") con los umbrales. En ambos: "Pidiendo en la web ya llevas **Bs X** ahorrados" si hay pedidos web anteriores con ahorro |
| Pedidos | Arriba de la lista, bloque negro; y dentro de cada tarjeta | Arriba: "Por WhatsApp, tus pedidos te habrían costado **Bs X más**. Es lo que llevas ahorrado pidiendo en la web." En cada tarjeta: "Por WhatsApp, este pedido te salía **Bs X más caro**" y "Envío gratis (Bs 35) y 10 kg de papa de regalo (Bs 61) por pedirlo en la web"; sin diferencia, solo "Envío gratis" o "Envío Bs 35" |
| Crédito, Configuración, Sucursales, Recepcionistas y navbar | — | No se muestra: sin avisos dentro de la tienda |

**El ahorro de un pedido** (17.1), con ejemplos:
- 10 @ de papa (Bs 673) en el primer pedido: Bs 35 de envío + 10 kg de regalo (Bs 61) = **Bs 96**.
- 3 @ de papa (Bs 210) en el primer pedido: los dos canales pagan Bs 35; ahorra el regalo, 3 kg = **Bs 18**, y la barra dice cuánto falta para el envío gratis.
- Solo café por Bs 350: **Bs 35** de envío; el regalo sigue disponible para un pedido con papa.

### 17.4. Panel de vendedores
- **Ficha:** "Regalo primer pedido web: Disponible" o "Usado · pedido #N, fecha" (8.3).
- **Pedidos:** envío y regalo de cada pedido, para que logística cargue la yapa (8.3).
- **Mensaje de bienvenida:** una línea con los beneficios y la diferencia con los otros canales (8.7).
- **Fuera de esta etapa:** configurar montos, perdonar envíos y marcar entregas tardías.

### 17.5. Fuera de la plataforma (recomendación para el equipo comercial)
- El momento en que el cliente siente la diferencia es cuando escribe por WhatsApp para pedir. Ahí el vendedor responde con una frase fija: *"Te lo cargamos con Bs 35 de envío. Si lo pides tú en la web, es gratis desde Bs 300: [enlace]"*.
- Sin ese guion, el cliente sigue escribiendo, alguien le carga el pedido y el incentivo no sirve.
