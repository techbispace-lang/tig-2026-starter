# Cronograma sugerido — 2 semanas

**Hipotesis**: dedicar 8-10 horas semanales al proyecto.

---

## Semana 1 — Datos + analisis

### Dias 1-2 (3-4 hrs)
- Elegi tu municipio y pregunta.
- Bajate los limites administrativos de GeoBolivia.
- Pone el GeoJSON en `data/` y verifica que carga en el mapa.

### Dias 3-4 (3-4 hrs)
- Identifica las capas que necesitas (escuelas, salud, bosque, etc).
- Descargalas y limpialas (verifica SRID, geometrias).
- Documenta cada fuente con URL y fecha en `docs/fuentes.md` (lo creas).

### Dias 5-7 (3-4 hrs)
- Hace tu analisis (buffers, intersecciones, conteo, etc).
- Si usas GEE, guarda el script en `gee/script.js`.
- Anota la respuesta numerica concreta a tu pregunta.

**Checkpoint dia 7**: tenes la respuesta a tu pregunta + capas listas.

---

## Semana 2 — Plataforma + presentacion

### Dias 8-10 (3-4 hrs)
- Carga TODAS tus capas en `index.html`.
- Agrega popups, leyenda, controles.
- Probalo en celular real (no solo emulador).

### Dias 11-12 (2-3 hrs)
- Escribi el informe (template en `docs/informe-template.md`).
- Limites del proyecto + extension propuesta.

### Dia 13 (2 hrs)
- Publica en GitHub Pages.
- Probe la URL en una computadora distinta a la tuya.
- Comparte el link con un amigo no-tecnico y pedile feedback.

### Dia 14 (2 hrs)
- Ensaya la presentacion 2 veces, cronometrada.
- Prepara plan B (screenshots) por si la red del aula falla.

---

## Anti-patrones (que NO hacer)

| Anti-patron | Por que es malo |
|---|---|
| Empezar por el codigo del mapa | Sin datos, no podes probar nada. Empezas por datos. |
| Tratar de responder 3 preguntas | Vas a hacer 3 mediocres. Hace 1 bien. |
| Hacer el mapa hermoso y dejar el analisis para el final | El analisis es lo que vale, el mapa es el envase. |
| No probar en celular hasta el dia 14 | Vas a descubrir que la leyenda tapa el mapa. Probalo dia 8. |
| Inventar datos faltantes | Punto perdido directo. Documenta la falta, no la rellenes. |
