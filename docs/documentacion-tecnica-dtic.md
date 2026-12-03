# Documentación técnica del sistema

Módulo: Sistema de presupuestos de instalaciones de redes (Unidad de Redes y Telecomunicaciones).
Para: equipo técnico de DTIC — USFX que vaya a mantener, dar soporte o seguir desarrollando el sistema.
Fecha: 3 de diciembre de 2026.

Este documento explica **cómo está construido** el sistema: qué hace, con qué tecnología, cómo se organiza
el código y dónde vive cada regla de negocio. No es la guía de instalación (eso está en el manual de
configuración e instalación, aparte): este documento es para quien necesite entender, mantener o modificar
el código ya instalado.

## 1. Qué hace el sistema

Es un sistema en línea para elaborar y gestionar los presupuestos de las instalaciones de redes de la
Universidad San Francisco Xavier de Chuquisaca (USFX), para la Unidad de Redes y Telecomunicaciones de la
DTIC. Lo usa un solo tipo de usuario: el **Encargado de Redes**.

El recorrido de un proyecto es:

**Datos** (datos generales, unidades solicitante/beneficiada, área de intervención, equipo del proyecto) →
**Plantilla** (opcional, para empezar la lista con ítems ya cargados) → **Lista de ítems y especificaciones**
(cantidades, lugar de entrega y, por ítem, su especificación técnica — de ahí salen los formularios ET) →
**Cotización** (solicitudes de proforma a proveedores y las proformas que llegan) → **Presupuesto** (precio
de cada ítem, estados, PDF y carta de entrega).

Un proyecto puede tener varias **fases** (trabajos sucesivos con el mismo número de proyecto) y, sobre una
fase con su presupuesto ya aprobado, **órdenes de cambio** (para agregar algo no previsto) o **una nueva
versión** (para corregir cantidades, ítems o precios vencidos sin perder lo aprobado). La **ficha técnica**
del proyecto resume todo eso en un solo documento.

## 2. Tecnología

| Componente | Detalle |
|---|---|
| Backend | PHP 8.3 + Yii2 Advanced 2.0.55 |
| Frontend de las pantallas | jQuery y Bootstrap 5; valida en el navegador y, siempre, también en el servidor |
| Base de datos | SQL Server (servidor de la DTIC: 2012, compatibilidad 110) |
| PDF | mPDF |
| Servidor | Nginx + PHP-FPM sobre Ubuntu Server (Linux distingue mayúsculas en nombres de archivo) |
| Driver SQL Server para PHP | msphpsql (`pdo_sqlsrv` / `sqlsrv`) |

El manual de configuración e instalación detalla versiones exactas, extensiones de PHP y los paquetes del
sistema operativo.

## 3. Cómo se organiza el código

El proyecto usa la plantilla **Yii2 Advanced**, que separa el código en varias aplicaciones. El módulo de
redes vive entero dentro de `backend/`:

| Carpeta | Contenido |
|---|---|
| `backend/controllers/` | Un controlador por pantalla o grupo de pantallas. **Delgados**: reciben la petición, piden al servicio que haga el trabajo y devuelven la respuesta (ver sección 4). |
| `backend/services/` | Las reglas de negocio: validaciones que cruzan varias tablas, transacciones, cálculos. Aquí vive casi toda la lógica del sistema. |
| `backend/models/` | Un modelo (ActiveRecord) por tabla de `redes`, con sus relaciones entre tablas y los métodos de dominio simples que no necesitan consultar otra cosa (ej. "¿esta fase se puede editar?"). |
| `backend/views/` | El HTML de cada pantalla. No consultan la base de datos: solo muestran lo que el controlador les entrega. |
| `backend/components/` | Utilidades compartidas que no son modelos ni servicios (ej. manejo de montos, usuario actual en sesión). |
| `backend/web/js/` | JavaScript de las pantallas. Lo que usan varios formularios está en `comun.js` (objeto `Redes`). |
| `backend/web/css/redes.css` | Las clases propias del módulo (`rd-*`); el resto de estilos es de Bootstrap. |
| `common/` | Configuración compartida entre todas las aplicaciones (incluida la conexión a la base de datos). |
| `console/` | Comandos de consola y las **migraciones** (todo cambio al esquema `redes` se hace con una migración de Yii2, nunca con un script SQL suelto fuera de ellas). |

`frontend/` (el sitio público de la plantilla de Yii2) no se usa en este proyecto.

## 4. Las capas y la regla de cada una

Esta es la convención que sigue (y que se revisa en cada cambio de código) todo el módulo:

- **Controlador**: solo recibe la petición, decide a qué método del servicio llamar, y responde (redirige,
  muestra una vista o devuelve JSON/PDF). No valida reglas de negocio por su cuenta ni construye listas u
  ordenamientos con lógica propia: eso se le pide al servicio. La única lógica que un controlador puede
  tener es la que depende exclusivamente de él (renderizar una vista parcial, armar la respuesta HTTP).
