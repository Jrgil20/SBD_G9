# SBD_G9

Plataforma de subastas de flores para la asignatura **Sistemas de Bases de Datos** (Grupo 9). El sistema cubre el ciclo entre productoras, subastadoras y floristerías: contratos, oferta de flores, lotes, pagos, facturación, catálogo, historial de precios y ganancias netas.

## Stack

- **Base de datos:** PostgreSQL 15+ (SQL y PL/pgSQL).
- **Backend:** Node.js + Express 4, `pg` y `dotenv`.
- **Frontend:** HTML, CSS y JavaScript estáticos servidos desde `view/`.

## Arquitectura

La lógica de negocio crítica vive en PostgreSQL (restricciones, triggers y funciones PL/pgSQL); la aplicación Node actúa como capa de transporte y exposición HTTP.

- `view/`: interfaz estática que consume la API con `fetch`.
- `app.js`: servidor Express; sirve el frontend y define los endpoints REST.
- `db.js`: pool de conexiones `pg` configurado por variables de entorno y consultas a las funciones SQL.
- `commands.sql`: fuente de verdad del esquema; crea las 24 tablas, secuencias, restricciones, triggers, funciones y datos de ejemplo, e incluye los requerimientos individuales R1 y R2.
- `R1-MantenimientoHistorico.sql` y `R2_ganaciasNetas.sql`: scripts independientes de cada requerimiento; sus funciones ya están integradas en `commands.sql`.
- `.sql/`: material de apoyo por partes (scripts de tablas e inserts, salidas de ejemplo y diseño de seguridad).

## Modelo de datos

El diagrama ER resume las 24 tablas de `commands.sql`. Las cardinalidades opcionales corresponden a claves foráneas anulables y los arcos exclusivos se validan con restricciones `CHECK`.

