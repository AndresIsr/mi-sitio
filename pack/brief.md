\# Brief de la marca



> \*\*Estudiante:\*\* este archivo lo genera la IA (fase 2) a partir de tu plan aprobado. Revísalo antes de usar Cline: todo lo que dice aquí es lo que se va a construir.

> Si algo dice `POR DEFINIR`, decídelo tú y pídele a la IA que lo actualice.

>

> \*\*Agente:\*\* este brief es la única fuente de decisiones de diseño y contenido.

> Si un campo que necesitas dice `POR DEFINIR` o está vacío, \*\*detente y pregunta\*\*: no inventes, no busques en otros archivos, no supongas.

> Copia los textos tal cual están escritos (no los reescribas ni "mejores").



\## 1. Marca



| Campo | Decisión |

| --- | --- |

| Nombre de la marca | Oral Face |

| Tipo | marca real; clínica odontológica y de estética facial. |

| Qué hace, en una frase | Oral Face reúne servicios odontológicos y de estética facial para personas de Quito que buscan cuidar su salud bucal y la armonía de su rostro con atención profesional. |

| Para quién es (público) | jóvenes y adultos de Quito interesados en salud dental, estética de la sonrisa y cuidado facial. |

| Personalidad (3 adjetivos) | profesional, cercana y moderna. |

| Eslogan | Tu sonrisa, tu mejor expresión. |

| Descripción para Google (máx. 155 caracteres) | Oral Face en Quito: atención odontológica y estética facial para cuidar tu sonrisa y realzar tu expresión. Consulta nuestros servicios y agenda tu cita. |



\## 2. Referencias



Qué tomar de cada sitio de referencia (las capturas están en el plan, `pack/plan.pdf`).



| Ref | Sitio | Detalle que tomamos | Dónde se aplica |

| --- | --- | --- | --- |

| 1a | Oral Dent · https://oraldentec.com/ | Presenta una propuesta de valor principal con botones para agendar y consultar tratamientos. | Inicio · Portada |

| 1b | Oral Dent · https://oraldentec.com/ | Organiza tratamientos, equipo y sedes en bloques diferenciados. | Inicio · Servicios principales / Servicios destacados |

| 2a | FacialDent · https://www.facialdent.com/ | Presenta especialidades odontológicas y maxilofaciales por separado. | Servicios · Tratamientos (Odontología general y estética dental, Estética facial) |

| 2b | FacialDent · https://www.facialdent.com/ | Incluye información institucional y opciones de contacto/agendamiento distribuidas en el recorrido. | Nosotros · Bloques institucionales y llamado a contacto; Contacto |



\## 3. Paleta de color



Exactamente estos 7 colores, en hex (`#1a1a1a`). No se agregan otros.

`npm run verificar` exige contraste 4.5:1 o más en: `texto` sobre `fondo` y `superficie`, `texto-suave` sobre `fondo`, `marca-contraste` sobre `marca`.



| Token | Hex | Para qué se usa |

| --- | --- | --- |

| `fondo` | #F6F2ED | Fondo general de páginas |

| `superficie` | #FFFFFF | Tarjetas y formularios |

| `texto` | #293A40 | Títulos y texto prioritario |

| `texto-suave` | #6F7778 | Descripciones y metadatos |

| `borde` | #DED8D0 | Divisores y contornos |

| `marca` | #C8A887 | Acentos, iconos y detalles |

| `marca-contraste` | #293A40 | Texto en botón dorado claro |



## 4. Tipografías

Archivos (`.woff2`, `.woff`, `.ttf` u `.otf`) en `pack/fuentes/`. Solo fuentes con licencia libre.

| Uso | Nombre de la fuente | Archivo(s) en `pack/fuentes/` | Grosores |
| --- | --- | --- | --- |
| Títulos | Montserrat | pack/fuentes/montserrat-600.woff2, pack/fuentes/montserrat-700.woff2 | 600, 700 |
| Texto | Inter | pack/fuentes/inter-400.woff2, pack/fuentes/inter-500.woff2, pack/fuentes/inter-600.woff2 | 400, 500, 600 |



