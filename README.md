# Cooltiva · Prototipo navegable de flujos (Sprint 1)

Wireframes de mediana fidelidad en HTML/CSS/JS, sin backend. Recrea las 45 pantallas de `../pantallas/` según
`../docs/arquitectura_de_informacion_y_user_flows_cooltiva_sprint_1_v4`, en web y mobile, con la interacción real
de cada botón.

## Cómo abrirlo

Hay **una sola URL** (`index.html`) y es 100 % responsive. Sirve las dos plataformas:

- **Tienda del cliente:** `#/acceso`, la web de compra.
- **Panel de vendedores:** `#/panel`, para uso interno de Cooltiva (también desde la pestaña DEMO; el footer está oculto desde la ronda 10).

Para ver cómo se ve en mobile no hay otro link: en la pestaña **DEMO → Vista → Mobile** (o el botón del mapa de flujos)
la misma página se muestra dentro de un teléfono (360 / 390 / 430 px) y mantiene la pantalla en la que estabas.
"Ver en escritorio" vuelve. También funciona abriéndola en un celular real.

- **Mapa de flujos:** `index.html#/mapa` lista los 51 estados del cliente (1a … 7a), los 21 del panel (8a … 8u) y las 11 de beneficios web (9a … 9k).
  Tocar una abre ese estado con sus datos de ejemplo y desde ahí el flujo sigue siendo navegable.

## Panel de vendedores (flujo 8)

Panel interno para que los vendedores creen y administren cuentas de clientes. Ruta: `#/panel`.
El demo entra con un perfil elegible: Fabiana Paz, Jorge Llorenti o un Supervisor comercial.
La especificación completa está en `docs/arquitectura_de_informacion_y_user_flows_cooltiva_sprint_1_v5.md` (sección 8).

- **Empresas:** nombre de la empresa y sus usuarios. Tocar un usuario abre su edición.
- **Ficha:** Usuarios, Datos legales, Sucursales, Recepcionistas, Crédito, Pedidos e Historial.
  **Todo se edita, siempre en modal**; eliminar pide confirmación.
- **Confianza con trazabilidad:** guardar aplica el cambio al instante, queda en el **Registro de cambios** con el valor
  anterior y se avisa al equipo (sección **Notificaciones** del menú izquierdo, con contador y "Nuevo"). Otro vendedor puede **revertirlo**. No hay aprobaciones previas.
- **Crédito:** el vendedor **prepara** la solicitud (carga los documentos en un modal, con "cargado por [vendedor]") y la
  **envía al cliente para firmar** (correo y WhatsApp, sin avisos dentro de la tienda). La firma y la autorización las hace
  siempre el cliente desde su celular o PC. Fases: Sin crédito → En preparación → Pendiente de firma → En revisión → Aprobado.
  También puede solo **pedirle que lo haga él**.
- **Nueva cuenta (5 pasos):** Contacto → Forma jurídica → Sucursales y recepcionistas → Crédito → Revisar y crear.
  Siempre se puede agregar otra sucursal u otro recepcionista (en modal). La cuenta queda activa al crearla.
- **Pedidos:** solo lectura. **El vendedor no hace pedidos por el cliente** (se quitó "Hacer pedido" y el modo vendedor):
  todo pedido web lo confirma el cliente desde su cuenta. Cada pedido muestra su envío y su regalo (yapa).
- **Regalo del primer pedido web:** la ficha muestra si está disponible o ya se usó (pedido y fecha).
- **Equipo:** agregar y editar vendedores en modal.

## Beneficios por pedir en la web (rondas 8 a 10, 18 dic 2026)

Meta: que el cliente HORECA deje WhatsApp, llamada y correo. Mensaje único: **"Por WhatsApp te sale más caro"**
(`C.promoWeb`, `C.bwebBand`, `C.beneficioEstado`, `C.beneficioLinea`, `C.ahorroWeb` en `js/ui.js`; reglas en `C.BENEFICIO`, `js/data.js`):

- Envío gratis desde **Bs 300** de subtotal en la web (debajo, Bs 35 que se suman al total y al crédito);
  por WhatsApp, llamada o correo desde Bs 1.000.