```mermaid
erDiagram
    PAIS {
        NUMERIC paisId PK
        TEXT nombrePais
        TEXT continente
    }

    SUBASTADORA {
        NUMERIC subastadoraId PK
        TEXT nombreSubastadora
        NUMERIC idPais FK
    }

    PRODUCTORAS {
        NUMERIC productoraId PK
        VARCHAR nombreProductora
        VARCHAR paginaWeb
        NUMERIC idPais FK
    }

    FLORISTERIAS {
        NUMERIC floristeriaId PK
        VARCHAR nombre
        VARCHAR email
        VARCHAR paginaWeb
        NUMERIC idPais FK
    }

    CLIENTE_NATURAL {
        NUMERIC cliNaturalId PK
        NUMERIC documentoIdentidad
        VARCHAR primernombre
        VARCHAR primerApellido
        VARCHAR segundoApellido
        VARCHAR segundonombre
    }

    CLIENTE_JURIDICO {
        NUMERIC cliJuridicoId PK
        NUMERIC RIF UK
        VARCHAR nombre
    }

    FLOR_CORTES {
        NUMERIC corteId PK
        VARCHAR nombreComun
        VARCHAR Descripcion
        VARCHAR genero_especie
        VARCHAR etimologia
        VARCHAR colores
        NUMERIC temperatura
    }

    SIGNIFICADO {
        NUMERIC SignificadoId PK
        VARCHAR Tipo
        VARCHAR Descripcion
    }

    COLOR {
        NUMERIC colorId PK
        VARCHAR Nombre
        VARCHAR Descripcion
    }

    ENLACES {
        NUMERIC IdSignificado PK, FK
        NUMERIC enlaceId PK
        VARCHAR Descripcion
        NUMERIC idColor FK
        NUMERIC idCorte FK
    }

    CATALOGOPRODUCTOR {
        NUMERIC idProductora PK, FK
        NUMERIC idCorte PK, FK
        NUMERIC vbn PK, UK
        VARCHAR nombrepropio
        VARCHAR descripcion
    }

    CONTRATO {
        NUMERIC idSubastadora PK, FK
        NUMERIC idProductora PK, FK
        NUMERIC nContrato PK
        DATE fechaemision
        NUMERIC porcentajeProduccion
        VARCHAR tipoProductor
        NUMERIC idrenovS FK
        NUMERIC idrenovP FK
        NUMERIC ren_nContrato FK
        DATE cancelado
    }

    CANTIDAD_OFRECIDA {
        NUMERIC idContratoSubastadora PK, FK
        NUMERIC idContratoProductora PK, FK
        NUMERIC idNContrato PK, FK
        NUMERIC idCatalogoProductora PK, FK
        NUMERIC idCatalogoCorte PK, FK
        NUMERIC idVnb PK, FK
        NUMERIC cantidad
    }

    PAGOS {
        NUMERIC idContratoSubastadora PK, FK
        NUMERIC idContratoProductora PK, FK
        NUMERIC idNContrato PK, FK
        NUMERIC PagoId PK
        DATE fechaPago
        NUMERIC montoComision
        VARCHAR tipo
    }

    CONTACTOS {
        NUMERIC idFloristeria PK, FK
        NUMERIC contactoId PK
        NUMERIC documentoIdentidad
        VARCHAR primerNombre
        VARCHAR primerApellido
        VARCHAR segundoApellido
        VARCHAR segundoNombre
    }

    AFILIACION {
        NUMERIC idFloristeria PK, FK
        NUMERIC idSubastadora PK, FK
    }

    FACTURA {
        NUMERIC facturaId PK
        NUMERIC idAfiliacionFloristeria FK
        NUMERIC idAfiliacionSubastadora FK
        TIMESTAMP fechaEmision
        NUMERIC montoTotal
        NUMERIC numeroEnvio
    }

    LOTE {
        NUMERIC idCantidadContratoSubastadora PK, FK
        NUMERIC idCantidadContratoProductora PK, FK
        NUMERIC idCantidad_NContrato PK, FK
        NUMERIC idCantidadCatalogoProductora PK, FK
        NUMERIC idCantidadCorte PK, FK
        NUMERIC idCantidadvnb PK, FK
        NUMERIC NumLote PK
        NUMERIC bi
        NUMERIC cantidad
        NUMERIC precioInicial
        NUMERIC precioFinal
        NUMERIC idFactura FK
    }

    CATALOGO_FLORISTERIA {
        NUMERIC idFloristeria PK, FK
        NUMERIC codigo PK
        NUMERIC idCorteFlor FK
        NUMERIC idColor FK
        VARCHAR nombrePropio
        VARCHAR descripcion
    }

    HISTORICO_PRECIO_FLOR {
        NUMERIC idCatalogoFloristeria PK, FK
        NUMERIC idCatalogocodigo PK, FK
        DATE fechaInicio PK
        DATE fechaFin
        NUMERIC precio
        NUMERIC tamanoTallo
    }

    DETALLE_BOUQUET {
        NUMERIC idCatalogoFloristeria PK, FK
        NUMERIC idCatalogocodigo PK, FK
        NUMERIC bouquetId PK
        NUMERIC cantidad
        NUMERIC talloTamano
        VARCHAR descripcion
    }

    FACTURA_FINAL {
        NUMERIC idFloristeria PK, FK
        NUMERIC numFactura PK
        DATE fechaEmision
        NUMERIC montoTotal
        NUMERIC idClienteNatural FK
        NUMERIC idClienteJuridico FK
    }

    DETALLE_FACTURA {
        NUMERIC idFActuraFloristeria PK, FK
        NUMERIC idNumFactura PK, FK
        NUMERIC detalleId PK
        NUMERIC catalogoFloristeria FK
        NUMERIC catalogoCodigo FK
        NUMERIC bouquetFloristeria FK
        NUMERIC bouquetcodigo FK
        NUMERIC bouquetId FK
        NUMERIC cantidad
        NUMERIC valoracionPrecio
        NUMERIC valorancionCalidad
        NUMERIC valoracionPromedio
        VARCHAR detalles
    }

    TELEFONOS {
        NUMERIC codPais PK
        NUMERIC codArea PK
        NUMERIC numero PK
        NUMERIC idSubastadora FK
        NUMERIC idProductora FK
        NUMERIC idFloristeria FK
    }

    PAIS ||--o{ SUBASTADORA : "registra"
    PAIS ||--o{ PRODUCTORAS : "registra"
    PAIS ||--o{ FLORISTERIAS : "registra"
    SUBASTADORA ||--o{ CONTRATO : "suscribe"
    PRODUCTORAS ||--o{ CONTRATO : "suscribe"
    CONTRATO |o--o{ CONTRATO : "renueva"
    CONTRATO ||--o{ CANTIDAD_OFRECIDA : "oferta"
    CATALOGOPRODUCTOR ||--o{ CANTIDAD_OFRECIDA : "se ofrece"
    PRODUCTORAS ||--o{ CATALOGOPRODUCTOR : "publica"
    FLOR_CORTES ||--o{ CATALOGOPRODUCTOR : "tipifica"
    CONTRATO ||--o{ PAGOS : "genera"
    FLORISTERIAS ||--o{ CONTACTOS : "tiene"
    FLORISTERIAS ||--o{ AFILIACION : "se afilia"
    SUBASTADORA ||--o{ AFILIACION : "afilia"
    AFILIACION ||--o{ FACTURA : "emite"
    CANTIDAD_OFRECIDA ||--o{ LOTE : "se divide en"
    FACTURA ||--o{ LOTE : "agrupa"
    FLORISTERIAS ||--o{ CATALOGO_FLORISTERIA : "mantiene"
    FLOR_CORTES ||--o{ CATALOGO_FLORISTERIA : "clasifica"
    COLOR ||--o{ CATALOGO_FLORISTERIA : "colorea"
    CATALOGO_FLORISTERIA ||--o{ HISTORICO_PRECIO_FLOR : "historial"
    CATALOGO_FLORISTERIA ||--o{ DETALLE_BOUQUET : "compone"
    SIGNIFICADO ||--o{ ENLACES : "define"
    COLOR |o--o{ ENLACES : "enlaza"
    FLOR_CORTES |o--o{ ENLACES : "enlaza"
    FLORISTERIAS ||--o{ FACTURA_FINAL : "emite"
    CLIENTE_NATURAL |o--o{ FACTURA_FINAL : "factura a"
    CLIENTE_JURIDICO |o--o{ FACTURA_FINAL : "factura a"
    FACTURA_FINAL ||--o{ DETALLE_FACTURA : "detalla"
    CATALOGO_FLORISTERIA |o--o{ DETALLE_FACTURA : "detalla"
    DETALLE_BOUQUET |o--o{ DETALLE_FACTURA : "detalla"
    SUBASTADORA |o--o{ TELEFONOS : "contacto"
    PRODUCTORAS |o--o{ TELEFONOS : "contacto"
    FLORISTERIAS |o--o{ TELEFONOS : "contacto"
```