\## 5. Forma



| Decisión | Opciones | Decisión |

| --- | --- | --- |

| Esquinas (`radio`) | `0px` recto · `4px` · `8px` · `16px` · `9999px` píldora | `16px` |

| Grosor de borde | `0px` sin borde · `1px` · `2px` · `3px` | `1px` |

| Sombra | `none` · suave `0 4px 12px rgb(0 0 0 / 0.12)` · dura `4px 4px 0 0 <hex de borde>` | `0 4px 12px rgb(0 0 0 / 0.12)` |

| Ancho máximo del contenido | `max-w-3xl` estrecho · `max-w-5xl` medio · `max-w-7xl` ancho | `max-w-7xl` |



\## 6. Animación



| Decisión | Opciones | Decisión |

| --- | --- | --- |

| Intensidad | `ninguna` · `sutil` · `marcada` | `sutil` |



\## 7. Logo y menú



| Decisión | Opciones | Decisión |

| --- | --- | --- |

| Logo (archivo en `pack/logos/` + texto alternativo) | o "sin logo, solo nombre" | POR DEFINIR |

| Tipo de menú | `barra` (enlaces siempre visibles) · `desplegable` (botón "Menú" en celular y tablet, barra en computadora) · `desplegable-siempre` (botón en todas las pantallas) | `desplegable` |

| Encabezado fijo arriba al bajar | `sí` · `no` | `sí` |



\## 8. Mapa del sitio



Una fila por página. La primera es Inicio.



| Página | Ruta | Archivo | Texto en el menú | Título de la pestaña |

| --- | --- | --- | --- | --- |

| Inicio | `/` | `src/pages/index.astro` | Inicio | Oral Face | Odontología y estética facial en Quito |

| Servicios | `/servicios` | `src/pages/servicios.astro` | Servicios | Servicios | Oral Face |

| Nosotros | `/nosotros` | `src/pages/nosotros.astro` | Nosotros | Nosotros | Oral Face |

| Contacto | `/contacto` | `src/pages/contacto.astro` | Contacto | Contacto y citas | Oral Face |



\## 9. Contenido por página



Una sub-sección por página del mapa, y dentro sus secciones en orden de arriba hacia abajo.

La \*\*disposición\*\* describe el boceto en palabras (el agente no ve imágenes).

La primera sección de Inicio lleva el título principal (`<h1>`); en las demás páginas, la primera sección también lleva el `<h1>` de esa página.



\### Página: Inicio (`/`)



\#### Sección: Portada



\- \*\*id:\*\* portada

\- \*\*Título:\*\* Tu sonrisa, tu mejor expresión.

\- \*\*Texto:\*\* En Oral Face cuidamos tu sonrisa y tu expresión con servicios odontológicos y de estética facial. Conoce las opciones de atención y consulta por una valoración.

\- \*\*Elementos:\*\* ninguno

\- \*\*Imágenes:\*\* `pack/imagenes/portada-sonrisa.jpg` (fotografía horizontal, luminosa y natural de una persona sonriendo)

\- \*\*Botones:\*\* “Agendar cita” → `/contacto#agendar` · “Ver servicios” → `/servicios`

\- \*\*Disposición:\*\* celular: título, texto breve, botones e imagen apilados verticalmente; computadora: texto y botones principales en bloque destacado a la izquierda con imagen horizontal a la derecha.

\- \*\*Referencia aplicada:\*\* 1a



\#### Sección: Servicios principales



\- \*\*id:\*\* servicios-principales

\- \*\*Título:\*\* POR DEFINIR

\- \*\*Texto:\*\* POR DEFINIR

\- \*\*Elementos:\*\*

&#x20; - Odontología: POR DEFINIR (Confirmar cartera oficial antes de publicar)

&#x20; - Estética dental: POR DEFINIR (Confirmar cartera oficial antes de publicar)

&#x20; - Estética facial: POR DEFINIR (Confirmar cartera oficial antes de publicar)

