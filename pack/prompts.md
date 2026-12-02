\# Prompts



\## Prompt 01 · Identidad · Paleta, tipografías, forma y animación



\*\*Tarea:\*\* Configurar en la plantilla la identidad visual de Oral Face: variables de color, fuentes locales Montserrat e Inter, radio de esquinas, borde fino, sombra suave, ancho máximo del contenedor e intensidad de animación.

\*\*Datos:\*\* brief, secciones 3 (Paleta de color), 4 (Tipografías), 5 (Forma) y 6 (Animación).

\*\*Pega estos archivos (versión actual, con su ruta):\*\*

\- `src/styles/global.css`

\- `src/components/ui/Contenedor.astro`

\- `src/datos/sitio.ts`

\*\*Devuélveme completos:\*\*

\- `src/styles/global.css` (REEMPLAZA)

\- `src/components/ui/Contenedor.astro` (REEMPLAZA)

\- `src/datos/sitio.ts` (REEMPLAZA)

\*\*Borrar:\*\* nada

\*\*Terminado cuando:\*\*

\- Los tokens `--color-fondo`, `--color-superficie`, `--color-texto`, `--color-texto-suave`, `--color-borde`, `--color-marca` y `--color-marca-contraste` tienen los valores hex exactos del brief.

\- Se declaran las fuentes Montserrat (600, 700) e Inter (400, 500, 600) apuntando a `pack/fuentes/`, asignadas a `--font-titulos` y `--font-texto`.

\- `Contenedor.astro` usa `max-w-7xl` y la animación en `sitio.ts` se establece en `sutil`.

\- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.

\- `npm run verificar` termina sin errores.



\## Prompt 02 · Marco · Datos del sitio, encabezado, menú y páginas del mapa



\*\*Tarea:\*\* Configurar los datos institucionales de Oral Face en `sitio.ts`, el menú desplegable con cabecera fija, crear las páginas vacías del mapa del sitio con sus títulos de pestaña y limpiar las secciones de ejemplo de Inicio.

\*\*Datos:\*\* brief, secciones 1 (Marca), 7 (Logo y menú), 8 (Mapa del sitio) y 10 (Contacto y pie de página).

\*\*Pega estos archivos (versión actual, con su ruta):\*\*

\- `src/datos/sitio.ts`

\- `src/pages/index.astro`

\*\*Devuélveme completos:\*\*

\- `src/datos/sitio.ts` (REEMPLAZA)

\- `src/pages/index.astro` (REEMPLAZA)

\- `src/pages/servicios.astro` (NUEVO)

\- `src/pages/nosotros.astro` (NUEVO)

\- `src/pages/contacto.astro` (NUEVO)

\*\*Borrar:\*\*

\- `src/components/inicio/Portada.astro`

\- `src/components/inicio/Comprobacion.astro`

\- `src/components/inicio/Pasos.astro`

\*\*Terminado cuando:\*\*

\- `sitio.ts` tiene el nombre "Oral Face", descripción de 153 caracteres, pie institucional, menú con las 4 rutas (`/`, `/servicios`, `/nosotros`, `/contacto`), encabezado `desplegable` y `fijo: true`.

\- Existen las 4 páginas del mapa cargando `<Layout title="...">` con su título exacto de pestaña.

\- Inicio (`index.astro`) queda limpio sin componentes antiguos de ejemplo.

\- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.

\- `npm run verificar` termina sin errores.



\## Prompt 03 · Inicio · Portada



\*\*Tarea:\*\* Crear el componente de Portada para la página de inicio con el título principal H1, texto de presentación, botones de acción e imagen horizontal de sonrisa.

\*\*Datos:\*\* brief, sección 9, Página Inicio, Sección Portada.

\*\*Pega estos archivos (versión actual, con su ruta):\*\*

\- `src/pages/index.astro`

\*\*Devuélveme completos:\*\*

\- `src/components/inicio/Portada.astro` (NUEVO)

\- `src/pages/index.astro` (REEMPLAZA)

\*\*Borrar:\*\* nada

\*\*Disposición:\*\* celular: título, texto breve, botones de acción e imagen apilados verticalmente; computadora: texto y botones principales en bloque a la izquierda con imagen horizontal a la derecha.