- **Servicio**: tiene la lógica de negocio, las validaciones que cruzan tablas y las transacciones
  (`Yii::$app->db->beginTransaction()`). Si una operación tiene que guardar en más de una tabla a la vez, se
  guarda dentro de una transacción en el servicio, nunca repartida entre varias llamadas del controlador.
- **Modelo**: los datos de una tabla, sus relaciones hacia otras tablas (`getXxx(): ActiveQuery`, que se usan
  como `$modelo->xxx` en vez de volver a consultar la tabla relacionada a mano) y los métodos de dominio que
  no necesitan ir a buscar nada más (ej. `Proyecto::esEditable()`, `Presupuesto::estadoLabel()`).
- **Vista**: solo muestra lo que recibió. No hace consultas ni decide reglas de negocio.

## 5. Base de datos

- Base `POAPresupuestos`. Todo lo propio del módulo vive en el esquema **`redes`**, creado y modificado solo
  con migraciones de Yii2 (`php yii migrate`).
- `dbo.CatalogoSigma` (catálogo nacional del gobierno boliviano, decenas de miles de ítems): de **solo
  lectura**, nunca se modifica su estructura ni sus datos.
- `UsfxGEO` (infraestructura física de la universidad: edificios, bloques, niveles, ambientes), de otro
  sistema de la DTIC: también de solo lectura, por una conexión aparte (`dbGeo`).
- El diagrama entidad-relación y el diccionario completo de las tablas de `redes` están en
  `modelo-logico-datos.md`.

## 6. Reglas de negocio esenciales

El detalle de cada una, con las clases y métodos exactos donde vive, está en `reglas/` (ver la tabla de la
sección 7). Un resumen de las reglas más importantes para quien vaya a tocar el código:

- **Precio congelado**: el precio, la partida y la unidad de una línea del presupuesto se copian al crearla y
  nunca se recalculan después; para cambiar el precio hay que reemplazar la línea.
- **Lo emitido no cambia**: un formulario ET (especificación técnica) emitido guarda copias de todo lo que
  imprime; un error se corrige **reemitiendo** (mismo código, versión del documento + 1), nunca editando el
  ya emitido.
- **Los códigos los da el sistema**: todos los correlativos (número de proyecto, PT, LM, ET, SC, PR) se
  obtienen de un único servicio (`CodificacionService::tomar()`), siempre dentro de una transacción, y nunca
  se reutilizan ni se escriben a mano.
- **Cada fila de `redes.Proyecto` es una fase** (o una orden de cambio, o una nueva versión de una fase); las
  fases de un mismo proyecto comparten su número de proyecto.
- **El historial se escribe desde los servicios**, dentro de la misma transacción de la operación que lo
  genera (`HistorialService::registrar()`).
- **Un ítem de la lista es una línea del presupuesto**; hay un presupuesto por fase, orden de cambio o
  versión.
- **Catálogos**: solo se pueden elegir los activos; quien ya tenía elegido uno que después se desactivó lo
  conserva; un catálogo en uso no se elimina, se desactiva.
- **Montos**: hasta 2 decimales y un máximo de 99.999.999,99 (clase `Monto`).

## 7. Dónde seguir leyendo

| Documento | Para qué |
|---|---|
| `reglas/codificacion.md` | Códigos PT, LM, ET, SC, PR, número de proyecto; correlativos; versión de documentos |
| `reglas/proyecto-y-fases.md` | Proyecto, fases, orden de cambio, unidades, área de intervención, equipo, historial |
| `reglas/ficha-tecnica.md` | Ficha técnica del proyecto (PDF) |
| `reglas/catalogos.md` | Subcatálogo, SIGMA, partida, unidades y demás catálogos |
| `reglas/lista-y-especificaciones.md` | Lista de ítems, lugar de entrega, lista de materiales, librería de especificaciones y formulario ET |
| `reglas/cotizacion.md` | Solicitud de proforma, cotizaciones y proformas recibidas |
| `reglas/presupuesto.md` | Presupuesto (documento vivo, precios, estados, mano de obra, PDF) y carta de entrega |
| `reglas/impresos.md` | Lo común a todos los PDF (hoja, cabecera, firmas, marcas de agua) |
| `reglas/servidor-y-seguridad.md` | Seguridad, servidor Linux, base de datos y SQL Server 2012 |
| `glosario.md` | Nombres de pantalla ↔ nombre en el código ↔ nombre de la tabla, donde no coinciden |
| `modelo-logico-datos.md` | Diagramas entidad-relación y diccionario completo de datos |

## 8. Qué no incluye este sistema

Para no asumir que algo relacionado está resuelto aquí:

- Cómputos métricos de obra (se quitaron del alcance).
- Control de ejecución o avance de obra.
- Gestión de usuarios y roles propia: la administra el sistema institucional de la universidad;
  `redes.Usuario` son solo usuarios temporales para poder ingresar mientras no está esa integración, sin
  roles ni pantallas propias.
- El módulo de modificación presupuestaria institucional en sí: este sistema solo genera una
  "pre-modificación" como insumo para él.
- Adquisiciones o compras.
