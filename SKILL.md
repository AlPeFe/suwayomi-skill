---
name: suwayomi
description: Lanzar y gestionar Suwayomi Server (fork de Tachidesk) — manga reader autoalojado
version: 1.2.0
tags: [manga, server, java]
---

# Suwayomi Server

Servidor de lectura de manga (compatibilidad con extensiones de Tachiyomi).

## Ubicación y acceso

- Servidor corriendo en **Windows** (no en WSL), accesible desde WSL via gateway IP
- **URL desde WSL**: `http://172.26.240.1:4567`
- Puerto por defecto: `4567`
- Dashboard: `http://172.26.240.1:4567/library`

## API REST (Javalin)

La API responde en `/api/v1/`. Headers necesarios: `Accept: application/json`.

### Endpoints verificados (lectura):
```bash
# Datos de un manga
curl -s "http://172.26.240.1:4567/api/v1/manga/{id}" -H "Accept: application/json"

# Capítulos de un manga
curl -s "http://172.26.240.1:4567/api/v1/manga/{id}/chapters" -H "Accept: application/json"

# Buscar en una source
curl -s "http://172.26.240.1:4567/api/v1/source/{sourceId}/search?q=vagabond"
```

### Endpoints que NO funcionan (a fecha Abr 2026):
- `POST /api/v1/manga/{id}/library` — no responde (añadir a biblioteca)
- `PUT/PATCH /api/v1/manga/{id}` — no responde
- `GET /api/v1/library` — devuelve HTML (SPA), no JSON

### Fuentes disponibles:
```bash
curl -s "http://172.26.240.1:4567/api/v1/source/list" -H "Accept: application/json"
```

## Fuentes known (español)

| Source ID | Name |
|-----------|------|
| 2736232268051308623 | Bakaguya Scanlation (ES) |
| 7374498796507972405 | AnzManga (ES) |
| 8219271831795034464 | Biblio Panda (ES) |
| 6757330205319558057 | Bega Translation (ES) |

## Añadir manga a biblioteca — browser automation

Como el endpoint de API para añadir a library no funciona, usar **Playwright** para controlar la UI:

1. Navegar a la página del manga:
   ```
   http://172.26.240.1:4567/manga/{id}
   ```

2. Hacer snapshot para encontrar el ref del botón:
   ```
   browser_navigate(url="http://172.26.240.1:4567/manga/{id}")
   browser_snapshot(full=True)
   ```

3. Click en el botón "Add To Library" (el ref varía, buscarlo en el snapshot):
   ```
   browser_click(ref="e15")  # ejemplo
   ```

4. Verificar que el botón cambió a "In Library":
   ```
   browser_snapshot()
   ```

## Workflows completos

### Buscar manga y añadir a library

1. Ir a la source desired:
   ```
   http://172.26.240.1:4567/sources/2736232268051308623
   ```
2. Click "Popular" o "Latest" para listar manga
3. Click en el título del manga para ir a la página de detalle
4. Click "Add To Library"

### Ver estado de un manga (API)

```bash
curl -s "http://172.26.240.1:4567/api/v1/manga/1" | python3 -c "
import sys,json; d=json.load(sys.stdin)
print('inLibrary:', d.get('inLibrary'), '| Capítulos:', len(d.get('chapters',[])))"
```

### Ver capítulos de un manga (API)

```bash
curl -s "http://172.26.240.1:4567/api/v1/manga/1/chapters" | python3 -c "
import sys,json
chapters = json.load(sys.stdin)
for ch in chapters[:10]:
    print(f'Cap {ch[\"chapterNumber\"]}: {ch[\"name\"]}')"
```

### Descargar capítulos

En la página de detalle del manga:
- Botón "Download" → descarga todos los capítulos
- En la lista de capítulos, marcar capítulos con checkbox y luego click "Download"

## Lanzar (desde Windows, no WSL)

```bash
xvfb-run ~/.local/bin/AppRun --port 4567
```

O desde el acceso directo de Windows. No requiere Java del sistema — usa JRE bundled.

## Verificar que está corriendo

```bash
curl -s -o /dev/null -w "%{http_code}" http://172.26.240.1:4567
# Debe devolver 200
```

## Notas

- El servidor corre en **Windows**, no en WSL — `localhost:4567` desde WSL no funciona
- La IP de gateway WSL es `172.26.240.1` (ver con `ip route show | grep default`)
- La library es una SPA — el contenido está en IndexedDB del navegador, no disponible via API
- Para operaciones de escritura (añadir a library, marcar leído), usar browser automation o la UI web
- La API sí permite búsqueda en sources y lectura de datos de manga/capítulos