- Primer pedido web: **1 kg de papa de tercera por arroba completa** de papa, una vez por empresa (`empresa.regalo`).
- **Publicidad** (bloque negro, redacción de landing, sin tablas): card fija abajo en Registrar e Iniciar sesión; en la
  Tienda, tercera columna con cifras grandes y ejemplos (escritorio) o franja fija arriba (mobile y tablet).
- **Ahorro frente a WhatsApp** de cada pedido = envío que se cobraría por otro canal + regalo valorizado al precio base de
  la papa de tercera (supuesto). Se ve en el resumen del wizard y su hoja mobile, la barra mobile, Confirmar (lo del otro
  canal tachado), Pedido realizado (en grande) y Pedidos (`pedido.ahorro`).
- Identificador fijo para Clarity: `data-clarity="beneficio-web"`. Firma visual: bloque o franja negra; sin bordes punteados.
- Los pedidos de ejemplo de El Fogón son anteriores al programa: no muestran envío ni regalo y su regalo sigue disponible.

## Ronda 14 (19 dic 2026): barras fijas y Producto mínimo

- Tienda: navegación local centrada en web; en mobile título a la izquierda y pestañas a todo el ancho.
  Barra "N productos elegidos · **Siguiente**" fija al pie también en web (columna central).
- Mi cuenta en escritorio: el banderín va al pie del menú lateral (`.acc-micro`); menú y publicidad no se mueven al final.
- `C.reserveFixed()` (`js/core.js`): el contenido reserva el alto real de las barras fijas (wizard y Tienda).
- Café por unidades (`C.famUnit`, `C.unitLabel`), sin servicio de planta ni garantía; solo la papa los lleva.
- Producto sin ayudas, subtotales ni "Falta…"; Arrobas | Kilos al lado del título Papa. Total grande en la barra mobile.

## Ronda 13 (18 dic 2026): la Tienda solo elige

- La Tienda **solo sirve para elegir qué se quiere**: cada calibre o tipo es una tarjeta-casilla (`A.toggleLine`,
  `C.lineOn`). Sin cantidad, sin @/kg y sin bajada. Papa: nombre, tamaño en imagen y medida ("Mínima · 2 a 3 cm").
  Café: descripción y precio. Hasta 4 por fila en web, 2 en mobile. Título "Tienda" a la izquierda.
- **Cantidad y unidad (Arrobas | Kilos)** pasan al paso Producto del wizard; Siguiente exige cantidad en cada línea.
- **La publicidad tiene X** (`C.actions.cerrarPromo`, `C.S.promoCerrada`): se cierra en toda la web. El DEMO trae
  "Volver a mostrar la publicidad".

## Ronda 12 (18 dic 2026): varios calibres y cafés en un pedido

- **Tienda = catálogo con cantidades** (opción A): pestañas centradas **Papa** (los 7 calibres, de papines a super) y
  **Café** (agrupado por marca y luego tipo). Cada tarjeta trae su contador − / + y el precio por kg; la barra inferior
  suma "N productos · Bs X" y lleva a Comprar. El contenido de la Tienda va centrado (`.tienda-main`, máx. 720 px).
- **Wizard, Producto:** una tarjeta por familia (papa, café) con sus líneas y contador; servicio y garantía se eligen
  **una vez por familia** ("Vale para los N calibres"). "Agregar calibres" vuelve a la Tienda.
- Modelo: `cart.lines` por clave (`papa-Cuarta`, `cafe-a-grano`), `cart.fam`, `cart.unit`; cálculo en `C.lineCalc`,
  `C.cartLines`, `C.cartSubtotal` (`js/views-compra.js`); catálogo en `C.catalogLines()` (`js/data.js`).
  El estado guardado pasó a `cooltiva-proto-v7`.
- Las **marcas y tipos de café son de ejemplo** (`C.CAFE_MARCAS`), pendientes de la lista real.
- Escenarios nuevos en DEMO: 3a2 (varios calibres y café elegidos) y 3a3 (pestaña Café).

## Ronda 11 (18 dic 2026)

