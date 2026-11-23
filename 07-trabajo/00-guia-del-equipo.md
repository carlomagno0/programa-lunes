# Guía del equipo de agentes (cómo se construye el programa)

Estado: `borrador` · Fecha: 2026-11-23

Este archivo es para los agentes que construyen el programa y para que Carlo vea cómo se trabajó. No es contenido para pacientes.

## Roles

- **Orquestador:** reparte el trabajo, mantiene la coherencia entre entregables, hace los commits y registra decisiones en `preguntas-y-decisiones.md`.
- **Revisor:** revisa cada entregable contra la lista de control de abajo antes de que llegue a Carlo. Devuelve hallazgos; no reescribe.
- **Constructores:** escriben cada entregable. No hacen commits (los hace el orquestador).

## Lectura obligatoria antes de escribir

1. `CLAUDE.md`, `README.md`, `00-empieza-aqui/` completo (encargo, lo-determinante, decisiones).
2. `02-programa-lunes/notas-carlo-2026-11-19.md` — **manda sobre todo lo demás**.
3. `06-reglas-y-limites/limites.md` (ojo: algunos documentos lo citan como `07-reglas-y-limites/`; la ruta real es `06-`).
4. `07-trabajo/01-mapa-del-programa.md` y `02-curriculo.md` en cuanto existan: son la arquitectura que todos siguen.
5. Lo específico de tu entregable (ver "Fuentes por tema").

## Fuentes por tema

| Tema | Dónde |
|---|---|
| Evidencia GLP-1 (medicina, nutrición, ejercicio, conducta) | `03-evidencia/investigacion-pubmed-glp1-2026-11-20.md` + `03-evidencia/papers/pubmed-2026-11-20/indice.tsv` (IDs ME, NU, EJ, CO, RG) |
| Herramientas conductuales Macklin (H1–H14) | `03-evidencia/macklin-method/herramientas-macklin-2026-11-20.md` |
| Noom: arquitectura, lecciones, motor de hábitos | `04-benchmark-noom/como-funciona-noom-y-como-replicarlo.md`, `03-evidencia/noom/informe-programa-noom.md`, `03-evidencia/noom/matriz-evidencia-papers-noom.md` (IDs N01–N50) |
| Artículos del equipo | `03-evidencia/fichas-articulos-externos.md` |
| Dudas reales de pacientes en México | `05-pacientes-mexico/necesidades-pacientes-glp1-mexico.md` (solo temas y conteos; nunca citar publicaciones ni P-códigos en contenido para pacientes) |

## Reglas que no se rompen (resumen; detalle en `limites.md`)

1. Nunca dosis, ajustes, conversiones (mg/mL/clics/unidades), ni "cuántos clics". Nunca recomendar, comparar ni invitar a conseguir marcas o medicamentos. Nunca prometer kilos, plazos ni "para siempre".
2. Todo lo clínico, nutricional o psicológico lleva la marca **"Pendiente de revisión profesional (médico / nutrióloga con cédula / psicóloga con cédula)"**.
3. "Terapia" solo la da psicología con cédula. Lunes da **acompañamiento conductual** y **psicoeducación**. Un coach no da terapia.
4. Toda señal de malestar, riesgo o foco rojo abre una **ruta a una persona** (se diseña junto con el contenido). Todo contenido emocional cierra con "cuándo pedir ayuda".
5. Cada afirmación de efectividad cita fuente y nivel de confianza. Sin fuente → **s/d**. Nunca inventar datos, citas, testimonios, nombres de profesionales ni teléfonos.
6. De Noom y Macklin: arquitectura y técnica sí; textos, listas, nombres de categorías, personajes, ilustraciones, colores verde/amarillo/naranja y marcas, no.
7. No reconstruir datos de pacientes ni buscar las publicaciones del grupo de Facebook.
8. No editar `01-` a `06-`. Errores en fuentes → anotarlos en tu reporte final para que el orquestador los registre.
9. Lenguaje: "es una enfermedad" siempre con su otra mitad: *no es tu culpa, y hay cosas concretas que sí dependen de ti*. Sin comida buena/mala, sin "fuerza de voluntad", sin vergüenza, sin rachas que castigan. Adherencia = seguir el plan acordado con su médico (un cambio o pausa indicados por el médico no es fracaso).

## Formato de citas

Al final de la afirmación: `[ID · tipo]`, por ejemplo `[CO45 · ensayo]`, `[NU02 · opinión (consenso)]`, `[RG11 · regulatorio]`, `[Michie 2011 · marco]`.

| Nivel en el repo | Tipo que se escribe |
|---|---|
| N1, N2, GA | `ensayo` (ECA, metaanálisis de ECA o guía con método sistemático) |
| N3, N4 | `asociación` (observacional, cohortes, casos, encuestas) |
| Modelos teóricos (COM-B, autodeterminación, Marlatt) | `marco` |
| N5, GB, recomendaciones sin estudio | `opinión` (aclarar si es consenso de expertos) |
| REG, FAB | `regulatorio` (ficha autorizada / fabricante) |
| Decisión de Carlo | `decisión de Carlo` |
| Nada | `s/d` |

Verifica que cada ID exista en el repo (índice, matriz o fichas). No cites lo que no puedas ubicar.

## Estados de cada archivo (primera línea después del título)

`borrador` · `listo para revisión de Carlo` · `aprobado` · `pendiente de revisión profesional`. Un archivo puede tener dos: p. ej. `listo para revisión de Carlo · contenido clínico pendiente de revisión profesional`.

## Propuesto vs decidido

Todo lo que no esté en "Confirmadas" de `00-empieza-aqui/decisiones.md` se escribe como **propuesta**. Cuando una decisión abierta afecte tu entregable, presenta 2–3 opciones con una recomendación y escríbela en una sección final "Decisiones para Carlo".

## Lenguaje y ejemplos

Español de México, frases cortas, sin jerga; si nombras una técnica, explícala. Ejemplos mexicanos reales: tortilla, frijoles de olla, nopales, huevo con salsa, pan dulce, tamales, la comida del domingo con la familia, la posada, "sírvete más", "no hagas el feo", la tiendita, el café con pan de la tarde, la fonda de la oficina, los tacos de la esquina.

## Lista de control del revisor

1. ¿Respeta las 9 reglas de arriba? (dosis, marcas, kilos, terapia, rutas, citas, Noom, privacidad).
2. ¿Cada afirmación de efectividad tiene `[ID · tipo]` real y verificable en el repo, o `s/d`?
3. ¿Lo clínico/nutricional/psicológico está marcado como pendiente de revisión profesional?
4. ¿Toda señal de malestar o riesgo tiene ruta a una persona?
5. ¿Es coherente con las notas de Carlo (cubre lo que la persona "va a poder hacer") y con el mapa/currículo?
6. ¿Distingue propuesta de decisión? ¿Presenta opciones donde hay decisiones abiertas?
7. ¿Español de México claro, con ejemplos mexicanos y sin moralizar la comida?
8. ¿Nada copiado ni parafraseado de cerca de Noom o Macklin?
9. ¿Está completo según el encargo (`00-empieza-aqui/encargo.md`)?