\- \*\*Imágenes:\*\* ninguna

\- \*\*Botones:\*\* ninguno

\- \*\*Disposición:\*\* celular: tarjetas de servicios apiladas verticalmente; computadora: bloques de servicios organizados horizontalmente en cuadrícula limpia.

\- \*\*Referencia aplicada:\*\* 1b



\#### Sección: Por qué elegir Oral Face



\- \*\*id:\*\* por-que-elegir

\- \*\*Título:\*\* Por qué elegir Oral Face

\- \*\*Texto:\*\* POR DEFINIR

\- \*\*Elementos:\*\* POR DEFINIR

\- \*\*Imágenes:\*\* ninguna

\- \*\*Botones:\*\* ninguno

\- \*\*Disposición:\*\* celular: bloque de propuesta de valor en contenedor único vertical; computadora: sección destacada horizontal con información institucional de confianza.

\- \*\*Referencia aplicada:\*\* ninguna



\#### Sección: Llamado a reservar valoración



\- \*\*id:\*\* llamado-reservar

\- \*\*Título:\*\* Llamado a reservar valoración

\- \*\*Texto:\*\* POR DEFINIR

\- \*\*Elementos:\*\* ninguno

\- \*\*Imágenes:\*\* ninguna

\- \*\*Botones:\*\* POR DEFINIR

\- \*\*Disposición:\*\* celular: bloque de llamada a la acción con botón centrado; computadora: franja horizontal centrada con mensaje y botón de reserva.

\- \*\*Referencia aplicada:\*\* ninguna



\### Página: Servicios (`/servicios`)



\#### Sección: Encabezado de tratamientos



\- \*\*id:\*\* encabezado-tratamientos

\- \*\*Título:\*\* Tratamientos para tu sonrisa y tu rostro.

\- \*\*Texto:\*\* Conoce las opciones de atención de Oral Face. Cada tratamiento debe comenzar con una valoración profesional.

\- \*\*Elementos:\*\* ninguno

\- \*\*Imágenes:\*\* `pack/imagenes/servicios-consulta.jpg` (profesional conversando con paciente en consultorio moderno)

\- \*\*Botones:\*\* POR DEFINIR

\- \*\*Disposición:\*\* celular: título, texto e imagen apilados verticalmente; computadora: texto a la izquierda e imagen ilustrativa a la derecha en proporción equilibrada.

\- \*\*Referencia aplicada:\*\* ninguna



\#### Sección: Odontología general y estética dental



\- \*\*id:\*\* odontologia-estetica

\- \*\*Título:\*\* Odontología general y estética dental

\- \*\*Texto:\*\* POR DEFINIR

\- \*\*Elementos:\*\*

&#x20; - Odontología general: POR DEFINIR (confirmar cuáles ofrece la clínica)

&#x20; - Estética dental: POR DEFINIR (confirmar cuáles ofrece la clínica)

&#x20; - Ortodoncia: POR DEFINIR (solo si se confirma)

\- \*\*Imágenes:\*\* ninguna

\- \*\*Botones:\*\* “Consultar” → `/contacto#agendar`

\- \*\*Disposición:\*\* celular: tarjetas de tratamientos apiladas verticalmente; computadora: tarjetas dispuestas en cuadrícula con botón para consultar.

\- \*\*Referencia aplicada:\*\* 2a



\#### Sección: Estética facial



\- \*\*id:\*\* estetica-facial

\- \*\*Título:\*\* Estética facial

\- \*\*Texto:\*\* POR DEFINIR

\- \*\*Elementos:\*\*

&#x20; - Estética facial: POR DEFINIR (confirmar cuáles ofrece la clínica)

\- \*\*Imágenes:\*\* ninguna

\- \*\*Botones:\*\* “Consultar” → `/contacto#agendar`

\- \*\*Disposición:\*\* celular: bloque vertical de tratamientos faciales; computadora: bloque diferenciado de estética facial con información y botón de consulta.

\- \*\*Referencia aplicada:\*\* 2a