- El mensaje se adapta a cada pantalla y solo dice "más caro por WhatsApp" cuando es verdad para ese pedido (`C.bwebBand(ah, env)`).
- Confirmar: ahorras (envío), ganas (regalo) y los dos totales, web contra WhatsApp. Resumen "Tu pedido" sin fotos.
- Pedido realizado siempre informa (con o sin diferencia) y suma lo ahorrado en total (`C.ahorroAcumulado`).
- Pedidos: resumen de lo ahorrado arriba y, en cada tarjeta, "Por WhatsApp, este pedido te salía Bs X más caro".

## Ronda 10 (18 dic 2026)

- Publicidad rehecha como sección de landing en negro (titular + frases con negrita), sin tablas ni punteado.
- Wizard: bloque de beneficios con borde continuo y franja negra con el ahorro; Pedido realizado en bloque negro.
- Footer oculto en toda la web (no eliminado, `hidden`); microfooter tipo banderín. Botones "+ Agregar" sin punteado.

## Ronda 9 (18 dic 2026)

- Mobile: un solo menú a la **derecha** del navbar, con las secciones de Mi cuenta; ya no hay fila de pestañas.
- Producto: sin marcas de check junto a cada paso (parecían casilleros) y beneficios de la garantía como viñetas.
- Panel: **Notificaciones** es una sección del menú izquierdo (nuevas + anteriores, vacío explicado); sin campana arriba.

## Comprador: cambios de la ronda 4

- "Agregar empleado" pasa a **Agregar responsable**; los responsables solo se eliminan (no se editan).
- **Solicitar crédito:** sin crédito, el cliente lo solicita desde Mi Cuenta → Crédito o desde el modal de cuenta:
  6 documentos, firma electrónica (dedo o mouse) y autorización. En el pago, la opción Crédito muestra "Solicitar crédito".

## Pestaña DEMO (fija, a la derecha)

- Vista Escritorio / Mobile, y cambio entre Tienda y Panel.
- Reiniciar el demo (vuelve a los datos de ejemplo de las dos plataformas).
- Ir a cualquier pantalla o al mapa de flujos.
- Entrar o salir de la sesión con la cuenta demo.
- Crédito de la cuenta: **Aprobado / En revisión / Sin crédito**, con línea, usado y plazo.
- Beneficios web: regalo del primer pedido **Disponible / Ya usado**, y si ya rige el cobro de envío por WhatsApp,
  llamada o correo ("Todavía no" oculta la fila del envío).
- Rol del registro (con *Recepcionista*, se marca solo "Yo soy el recepcionista").
- Cargar o vaciar los datos de la cuenta, para ver los estados vacíos.
- Atajo: pedido listo para pagar.

El estado se guarda en el navegador (`localStorage`), así que un recargo no pierde el avance.

## Estilo

Blanco y negro con Arial. El único color es el logo real de Cooltiva. La navbar replica la estructura y las medidas de
staging.cooltiva.market (64 px, sticky), sin lupa ni carrito. Bajo 860 px, un solo menú a la derecha con drawer. Con la sesión iniciada
muestra "Mi cuenta".

## Comportamientos que el PNG no mostraba

- **Fijos:**
  - Navbar.
  - Barra Atrás / Siguiente.
  - "Tu pedido": sticky en escritorio; en mobile es una barra con el total que abre una hoja inferior.
  - Menú de Mi Cuenta: lateral en escritorio, tabs deslizables en mobile.
  - Barra Comprar en mobile.
  - Scroll interno del contrato.
- **Lógica de negocio:**
  - El rol Recepcionista marca "Yo soy el recepcionista".
  - Solo se ofrecen los recepcionistas de la sucursal elegida.
  - Si hay una sola sucursal o un solo recepcionista, queda preelegido.
  - Totales en vivo (1 @ = 11,5 kg).
  - El crédito descuenta del disponible.
  - Sin confirmación final en el onboarding (0 clicks first).
- **Firma:** con mouse en escritorio y "Firmar con el dedo" en mobile; o cargando una imagen.
- **Estados:** validación con mensajes, botones deshabilitados, diálogos de eliminar, éxito y vacíos.

## Micro-añadidos a validar (no están literalmente en el documento)