\*\*Referencia:\*\* 1a (propuesta de valor principal con botones para agendar y consultar tratamientos).

\*\*Terminado cuando:\*\*

\- Se muestra el H1 "Tu sonrisa, tu mejor expresión." con el texto exacto del brief.

\- Se incluyen los botones "Agendar cita" hacia `/contacto#agendar` y "Ver servicios" hacia `/servicios`.

\- Se importa y renderiza `pack/imagenes/portada-sonrisa.jpg` con `<Image />` sin width ni height fijos.

\- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.

\- `npm run verificar` termina sin errores.



\## Prompt 04 · Inicio · Servicios principales



\*\*Tarea:\*\* Crear la sección de servicios destacados en la página de Inicio organizando los tres bloques de atención (Odontología, Estética dental y Estética facial).

\*\*Datos:\*\* brief, sección 9, Página Inicio, Sección Servicios principales.

\*\*Pega estos archivos (versión actual, con su ruta):\*\*

\- `src/pages/index.astro`

\*\*Devuélveme completos:\*\*

\- `src/components/inicio/ServiciosPrincipales.astro` (NUEVO)

\- `src/pages/index.astro` (REEMPLAZA)

\*\*Borrar:\*\* nada

\*\*Disposición:\*\* celular: tarjetas de servicios apiladas verticalmente; computadora: bloques de servicios organizados horizontalmente en cuadrícula limpia.

\*\*Referencia:\*\* 1b (organiza tratamientos en bloques diferenciados).

\*\*Terminado cuando:\*\*

\- Se muestra el bloque de servicios principales con tarjetas diferenciadas para Odontología, Estética dental y Estética facial.

\- Se utilizan los tokens de superficie, borde y radio de la marca.

\- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.

\- `npm run verificar` termina sin errores.



\## Prompt 05 · Inicio · Por qué elegir Oral Face



\*\*Tarea:\*\* Crear la sección de propuesta de valor institucional "Por qué elegir Oral Face" en la página de inicio.

\*\*Datos:\*\* brief, sección 9, Página Inicio, Sección Por qué elegir Oral Face.

\*\*Pega estos archivos (versión actual, con su ruta):\*\*

\- `src/pages/index.astro`

\*\*Devuélveme completos:\*\*

\- `src/components/inicio/PorQueElegir.astro` (NUEVO)

\- `src/pages/index.astro` (REEMPLAZA)

\*\*Borrar:\*\* nada

\*\*Disposición:\*\* celular: bloque de propuesta de valor en contenedor único vertical; computadora: sección destacada horizontal con información institucional de confianza.

\*\*Referencia:\*\* ninguna

\*\*Terminado cuando:\*\*

\- Se implementa el componente con id `por-que-elegir` y el título "Por qué elegir Oral Face".

\- El diseño respeta los márgenes estándar utilizando el componente `Seccion`.

\- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.

\- `npm run verificar` termina sin errores.



\## Prompt 06 · Inicio · Llamado a reservar valoración



\*\*Tarea:\*\* Crear la sección de llamado a la acción para reservar valoración al final del recorrido de Inicio.

\*\*Datos:\*\* brief, sección 9, Página Inicio, Sección Llamado a reservar valoración.

\*\*Pega estos archivos (versión actual, con su ruta):\*\*

\- `src/pages/index.astro`

\*\*Devuélveme completos:\*\*

\- `src/components/inicio/LlamadoReservar.astro` (NUEVO)

\- `src/pages/index.astro` (REEMPLAZA)

\*\*Borrar:\*\* nada

\*\*Disposición:\*\* celular: bloque de llamada a la acción con botón centrado; computadora: franja horizontal centrada con mensaje y botón de reserva.

\*\*Referencia:\*\* ninguna

\*\*Terminado cuando:\*\*

\- Se muestra el bloque destacado con botón de agendamiento hacia `/contacto#agendar`.

\- Se utiliza el botón con estilo primario de la marca.

\- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.

\- `npm run verificar` termina sin errores.



\## Prompt 07 · Servicios · Encabezado de tratamientos



\*\*Tarea:\*\* Crear la portada y encabezado principal de la página de Servicios con el título H1, texto explicativo e imagen de consulta en consultorio.

\*\*Datos:\*\* brief, sección 9, Página Servicios, Sección Encabezado de tratamientos.

