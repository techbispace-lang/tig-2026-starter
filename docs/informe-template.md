# Informe tecnico — Mini-Observatorio de [MUNICIPIO]

**Estudiante**: [Nombre]
**Carrera**: Ingenieria Geografica — 5to ano
**Materia**: Proyectos de Tecnologias de Informacion Geografica
**Fecha**: [DD/MM/AAAA]
**URL de la plataforma**: [https://...]

---

## 1. Contexto

[1-2 parrafos]

- ¿Por que elegiste este municipio? (relacion personal, oportunidad de mercado, problema observado)
- ¿Que sabias del municipio antes de empezar?
- ¿Quien seria el cliente real de este sistema?

---

## 2. Pregunta a responder

> **Pregunta**: [escribi la pregunta tal cual]

[3-5 lineas]

- ¿Por que esta pregunta importa?
- ¿Quien toma decisiones con esta respuesta?
- ¿Hoy como se responde (si es que se responde)?

---

## 3. Datos utilizados

Tabla obligatoria:

| Capa | Fuente | URL | Fecha descarga | Formato | SRID | Problemas detectados |
|---|---|---|---|---|---|---|
| Limite municipal | GeoBolivia | https://... | 2026-XX-XX | Shapefile | 4326 | Ninguno |
| Escuelas | INE | https://... | 2026-XX-XX | CSV | — | Faltan coordenadas en 12% |
| ... | ... | ... | ... | ... | ... | ... |

---

## 4. Metodologia

[1-2 paginas]

Describe paso a paso COMO procesaste los datos:

1. **Adquisicion**: como bajaste los datos.
2. **Limpieza**: que problemas detectaste y como los resolviste.
3. **Analisis**: que operaciones espaciales usaste (buffer, interseccion, NDVI, etc.).
4. **Visualizacion**: como decidiste los colores, simbolos, leyenda.

Incluye al menos UN diagrama (puede ser hecho a mano + foto).

---

## 5. Resultados

[1-2 paginas]

- Respuesta numerica concreta a tu pregunta.
- Capturas de pantalla del mapa con la respuesta.
- Tabla con los numeros clave (con contexto: absoluto + relativo).

Ejemplo:
> El 14% de las escuelas del municipio (12 de 84) estan a mas de 1 km del centro de salud mas cercano.
> Las 12 escuelas afectadas concentran 1,847 estudiantes (8.3% de la matricula total).

---

## 6. Limitaciones

[1/2 pagina]

Honestidad obligatoria:
- ¿Que datos te faltaron y como afecto el resultado?
- ¿Que supuestos hiciste? (ej: "asumi que las coordenadas de las escuelas son las del edificio, no del predio").
- ¿En que casos tu respuesta podria estar equivocada?

---

## 7. Propuesta de extension

[1/2 pagina]

Si tuvieras 1 mes mas y Bs 5,000 de presupuesto, ¿que mejorarias?

Pensa en:
- Series temporales (¿como evoluciona la respuesta en 5 anos?).
- Mas capas (clima, vialidad, riesgo).
- Validacion en campo (GPS, encuestas).
- Sistema de alertas automatico.

---

## 8. Reflexion personal

[1 parrafo]

- ¿Que aprendiste que NO sabias antes?
- ¿Que harias distinto la proxima vez?
- ¿Como cambio tu vision sobre el rol del ingeniero geografo?

---

## Anexos (opcional)

- Codigo del script de GEE (si usaste).
- Scripts SQL si trabajaste con PostGIS.
- Capturas adicionales.
- Tabla completa de datos procesados.

---

## Checklist antes de entregar

- [ ] Cite TODAS las fuentes con URL y fecha
- [ ] Documente al menos 2 problemas de datos
- [ ] El informe tiene 5-8 paginas (sin contar anexos)
- [ ] La URL publica funciona y abre en celular
- [ ] Probe la presentacion cronometrada (8 min)
- [ ] Plan B (screenshots) listo por si falla la red
