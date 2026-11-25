# Informe Práctica 1 (RA3) — Administración de WordPress: WP-CLI, Usuarios y Módulos

**Alumno:** Sergio Sala Gómez  
**Módulo:** Implantación de Aplicaciones Web (IAW) — 2º ASIX  
**Repositorio:** `https://github.com/XxSergio06xX/proyecto-wordpress-stack` (Rama: `ra3-admin`)  

---

## 1. Gestión mediante WP-CLI y Administración de Usuarios
Se ha utilizado el wrapper `./wp` conectado al contenedor Docker de WordPress para administrar la instancia desde línea de comandos sin depender exclusivamente de la interfaz gráfica:
* **Gestión de usuarios y perfiles:** Creación y asignación de roles diferenciados (como el perfil de pruebas `alumna.fct`), aplicando el principio de mínimo privilegio para separar las tareas de administración del sistema de las de edición de contenido.
* **Automatización de contenidos:** Creación de páginas base mediante comandos (`./wp post create --post_type=page...`).

---

## 2. Integración de Módulos Funcionales (Requisitos R1, R2 y R3)

### R1 — Formulario de contacto con almacenamiento en base de datos
* **Plugins utilizados:** `contact-form-7` y `flamingo` (instalados y activados vía WP-CLI).
* **Configuración:** 
  * Se ha editado el formulario añadiendo un campo desplegable personalizado (`[select ciclo "ASIR" "DAW" "SMR"]`).
  * En la pestaña de **Ajustes adicionales** se ha añadido la directiva `skip_mail: on` para evitar errores de envío SMTP al carecer el contenedor de servidor de correo saliente, delegando el almacenamiento de los envíos directamente en la base de datos mediante **Flamingo**.
* **Verificación:** Publicación del bloque en la página **Contacto** y comprobación del registro en **Flamingo → Mensajes entrantes**.

### R2 — Cumplimiento RGPD y Aviso de Cookies
* **Plugin utilizado:** `complianz-gdpr` (Complianz | GDPR/CCPA Cookie Consent), instalado desde el repositorio oficial de plugins del panel web.
* **Configuración:** 
  * Creación de la página **Política de cookies** y enlace dentro del asistente de configuración para la región **Unión Europea (RGPD)** en idioma español.
  * Configuración del banner de consentimiento con los botones **Aceptar** y **Rechazar** con el mismo peso visual.
* **Verificación:** Prueba de navegación en ventana privada limpiando caché y cookies, comprobando que el banner salta al acceder por primera vez y desaparece tras registrar el consentimiento.

### R3 — Auditoría y Registro de Actividad
* **Plugin utilizado:** `simple-history` (`./wp plugin install simple-history --activate`).
* **Verificación:** Se ha realizado una prueba de acceso fallido con el usuario `alumna.fct` seguida de un inicio de sesión válido, verificando en **Escritorio → Historial** que el sistema registra tanto los intentos fallidos de autenticación como los cambios realizados en plugins y contenidos.

---

## 3. Limpieza de Plugins Inactivos y Control de Versiones
* **Endurecimiento (*Hardening*):** Se han desactivado y eliminado completamente los plugins preinstalados sin uso (`akismet` y `hello`) mediante `./wp plugin delete akismet hello` para reducir la superficie de exposición ante posibles vulnerabilidades.
* **Control de versiones en Git:** Se ha configurado `.gitignore` para excluir datos sensibles (`.env`) y volúmenes persistentes (`wp-content/`, `mysql/`, `db_data/`), subiendo únicamente la infraestructura como código (`docker-compose.yml`), el script `./wp` y la documentación a la rama `ra3-admin`.

---

## 4. Copias de Seguridad Automatizadas y Restauración (Práctica 2)

- **Estrategia de respaldo:** Implementación de `scripts/backup.sh` y `scripts/restore.sh` para volcar MariaDB (`mariadb-dump --single-transaction`) y empaquetar `wp-content` desde el contenedor `wordpress`, con rotación automática de 7 copias y verificación con `gzip -t`.
- **Automatización:** Tarea programada en `cron` (`30 13 * * 2,3`) ejecutando `./scripts/backup.sh` hacia `backups/backup.log`.
- **Prueba de restauración:** Se creó la copia `20261117-181137`, se eliminaron la entrada `ID 106` (*"Jope macho"*) y el plugin `flamingo`, y tras ejecutar `./scripts/restore.sh 20261117-181137` confirmando con `SI`, se verificó mediante `./wp post list` y `./wp plugin list` la recuperación completa de datos y plugins.