\*\*Pega estos archivos (versión actual, con su ruta):\*\*

\- `src/pages/servicios.astro`

\*\*Devuélveme completos:\*\*

\- `src/components/servicios/EncabezadoTratamientos.astro` (NUEVO)

\- `src/pages/servicios.astro` (REEMPLAZA)

\*\*Borrar:\*\* nada

\*\*Disposición:\*\* celular: título, texto e imagen apilados verticalmente; computadora: texto a la izquierda e imagen ilustrativa a la derecha en proporción equilibrada.

\*\*Referencia:\*\* ninguna

\*\*Terminado cuando:\*\*

\- Se renderiza el H1 único de la página: "Tratamientos para tu sonrisa y tu rostro."

\- Se incluye el texto descriptivo exacto y la imagen `pack/imagenes/servicios-consulta.jpg` mediante `<Image />`.

\- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.

\- `npm run verificar` termina sin errores.



\## Prompt 08 · Servicios · Odontología general y estética dental



\*\*Tarea:\*\* Crear la sección de especialidades dentales agrupando Odontología general, Estética dental y Ortodoncia, con botón de consulta.

\*\*Datos:\*\* brief, sección 9, Página Servicios, Sección Odontología general y estética dental.

\*\*Pega estos archivos (versión actual, con su ruta):\*\*

\- `src/pages/servicios.astro`

\*\*Devuélveme completos:\*\*

\- `src/components/servicios/OdontologiaEstetica.astro` (NUEVO)

\- `src/pages/servicios.astro` (REEMPLAZA)

\*\*Borrar:\*\* nada

\*\*Disposición:\*\* celular: tarjetas de tratamientos apiladas verticalmente; computadora: tarjetas dispuestas en cuadrícula con botón para consultar.

\*\*Referencia:\*\* 2a (presenta especialidades odontológicas y maxilofaciales por separado).

\*\*Terminado cuando:\*\*

\- Se visualizan las tarjetas de servicios odontológicos diferenciados.

\- Cada tarjeta o grupo incluye el botón "Consultar" dirigido a `/contacto#agendar`.

\- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.

\- `npm run verificar` termina sin errores.



\## Prompt 09 · Servicios · Estética facial



\*\*Tarea:\*\* Crear la sección especializada de Estética facial en la página de Servicios con su bloque informativo y botón de consulta.

\*\*Datos:\*\* brief, sección 9, Página Servicios, Sección Estética facial.

\*\*Pega estos archivos (versión actual, con su ruta):\*\*

\- `src/pages/servicios.astro`

\*\*Devuélveme completos:\*\*

\- `src/components/servicios/EsteticaFacial.astro` (NUEVO)

\- `src/pages/servicios.astro` (REEMPLAZA)

\*\*Borrar:\*\* nada

\*\*Disposición:\*\* celular: bloque vertical de tratamientos faciales; computadora: bloque diferenciado de estética facial con información y botón de consulta.

\*\*Referencia:\*\* 2a (presenta especialidades por separado).

\*\*Terminado cuando:\*\*

\- Se presenta el bloque dedicado a los tratamientos faciales de Oral Face.

\- Se incluye el botón "Consultar" hacia `/contacto#agendar`.

\- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.

\- `npm run verificar` termina sin errores.



\## Prompt 10 · Servicios · Información breve por servicio



\*\*Tarea:\*\* Crear el bloque de información sintética por servicio para orientar a los pacientes sobre las valoraciones y cuidados previos.

\*\*Datos:\*\* brief, sección 9, Página Servicios, Sección Información breve por servicio.

\*\*Pega estos archivos (versión actual, con su ruta):\*\*

\- `src/pages/servicios.astro`

\*\*Devuélveme completos:\*\*

\- `src/components/servicios/InformacionServicios.astro` (NUEVO)

\- `src/pages/servicios.astro` (REEMPLAZA)

\*\*Borrar:\*\* nada

\*\*Disposición:\*\* celular: lista o tarjetas breves apiladas en una columna; computadora: distribución horizontal de bloques de información sintética por servicio.

\*\*Referencia:\*\* 1b (organiza información en bloques diferenciados).

\*\*Terminado cuando:\*\*

\- Se estructuran los puntos de información breve en contenedores con fondo de superficie y borde sutil.

\- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.

\- `npm run verificar` termina sin errores.



\## Prompt 11 · Servicios · Llamado a agendar cita



\*\*Tarea:\*\* Crear la sección de cierre de la página de Servicios con el llamado a la acción y el botón para agendar cita.

\*\*Datos:\*\* brief, sección 9, Página Servicios, Sección Llamado a agendar cita.

\*\*Pega estos archivos (versión actual, con su ruta):\*\*

\- `src/pages/servicios.astro`

\*\*Devuélveme completos:\*\*

\- `src/components/servicios/LlamadoAgendar.astro` (NUEVO)

\- `src/pages/servicios.astro` (REEMPLAZA)

\*\*Borrar:\*\* nada

\*\*Disposición:\*\* celular: bloque centrado con botón de acción accesible; computadora: bloque de llamado a la acción centrado con botón principal.

\*\*Referencia:\*\* ninguna

\*\*Terminado cuando:\*\*

\- Se muestra el bloque de llamada con el botón "Agendar cita" enlazando a `/contacto#agendar`.

\- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.

\- `npm run verificar` termina sin errores.



\## Prompt 12 · Nosotros · Portada quiénes somos



\*\*Tarea:\*\* Crear la sección de portada de la página Nosotros con el H1 institucional, texto de presentación de la clínica, botón de contacto y fotografía interior.

\*\*Datos:\*\* brief, sección 9, Página Nosotros, Sección Portada quiénes somos.

\*\*Pega estos archivos (versión actual, con su ruta):\*\*

\- `src/pages/nosotros.astro`

\*\*Devuélveme completos:\*\*

\- `src/components/nosotros/PortadaNosotros.astro` (NUEVO)

\- `src/pages/nosotros.astro` (REEMPLAZA)

\*\*Borrar:\*\* nada

\*\*Disposición:\*\* celular: título, texto breve, botón e imagen apilados verticalmente; computadora: texto y botón a la izquierda con fotografía institucional de la clínica a la derecha.

\*\*Referencia:\*\* ninguna

\*\*Terminado cuando:\*\*

\- Se muestra el H1 "Atención profesional, cercana y personalizada." con el texto exacto.

\- Se incluye el botón "Contactar" dirigido a `/contacto`.

\- Se importa y renderiza `pack/imagenes/clinica-interior.jpg` con `<Image />`.

\- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.

\- `npm run verificar` termina sin errores.



\## Prompt 13 · Nosotros · Enfoque de atención personalizada



\*\*Tarea:\*\* Crear la sección que expone el enfoque de atención cálida y personalizada de la clínica Oral Face.

\*\*Datos:\*\* brief, sección 9, Página Nosotros, Sección Enfoque de atención personalizada.

\*\*Pega estos archivos (versión actual, con su ruta):\*\*

\- `src/pages/nosotros.astro`

\*\*Devuélveme completos:\*\*

\- `src/components/nosotros/EnfoqueAtencion.astro` (NUEVO)

\- `src/pages/nosotros.astro` (REEMPLAZA)

\*\*Borrar:\*\* nada

\*\*Disposición:\*\* celular: bloque de texto explicativo en columna vertical; computadora: contenedor centrado o columnas de atributos de atención.

\*\*Referencia:\*\* 2b (información institucional orientada a confianza).

\*\*Terminado cuando:\*\*

\- Se presenta el bloque conceptual de enfoque de atención con tipografía balanceada.

\- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.

\- `npm run verificar` termina sin errores.



\## Prompt 14 · Nosotros · Equipo profesional



\*\*Tarea:\*\* Crear la sección de equipo profesional con la estructura de tarjetas para los especialistas de Oral Face.

\*\*Datos:\*\* brief, sección 9, Página Nosotros, Sección Equipo profesional.

\*\*Pega estos archivos (versión actual, con su ruta):\*\*

\- `src/pages/nosotros.astro`

\*\*Devuélveme completos:\*\*

\- `src/components/nosotros/EquipoProfesional.astro` (NUEVO)

\- `src/pages/nosotros.astro` (REEMPLAZA)

\*\*Borrar:\*\* nada

\*\*Disposición:\*\* celular: fichas de profesionales apiladas una debajo de otra; computadora: cuadrícula horizontal con tarjetas de integrantes del equipo.

