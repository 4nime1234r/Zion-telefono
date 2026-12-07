# Zion 🚀

**Android** · [Descargar el APK](https://github.com/4nime1234r/Zion-telefono/releases/latest)

Zion es la app móvil para comunidades y chat en tiempo real: servidores, canales, voz, foros, roles con permisos granulares y bots propios, todo desde el celular.

## Funcionalidades

### Servidores y estructura
- Servidores con categorías y canales de texto, voz y foro.
- Plantillas de servidor para replicar una estructura ya armada.
- Creación de canales directamente desde una categoría, heredando su configuración.
- Directorio de comunidades públicas con búsqueda y filtros por categoría (Explorar).

### Roles y permisos
- Roles personalizados con color propio y plantillas rápidas (Moderador, Administrador).
- Motor de permisos granular: permisos generales por rol con overrides específicos por canal o categoría, con jerarquía y precedencia estrictas.
- Reordenamiento de la jerarquía de roles.

### Canales de foro
- Publicaciones con título y cuerpo, organizadas en hilos.
- Etiquetas para clasificar publicaciones.
- Fijar, bloquear y eliminar hilos según permisos.

### Mensajería
- Formato enriquecido, fragmentos de código, respuestas, reenvío de mensajes, mensajes fijados y búsqueda.
- Reacciones, menciones y autocompletado de emojis.
- Separadores por día en el chat: Hoy, Ayer o la fecha completa.
- Adjuntos de imagen y video, con visor de imágenes con zoom.
- Emojis y stickers propios por servidor (Expresiones).
- Crear un hilo a partir de un mensaje.
- Notas de voz y comandos slash de los bots.
- Guardar en la galería las imágenes recibidas.

### Voz
- Canales de voz con micrófono, silenciar y ensordecer.

### Miembros y moderación
- Gestión de miembros y roles del servidor.
- Niveles de moderación configurables por servidor y AutoMod: filtro de palabras, modo lento, control de cuentas nuevas y límite anti-raid.
- Registro de auditoría de las acciones realizadas en el servidor.
- Zona de peligro: transferir titularidad o eliminar el servidor.

### Mensajes directos y social
- Conversaciones directas y panel de amigos, con solicitudes de amistad.
- Notificaciones dentro de la app, con acciones para aceptar solicitudes de amistad y unirte a servidores desde una invitación.
- Perfiles personalizables: avatar, banner, biografía, color, color del texto y estado.
- Actividad de juego: ves a qué están jugando tus amigos y hace cuánto.
- Estados de presencia (en línea, ausente, ocupado, desconectado).
- Mensajes guardados como marcadores personales.

### Apps y Webhooks
- Webhooks atados a un canal fijo para integraciones simples.
- Apps con token propio atado a un rol: cada app crea un bot con identidad real (miembro del servidor, con insignia "BOT", nombre y avatar personalizables), limitado exactamente a los permisos de su rol.

### Seguridad
- Verificación en dos pasos (TOTP), con códigos de recuperación y opción si perdiste el autenticador.
- Suspender o eliminar tu propia cuenta desde Ajustes, en la zona de peligro.
- Comentarios y reportes de errores privados: solo los ve el equipo de Zion.

### Apariencia, accesibilidad y atajos
- Temas y fondos; las preferencias se sincronizan con tu cuenta.
- Opciones para lector de pantalla y vista.
- Idioma de la app, con traducciones que propone la comunidad y revisa el equipo de Zion.
- Atajos en la barra de abajo.

### Beta / Desarrollo
- Se activa en Configuración de la app: Temas.

### Equipo de Zion
- Panel de staff con roles y permisos editables, historial que se puede corregir según el rol y comentarios de los usuarios.
- Sección de errores de la app, separada de las ideas y comentarios.

### Actualizaciones
- Aviso dentro de Zion cuando hay una versión nueva; nada se instala sin que lo aceptes.
- Vuelta a una versión estable anterior desde el Perfil, si una actualización te da problemas.

### Todavía no disponible en la app móvil
- Cámara y compartir pantalla en los canales de voz.
- Detectar a qué juego estás jugando (solo la app de escritorio).

## Cómo funciona

Zion combina dos capas:

- **En la nube**: el contenido de las comunidades (mensajes, servidores, roles, canales, archivos) se sincroniza en tiempo real entre todos tus dispositivos apenas se envía o se modifica, sin que tengas que actualizar nada manualmente.
- **En el dispositivo**: la app corre de forma nativa en tu celular, con integración al sistema operativo (notificaciones, selector de fotos, enlaces de invitación directos, actualizaciones en segundo plano). La personalización local solo está disponible a través de los archivos y herramientas oficiales que provee el desarrollador — nunca modificando el código o los binarios por cuenta propia.

> **Plataformas**: Zion para móvil está disponible para Android. En Mac y iOS no hay app: Zion se usa solo a través de la [web](https://zionq.netlify.app).

## Licencia

Zion es una app de código propietario: podés usarla tal como se distribuye oficialmente, pero no copiarla, redistribuirla ni modificarla. Ver [LICENSE](./LICENSE) para los términos completos.

Contacto: avisoszion@gmail.com

© 2026 @anime1234rr. Todos los derechos reservados.