\#### Sección: Información breve por servicio



\- \*\*id:\*\* informacion-servicios

\- \*\*Título:\*\* Información breve por servicio

\- \*\*Texto:\*\* POR DEFINIR

\- \*\*Elementos:\*\* POR DEFINIR

\- \*\*Imágenes:\*\* ninguna

\- \*\*Botones:\*\* ninguno

\- \*\*Disposición:\*\* celular: lista o tarjetas breves apiladas en una columna; computadora: distribución horizontal de bloques de información sintética por servicio.

\- \*\*Referencia aplicada:\*\* 1b



\#### Sección: Llamado a agendar cita



\- \*\*id:\*\* llamado-agendar

\- \*\*Título:\*\* POR DEFINIR

\- \*\*Texto:\*\* POR DEFINIR

\- \*\*Elementos:\*\* ninguno

\- \*\*Imágenes:\*\* ninguna

\- \*\*Botones:\*\* Botón Agendar cita → `/contacto#agendar`

\- \*\*Disposición:\*\* celular: bloque centrado con botón de acción accesible; computadora: bloque de llamado a la acción centrado con botón principal.

\- \*\*Referencia aplicada:\*\* ninguna



\### Página: Nosotros (`/nosotros`)



\#### Sección: Portada quiénes somos



\- \*\*id:\*\* portada-quienes-somos

\- \*\*Título:\*\* Atención profesional, cercana y personalizada.

\- \*\*Texto:\*\* En Oral Face queremos que cada paciente conozca sus opciones de atención y pueda resolver sus dudas antes de iniciar un tratamiento.

\- \*\*Elementos:\*\* ninguno

\- \*\*Imágenes:\*\* `pack/imagenes/clinica-interior.jpg` (fotografía real de recepción o consultorio de Oral Face)

\- \*\*Botones:\*\* “Contactar” → `/contacto`

\- \*\*Disposición:\*\* celular: título, texto breve, botón e imagen apilados verticalmente; computadora: texto y botón a la izquierda con fotografía institucional de la clínica a la derecha.

\- \*\*Referencia aplicada:\*\* ninguna



\#### Sección: Enfoque de atención personalizada



\- \*\*id:\*\* enfoque-atencion

\- \*\*Título:\*\* Enfoque de atención personalizada

\- \*\*Texto:\*\* POR DEFINIR

\- \*\*Elementos:\*\* POR DEFINIR

\- \*\*Imágenes:\*\* ninguna

\- \*\*Botones:\*\* ninguno

\- \*\*Disposición:\*\* celular: bloque de texto explicativo en columna vertical; computadora: contenedor centrado o columnas de atributos de atención.

\- \*\*Referencia aplicada:\*\* 2b



\#### Sección: Equipo profesional



\- \*\*id:\*\* equipo-profesional

\- \*\*Título:\*\* Equipo profesional

\- \*\*Texto:\*\* POR DEFINIR

\- \*\*Elementos:\*\*

&#x20; - Equipo profesional: nombres y credenciales por confirmar (POR DEFINIR)

\- \*\*Imágenes:\*\* POR DEFINIR (fotografías reales pendientes)

\- \*\*Botones:\*\* ninguno

\- \*\*Disposición:\*\* celular: fichas de profesionales apiladas una debajo de otra; computadora: cuadrícula horizontal con tarjetas de integrantes del equipo.

\- \*\*Referencia aplicada:\*\* 1b



\#### Sección: Instalaciones y experiencia



\- \*\*id:\*\* instalaciones-experiencia

\- \*\*Título:\*\* Instalaciones / experiencia

\- \*\*Texto:\*\* POR DEFINIR

\- \*\*Elementos:\*\* POR DEFINIR (fotografías reales pendientes)

\- \*\*Imágenes:\*\* POR DEFINIR

\- \*\*Botones:\*\* ninguno

\- \*\*Disposición:\*\* celular: tarjetas o fotos de instalaciones apiladas; computadora: galería en cuadrícula que combina imágenes y detalles de experiencia.