\*\*Referencia:\*\* 1b (organiza equipo en bloques diferenciados).

\*\*Terminado cuando:\*\*

\- Se renderiza la cuadrícula de tarjetas de profesionales lista para recibir los nombres y credenciales finales.

\- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.

\- `npm run verificar` termina sin errores.



\## Prompt 15 · Nosotros · Instalaciones y experiencia



\*\*Tarea:\*\* Crear la sección de instalaciones y experiencia para transmitir el ambiente clínico moderno y de confianza.

\*\*Datos:\*\* brief, sección 9, Página Nosotros, Sección Instalaciones y experiencia.

\*\*Pega estos archivos (versión actual, con su ruta):\*\*

\- `src/pages/nosotros.astro`

\*\*Devuélveme completos:\*\*

\- `src/components/nosotros/InstalacionesExperiencia.astro` (NUEVO)

\- `src/pages/nosotros.astro` (REEMPLAZA)

\*\*Borrar:\*\* nada

\*\*Disposición:\*\* celular: tarjetas o fotos de instalaciones apiladas; computadora: galería en cuadrícula que combina imágenes y detalles de experiencia.

\*\*Referencia:\*\* 2b (presentación del centro y experiencia profesional).

\*\*Terminado cuando:\*\*

\- Se implementa el contenedor con id `instalaciones-experiencia`.

\- Se estructura la cuadrícula respetando las esquinas y sombras de la marca.

\- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.

\- `npm run verificar` termina sin errores.



\## Prompt 16 · Nosotros · Llamado a contactar



\*\*Tarea:\*\* Crear la sección final de llamado a la acción en Nosotros con el botón de contacto.

\*\*Datos:\*\* brief, sección 9, Página Nosotros, Sección Llamado a contactar.

\*\*Pega estos archivos (versión actual, con su ruta):\*\*

\- `src/pages/nosotros.astro`

\*\*Devuélveme completos:\*\*

\- `src/components/nosotros/LlamadoContactar.astro` (NUEVO)

\- `src/pages/nosotros.astro` (REEMPLAZA)

\*\*Borrar:\*\* nada

\*\*Disposición:\*\* celular: bloque inferior centrado con botón de contacto; computadora: franja horizontal con botón principal de contacto.

\*\*Referencia:\*\* ninguna

\*\*Terminado cuando:\*\*

\- Se visualiza el bloque de llamado con el botón "Contactar" enlazando a `/contacto`.

\- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.

\- `npm run verificar` termina sin errores.



\## Prompt 17 · Contacto · Portada agenda tu valoración



\*\*Tarea:\*\* Crear el encabezado principal de la página de Contacto con el H1 y texto de bienvenida a consultas.

\*\*Datos:\*\* brief, sección 9, Página Contacto, Sección Portada agenda tu valoración.

\*\*Pega estos archivos (versión actual, con su ruta):\*\*

\- `src/pages/contacto.astro`

\*\*Devuélveme completos:\*\*

\- `src/components/contacto/PortadaContacto.astro` (NUEVO)

\- `src/pages/contacto.astro` (REEMPLAZA)

\*\*Borrar:\*\* nada

\*\*Disposición:\*\* celular: título y texto introductorio centrados y apilados; computadora: cabecera amplia centrada con texto invitando al contacto.

\*\*Referencia:\*\* 1a (propuesta y acceso directo a citas).

\*\*Terminado cuando:\*\*

\- Se muestra el H1 "Hablemos de tu próxima cita." con el texto exacto del brief.

\- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.

\- `npm run verificar` termina sin errores.



\## Prompt 18 · Contacto · Teléfono y WhatsApp



\*\*Tarea:\*\* Crear la sección con los canales directos de atención (número telefónico/WhatsApp y correo).

\*\*Datos:\*\* brief, sección 9, Página Contacto, Sección Teléfono y WhatsApp.

\*\*Pega estos archivos (versión actual, con su ruta):\*\*

\- `src/pages/contacto.astro`

\*\*Devuélveme completos:\*\*

\- `src/components/contacto/CanalesAtencion.astro` (NUEVO)

\- `src/pages/contacto.astro` (REEMPLAZA)

\*\*Borrar:\*\* nada

