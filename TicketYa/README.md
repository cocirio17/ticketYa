# TicketYa

**Plataforma de venta y gestión de entradas para eventos.** TicketYa reúne en un mismo recorrido el descubrimiento de eventos, la selección de ubicaciones, la gestión de entradas y la posventa. El organizador configura el cupo y consulta el desempeño de cada evento. El equipo de acceso puede consultar una entrada antes de registrar el ingreso.

![Destacados de TicketYa con buscador de eventos](docs/screenshots/05-destacados.jpg)

El comienzo combina eventos destacados con búsqueda por nombre, categoría, ciudad y fecha. La persona puede elegir un evento directamente o acotar la búsqueda desde el mismo lugar.

[Recorrido visual](#recorrido-visual) · [Arquitectura](#arquitectura-y-decisiones-técnicas) · [Arranque local](#arranque-local) · [Alcance de la demostración](#alcance-de-la-demostración)

## Recorrido visual

### Acceso y exploración

![Pantalla de inicio de sesión](docs/screenshots/01-login.jpg)

La sesión se valida en el backend. Cuando el acceso parte de una página protegida, el parámetro de retorno permite retomar esa pantalla tras autenticarse.

![Formulario de creación de cuenta](docs/screenshots/02-registro.jpg)

El registro conserva el contexto de navegación y valida los campos antes de enviar el formulario. La captura muestra el formulario vacío.

![Página completa de inicio](docs/screenshots/04-home.jpg)

La portada autenticada muestra destacados, el espacio de recomendaciones, el catálogo paginado y los accesos por categoría en una sola página.

![Catálogo de próximos eventos](docs/screenshots/06-catalogo.jpg)

Las tarjetas permiten comparar fecha, lugar y precio inicial. Las acciones distinguen entre eventos con compra disponible y eventos que admiten consulta de detalle.

![Categorías del catálogo](docs/screenshots/07-categorias.jpg)

Los accesos por categoría ofrecen una segunda forma de descubrir eventos sin tener que conocer su nombre de antemano.

### Selección, compra y cuenta

![Detalle del evento La casa de las mareas](docs/screenshots/08-detalle-evento.jpg)

La ficha reúne fecha, ubicación y condiciones de acceso con el selector de entradas. El cupo y el precio se consultan en el backend.

![Selección de cantidad en un sector de acceso general](docs/screenshots/09-seleccion-y-cupo.jpg)

En un sector sin ubicación asignada, la persona elige la cantidad y ve el total estimado antes de pasar al resumen.

![Mapa de platea numerada con asientos disponibles, vendidos y seleccionados](docs/screenshots/23-mapa-de-asientos.jpg)

La platea diferencia los estados con color y etiquetas. Cada asiento conserva su fila y número, y los asientos vendidos quedan fuera de la selección.

![Resumen de dos asientos de platea](docs/screenshots/24-resumen-platea.jpg)

El resumen permite comprobar las ubicaciones y el importe antes de reservar. También ofrece guardar la selección en el carrito para retomarla.

![Modal de revisión con opción de entrar a la fila virtual](docs/screenshots/10-resumen-y-fila-virtual.jpg)

En eventos de alta demanda, el resumen muestra el paso de fila virtual. El botón de reserva queda deshabilitado hasta que el flujo autorice avanzar.

![Área de cuenta con entradas y filtros por estado](docs/screenshots/11-mis-entradas.jpg)

Las entradas se pueden filtrar por fecha y estado. Al abrir una entrada elegible, la interfaz verifica su estado y representa el QR que entrega el servidor.

![Historial de compras y devoluciones](docs/screenshots/12-historial-de-compras.jpg)

La cuenta reúne el historial y el seguimiento de devoluciones. La demo muestra estados persistidos de compras simuladas.

![Preferencias y artistas favoritos](docs/screenshots/13-preferencias.jpg)

El usuario puede indicar tipos de evento, ciudad y artistas de interés. El servicio de recomendaciones combina señales del perfil y del historial disponible.

![Bandeja de notificaciones del perfil](docs/screenshots/26-notificaciones.jpg)

La bandeja centraliza avisos del usuario y permite filtrarlos, con independencia de que haya correo SMTP configurado en el entorno.

![Ayuda para compra, acceso y devoluciones](docs/screenshots/03-ayuda-y-devoluciones.jpg)

La ayuda aclara cuándo se confirma el cupo y desde dónde se consulta una compra o se solicita una devolución. Los enlaces llevan a la sección correspondiente de la cuenta.

### Organización y administración

![Panel de organización con eventos y métricas generales](docs/screenshots/14-panel-organizador.jpg)

El organizador distingue borradores, publicaciones y otros estados operativos desde un listado que enlaza a las acciones disponibles para cada evento.

![Editor de un evento en borrador](docs/screenshots/15-configuracion-evento.jpg)

El formulario reúne horarios, lugar, artistas, descripción y la opción de habilitar fila virtual para alta demanda.

![Configuración de sectores, asientos e inventario](docs/screenshots/16-configuracion-inventario.jpg)

La operación distingue la distribución física del lugar del stock de cada evento. Un sector numerado exige que su capacidad coincida con los asientos configurados.

![Formularios de lugares y artistas](docs/screenshots/27-gestion-lugares-y-artistas.jpg)

Los catálogos de recintos y artistas se administran desde el panel y pueden reutilizarse al configurar eventos.

![Reporte de ventas, devoluciones y ocupación por sector](docs/screenshots/17-reporte-evento.jpg)

El reporte consulta las cifras de un evento y las desglosa por sector. La captura corresponde a datos de demostración.

![Panel de solicitudes de devolución](docs/screenshots/18-admin-devoluciones.jpg)

Administración reúne las solicitudes pendientes y su detalle para revisión. En esta sesión la cola estaba vacía.

![Listado administrativo de eventos publicados](docs/screenshots/19-admin-eventos.jpg)

La vista administrativa permite consultar el estado de los eventos en un listado paginado.

![Directorio administrativo filtrado al usuario de prueba](docs/screenshots/20-admin-usuarios-y-roles.jpg)

El directorio permite buscar por nombre o ID y consultar el rol de la cuenta. La captura se limita al perfil de demostración.

![Control de acceso por código de entrada](docs/screenshots/25-control-de-acceso.jpg)

El operador puede consultar un código pegado o leído por un escáner configurado como teclado. La consulta y el registro de ingreso son pasos separados.

### Experiencia móvil

![Vista móvil del inicio con eventos destacados](docs/screenshots/21-mobile-inicio.jpg)

Los destacados conservan jerarquía y llevan al buscador en una sola columna.

![Vista móvil del mapa de asientos y resumen fijo de selección](docs/screenshots/22-mobile-mapa-de-asientos.jpg)

La grilla permite desplazarse horizontalmente cuando la fila excede el ancho disponible. La acción de revisión sigue a mano durante la selección.

## Arquitectura y decisiones técnicas

```mermaid
flowchart LR
  UI["Astro + TypeScript · Nginx"] --> GW["API Gateway · Spring Cloud Gateway MVC"]
  GW --> U["Usuarios y roles"]
  GW --> E["Eventos, lugares y fila"]
  GW --> I["Sectores, asientos e inventario"]
  GW --> C["Compras, entradas y devoluciones"]
  GW --> N["Notificaciones y reportes"]
  U --> Mongo["MongoDB"]
  E --> Redis["Redis"]
  E --> SQL["MySQL · esquemas por servicio"]
  I --> SQL
  C --> SQL
  N --> SQL
```

- **Frontend y enrutamiento.** Astro genera páginas estáticas. TypeScript maneja la sesión, la selección y los estados de compra. En Compose, Nginx sirve los archivos y reenvía `/gateway` hacia Spring Cloud Gateway MVC.
- **Backend.** Java 21, Spring Boot y Maven. Los límites de servicio siguen las áreas de negocio. Los controladores exponen contratos HTTP, los servicios concentran reglas y los repositorios manejan persistencia. Hay llamadas HTTP internas con OpenFeign y clientes Spring.
- **Seguridad.** Spring Security valida JWT firmados con HS256. El gateway descarta encabezados de identidad entrantes y reconstruye la identidad a partir del token validado. Usuarios usa BCrypt para las contraseñas. Las vistas y los servicios aplican permisos y propiedad del recurso según el flujo.
- **Concurrencia.** Los repositorios usan bloqueo pesimista en operaciones críticas de inventario, compras y devoluciones. Restricciones únicas protegen invariantes como la posición de un asiento por sector. Una tarea programada procesa vencimientos de reservas. La fila virtual usa scripts atómicos en Redis para administrar turnos y autorizaciones.
- **Reintentos.** El frontend conserva la clave de idempotencia del intento de compra para consultar o retomar el flujo tras una interrupción. El backend usa esa clave para reconocer solicitudes repetidas.
- **Persistencia e integraciones.** MongoDB persiste usuarios y roles. MySQL guarda eventos, inventario, compras y notificaciones en esquemas separados. Redis sostiene la coordinación de la fila virtual. Notificaciones contempla configuración SMTP. Docker Compose define redes, volúmenes y comprobaciones de salud.

## Arranque local

Con Docker Desktop iniciado, ejecutá en PowerShell desde la carpeta que contiene [docker-compose.yml](docker-compose.yml):

```powershell
if (-not (Test-Path .env)) {
    Copy-Item .env.example .env
}
notepad .env
```

Definí `JWT_SECRET` con al menos 32 bytes y `ADMIN_SEED_PASSWORD` con una contraseña local. Para usar claves propias de MySQL, configurá `MYSQL_ROOT_PASSWORD` y `DB_PASSWORD` antes de inicializar los volúmenes. Conservá `FRONTEND_PORT=8081` para usar la URL de la demo.

```powershell
docker compose config --quiet
docker compose up -d --build
docker compose ps
curl.exe --fail http://localhost:8081/gateway/actuator/health
```

Abrí [TicketYa local](http://localhost:8081/). Para ver contratos, reglas y detalles de operación, consultá la [documentación técnica del sistema](DOCUMENTACION-TICKETYA.md).

## Alcance de la demostración

Las capturas son del entorno local, tomadas con viewport de escritorio **1920 × 1080** y móvil **390 × 844**. La portada de escritorio incluye el desplazamiento completo de la página. Se ocultó el correo de la cuenta de prueba en las capturas de perfil.

Login, registro y ayuda están disponibles antes de entrar. El intento de visita anónima a la portada redirigió al login. La cuenta estándar del ejemplo no autenticó en esta instancia, por lo que se recorrieron las vistas compartidas de compra y cuenta con el administrador de prueba y se identificaron sus permisos en las capturas. Se revisaron los formularios y la selección, sin confirmar reservas, compras, cambios administrativos ni ingresos.

Esta versión sirve como demo funcional del recorrido y de las reglas de negocio. Los pagos y reintegros son simulados. Para operar ventas reales falta integrar un proveedor de pagos y validar el entorno de producción, incluida la gestión de secretos, respaldos y monitoreo.
