# OpenSearch local con Docker Compose: Dashboard, Faceted Search y API REST

Ejercicio práctico: levantar OpenSearch en local con Docker Compose, cargar un dataset de ejemplo, agregar un registro propio, construir un dashboard con búsqueda facetada y consultar el motor directamente por su API REST.

> **Entorno probado:** Ubuntu + Docker Engine + Docker Compose (plugin) + OpenSearch 3.x

---

## Contenido

1. [Levantar los contenedores con Docker](#1-levantar-los-contenedores-con-docker)
2. [Configurar la contraseña y acceder](#2-configurar-la-contraseña-y-acceder)
3. [Visualizaciones, dashboard y faceted search](#3-visualizaciones-dashboard-y-faceted-search)
4. [Agregar un registro propio](#4-agregar-un-registro-propio)
5. [Consultas por API REST](#5-consultas-por-api-rest)

### Estructura del proyecto

```text
.
├── README.md
├── docker-compose.yml   # 2 nodos de OpenSearch + OpenSearch Dashboards
├── .env.example         # plantilla de variables de entorno
├── .env                 # valores reales (NO se sube al repositorio)
├── .gitignore
└── imagenes/            # evidencias
```

---

## 1. Levantar los contenedores con Docker

### 1.1 Prerrequisitos (solo la primera vez)

Verificar Docker y Docker Compose:

```bash
docker --version && docker compose version
```

Si no están instalados, instalar Docker Engine y el plugin de Compose:

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Usar Docker sin `sudo`:

```bash
sudo usermod -aG docker $USER
newgrp docker
```

Ajustar `vm.max_map_count`. Es **obligatorio** para OpenSearch: sin esto los nodos no arrancan. Este comando lo deja configurado de forma permanente, así que se ejecuta una sola vez:

```bash
echo "vm.max_map_count=262144" | sudo tee /etc/sysctl.d/99-opensearch.conf
sudo sysctl --system
cat /proc/sys/vm/max_map_count   # debe mostrar 262144
```

Verificar la RAM (se recomiendan al menos 4 GB libres) y que los puertos estén libres:

```bash
free -h
sudo ss -tulpn | grep -E ':9200|:9600|:5601'   # si no muestra nada, los puertos están libres
```

### 1.2 Configurar la contraseña

> ⚠️ Antes de levantar los contenedores hay que crear el archivo `.env` con la contraseña del administrador. Sin él, Docker Compose se detiene con un error. Ver la **[sección 2](#2-configurar-la-contraseña-y-acceder)**.

### 1.3 Levantar el entorno

Desde la raíz del proyecto:

```bash
docker compose config -q      # valida el docker-compose.yml (si no muestra nada, está bien)
docker compose up -d          # descarga las imágenes (la primera vez) y levanta los contenedores
docker compose ps             # estado de los contenedores
```

Resultado esperado: 3 contenedores en estado `Up`.

| Contenedor | Función | Puerto en el host |
|---|---|---|
| `opensearch-node1` | Nodo del cluster: almacena, indexa y busca. Expone la API REST | `9200` (API), `9600` (métricas) |
| `opensearch-node2` | Segundo nodo del cluster: guarda las réplicas de los datos | (solo red interna) |
| `opensearch-dashboards` | Interfaz web para explorar, visualizar y consultar | `5601` |

```text
 Navegador ──► opensearch-dashboards (:5601)
                       │  red interna opensearch-net
 curl ──────► opensearch-node1 (:9200) ◄──► opensearch-node2
```

OpenSearch tarda **1 o 2 minutos** en arrancar. Para seguir el arranque:

```bash
docker compose logs -f opensearch-node1   # salir con Ctrl + C
```

### 1.4 Apagar el entorno

```bash
docker compose down       # detiene los contenedores, conserva los datos
docker compose down -v    # detiene y borra los datos (volúmenes)
```

---

## 2. Configurar la contraseña y acceder

Desde OpenSearch 2.12, el usuario `admin` **ya no usa la contraseña `admin`**: hay que definir una propia antes del primer arranque, con la variable `OPENSEARCH_INITIAL_ADMIN_PASSWORD`.

### 2.1 Crear el archivo `.env`

Crear el archivo `.env` en la raíz del proyecto (al mismo nivel que `docker-compose.yml`) a partir de la plantilla:

```bash
cp .env.example .env
```

Editarlo y definir una contraseña fuerte (mínimo 8 caracteres, con mayúscula, minúscula, número y símbolo):

```ini
OPENSEARCH_INITIAL_ADMIN_PASSWORD=MiClave_Segura2026!
CLUSTER_NAME=opensearch-cluster
OPENSEARCH_VERSION=latest
OPENSEARCH_DASHBOARDS_VERSION=latest
OPENSEARCH_HEAP=512m
```

| Variable | Descripción | ¿Obligatoria? |
|---|---|---|
| `OPENSEARCH_INITIAL_ADMIN_PASSWORD` | Contraseña del usuario `admin` | **Sí** |
| `CLUSTER_NAME` | Nombre del cluster | No (por defecto `opensearch-cluster`) |
| `OPENSEARCH_VERSION` | Versión de la imagen de OpenSearch | No (por defecto `latest`) |
| `OPENSEARCH_DASHBOARDS_VERSION` | Versión de la imagen de Dashboards | No (por defecto `latest`) |
| `OPENSEARCH_HEAP` | Memoria Java por nodo | No (por defecto `512m`) |

> El archivo `.env` está en `.gitignore`: **nunca** se sube al repositorio.

### 2.2 Cargar la contraseña en la terminal

Para usarla en los comandos `curl` sin escribirla cada vez (hay que repetirlo en cada terminal nueva):

```bash
export OSPASS=$(grep OPENSEARCH_INITIAL_ADMIN_PASSWORD .env | cut -d= -f2-)
```

### 2.3 Verificar el acceso

**Por API.** OpenSearch usa HTTPS con certificados de demostración; `-k` omite la validación del certificado:

```bash
curl -k -u "admin:$OSPASS" "https://localhost:9200?pretty"
curl -k -u "admin:$OSPASS" "https://localhost:9200/_cat/nodes?v"
curl -k -u "admin:$OSPASS" "https://localhost:9200/_cluster/health?pretty"
```

Resultado esperado: `"cluster_name" : "opensearch-cluster"`, 2 nodos (el marcado con `*` es el *cluster manager*) y estado `green`.

> Si responde `failed to receive handshake` o `connection reset`, OpenSearch todavía está arrancando: hay que esperar 1 o 2 minutos.

**Por navegador.** Abrir **http://localhost:5601** e iniciar sesión con:
- **Usuario:** `admin`
- **Contraseña:** la definida en `.env`

Si pregunta por el *tenant*, elegir **Global**.

---

## 3. Visualizaciones, dashboard y faceted search

### 3.1 Cargar el dataset de ejemplo

1. En OpenSearch Dashboards, ir a **Home → Add sample data**.
2. En **Sample web logs**, pulsar **Add data**.

Esto crea el índice `opensearch_dashboards_sample_data_logs` con 14.074 documentos. Cada documento representa una visita simulada a un sitio web, con campos como fecha, IP, país de origen, código HTTP, sistema operativo y bytes transferidos.

Verificar la carga:

```bash
curl -k -u "admin:$OSPASS" "https://localhost:9200/_cat/indices/opensearch_dashboards_sample*?v"
```

> **Equivalencia con una base de datos:** índice = tabla · documento (JSON) = fila · campo = columna · mapping = esquema.

### 3.2 Explorar los datos

**Menú ☰ → Discover** → seleccionar `opensearch_dashboards_sample_data_logs` → rango de tiempo **Last 7 days**.

> Si no aparece el index pattern: **Dashboards Management → Index patterns → Create**, con nombre `opensearch_dashboards_sample_data_logs` y campo de tiempo `timestamp`.

### 3.3 Crear las visualizaciones

Ir a **Menú ☰ → Visualize → Create visualization**, elegir el tipo, seleccionar el origen `opensearch_dashboards_sample_data_logs`, configurar, pulsar **Update** y luego **Save**.

**Visualización 1: Metric · `Total peticiones y bytes`**
- **Metrics:** `Count` (viene por defecto).
- **Add → Metric:** Aggregation `Sum`, Field `bytes`.

**Visualización 2: Vertical Bar · `Peticiones por código HTTP`**
- **Metrics → Y-axis:** `Count`.
- **Buckets → Add → X-axis:** Aggregation `Terms`, Field `response.keyword`, Order by `Count`, Descending, Size `10`.

> Si solo aparece una barra llamada *"All docs"*, falta agregar el bucket del eje X.

**Visualización 3: Line · `Tráfico en el tiempo por SO`**
- **Metrics → Y-axis:** `Count`.
- **Buckets → Add → X-axis:** Aggregation `Date Histogram`, Field `timestamp`, Interval `Auto`.
- **Buckets → Add → Split series:** Sub aggregation `Terms`, Field `machine.os.keyword`, Size `5`.

> Se usan los campos `.keyword` (`response.keyword`, `machine.os.keyword`) porque son los que permiten agrupar (*aggregatable*). Los campos de tipo `text` sirven para búsqueda de texto, pero no para agrupar.

### 3.4 Crear el dashboard

1. **Menú ☰ → Dashboards → Create new dashboard**.
2. **Add** → seleccionar las 3 visualizaciones.
3. Acomodar los paneles: la métrica y las barras arriba, y la línea de tiempo abajo.
4. **Save** con el nombre del dashboard.

![Dashboard con las tres visualizaciones](imagenes/dashboard_before.jepg)

### 3.5 Configurar el faceted search

Las facetas son filtros dinámicos por categoría. Al elegir un valor, **todas** las visualizaciones del dashboard se recalculan.

**Faceta de fecha.** Ya viene incluida: es el selector de tiempo, arriba a la derecha.

**Facetas por categoría.** Se crean con una visualización de tipo **Controls**:

1. **Menú ☰ → Visualize → Create visualization → Controls**.
2. Pestaña **Controls** → **Options list** → **Add**:
   - Control Label: `País origen` · Index pattern: `opensearch_dashboards_sample_data_logs` · Field: `geo.src` · Multiselect activado.
3. Otra vez **Options list** → **Add**:
   - Control Label: `Código HTTP` · Index pattern: `opensearch_dashboards_sample_data_logs` · Field: `response.keyword`.
4. Pestaña **Options**:
   - ✅ *Update OpenSearch Dashboards filters on each change*
   - ✅ *Use time filter*
   - ⬜ *Pin filters to global state*
5. **Update** → **Save** con el nombre `Facetas`.
6. Abrir el dashboard → **Edit → Add** → `Facetas` → ubicarlo arriba, a lo ancho → **Save**.

### 3.6 Probar facetas combinadas

| Combinación | Cómo hacerlo |
|---|---|
| Solo fecha | Selector de tiempo → **Last 24 hours** |
| Ubicación | País origen = `US` |
| Ubicación + código | País origen = `US` + Código HTTP = `404` |
| Fecha + varias ubicaciones | **Last 3 days** + País origen = `IN` y `CN` |
| Faceta + búsqueda | Facetas + en la barra *Search* (DQL): `machine.os:"win 8"` |

Otras formas de filtrar:
- **Clic en un elemento de una gráfica**, por ejemplo la barra `404`: crea un filtro automático.
- **Filtros (pills)** bajo la barra de búsqueda: se pueden desactivar, invertir (*Exclude results*) o eliminar.

![Dashboard con facetas aplicadas](imagenes/dashboard_faceted.png)

---

## 4. Agregar un registro propio

En un caso real no existe el botón *Add sample data*: los datos llegan por la **API REST**. En este paso se construye un documento a mano, con la misma estructura del índice, y se agrega al dataset de ejemplo.

### 4.1 Revisar la estructura del índice

Antes de construir el documento hay que conocer los campos y sus tipos:

```bash
curl -k -u "admin:$OSPASS" "https://localhost:9200/opensearch_dashboards_sample_data_logs/_mapping?pretty"
```

También se puede ver en **Dashboards Management → Index patterns → `opensearch_dashboards_sample_data_logs`**, que muestra cada campo con su tipo.

### 4.2 Insertar el documento

**Opción A: Dev Tools** (en la interfaz web, **Menú ☰ → Dev Tools**). Se pega la petición en el panel izquierdo y se ejecuta con ▶ o `Ctrl + Enter`:

```text
PUT opensearch_dashboards_sample_data_logs/_doc/mi-log-001?refresh=true
{
  "timestamp": "2026-11-27T17:55:00.000Z",
  "utc_time": "2026-11-27T17:55:00.000Z",
  "host": "www.mi-ejercicio.co",
  "clientip": "181.49.10.25",
  "ip": "181.49.10.25",
  "request": "/ejercicio/opensearch.html",
  "url": "https://www.mi-ejercicio.co/ejercicio/opensearch.html",
  "response": "200",
  "extension": "html",
  "bytes": 500000,
  "machine": { "os": "ubuntu", "ram": 8589934592 },
  "geo": {
    "src": "CO",
    "dest": "US",
    "srcdest": "CO:US",
    "coordinates": { "lat": 4.711, "lon": -74.0721 }
  },
  "tags": ["ejercicio", "manual"],
  "agent": "Mozilla/5.0 (X11; Linux x86_64) Firefox/120.0",
  "message": "Documento cargado manualmente para el ejercicio"
}
```

> **Importante:** `timestamp` debe ser la fecha y hora actual en **UTC** (Bogotá = UTC−5) y **anterior** al momento de la inserción. Si queda en el futuro o fuera del rango de tiempo, no aparece en el dashboard.

**Opción B: curl** (en la terminal). La fecha actual se genera automáticamente:

```bash
NOW=$(date -u +"%Y-%m-%dT%H:%M:%S.000Z")

curl -k -u "admin:$OSPASS" -X PUT \
  "https://localhost:9200/opensearch_dashboards_sample_data_logs/_doc/mi-log-001?refresh=true" \
  -H 'Content-Type: application/json' -d "{
  \"timestamp\": \"$NOW\",
  \"utc_time\": \"$NOW\",
  \"host\": \"www.mi-ejercicio.co\",
  \"clientip\": \"181.49.10.25\",
  \"ip\": \"181.49.10.25\",
  \"request\": \"/ejercicio/opensearch.html\",
  \"response\": \"200\",
  \"extension\": \"html\",
  \"bytes\": 500000,
  \"machine\": { \"os\": \"ubuntu\", \"ram\": 8589934592 },
  \"geo\": { \"src\": \"CO\", \"dest\": \"US\", \"srcdest\": \"CO:US\",
             \"coordinates\": { \"lat\": 4.711, \"lon\": -74.0721 } },
  \"tags\": [\"ejercicio\", \"manual\"],
  \"message\": \"Documento cargado manualmente para el ejercicio\"
}"
```

Respuesta esperada: `"result" : "created"`.

| Parte | Significado |
|---|---|
| `PUT` | Crea (o reemplaza) el documento |
| `opensearch_dashboards_sample_data_logs` | Índice destino |
| `_doc/mi-log-001` | Documento con ID propio; si se repite el `PUT`, se actualiza en vez de duplicarse |
| `?refresh=true` | El documento queda disponible para búsqueda de inmediato |

### 4.3 Verificar la inserción

```bash
curl -k -u "admin:$OSPASS" "https://localhost:9200/opensearch_dashboards_sample_data_logs/_doc/mi-log-001?pretty"
curl -k -u "admin:$OSPASS" "https://localhost:9200/opensearch_dashboards_sample_data_logs/_count?pretty"   # 14075
```

En la interfaz:
- **Discover:** buscar `tags:ejercicio`.
- **Dashboard:** pulsar **Refresh**. *Count* sube en 1 y *Sum of bytes* sube en unos 500.000.
- **Dashboard + faceta:** País origen = `CO`, o en la barra *Search* `tags:ejercicio`. El dashboard muestra **solo** el registro propio: Count = 1, Sum of bytes = 500,000.

![Dashboard después de agregar el registro propio](imagenes/dashboard_after.jepg)

---

## 5. Consultas por API REST

Todo lo que muestra OpenSearch Dashboards se obtiene con consultas a la API REST. Cada consulta puede hacerse de dos formas:

| | `curl` (terminal) | Dev Tools (navegador) |
|---|---|---|
| Dónde | Terminal de Ubuntu | **Menú ☰ → Dev Tools** en `http://localhost:5601` |
| Formato | `curl -k -u "admin:$OSPASS" "https://localhost:9200/<índice>/<endpoint>"` | `GET <índice>/<endpoint>` |
| Autenticación | Se indica con `-u` | Usa la sesión iniciada |

> Los ejemplos de referencia del ejercicio usan `http://` y `admin:admin`. En este entorno la seguridad está activa por defecto (OpenSearch ≥ 2.12), así que se usa `https://`, `-k` y la contraseña del `.env`.

Variables usadas en los comandos:

```bash
export OSPASS=$(grep OPENSEARCH_INITIAL_ADMIN_PASSWORD .env | cut -d= -f2-)
IDX="https://localhost:9200/opensearch_dashboards_sample_data_logs"
```

### 5.1 Obtener un solo documento: `_search` con `size: 1`

```bash
curl -k -u "admin:$OSPASS" "$IDX/_search?size=1&pretty"
```

```text
GET opensearch_dashboards_sample_data_logs/_search
{
  "size": 1
}
```

Cómo leer la respuesta:
- `took`: tiempo de la búsqueda en milisegundos.
- `hits.total.value`: número de coincidencias. Si aparece `10000` con `"relation": "gte"`, significa "10.000 o más"; el valor exacto se obtiene con `_count`.
- `hits.hits[0]._source`: el documento en formato JSON.

### 5.2 Contar documentos: `_count`

```bash
curl -k -u "admin:$OSPASS" "$IDX/_count?pretty"
```

```text
GET opensearch_dashboards_sample_data_logs/_count
```

Respuesta: `count` es el total exacto de documentos del índice (14.074 del dataset, más los registros propios). `_shards` indica en cuántos shards se ejecutó la consulta y si alguno falló.

![Resultado de la consulta _count](imagenes/results.png)

### 5.3 Estructura del índice: `_mapping`

```bash
curl -k -u "admin:$OSPASS" "$IDX/_mapping?pretty"
```

```text
GET opensearch_dashboards_sample_data_logs/_mapping
```

Muestra cada campo con su tipo (`text`, `keyword`, `long`, `date`, `ip`, `geo_point`…). Por ejemplo, `host` es de tipo `text` y tiene el subcampo `host.keyword`, que es el que se usa para filtros exactos y agregaciones.

### 5.4 Configuración del índice: `_settings`

```bash
curl -k -u "admin:$OSPASS" "$IDX/_settings?pretty"
```

```text
GET opensearch_dashboards_sample_data_logs/_settings
```

Muestra `number_of_shards` (1), `number_of_replicas` (1), `creation_date` y `uuid`. La réplica se guarda en el segundo nodo del cluster.

### 5.5 Filtro específico: `term`

Primero se obtienen los valores reales del campo `host`:

```bash
curl -k -u "admin:$OSPASS" -X GET "$IDX/_search?pretty" -H 'Content-Type: application/json' -d '
{ "size": 0, "aggs": { "hosts": { "terms": { "field": "host.keyword" } } } }'
```

Luego se filtra por uno de ellos, por ejemplo `artifacts.opensearch.org`:

```bash
curl -k -u "admin:$OSPASS" -X GET "$IDX/_search?pretty" -H 'Content-Type: application/json' -d '
{
  "size": 1,
  "query": { "term": { "host.keyword": "artifacts.opensearch.org" } }
}'
```

```text
GET opensearch_dashboards_sample_data_logs/_search
{
  "size": 1,
  "query": { "term": { "host.keyword": "artifacts.opensearch.org" } }
}
```

> El valor `web-server-01` de los ejemplos de referencia no existe en este dataset. Hay que usar un host real, obtenido con la agregación anterior.

### 5.6 Faceted search con agregaciones

```bash
curl -k -u "admin:$OSPASS" -X GET "$IDX/_search?pretty" -H 'Content-Type: application/json' -d '
{
  "size": 0,
  "aggs": {
    "por_host":     { "terms": { "field": "host.keyword" } },
    "por_response": { "terms": { "field": "response.keyword" } }
  }
}'
```

```text
GET opensearch_dashboards_sample_data_logs/_search
{
  "size": 0,
  "aggs": {
    "por_host":     { "terms": { "field": "host.keyword" } },
    "por_response": { "terms": { "field": "response.keyword" } }
  }
}
```

Cómo leer la respuesta: en `aggregations.<nombre>.buckets`, cada bucket es un valor de la faceta (`key`) con su cantidad de documentos (`doc_count`). Es la misma información que muestran las listas del panel de facetas. Con `size: 0` no se devuelven documentos, solo los conteos.

### 5.7 Faceted search combinando filtros y agregaciones

Equivale a elegir en el dashboard País = `US` y *Last 7 days*, y ver cómo se reparten los resultados por host y por código HTTP:

```bash
curl -k -u "admin:$OSPASS" -X GET "$IDX/_search?pretty" -H 'Content-Type: application/json' -d '
{
  "size": 0,
  "query": {
    "bool": {
      "filter": [
        { "term":  { "geo.src": "US" } },
        { "range": { "timestamp": { "gte": "now-7d" } } }
      ]
    }
  },
  "aggs": {
    "por_host":     { "terms": { "field": "host.keyword" } },
    "por_response": { "terms": { "field": "response.keyword" } }
  }
}'
```

```text
GET opensearch_dashboards_sample_data_logs/_search
{
  "size": 0,
  "query": {
    "bool": {
      "filter": [
        { "term":  { "geo.src": "US" } },
        { "range": { "timestamp": { "gte": "now-7d" } } }
      ]
    }
  },
  "aggs": {
    "por_host":     { "terms": { "field": "host.keyword" } },
    "por_response": { "terms": { "field": "response.keyword" } }
  }
}
```

### 5.8 Relación entre el dashboard y la API

Cada panel del dashboard es una consulta `_search` por debajo:

| En el dashboard | En la API REST |
|---|---|
| Selector *Last 7 days* | `range` sobre `timestamp` con `now-7d` |
| Count | `hits.total.value` (o `_count` con el mismo rango) |
| Sum of bytes | Agregación `sum` sobre `bytes` |
| Barras por código HTTP | Agregación `terms` sobre `response.keyword` |
| Línea por sistema operativo | `date_histogram` sobre `timestamp` + `terms` sobre `machine.os.keyword` |
| Facetas | Filtros `term` dentro de `bool.filter` |

Consulta equivalente al panel *Total peticiones y bytes*:

```bash
curl -k -u "admin:$OSPASS" -X GET "$IDX/_search?pretty" -H 'Content-Type: application/json' -d '
{
  "size": 0,
  "track_total_hits": true,
  "query": { "range": { "timestamp": { "gte": "now-7d", "lte": "now" } } },
  "aggs": { "suma_bytes": { "sum": { "field": "bytes" } } }
}'
```

Para ver la consulta exacta de cualquier panel: menú del panel → **Inspect** → **View: Requests** → pestaña **Request**.

> **Nota sobre los números:** el rango *Last 7 days* se desplaza con el reloj, y al cargar el dataset de ejemplo OpenSearch ajusta las fechas al momento de la carga. Por eso los valores del dashboard cambian ligeramente con el tiempo y entre instalaciones. La validación correcta es comparar el panel y la consulta **en la misma instalación y en el mismo momento**. El total sin filtro de fecha (`_count`) sí es estable.

---

## Problemas comunes

| Síntoma | Solución |
|---|---|
| `Define OPENSEARCH_INITIAL_ADMIN_PASSWORD en el archivo .env` | Falta el `.env` en la raíz del proyecto ([sección 2](#2-configurar-la-contraseña-y-acceder)) |
| El contenedor se detiene con un error de contraseña | La contraseña no cumple los requisitos de complejidad |
| `max virtual memory areas vm.max_map_count [65530] is too low` | Aplicar el ajuste de `vm.max_map_count` ([sección 1.1](#11-prerrequisitos-solo-la-primera-vez)) |
| Contenedor en estado `Exited (137)` | Falta memoria RAM: cerrar aplicaciones y revisar con `free -h` |
| `permission denied ... docker.sock` | Agregar el usuario al grupo `docker` y volver a iniciar sesión |
| `curl: (35) ... handshake` o `connection reset` | OpenSearch aún está arrancando: esperar 1 o 2 minutos |
| El registro propio no aparece en el dashboard | Revisar que `timestamp` esté en UTC, en el pasado y dentro del rango de tiempo |
