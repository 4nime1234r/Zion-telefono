# Zion 🚀

**Versión actual: 2.10.7** · [Descargar el APK](https://github.com/4nime1234r/Zion-telefono/releases/latest)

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
- Notificaciones dentro de la app.
- Perfiles personalizables: avatar, banner, biografía, color, color del texto y estado.
- Actividad de juego: ves a qué están jugando tus amigos y hace cuánto.
- Estados de presencia (en línea, ausente, ocupado, desconectado).
- Mensajes guardados como marcadores personales.

### Apps y Webhooks
- Webhooks atados a un canal fijo para integraciones simples.
- Apps con token propio atado a un rol: cada app crea un bot con identidad real (miembro del servidor, con insignia "BOT", nombre y avatar personalizables), limitado exactamente a los permisos de su rol.

### Seguridad
- Verificación en dos pasos (TOTP), con códigos de recuperación y opción si perdiste el autenticador.
- Ajuste de quién puede enviarte mensajes privados.
- Comentarios y reportes de errores privados: solo los ve el equipo de Zion.

### Apariencia, accesibilidad y atajos
- Temas y fondos; las preferencias se sincronizan con tu cuenta.
- Opciones para lector de pantalla y vista.
- Atajos en la barra de abajo.

### Beta / Desarrollo
- Se activa en Configuración de la app: Temas y Solicitudes de mensajes.

### Equipo de Zion
- Panel de staff con roles y permisos editables, historial que se puede corregir según el rol y comentarios de los usuarios.

### Actualizaciones
- Actualización automática en segundo plano (OTA), con aviso dentro de Zion cuando hay una versión nueva lista para instalar.

### Todavía no disponible en la app móvil
- Cámara y compartir pantalla en los canales de voz.
- Detectar a qué juego estás jugando (solo la app de escritorio).
- Otros idiomas además del español.

## Cómo funciona

Zion combina dos capas:

- **En la nube**: el contenido de las comunidades (mensajes, servidores, roles, canales, archivos) se sincroniza en tiempo real entre todos tus dispositivos apenas se envía o se modifica, sin que tengas que actualizar nada manualmente.
- **En el dispositivo**: la app corre de forma nativa en tu celular, con integración al sistema operativo (notificaciones, selector de fotos, enlaces de invitación directos, actualizaciones en segundo plano). La personalización local solo está disponible a través de los archivos y herramientas oficiales que provee el desarrollador — nunca modificando el código o los binarios por cuenta propia.

> **Plataformas**: Zion para móvil está disponible para Android.

## Versiones

### 2.10.7 (2026-12-03)

- Panel de staff: desde el Historial se pueden corregir sanciones, anuncios y reportes, según el rol.
- Se pueden editar las entradas del historial (quedan marcadas) y el fundador puede borrarlas.
- Seguridad: nadie del staff puede levantar su propia sanción.

### 2.10.6 (2026-12-03)

- Actividad de juego: mirá qué están jugando tus amigos y cuánto tiempo llevan.
- Color del texto del perfil, para que combine con tu banner.
- Tus preferencias se sincronizan entre tus dispositivos.
- Verificación en dos pasos: códigos de recuperación y opción si perdiste tu autenticador.
- Más accesibilidad, atajos y preguntas frecuentes. Se quitaron los subrayados.
- Equipo: historial del panel de staff, comentarios privados, permisos editables por rol y rol nuevo Creativo.
- Términos y Privacidad actualizados.

### 2.10.5 (2026-12-03)

- Beta / Desarrollo: activalo en Configuración de la app para ver Temas y Solicitudes de mensajes.
- Preguntas frecuentes ampliadas.
- Accesibilidad: los botones con icono ahora se anuncian en el lector de pantalla.

### 2.10.4 (2026-12-03)

- Temas: ahora se guardan en tu cuenta y se aplican en teléfono, web y escritorio.
- Actualizaciones: la descarga avisa que está en curso y se comprueba antes de instalar.

### 2.10.3 (2026-12-03)

- Explorar: al buscar o filtrar ves directamente los resultados.
- Explorar: al unirte, la comunidad queda marcada en todas las secciones.
- Temas: se ve cuál está en uso y podés quitarlo para volver a tu apariencia anterior.

### 2.10.2 (2026-12-03)

- Actualizaciones: con la app abierta, ahora te avisa cuando hay una versión nueva.
- Rendimiento: menos consultas cuando la app está en segundo plano.
- Comentarios: son privados, solo los ve el equipo de Zion.

### 2.10.1 (2026-12-03)

- Temas: ahora "Aplicar" funciona con los temas de otras personas.
- Solicitudes de mensaje: quien la envía ve que se la aceptaron sin reabrir el chat.
- Actualizaciones: la app busca siempre el último release.

### 2.10.0 (2026-12-03)

- Temas (Beta): explorá el catálogo de la comunidad, publicá, descargá y aplicá temas, crealos con código, importalos o exportalos y miralos en vista previa.
- Solicitudes de mensaje (Beta): quien no es tu amigo pasa por una solicitud que podés aceptar, rechazar o marcar como spam.
- Seguridad: nuevo ajuste "Mensajes privados".

### 2.9.0 (2026-11-28)

- Comandos: al escribir / en un canal ahora aparecen los comandos de los bots.
- Bots: podés cambiarles nombre, imagen, banner y descripción, transferirlos y generar un token nuevo.
- Mensajes: los bots y webhooks se ven con su etiqueta, nombre e imagen.
- Perfiles: ahora se muestra la imagen del banner.

### 2.8.6 (2026-11-27)

- Mensajes: ahora el icono de Inicio muestra cuántas conversaciones tenés sin leer.
- Notificaciones: la app registra tu teléfono cada vez que la abrís.

### 2.8.5 (2026-11-27)

- Barra inferior: ahora sí quité por completo el efecto al pulsar las pestañas.
- Mensajes: quité el icono de perfil de arriba; Mi perfil ya está en la barra de abajo.

### 2.8.4 (2026-11-27)

- Llamadas: ahora te pregunto antes de unirte.
- Mi perfil: lo puse en la barra de abajo, junto a Inicio, Servidores y Explorar.
- Barra inferior: dejé solo los iconos y quité el efecto al pulsar.
- Notas de versión: arreglé los símbolos que aparecían.

### 2.8.3 (2026-11-27)

- Contraseñas más seguras: ahora pido al menos 16 caracteres con minúsculas, mayúsculas, números y símbolos, y rechazo las que aparecen en filtraciones públicas.
- Cambio de contraseña: lo arreglé; ahora te pide la contraseña actual.
- Beta Tester: preparé la app para que pueda dar acceso anticipado a novedades.

### 2.8.2 (2026-11-20)

- **Webhooks más seguros**: el token de un webhook ahora solo lo ven quienes gestionan el servidor.

### 2.8.1 (2026-11-20)

- **Ajustes del servidor protegidos**: ahora solo ves las opciones y pantallas de ajustes que tu rol permite. Quien no tiene permisos ya no puede abrirlas.

### 2.8.0 (2026-11-20)

- **Canales y categorías**: ahora podés crear, editar y borrar canales y categorías, y configurar sus permisos por rol, desde el celular.
- **Roles**: nueva vista previa de lo que ve y puede hacer cada rol.
- **Explorar**: las tarjetas de las comunidades muestran qué amigos ya están ahí.
- **Panel de staff**: más completo, con tus acciones, la lista de usuarios y los roles nuevos del equipo.
- **Más segura**: tu sesión ahora se guarda cifrada en el teléfono.
- **Ayuda y soporte**: preguntas frecuentes al día con todo lo que tiene Zion.

### 2.7.0 (2026-11-11)

- **Enviar comentarios**: desde tu perfil podés mandarnos ideas, mejoras o errores.
- **Aviso de fallos**: si la app tiene un fallo inesperado, nos avisa sola para que podamos arreglarlo.

### 2.6.1 (2026-11-10)

- **Actualización de seguridad**: se actualizaron componentes internos que tenían vulnerabilidades conocidas.
- **Datos de sesión más protegidos**: se desactivó la copia de seguridad automática de Android, que podía dejar copias de tu sesión fuera de la app.

### 2.6.0 (2026-11-10)

- **Carpetas de servidores**: creá carpetas, colapsalas, cambiales el nombre y el color, y mové tus servidores con "Mover a carpeta" (mantené apretado un servidor).
- **Explorar con más secciones**: comunidades con voz activa, donde están tus amigos, nuevas y prometedoras, recomendadas y verificadas, con las insignias Verificado y Socio.
- **Mensajes directos**: en las cuentas bot, como la oficial de Zion, aparece un aviso en lugar del cuadro para escribir.

### 2.5.3 (2026-11-10)

- **Barra de navegación de Android**: la barra de abajo ya no se ve blanca, usa el color oscuro de la app.
- **Efecto al tocar las pestañas**: ahora queda dentro del botón y no se desborda como un círculo grande.

### 2.5.2 (2026-11-10)

- **Mejoras en la sesión**: la renovación automática se pausa cuando la app pasa a segundo plano y se retoma al abrirla.
- **Cerrar sesión ahora es solo en este dispositivo**: ya no te saca de tus otros dispositivos.

### 2.5.0 (2026-11-10)

- **Los mensajes ahora se leen con formato**: los títulos, las listas, las **negritas** y los enlaces se muestran bien en vez de verse como símbolos sueltos. Los enlaces se pueden tocar para abrirlos.

### 2.4.0 (2026-11-10)

- **Recordatorios en mensajes guardados**: elegí cuándo querés que la app te avise.
- **Búsqueda con filtros**: podés usar `de:`, `en:`, `tiene:` y `durante:` para encontrar mensajes.
- **Más accesibilidad**: alto contraste, enlaces subrayados e indicadores de estado con forma, pensados también para daltonismo.
- **Explorar**: etiquetas de servidor y "Destacado" por día, semana, mes y año.
- **La voz sigue mientras navegás**: una barra flotante te deja volver a la llamada o salir sin cortarla.
- **Banner de perfil**: ahora podés cambiar el de tu perfil, con una imagen o un color.
- **Reordenar canales y categorías** arrastrándolos.

## Licencia

Zion es una app de código propietario: podés usarla tal como se distribuye oficialmente, pero no copiarla, redistribuirla ni modificarla. Ver [LICENSE](./LICENSE) para los términos completos.

Contacto: avisoszion@gmail.com

© 2026 @anime1234rr. Todos los derechos reservados.
