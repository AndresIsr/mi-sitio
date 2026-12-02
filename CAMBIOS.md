# Registro de cambios

## 2026-11-11 · Sitio completo y accesible

- Archivos: `src/pages/`, `src/components/inicio/`, `src/components/servicios/`, `src/components/nosotros/`, `src/components/contacto/`, `src/styles/global.css`, `CAMBIOS.md`
- Qué cambió: se completaron las cuatro páginas con secciones como componentes, imágenes locales, navegación accesible, formularios etiquetados, foco visible y diseños adaptables.
- Contacto: el formulario prepara la consulta y abre WhatsApp; no envía datos hasta que el visitante confirma el envío en WhatsApp.
- Contraste: `--color-texto-suave` usa `#293A40`, elegido para que el texto pequeño cumpla el contraste AA sobre el fondo de la marca.
- Contenido consultado: publicaciones públicas asociadas a Oral Face; no se agregaron promociones temporales ni credenciales personales.

## 2026-10-28 · Inicio completo

- Archivos: `src/pages/index.astro`, `src/components/inicio/`, `src/styles/global.css`, `pack/imagenes/`, `CAMBIOS.md`
- Qué cambió: se construyeron Portada, Opciones de atención, Por qué elegir Oral Face y el llamado a agendar como componentes separados. Se conectaron las fuentes locales que ya estaban en `pack/fuentes/` y se corrigió el nombre del archivo de la foto institucional.
- Contenido: se usaron los textos y categorías confirmados por el brief. La cartera de tratamientos sigue pendiente de confirmación, así que no se publican procedimientos específicos.

## 2026-10-28 · Prompt 02 · Marco

- Archivos: `src/datos/sitio.ts`, `src/pages/`, `src/components/inicio/`
- Qué cambió: datos de Oral Face, menú de cuatro rutas, encabezado fijo y páginas del mapa con sus títulos de pestaña. Inicio quedó preparado para sus secciones y se retiraron los componentes de plantilla indicados.

## 2026-10-28 · Prompt 01 · Identidad

- Archivos: `src/styles/global.css`, `src/components/ui/Contenedor.astro`, `src/datos/sitio.ts`
- Qué cambió: tokens de color, tipografías locales Montserrat e Inter, radio, borde, sombra, ancho máximo y animación `sutil` según el brief.

## Inicio · Plantilla v3 sin estilo

- Archivos: todos
- Qué cambió: punto de partida. Diseño en grises a la espera del brief.