Notas del modelo:

- **Claves compuestas:** `CONTRATO` se identifica por `(idSubastadora, idProductora, nContrato)`; `CANTIDAD_OFRECIDA` añade el catálogo del productor; `LOTE` añade `NumLote` a la cantidad ofrecida.
- **Arcos exclusivos:** una `FACTURA_FINAL` pertenece a un cliente natural **o** jurídico; una línea de `DETALLE_FACTURA` referencia un ítem de catálogo **o** un bouquet; cada `TELEFONOS` pertenece a una subastadora, productora o floristería.
- **Otras restricciones:** `ENLACES` exige al menos color o corte; `CLIENTE_JURIDICO.RIF` y `CATALOGOPRODUCTOR.vbn` son únicos; `CONTRATO` se autorreferencia para modelar renovaciones.

## Reglas de negocio en la base de datos

| Área | Reglas principales | Objetos destacados |
|------|--------------------|--------------------|
| Contratos | Valida la nacionalidad de la productora según el tipo (`Ka` no puede ser de Holanda; el resto sí). Evita contratos activos simultáneos por productora, limita la suma de porcentajes `Cg` a 100 % y solo permite actualizar `cancelado` cuando está en `NULL`. Al insertar un contrato registra automáticamente el pago de membresía. | `check_nacionalidad_productor_contrato`, `check_contrato_activo`, `check_porcentaje_cg`, `verificar_update_contrato`, `crear_nuevo_contrato`, `renovar_contrato`, `cancelar_contrato`, `Pago_contrato_nuevo` |
| Pagos y multas | Valida fechas de pago crecientes y dentro de la vigencia del contrato. Calcula comisiones por tipo de productor (`Ca` 0,5 %, `Cb` 1 %, `Cc` 2 %, `Cg` 5 %, `Ka` 0,25 %). Detecta meses sin pago de comisión en los primeros cinco días y calcula la multa (20 % de las ventas del mes). | `check_fecha_Pago`, `verificar_fecha_Pago_validez`, `MontoComision`, `insertar_Pago`, `MontoMulta`, `reporte_multas_generadas_y_pagadas` |
| Facturación | Las facturas solo se emiten en días hábiles, entre 15:00 y 19:00, y no en fechas futuras. Agrupa lotes por factura y detalla ventas finales por floristería, cliente, flor de catálogo o bouquet. | `insertar_factura`, `obtener_facturas`, `obtener_informacion_factura`, `Traer_lotes`, `facturas_afiliacion` |
| Catálogo y precios | Mantiene el histórico de precios por flor de floristería y exige al menos siete días entre cambios de precio. Expone flores con precio activo o vencido, valoraciones promedio y búsqueda por ocasión o emoción. | `cambiar_precio_flor`, `cambiar_precio_flor_super`, `obtener_flores_precio_activo`, `obtener_valoraciones_por_floristeria`, `match_flowers` |
| Ganancias netas | Calcula para una floristería y un mes: ganancias brutas (`FACTURA_FINAL`), costos (`FACTURA`) y diferencia neta. Rechaza meses que aún no terminan. | `ganancias_floristeria` (R2) |

El diseño de roles, permisos, tablespace y vistas de seguridad está documentado como propuesta en `.sql/SegurityDesing.md`; no forma parte del script `commands.sql`.