1. Link **"Borrar firma"** en el recuadro de firma.
2. **Toasts** breves de confirmación ("Cambios guardados", "Cuenta creada"), sin pantallas extra.
3. **Monto** debajo del QR y ayuda **"= 575 kg"** bajo la cantidad.
4. **"+ Crear sucursal" / "+ Agregar recepcionista"** en la compra abren el modal de cuenta con campos vacíos (sección 11.2).
   La sucursal o el recepcionista nuevos quedan elegidos.
5. Dentro del modal, las secciones sin contexto muestran el **listado** con Editar.
6. **Eliminar una sucursal** elimina también sus recepcionistas (el diálogo lo avisa).
7. **"Elegir existente"** asigna a la misma persona a otra sucursal (aparece en ambas).
8. **Registrarse con Google** exige antes rol y términos.
9. Textos de las **3 tarjetas explicativas** del crédito, el contrato de ejemplo y el footer.
10. Tag **"Nuevo"** en el pedido recién creado y "Pedido #N" en *Pedido realizado*.

## Cambios de la ronda 2 (feedback)

- **Tienda:** ocupa todo el ancho del contenido.
- **Configura tu pedido:** cada decisión es un bloque con título, explicación y marca de completado (Tamaño comercial con su
  referencia, Cantidad, Servicio de planta, Garantía). La cabecera muestra "N de 4 elegidos" y el pie, el desglose del precio
  por kg, el subtotal y lo que falta elegir. Las opciones muestran nombre y recargo arriba y la explicación abajo, sin superponerse.
- **Franja de entrega:** el cliente solo elige **Mañana (9:00 a 12:00)** o **Tarde (14:00 a 17:00)**.
- **Saldo del crédito siempre visible:** con crédito vigente, una tarjeta informativa en el menú de Mi Cuenta (arriba del contenido
  en mobile) y un bloque "Tu crédito" arriba del panel "Tu pedido" del wizard (Línea, Disponible y, con pago a crédito, "Después de
  este pedido"), con alerta si el pedido supera el disponible. Mi Cuenta → Crédito y el modal muestran el detalle: línea, usado,
  disponible, plazo y el contrato con descarga. Cada pedido a crédito (Mi Cuenta → Pedidos) trae su bloque "Crédito en este pedido":
  disponible antes, este pedido y disponible después. En mobile la barra "Tu pedido" muestra siempre el crédito y se invierte si el
  pedido lo supera. Dentro de Mi Cuenta la barra superior muestra el nombre de la empresa (sin botón "Mi cuenta").
- **DEMO → Crédito Cooltiva de la cuenta:** estado (Aprobado / En revisión / Sin crédito) y, si está aprobado, línea total, usado y plazo.
- **Modal de cuenta:**
  - "Agregar recepcionista" ya no tiene el toggle Crear nuevo / Elegir existente: se elige la sucursal y se crea uno nuevo.
  - En Empleados se invita y se elimina, pero no se edita.
  - Corregido el mapa de las sucursales, que se desbordaba.

## Pendiente de definición (placeholder, sin inventar contenido)

- Tab **Configuración**.
- Tab **Crédito** sin crédito aprobado o con solicitud en revisión. En ese caso la opción de pago con crédito queda deshabilitada.
- Panel de vendedores (flujo 8).

## Estructura

```
index.html        app (router por hash); sirve tienda y panel, escritorio y mobile
css/base.css      tokens y componentes
css/screens.css   layouts y pantallas de la tienda
css/panel.css     panel de vendedores y marco de teléfono
js/panel.js       panel de vendedores
js/panel-data.js  empresas, equipo y motor de borradores/cambios
js/data.js        catálogo, cuenta semilla, contrato
js/core.js        estado, router, acciones
js/ui.js          componentes
js/layout.js      navbar, footer, Mi Cuenta, wizard
js/views-*.js     flujos 1–7
js/modal.js       modal de cuenta y diálogos
js/demo.js        pestaña DEMO, mapa de flujos y escenarios 1a–7a
```

## Despliegue

- **Producción (Vercel):** https://cooltiva-prototipo.vercel.app
- **Código (GitHub, privado):** https://github.com/stratuxtech/cooltiva-prototipo
- Cada `git push` a `main` se despliega solo en Vercel. Es un sitio estático: no tiene build ni dependencias.
- Para correrlo en local: `python -m http.server 5500` dentro de esta carpeta, o abrir `index.html`.