\*\*Disposición:\*\* celular: tarjetas de datos de contacto apiladas verticalmente; computadora: tarjetas de vías directas de atención en columnas contiguas.

\*\*Referencia:\*\* 2b (dirección, teléfonos y opciones de contacto).

\*\*Terminado cuando:\*\*

\- Se presenta el teléfono/WhatsApp "099 133 5357" con enlace de llamada o mensaje.

\- Se mantiene la estructura para correo electrónico en cuanto se confirme.

\- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.

\- `npm run verificar` termina sin errores.



\## Prompt 19 · Contacto · Sedes Quito norte y sur



\*\*Tarea:\*\* Crear la sección de sedes físicas en Quito (Quito norte y Quito sur) con sus referencias de ubicación.

\*\*Datos:\*\* brief, sección 9, Página Contacto, Sección Sedes Quito norte y sur.

\*\*Pega estos archivos (versión actual, con su ruta):\*\*

\- `src/pages/contacto.astro`

\*\*Devuélveme completos:\*\*

\- `src/components/contacto/SedesQuito.astro` (NUEVO)

\- `src/pages/contacto.astro` (REEMPLAZA)

\*\*Borrar:\*\* nada

\*\*Disposición:\*\* celular: bloques de sedes apilados en columna; computadora: dos columnas paralelas comparativas (Quito norte y Quito sur).

\*\*Referencia:\*\* 1b (organiza sedes en bloques diferenciados).

\*\*Terminado cuando:\*\*

\- Se presentan las dos sedes: Quito norte (Av. República del Salvador y Portugal) y Quito sur (sector Solanda, calles Benancio Estandoque y Antonio Arellano).

\- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.

\- `npm run verificar` termina sin errores.



\## Prompt 20 · Contacto · Formulario de contacto



\*\*Tarea:\*\* Crear el formulario de contacto interactivo con id `agendar` para recibir consultas y solicitudes de cita de los pacientes.

\*\*Datos:\*\* brief, sección 9, Página Contacto, Sección Formulario de contacto.

\*\*Pega estos archivos (versión actual, con su ruta):\*\*

\- `src/pages/contacto.astro`

\*\*Devuélveme completos:\*\*

\- `src/components/contacto/FormularioContacto.astro` (NUEVO)

\- `src/pages/contacto.astro` (REEMPLAZA)

\*\*Borrar:\*\* nada

\*\*Disposición:\*\* celular: campos de formulario y botón apilados a ancho completo; computadora: formulario estructurado en caja de superficie con campos ordenados y botón de envío destacado.

\*\*Referencia:\*\* 2b (opciones de contacto y agendamiento).

\*\*Terminado cuando:\*\*

\- El contenedor tiene id `agendar` para responder al ancla `/contacto#agendar`.

\- Incluye los 4 campos: Nombre, teléfono, servicio de interés (selector o texto) y mensaje.

\- El botón muestra el texto exacto "Enviar consulta" con tipo submit.

\- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.

\- `npm run verificar` termina sin errores.



\## Prompt 21 · Todas las páginas · Revisión final



\*\*Tarea:\*\* Realizar la auditoría de calidad de todo el sitio web en resoluciones de 360 px, 768 px y 1280 px, verificando textos alternativos (alt), funcionamiento de enlaces internos y botones, contraste y ausencia de errores de compilación.

\*\*Datos:\*\* brief, secciones 8, 9 y 10.

\*\*Pega estos archivos (versión actual, con su ruta):\*\*

\- `src/pages/index.astro`

\- `src/pages/servicios.astro`

\- `src/pages/nosotros.astro`

\- `src/pages/contacto.astro`

\*\*Devuélveme completos:\*\*

\- Archivos corregidos en caso de encontrarse desajustes o errores (REEMPLAZA).

\*\*Borrar:\*\* nada

\*\*Terminado cuando:\*\*

\- Todas las imágenes cuentan con su atributo `alt` descriptivo y no generan scroll horizontal a 360 px.

\- Los enlaces del menú (`/`, `/servicios`, `/nosotros`, `/contacto`) y los botones hacia `/contacto#agendar` navegan correctamente.

\- El contraste y los estilos respetan fielmente el brief de la marca Oral Face.

\- Se ve bien a 360, 768 y 1280 px, sin scroll horizontal.

\- `npm run verificar` termina sin errores.