## API HTTP

El servidor Express expone las siguientes rutas:

| Método | Ruta | Descripción |
|--------|------|-------------|
| `GET` | `/` | Sirve la interfaz principal (`view/index.html`). |
| `GET` | `/test` | Comprueba la conexión ejecutando `SELECT NOW()`. |
| `GET` | `/api/productoras` | Lista productoras con su país. |
| `GET` | `/api/catalogoProductor/:id` | Catálogo de una productora. |
| `GET` | `/api/detalleFlores/:florId/:productorId` | Detalle de una flor de un productor. |
| `GET` | `/api/floristerias` | Lista floristerías. |
| `GET` | `/api/floresValoraciones/:idFloristeria` | Flores y valoración promedio de una floristería. |
| `GET` | `/api/informacionFlor/:idFloristeria/:idFlor` | Información de una flor del catálogo de la floristería. |
| `GET` | `/api/facturas` | Lista facturas emitidas por subastadoras a floristerías. |
| `GET` | `/api/florCortes` | Lista tipos de corte de flor. |
| `GET` | `/api/coloresDeCorte/:corteId` | Colores asociados a un corte por ID. |
| `GET` | `/api/coloresDeCortePorNombre/:nombre` | Colores asociados a un corte por nombre común. |
| `GET` | `/api/obtener-contratos-productora?productoraId=1` | Contratos de una productora. |
| `GET` | `/api/informacionFactura/:facturaId` | Cabecera de factura y sus lotes. |

Ejemplo:

```bash
curl http://localhost:3000/api/productoras
```

## Setup

Requisitos: Node.js 18+ y PostgreSQL 15+ (probado con Node.js 24 y PostgreSQL 15).

1. Crear el archivo de entorno local a partir de la plantilla:

   ```bash
   cp .env.example .env
   ```

   Completar las credenciales en `.env` (archivo ignorado por Git):

   ```dotenv
   DB_USER=postgres
   DB_PASSWORD=tu_password
   DB_HOST=localhost
   DB_PORT=5432
   DB_DATABASE=sbd_g9
   ```

2. Crear la base de datos y cargar el esquema, triggers, funciones y datos de ejemplo:

   ```bash
   createdb -h localhost -U postgres sbd_g9
   psql -h localhost -U postgres -d sbd_g9 -v ON_ERROR_STOP=1 -f commands.sql
   ```

   Ajustar usuario, host y nombre de base si difieren de los valores de `.env`.

3. Instalar dependencias e iniciar el servidor:

   ```bash
   npm install
   node app.js
   ```

4. Abrir `http://localhost:3000`. El puerto se puede cambiar con la variable de entorno `PORT` (por defecto `3000`).

## Comandos

| Comando | Qué hace |
|---------|----------|
| `cp .env.example .env` | Crea la configuración local de conexión. |
| `npm install` | Instala Express, `pg`, `dotenv` y demás dependencias. |
| `createdb -h localhost -U postgres sbd_g9` | Crea la base de datos PostgreSQL. |
| `psql -h localhost -U postgres -d sbd_g9 -v ON_ERROR_STOP=1 -f commands.sql` | Carga el esquema completo y los datos de ejemplo. |
| `node app.js` | Inicia el servidor Express en el puerto `PORT` (3000 por defecto). |
| `psql -h localhost -U postgres -d sbd_g9 -f R1-MantenimientoHistorico.sql` | Reaplica las funciones del requerimiento 1 (opcional). |
| `psql -h localhost -U postgres -d sbd_g9 -f R2_ganaciasNetas.sql` | Reaplica la función del requerimiento 2 (opcional). |

## Estructura del repositorio

```text
.
├── app.js                          # Servidor Express y rutas HTTP
├── db.js                           # Pool pg y consultas a funciones SQL
├── commands.sql                    # Esquema integral, triggers, funciones y datos de ejemplo
├── R1-MantenimientoHistorico.sql   # Funciones del requerimiento 1
├── R2_ganaciasNetas.sql            # Función del requerimiento 2
├── ganaciasNetas.sql               # Versión base previa de la función de ganancias
├── package.json
├── package-lock.json
├── .env.example                    # Plantilla de variables de entorno
├── .sql/                           # Scripts y documentación SQL por partes
│   ├── SecuenciasTablasConstrains.sql
│   ├── inserts.sql
│   ├── SegurityDesing.md           # Propuesta de roles, permisos y tablespace
│   ├── Inserts.md
│   ├── SecuenciasTablasConstrains.md
│   ├── comandos.md
│   └── ScriptsInsertsConsultasSQL.txt
└── view/                           # Frontend estático: HTML, CSS, JS e imágenes
```

## Licencia

MIT. Ver `LICENSE`.
