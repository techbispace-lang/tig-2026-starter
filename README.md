# Mini-Observatorio Municipal — Starter TIG 2026

> Plantilla para el **proyecto final** del curso de Proyectos TIG
> (Ing. Geografica, 5to ano)

Construi una plataforma web GIS de **1 sola pagina** que responda **1 sola pregunta** sobre el municipio que vos elijas.

---

## Que tenes que entregar (3 piezas)

| Pieza | Que es | Donde lo subis | Peso |
|---|---|---|---|
| URL publica | Tu mapa funcionando, abre en celular | GitHub Pages / Vercel / Netlify (gratis) | 40% |
| Informe tecnico | 5-8 paginas PDF | Drive o repo (carpeta `informe/`) | 30% |
| Presentacion | 8 min al "alcalde simulado" | En clase | 30% |

Fecha de entrega: **(la pone el docente)**

---

## Pasos para arrancar (30 min)

### 1. Forkea o clona este repo
```bash
git clone <este-repo>.git mi-observatorio-<TU-MUNICIPIO>
cd mi-observatorio-<TU-MUNICIPIO>
```

### 2. Elegi UNA pregunta
NO trates de responder varias. Elegi UNA del listado o inventa tu propia (consulta con docente):

1. *Que escuelas de mi municipio estan a mas de 1 km de un centro de salud?*
2. *Cuanto bosque perdio mi municipio entre 2020 y 2025?* (Sentinel-2 + GEE)
3. *Donde se concentran los focos de calor de los ultimos 90 dias?* (NASA FIRMS)
4. *Que barrios del casco urbano estan mas expuestos a inundacion por cercania a quebradas?*
5. *Cuanta superficie cultivable perdio el municipio en 10 anos por expansion urbana?*

### 3. Descarga datos reales
Mira `docs/datasets-bolivia.md` para la lista de fuentes gratis. **NO inventes datos**. Si una capa no existe, el informe debe decirlo.

### 4. Pone tus datos en `data/`
Reemplaza `data/ejemplo-municipio.geojson` con tu municipio real.

### 5. Edita `index.html`
Cambia el `center`, las capas y los textos. NO tenes que reescribir el codigo, solo adaptarlo.

### 6. Publica
GitHub Pages es lo mas facil:
```bash
git add . && git commit -m "feat: mi observatorio de <MUNICIPIO>"
git push
# Settings > Pages > Branch: main, Folder: / (root)
```
Tu URL queda como: `https://<usuario>.github.io/<repo>/`

---

## Estructura de carpetas

```
tig-2026-starter/
├── README.md                      # este archivo
├── index.html                     # mapa base — editar aqui
├── data/
│   └── ejemplo-municipio.geojson  # reemplazar por tu municipio
├── docs/
│   ├── datasets-bolivia.md        # de donde sacar datos
│   ├── rubrica.md                 # como te van a evaluar
│   ├── cronograma.md              # plan de 2 semanas
│   └── informe-template.md        # esqueleto del informe
├── LICENSE                        # MIT
└── .gitignore
```

---

## Mini-checklist antes de entregar

- [ ] La URL abre en celular sin errores
- [ ] El mapa tiene UN solo mensaje claro (no 5 capas amontonadas)
- [ ] La leyenda esta en castellano (NO en jerga GIS: "estres severo" SI, "NDVI 0.45" NO)
- [ ] Cite las fuentes de datos en el informe
- [ ] Documente las limitaciones (cobertura, fechas, exactitud)
- [ ] Probe que abre en navegador del laboratorio de la universidad
- [ ] El repo tiene un commit con tu nombre y CI/correo de estudiante

---

## Reglas anti-trampa (importantes)

1. **NO inventar datos**. Si una capa no esta, decilo. Datos falsos = 0 puntos.
2. **NO entregar PDF estatico**. El componente web es obligatorio.
3. **Citas obligatorias**: cada fuente con URL + fecha de descarga.
4. **El mapa debe responder UNA pregunta**, no ser un catalogo de capas.
5. **Trabajo individual o pareja** (no mas).

---

## Ayuda

- **Demo en vivo del docente**: en `presentaciones/demo-tig/` del repo del curso.
- **Stack recomendado**: MapLibre GL JS (visor) + GeoJSON o tiles MVT.
- **Tile server publico de Bispace para bases tematicas**: `https://tiles.bispace.tech/catalog`
- **Si te trabas**: abrir un issue en este repo o escribir al docente.

---

## Licencia

MIT. Hacelo tuyo. Si tu proyecto sale bueno, te van a ver consultoras y empresas. Esto es tu CV.