# Informe RA3 · Administración de gestores de contenidos (WordPress)

**Módulo:** Implantación de Aplicaciones Web (0376) — 2.º ASIR  
**Autor:** Sergio Sala Gómez  
**Entorno:** Stack Docker Compose (`wordpress` + `db` + `wpcli`) en Ubuntu  

---

## 1. Arquitectura de temas de bloques y jerarquía de plantillas

Los temas modernos de WordPress (Full Site Editing, como `Twenty Twenty-Five`) sustituyen los archivos PHP clásicos por plantillas declarativas en formato HTML estructuradas mediante comentarios de bloques (`<!-- wp:... -->`) y configuración global centralizada en `theme.json`:

* **Tema:** Diseño completo del sitio (`Twenty Twenty-Five` / `iaw-hijo`).
* **Plantilla:** Estructura de presentación para un tipo de contenido concreto (`single.html`, `page.html`, `archive.html`, `404.html`).
* **Parte de plantilla:** Fragmento reutilizable transversal a varias plantillas (`header`, `footer`).
* **Patrón:** Composición predefinida de bloques insertable y editable en cualquier página o plantilla.
* **Estilos:** Paleta de colores, tipografías y espaciados globales definidos en `theme.json`.

---

## 2. Creación y activación del tema hijo (`iaw-hijo`)

Para personalizar el diseño sin comprometer la capacidad de actualizar el tema oficial, se generó un tema hijo mediante WP-CLI heredando de `twentytwentyfive`:

```bash
./wp scaffold child-theme iaw-hijo --parent_theme=twentytwentyfive --theme_name="IAW Hijo" --activate
```

Se incorporó el fichero `temas/iaw-hijo/theme.json` al repositorio y se desplegó en el contenedor para sobreescribir únicamente la paleta de colores (fondo `#F4F7FA`, texto y encabezados `#21295C`, enlaces `#065A82` y `:hover` `#1C7293`):

```json
{
  "$schema": "[https://schemas.wp.org/trunk/theme.json](https://schemas.wp.org/trunk/theme.json)",
  "version": 3,
  "styles": {
    "color": {
      "background": "#F4F7FA",
      "text": "#21295C"
    },
    "elements": {
      "link": {
        "color": { "text": "#065A82" },
        ":hover": { "color": { "text": "#1C7293" } }
      },
      "heading": {
        "color": { "text": "#21295C" }
      }
    }
  }
}
```

---

## 3. Edición de plantillas y partes de plantilla

Desde el **Editor del Sitio** (*Apariencia → Editor*):
1. **Plantilla `Entradas individuales` (`single`):** Se añadieron debajo del título los bloques **Autor de la entrada** y **Categorías**, aplicando el cambio únicamente a las publicaciones del blog.
2. **Parte de plantilla `Pie` (`footer`):** Se sustituyó el texto original por `Ciclo ASIR · Implantación de Aplicaciones Web - 2026`, propagándose de forma automática a todas las vistas del sitio que comparten dicho pie.

---

## 4. Creación de plantilla personalizada (`Página informativa`)

Se creó una nueva plantilla personalizada denominada **Página informativa** compuesta exclusivamente por **Cabecera**, **Título**, **Contenido** (configurado a ancho amplio, sin barra lateral ni bloque de comentarios) y **Pie**. Posteriormente se asignó dicha plantilla únicamente a la página *Horario del ciclo*, manteniendo intacto el diseño del resto de páginas.

---

## 5. Personalización de temas, plantillas y almacenamiento

### 5.1. ¿Dónde se guardan los cambios realizados en el Editor del Sitio?
Las modificaciones realizadas desde el Editor del Sitio **no modifican los ficheros físicos** del tema hijo en `wp-content/themes/iaw-hijo/` (donde únicamente residen `style.css`, `functions.php` y `theme.json`). WordPress almacena las plantillas y partes personalizadas como registros en la tabla `wp_posts` de la base de datos bajo los tipos de contenido `wp_template` y `wp_template_part`:

```text
$ ./wp post list --post_type=wp_template,wp_template_part --fields=ID,post_name,post_type,post_modified
ID   post_name              post_type         post_modified
192  p-gina-informativa     wp_template       2026-11-24 21:42:46
182  footer                 wp_template_part  2026-11-24 22:03:44
175  single                 wp_template       2026-11-24 21:37:28
```

```text
$ docker compose exec wordpress ls -la wp-content/themes/iaw-hijo
total 20
drwxr-xr-x 2 www-data www-data 4096 nov 24 21:36 .
drwxr-xr-x 6 www-data www-data 4096 nov 24 21:36 ..
-rw-r--r-- 1 www-data www-data  133 nov 24 21:36 functions.php
-rw-r--r-- 1 www-data www-data  218 nov 24 21:36 style.css
-rw-rw-r-- 1     1000     1000  379 nov 24 21:36 theme.json
```

**Consecuencia práctica:** Al guardarse en base de datos, todas las modificaciones visuales quedan respaldadas automáticamente dentro del volcado SQL del proyecto, y la acción *Restablecer* en el Editor elimina el registro en `wp_posts` para volver a leer la plantilla base en disco.

---

## 6. Sindicación de contenidos (RSS 2.0 y Atom 1.0)

### 6.1. Comparativa técnica entre RSS 2.0 y Atom 1.0

| Característica | RSS 2.0 | Atom 1.0 | Ejemplo real extraído del sitio |
| :--- | :--- | :--- | :--- |
| **Elemento raíz** | `<rss><channel>` | `<feed>` | `<rss version="2.0">` frente a `<feed xmlns="http://www.w3.org/2005/Atom">` |
| **Cada entrada** | `<item>` | `<entry>` | `<item><title>Jope macho</title>...</item>` frente a `<entry>` |
| **Formato de fecha** | `<pubDate>` (RFC 822) | `<updated>` y `<published>` (ISO 8601) | `<pubDate>Tue, 17 Nov 2026 15:41:03 +0000</pubDate>` frente a `<updated>2026-11-17T15:41:03Z</updated>` |
| **Identificador** | `<guid>` (opcional) | `<id>` (obligatorio) | `<guid isPermaLink="false">http://localhost:8080/?p=106</guid>` frente a `<id>http://localhost:8080/feed/atom/</id>` |
| **Estándar** | Especificación de Harvard | RFC 4287 del IETF | Canales `/feed/` (RSS 2.0) y `/feed/atom/` (Atom 1.0) |

### 6.2. Canales específicos y configuración de distribución
* **Canales segmentados:** Se comprobó mediante `curl` que `/category/eventos/feed/` filtra exclusivamente las entradas de la categoría *Eventos* (*Hackathon de ciberseguridad*, *Charla: contenedores en producción* y *Jornada de puertas abiertas del ciclo ASIR*), mientras que `/comments/feed/` devuelve `0` elementos al no haber comentarios aprobados.
* **Ajustes de lectura y validación W3C:** En *Ajustes → Lectura* se fijó un máximo de `5` entradas por canal (`posts_per_rss = 5`) y la distribución mediante extractos (`rss_use_excerpt = 1`), eliminando las etiquetas `<content:encoded>` del XML (`0` ocurrencias). El feed resultante superó la validación oficial del W3C con el resultado **`This is a valid RSS feed`**.

### 6.3. Integración como productor y consumidor
* **Como productor:** Se añadió el icono social **RSS** apuntando a `/feed/` en la parte de plantilla **Pie** y el enlace `Suscríbete a los eventos` apuntando a `/category/eventos/feed/` en el menú de navegación mediante rutas relativas.
* **Como consumidor:** Se publicó la página **Noticias del sector** integrando mediante bloques **RSS** el canal externo `https://wordpress.org/news/feed/` (5 elementos, con fecha y extracto) junto con el canal de red local del compañero de clase (`http://<IP-COMPAÑERO>:8080/feed/`).
