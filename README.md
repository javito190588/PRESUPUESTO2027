# Dashboard — Ley de Presupuesto 2027 · Gobierno Regional de San Martín

Tablero interactivo del presupuesto de gasto 2027 (PIA) del **pliego 459 – Gobierno Regional del Departamento de San Martín**, construido a partir del archivo `LeyPresupuesto2027_Gasto.xlsx`.

- **Total:** S/ 2,542,247,765 · 21 unidades ejecutoras
- **Proyectos de inversión:** 75 (S/ 562,233,579)

## Qué incluye

| Sección | Detalle |
|---|---|
| Filtros | Fuente de financiamiento, rubro, unidad ejecutora y genérica de gasto. Todo el tablero se recalcula. |
| Indicadores | Total y monto por fuente (Recursos Ordinarios, Recursos Determinados, Recursos Directamente Recaudados) con su porcentaje. |
| Buscador de proyectos | Búsqueda por **CUI** o por palabras del **nombre del proyecto** (sin importar tildes ni mayúsculas). Muestra unidad ejecutora, fuente y monto 2027. |
| Gráficos | Barras apiladas por unidad ejecutora y fuente; por rubro; por genérica de gasto; 10 funciones principales. |
| Tabla | Detalle por unidad ejecutora con monto por fuente, total y % del total. |

Al hacer clic en una unidad ejecutora, rubro o genérica, el tablero se filtra por ese valor. Los filtros y la búsqueda quedan en la URL, así que puedes compartir un enlace con una vista específica (por ejemplo `?fuente=5.%20RECURSOS%20DETERMINADOS&q=agua`).

## Estructura

```
.
├── index.html               # Página del dashboard
├── css/estilos.css          # Estilos (modo claro y oscuro)
├── js/app.js                # Lógica: filtros, cálculos, gráficos (D3 v7) y buscador
├── data/
│   ├── ppto.js              # Montos agregados (generado)
│   └── proyectos.js         # Proyectos de inversión con CUI (generado)
└── scripts/generar_datos.py # Genera data/*.js a partir del Excel
```

## Publicar en GitHub Pages

1. Crea un repositorio en GitHub y sube todos los archivos (o usa los comandos de abajo).
2. En el repositorio ve a **Settings → Pages**.
3. En **Build and deployment** elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guarda.
4. En uno o dos minutos el tablero estará en `https://<tu-usuario>.github.io/<nombre-del-repo>/`.

```bash
git init
git add .
git commit -m "Dashboard Ley de Presupuesto 2027"
git branch -M main
git remote add origin https://github.com/<tu-usuario>/<nombre-del-repo>.git
git push -u origin main
```

## Ver en tu computadora

Abre `index.html` directamente en el navegador (doble clic). Necesita conexión a internet solo para cargar la librería D3 desde jsDelivr.

## Actualizar los datos

Cuando tengas un Excel nuevo (por ejemplo, otro año o una versión actualizada con el mismo formato de columnas de la Consulta Amigable del MEF):

```bash
pip install pandas openpyxl
python scripts/generar_datos.py ruta/al/archivo.xlsx
```

Esto reescribe `data/ppto.js` y `data/proyectos.js`. Luego haz `git commit` y `git push`, y GitHub Pages se actualiza solo.

Columnas del Excel que usa el script: `EJECUTORA`, `FUENTE_FINANCIAMIENTO`, `RUBRO`, `CATEGORIA_GASTO`, `GENERICA`, `FUNCION`, `CATEGORIA_PPTAL`, `PROVINCIA_META`, `TIPO_PROD_PROY`, `PRODUCTO_PROYECTO` y `MONTO_PPTO`. El CUI se toma del código que antecede al nombre en `PRODUCTO_PROYECTO` (por ejemplo `2501142. MEJORAMIENTO DEL SERVICIO…`).

## Notas

- Los montos corresponden a la Ley de Presupuesto (Presupuesto Institucional de Apertura), en soles.
- Los porcentajes se calculan sobre el total con los filtros aplicados.
- Algunos códigos agrupan varias unidades ejecutoras (por ejemplo `2001621 · ESTUDIOS DE PRE-INVERSION`); en el buscador se listan todas.
