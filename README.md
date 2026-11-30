# Activos Fijos

App web para registrar, consultar y reportar los activos fijos de las sociedades de AYNN - OROEXPRESS, por sociedad y joyería. Se accede en https://calidad025.github.io/activos-fijos/.

> Este README es **bitácora viva del proyecto**. Cada iteración suma una sección al final con lo que se hizo, las decisiones tomadas, problemas encontrados y pendientes. Está pensado para que cualquiera (incluyendo Claude en sesiones futuras) pueda recuperar contexto rápido.

## Arquitectura general

```
Navegador ──> index.html (GitHub Pages) ──> localStorage del navegador
                    │
                    └── Importar / Exportar Excel (SheetJS)
```

Hoy no hay backend: cada navegador guarda sus propios datos.

## Stack técnico

- **Frontend:** un solo `index.html` (HTML + CSS + JavaScript puro).
- **Excel:** SheetJS (`xlsx@0.18.5`) desde jsDelivr.
- **Almacenamiento:** `localStorage` (claves `af_sociedades`, `af_currentSociedad`, `af_joyerias`, `af_activos`).
- **Publicación:** GitHub Pages desde `github.com/calidad025/activos-fijos`, rama `main`.

## Decisiones de arquitectura clave

| Decisión | Razón |
|---|---|
| Consecutivos independientes por sociedad (número AF y código interno) | Requisito de Erica Mesa: cada sociedad lleva su propia numeración. |
| Base de datos central en server4 (planificada) | Erica Mesa (2026-11-30): guardar los datos de todas las sociedades en un solo lugar, con login y permisos. Datos financieros en infraestructura propia, según la política de infraestructura. |

## Iteraciones planificadas

| # | Objetivo | Estado |
|---|---|---|
| 0.1 | Importación crea la sociedad con el nombre del archivo; tablero por sociedad | 🔨 Lista para deploy |
| 1 | Base central en server4 (Python + PostgreSQL), login y roles | Pendiente (requiere TI) |
| 2 | Cargar la información de las demás sociedades a la base central | Pendiente |
| 3 | Búsquedas y reportes | Pendiente |
| 4 | Mejoras: depreciación, bajas, edición, historial de cambios | Pendiente |

## Bitácora de iteraciones

### Iteración 0.1 — La importación crea la sociedad y el tablero sigue a la sociedad elegida

| | |
|---|---|
| **Fecha** | 2026-11-30 |
| **Estado** | 🔨 Lista para deploy (push a GitHub Pages pendiente) |
| **Objetivo** | Al importar el Excel de Aburrá no se creó la sociedad: los 339 activos quedaron dentro de MERCANTIL DEL CAUCA S.A.S, que estaba vacía. Además, el tablero no se actualizaba al cambiar de sociedad. |

#### Qué se hizo
- [index.html](index.html), importación: la sociedad destino toma el nombre del archivo (sin extensión ni prefijo `ACTIVOS_FIJOS_`). Se confirma o edita en un cuadro antes de importar, y se crea si no existe. La comparación con las sociedades existentes ignora tildes, mayúsculas y puntuación.
- Las joyerías del Excel se agregan al Maestro de la sociedad. Si el archivo no trae codificación, se toma del código interno.
- El resumen de la importación muestra la sociedad destino (y si es nueva) y cuántas joyerías se agregaron.
- Al cambiar de sociedad se vuelve a pintar la pestaña visible (Listado, Resumen, Consecutivos, Maestro).
- Gestionar sociedades: muestra cuántos activos tiene cada una y un botón **Vaciar activos**, que borra los activos y conserva la sociedad y su Maestro.
- Se crearon este `README.md` y el `.gitignore` (política TI), que además ignora `*.xlsx`, `*.xls` y `*.csv` para no subir datos de las sociedades al repo.
- El remote `origin` se cambió de `git.aynn.pro/emesa/activos-fijos` a `github.com/calidad025/activos-fijos`, a pedido de Erica Mesa, para publicar en GitHub Pages.

#### Decisiones tomadas (con el usuario)
- **Erica Mesa:** el nombre de la sociedad es el nombre del archivo que se importa.
- **Erica Mesa:** los consecutivos son por sociedad (la app ya funcionaba así).
- **Erica Mesa:** la base central irá en el servidor de la empresa (server4). Se descartaron Google Sheets y Supabase/Firebase.
- **Erica Mesa:** el commit y el push los hace ella; Claude entrega el comando.

#### ⏳ Diferido — NO perder
- ⏳ **Corregir los datos de Aburrá en el navegador de Erica** — reimportar el Excel de Aburrá (crea su sociedad) y luego "Vaciar activos" en MERCANTIL DEL CAUCA S.A.S. Es una acción de la usuaria en su navegador, porque los datos viven en su localStorage.
- ⏳ **Base central en server4 (Iteración 1)** — bloqueada por TI: proyecto GitLab + runner, stack en Portainer, dominio y variables por environment. Implica volver el repo al GitLab corporativo y dejar GitHub Pages.
- ⏳ **Lotes de importación (mover o deshacer una importación)** — propuesto; se pospuso porque con el nombre por archivo ya no se mezclan sociedades. Retomar en la Iteración 1.
- ⏳ **Resumen por año de adquisición y por proveedor en el tablero** — propuesto; va con la Iteración 3 (reportes).
- ⏳ **Roles y usuarios** — falta que Erica Mesa defina quién usa la app y con qué permisos.