\- \*\*Referencia aplicada:\*\* 2b



\#### Sección: Llamado a contactar



\- \*\*id:\*\* llamado-contactar

\- \*\*Título:\*\* POR DEFINIR

\- \*\*Texto:\*\* POR DEFINIR

\- \*\*Elementos:\*\* ninguno

\- \*\*Imágenes:\*\* ninguna

\- \*\*Botones:\*\* “Contactar” → `/contacto`

\- \*\*Disposición:\*\* celular: bloque inferior centrado con botón de contacto; computadora: franja horizontal con botón principal de contacto.

\- \*\*Referencia aplicada:\*\* ninguna



\### Página: Contacto (`/contacto`)



\#### Sección: Portada agenda tu valoración



\- \*\*id:\*\* portada-contacto

\- \*\*Título:\*\* Hablemos de tu próxima cita.

\- \*\*Texto:\*\* Escríbenos para consultar disponibilidad, resolver tus dudas y conocer las opciones de atención.

\- \*\*Elementos:\*\* ninguno

\- \*\*Imágenes:\*\* ninguna

\- \*\*Botones:\*\* POR DEFINIR

\- \*\*Disposición:\*\* celular: título y texto introductorio centrados y apilados; computadora: cabecera amplia centrada con texto invitando al contacto.

\- \*\*Referencia aplicada:\*\* 1a



\#### Sección: Teléfono y WhatsApp



\- \*\*id:\*\* telefono-whatsapp

\- \*\*Título:\*\* Teléfono y WhatsApp

\- \*\*Texto:\*\* POR DEFINIR

\- \*\*Elementos:\*\*

&#x20; - Teléfono / WhatsApp: 099 133 5357 (aparece en directorios públicos; confirmar con la clínica antes de publicarlo)

&#x20; - Correo electrónico: POR DEFINIR (por confirmar)

\- \*\*Imágenes:\*\* ninguna

\- \*\*Botones:\*\* ninguno

\- \*\*Disposición:\*\* celular: tarjetas de datos de contacto apiladas verticalmente; computadora: tarjetas de vías directas de atención en columnas contiguas.

\- \*\*Referencia aplicada:\*\* 2b



\#### Sección: Sedes Quito norte y sur



\- \*\*id:\*\* sedes-quito

\- \*\*Título:\*\* Sedes Quito norte y sur

\- \*\*Texto:\*\* POR DEFINIR

\- \*\*Elementos:\*\*

&#x20; - Sede Quito norte: Av. República del Salvador y Portugal (confirmar dirección exacta)

&#x20; - Sede Quito sur: sector Solanda, calles Benancio Estandoque y Antonio Arellano (confirmar dirección exacta)

\- \*\*Imágenes:\*\* ninguna

\- \*\*Botones:\*\* ninguno

\- \*\*Disposición:\*\* celular: tarjetas de sedes apiladas en columna; computadora: dos columnas paralelas comparativas (Quito norte y Quito sur).

\- \*\*Referencia aplicada:\*\* 1b



\#### Sección: Formulario de contacto



\- \*\*id:\*\* formulario-contacto

\- \*\*Título:\*\* Formulario de contacto

\- \*\*Texto:\*\* POR DEFINIR

\- \*\*Elementos:\*\*

&#x20; - Campos: Nombre, teléfono, servicio de interés y mensaje.

\- \*\*Imágenes:\*\* ninguna

\- \*\*Botones:\*\* “Enviar consulta” (botón tipo submit)

\- \*\*Disposición:\*\* celular: campos de formulario y botón apilados a ancho completo; computadora: formulario estructurado en caja de superficie con campos ordenados y botón de envío destacado.

\- \*\*Referencia aplicada:\*\* 2b



\## 10. Contacto y pie de página



| Campo | Decisión |

| --- | --- |

| Correo | POR DEFINIR |

| Redes (nombre → enlace) | POR DEFINIR |

| Texto del pie | Oral Face | Odontología y estética facial en Quito. Información y citas: datos oficiales por confirmar. |

