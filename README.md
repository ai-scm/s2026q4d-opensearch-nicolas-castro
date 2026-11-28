# OpenSearch local: Dashboard, Faceted Search y API REST

Este proyecto levanta OpenSearch en local con Docker Compose y explora un dataset de ejemplo con un dashboard, búsqueda facetada y consultas a la API REST.

**Entorno:** Ubuntu · Docker Compose · OpenSearch 3.x

---

## 1. Levantar los contenedores

Prerrequisito, una sola vez (sin este ajuste, OpenSearch no arranca):

```bash
echo "vm.max_map_count=262144" | sudo tee /etc/sysctl.d/99-opensearch.conf
sudo sysctl --system
```

Para levantar el entorno, primero crea el `.env` (ver la sección 2) y luego, desde la raíz del proyecto, ejecuta:

```bash
docker compose up -d
docker compose ps
```

Se levantan 3 contenedores:

| Contenedor | Función | Puerto |
|---|---|---|
| `opensearch-node1` | Nodo del cluster; expone la API REST | 9200 |
| `opensearch-node2` | Segundo nodo; guarda las réplicas | interno |
| `opensearch-dashboards` | Interfaz web | 5601 |

Para apagarlo: `docker compose down` (con `-v` también se borran los datos).

---

## 2. Configurar la contraseña y acceder

Desde OpenSearch 2.12 no se usa `admin/admin`, así que hay que definir una contraseña propia. Crea un archivo `.env` junto al `docker-compose.yml`:

```ini
OPENSEARCH_INITIAL_ADMIN_PASSWORD=MiClave_Segura2026!
```

La contraseña debe tener mínimo 8 caracteres, con mayúscula, minúscula, número y símbolo. El `.env` está en `.gitignore`, así que no se sube al repositorio.

Carga la contraseña en la terminal y verifica el acceso (OpenSearch tarda 1 o 2 minutos en arrancar):

```bash
export OSPASS=$(grep OPENSEARCH_INITIAL_ADMIN_PASSWORD .env | cut -d= -f2-)
curl -k -u "admin:$OSPASS" "https://localhost:9200/_cat/nodes?v"
```

Después entra en **http://localhost:5601** con el usuario `admin` y tu contraseña.

---

## 3. Visualizaciones, dashboard y facetas

**Cargar los datos:** ve a **Home → Add sample data → Sample web logs → Add data**. Esto crea el índice `opensearch_dashboards_sample_data_logs` con 14.074 documentos.

**Visualizaciones:** ve a **Menú ☰ → Visualize → Create visualization** y crea estas tres:

| Tipo | Configuración |
|---|---|
| Metric | `Count` + `Sum` de `bytes` |
| Vertical Bar | X-axis: `Terms` sobre `response.keyword` |
| Line | X-axis: `Date Histogram` sobre `timestamp` · Split series: `Terms` sobre `machine.os.keyword` |

**Dashboard:** ve a **Menú ☰ → Dashboards → Create new dashboard → Add**, selecciona las 3 visualizaciones y guarda.

![Dashboard](imagenes/dashboard_before.jpeg)

**Facetas:** ve a **Visualize → Create → Controls** y agrega dos controles de tipo *Options list*, uno sobre `geo.src` (país) y otro sobre `response.keyword` (código HTTP). En *Options* activa *Use time filter* y *Update filters on each change*. Guárdalo y agrégalo al dashboard.

Para filtrar, combina las facetas con el selector de fechas. Por ejemplo: **Last 7 days** + País `US` + Código `404`.

![Dashboard con facetas](imagenes/dashboard_faceted.png)

---

## 4. Agregar un registro propio

Ve a **Menú ☰ → Dev Tools** y ejecuta lo siguiente. El `timestamp` debe ser la fecha actual en UTC y anterior a la hora actual:

```text
PUT opensearch_dashboards_sample_data_logs/_doc/mi-log-001?refresh=true
{
  "timestamp": "2026-11-27T17:55:00.000Z",
  "host": "www.mi-ejercicio.co",
  "response": "200",
  "extension": "html",
  "bytes": 500000,
  "machine": { "os": "ubuntu" },
  "geo": { "src": "CO", "dest": "US" },
  "tags": ["ejercicio", "manual"]
}
```

También puedes hacerlo con `curl`:

```bash
curl -k -u "admin:$OSPASS" -X PUT \
  "https://localhost:9200/opensearch_dashboards_sample_data_logs/_doc/mi-log-001?refresh=true" \
  -H 'Content-Type: application/json' \
  -d '{"timestamp":"2026-11-27T17:55:00.000Z","host":"www.mi-ejercicio.co","response":"200","extension":"html","bytes":500000,"machine":{"os":"ubuntu"},"geo":{"src":"CO","dest":"US"},"tags":["ejercicio","manual"]}'
```

Para comprobarlo, en el dashboard pulsa **Refresh** y filtra por País `CO` o busca `tags:ejercicio`.

![Dashboard con el registro propio](imagenes/dashboard_after.jpeg)

---

## 5. Consultas por API REST

Cada consulta se puede hacer con `curl` desde la terminal o desde **Dev Tools** con la forma corta (`GET <índice>/<endpoint>`).

```bash
IDX="https://localhost:9200/opensearch_dashboards_sample_data_logs"
```

**Un documento:**
```bash
curl -k -u "admin:$OSPASS" "$IDX/_search?size=1&pretty"
```

**Conteo total:**
```bash
curl -k -u "admin:$OSPASS" "$IDX/_count?pretty"
```

![Resultado de _count](imagenes/results.png)

**Estructura y configuración del índice:**
```bash
curl -k -u "admin:$OSPASS" "$IDX/_mapping?pretty"
curl -k -u "admin:$OSPASS" "$IDX/_settings?pretty"
```

**Filtro por host:**
```bash
curl -k -u "admin:$OSPASS" -X GET "$IDX/_search?pretty" -H 'Content-Type: application/json' \
  -d '{"size":1,"query":{"term":{"host.keyword":"artifacts.opensearch.org"}}}'
```

**Faceted search (agregaciones):**
```bash
curl -k -u "admin:$OSPASS" -X GET "$IDX/_search?pretty" -H 'Content-Type: application/json' \
  -d '{"size":0,"aggs":{"por_host":{"terms":{"field":"host.keyword"}},"por_response":{"terms":{"field":"response.keyword"}}}}'
```

**Faceted search con filtros y agregaciones:**
```bash
curl -k -u "admin:$OSPASS" -X GET "$IDX/_search?pretty" -H 'Content-Type: application/json' \
  -d '{"size":0,"query":{"bool":{"filter":[{"term":{"geo.src":"US"}},{"range":{"timestamp":{"gte":"now-7d"}}}]}},"aggs":{"por_host":{"terms":{"field":"host.keyword"}},"por_response":{"terms":{"field":"response.keyword"}}}}'
```

En las respuestas, `hits.hits[]._source` contiene los documentos, `hits.total.value` el número de coincidencias y `aggregations.<nombre>.buckets` los conteos por cada valor de la faceta.

> **Notas:**
> - Se usa `https` y `-k` porque la seguridad viene activa por defecto con certificados de demostración.
> - `web-server-01`, el host de los ejemplos de referencia, no existe en este dataset.
> - Los números del dashboard cambian ligeramente con el tiempo, porque el rango *Last 7 days* se mueve con el reloj.
