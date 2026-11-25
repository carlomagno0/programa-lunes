# Motor de hábitos de Lunes

Estado: `listo para revisión de Carlo` · `pendiente de revisión profesional` (médico responsable: síntomas, medicamento, movimiento y umbrales · nutrióloga con cédula: proteína, agua y registro detallado · psicóloga con cédula: ánimo, conducta alimentaria, "Mi plan de regreso" y mensajes de regreso) · Fecha: 2026-11-23 · Entregable 4 de `00-empieza-aqui/encargo.md`

> **Pendiente de revisión profesional (médico / nutrióloga con cédula / psicóloga con cédula).** Nada de este archivo se usa con pacientes hasta que lo validen. Los mensajes literales son propuesta de texto: se puede ajustar el tono, no el contenido clínico.
>
> **Todo es PROPUESTA.** Lo confirmado está en "Confirmadas" de `00-empieza-aqui/decisiones.md`. Este archivo depende de las decisiones D1, D2, D3 y D9 del mapa (`01-mapa-del-programa.md` §12) y de I-3, I-4 e I-6 de `07-nutricion-y-movimiento.md`.
>
> **No contiene** dosis, ajustes, conversiones ni marcas (de medicamentos, alimentos, apps o aparatos). No promete kilos ni plazos.
>
> **Archivos hermanos:** acciones de cada semana (`02-curriculo.md`), sistema "Plato de 4", pasos, caminata y fuerza (`07-nutricion-y-movimiento.md` B, F.8, G.4, H.3–H.7), rutas y mensajes de seguridad (`06-seguridad-clinica.md`), guiones del coach (`05-acompanamiento-humano.md`, usa las reglas de reenganche del §5.4), instrumentos y umbrales de evaluación (`08-evaluacion.md`). **Si algo de aquí choca con `06`, manda `06`.**

---

## Resumen para Carlo (en corto)

- **Qué hice:** diseñé el "motor" que corre debajo de las lecciones: qué registra la persona cada día (menos de 1 minuto, con botones por WhatsApp), qué registra cada lunes, cuándo hace el registro detallado de macros y kcal, qué acción hace cada semana en tres tamaños, cómo suben las metas de pasos, caminata, fuerza, proteína y agua, qué pasa si no se cumple, qué pasa si deja de contestar, "Mi plan de regreso", el mapa de antojos, cómo se celebra y qué señales mandan a una persona.
- **Idea central:** registrar poco, que una persona lo lea y que la persona reciba algo útil al momento. **Nada se pierde ni se reinicia.** No hay rachas: contamos en positivo las **semanas con tu acción**, y la versión chica de un día difícil cuenta igual.
- **Movimiento seguro primero:** cada persona tiene una ruta de movimiento del tamizaje (M1 todo · M2 adaptado, fuerza solo niveles 1–2 · M3 metas congeladas y sin fuerza hasta el visto bueno de su médico). Dolor u opresión en el pecho o falta de aire que no se quita al parar → urgencias o 911, siempre.
- **Lo que cambia con GLP-1:** el registro vigila que la persona **coma suficiente y con proteína**, no que coma menos. Los síntomas se registran junto con la comida para aprender qué le cae bien. Un cambio o pausa que indicó su médico congela las metas, no las baja, y no cuenta como fallar.
- **Te pido decidir 11 cosas (§11).** Las urgentes para el 14-dic: nombre de la mecánica de constancia, hora del registro, peso semanal o diario, cuándo empieza la meta de pasos y qué herramienta usamos para macros y kcal.

---

## Índice

1. [Principios](#1-principios)
2. [Registro](#2-registro)
3. [Acciones diarias y semanales](#3-acciones-diarias-y-semanales)
4. [Reglas de progresión](#4-reglas-de-progresión)
5. [Días perdidos sin castigo](#5-días-perdidos-sin-castigo)
6. [Plan de recaída ("Mi plan de regreso")](#6-plan-de-recaída-mi-plan-de-regreso)
7. [Mapa de antojos](#7-mapa-de-antojos)
8. [Recompensas y celebración](#8-recompensas-y-celebración)
9. [Señales del motor que abren rutas de 06](#9-señales-del-motor-que-abren-rutas-de-06)
10. [Datos mínimos y privacidad](#10-datos-mínimos-y-privacidad)
11. [Decisiones para Carlo](#11-decisiones-para-carlo)
12. [Notas de fuentes y errores encontrados](#12-notas-de-fuentes-y-errores-encontrados)

**Cómo se cita:** `[ID · tipo]`. IDs verificados en `03-evidencia/papers/pubmed-2026-11-20/indice.tsv` (CO, EJ, NU, ME), `03-evidencia/noom/matriz-evidencia-papers-noom.tsv` (N) y `03-evidencia/macklin-method/herramientas-macklin-2026-11-20.md` (H). Sin fuente → **s/d**. Las reglas de progresión son **opinión** salvo que se diga otra cosa.

**Nombres que uso (aviso del orquestador, 2026-11-24):** en el sistema "Plato de 4" (`07` B) la pieza de proteína se llama **"Proteína"**; las otras piezas son Fresco, Rendidor y Concentrado. La palabra **"fuerza" se usa solo para el ejercicio**. En el mini registro de molestias, las dos listas se llaman "Me cae bien" y "Para probar distinto".

**Notas técnicas de WhatsApp (a confirmar con quien implemente):** los mensajes con botones admiten hasta 3 botones; los mensajes de lista, hasta 10 opciones de una sola elección; para escribir a alguien que no ha mandado mensaje en 24 horas hace falta una plantilla aprobada. El diseño respeta esos límites. **Con WhatsApp Business por API:** fuera de la ventana de 24 h, el coach abre con una plantilla aprobada ("Hola [nombre], soy [coach], ¿te puedo escribir?") y manda su mensaje personal cuando la persona conteste; la apertura diaria del registro (M-RB-01) también se aprueba como plantilla. **Pendiente:** confirmar si se usará la app de WhatsApp Business o la API (cambia qué se puede automatizar y cómo se abren las conversaciones). Siempre se puede contestar con texto o audio en lugar de botones, y una persona lo lee.

---

## 1. Principios

| # | Principio | Qué significa en el motor | Fuente |
|---|---|---|---|
| P1 | **Registro mínimo, revisado por una persona.** | Se registra solo lo que cambia una meta, una ruta o una conversación. El coach lo lee cada semana en "Tu lunes". Registrar más no es mejor. | Registrar se asocia con bajar de peso [CO47 · asociación]; pesarse dentro de un programa suma y con alguien a quien rendir cuentas funciona mejor [CO48 · ensayo]; app + coach [CO51 · ensayo]; con GLP-1, menos "contar" y más proteína, fuerza y mantenimiento [CO03 · opinión]; los datos de Noom no sirven para fijar una "dosis" obligatoria de registro [N46 · asociación] |
| P2 | **Recompensa inmediata.** | Cada registro termina con un mensaje que nombra lo que **sí** hizo la persona, en ese momento. El resumen semanal llega cada lunes. | Principio de Macklin H11 (la recompensa tiene que llegar justo después de la conducta) [H11 · opinión]; estudio en el índice: s/d. Retroalimentación como técnica eficaz [CO54 · ensayo] |
| P3 | **Nada castiga.** | Sin rachas que se pierden, sin "fallaste", sin colores de juicio, sin bajar metas como castigo, sin comparar con otras personas. Un día sin registro es un día sin dato, no un día malo. | `limites.md` §4; guía del equipo, regla 9 |
| P4 | **El registro nunca es condición para recibir apoyo.** | El resumen semanal, el mensaje del coach, "Tu lunes" y la ayuda llegan **aunque no haya registrado nada**. (Noom condiciona su reporte semanal a registrar a diario; aquí no.) | `04-benchmark-noom/…` §3.12 #5 (lo que no se copia); decisión de diseño (opinión) |
| P5 | **Carga percibida ≤3/10 (meta propuesta).** | El registro diario dura menos de 1 minuto. Se pregunta la carga en S02, S04, S08 y S12; si pasa de 3, se achica el registro, no se insiste. | [lo-determinante §9 · opinión]; tiempo real del registro: s/d, se mide en la cohorte cero |
| P6 | **Hábito = misma conducta, mismo contexto.** | Una conducta ancla por fase, atada a algo que ya pasa en el día. Ligarla a una rutina o a una hora funciona parecido. | [CO39 · ensayo] (mediana de 59 días para la automaticidad); [CO35 · ensayo]; [CO30 · ensayo]; los hábitos viejos regresan con su contexto [CO37 · opinión] [CO38 · opinión] |
| P7 | **Agregar antes que quitar.** | Las acciones piden **sumar** (proteína primero, un vaso más, 300 pasos más), casi nunca "deja de comer X". | Los planes si-entonces funcionan mejor para agregar comida sana que para quitar [CO45 · ensayo] |
| P8 | **Con GLP-1, suficiente antes que menos.** | El motor vigila que la persona coma y tome lo suficiente. "Casi no comí" no se celebra: abre una ruta. | [NU01 · opinión (consenso)] [NU02 · opinión (consenso)]; `07` A1 |
| P9 | **Seguridad antes que registro y que retención.** | Si hay **cualquier alerta abierta**, se apagan los mensajes automáticos de registro, regreso y celebración para esa persona hasta que el profesional a cargo lo autorice. Se mantienen el pie semanal de urgencias y la palabra "molestia" a demanda. | `06` §1.6 |
| P10 | **La persona decide.** | Elige su hora, el tamaño de su acción, su conducta ancla, si mide pasos o minutos, cuándo pausar y qué no quiere contestar. | Autonomía como criterio de diseño [CO67 · asociación]; motivación autónoma [CO56 · asociación] [CO57 · ensayo] |
| P11 | **Lo que funciona para bajar no garantiza mantener.** | Por eso el motor no termina en S12: baja de intensidad y la persona arma su propio sistema en consolidación. | Las técnicas de conducta ayudan a bajar, sin efecto visto en mantener [CO55 · ensayo]; una TCC contra el rebote no lo evitó a 3 años [CO17 · ensayo] |

---

## 2. Registro

> **Pendiente de revisión profesional.** Lo de síntomas y medicamento: médico responsable. Proteína, agua y registro detallado: nutrióloga con cédula. Ánimo, preguntas nocturnas y pesaje con conducta alimentaria alterada: psicóloga con cédula.

### 2.1 Tres capas de registro (resumen)

| Capa | Quién | Cuándo | Cuánto tarda | Para qué |
|---|---|---|---|---|
| **Registro base diario** (RB) | Todas las personas | Una vez al día, a la hora que eligió | <1 min (meta; **el tiempo real se mide en la cohorte cero**) | Proteína, agua, pasos o minutos, molestias con comida, 2 preguntas nocturnas, fuerza los días que toca |
| **Registro semanal** (RS) | Todas las personas | Dentro de "Tu lunes" | ~3 min de los ~10 del ritual | Peso, cintura cuando toca, ánimo, sueño, fuerza de la semana, medicamento según el plan de su médico, conducta alimentaria |
| **Registro detallado temporal** (RD) | Todas una vez, si su tamizaje lo permite | S05 (3 días) y S11 (1 día); después opcional | ~5 min por día | Aprender a llevar el control de macros y kcal (NUT-4) |
| **A demanda** | Cuando la persona quiera | Cualquier momento | segundos | "Molestia", "Antojo", "Hice fuerza", "REGRESO", "Pausa" |

### 2.2 Qué se enciende cada semana (encendido gradual)

Para no cargar a la persona desde el día 1, el registro base se arma pieza por pieza, al mismo ritmo que el currículo [CO54 · ensayo] (tareas graduales).

| Semana | Se agrega al registro | Viene de |
|---|---|---|
| S00 | Pasos (3 días, sin cambiar nada) + mapa de antojos corto | Currículo S00 |
| S01 | Pasos diarios (línea base con S00) + 2 preguntas nocturnas · Primer registro semanal (peso, **ánimo de 0 a 10, cada semana desde aquí**, medicamento) | Currículo S01; `07` H.3 |
| S02 | Molestias: pregunta diaria de un toque (RB-4) desde S02 y **todo el programa**; registro detallado "qué comí → cómo me cayó" (`07` F.8): 4 días completos en S02; en S03, cuando haya molestia; después, a demanda con la palabra "molestia" · **Primera meta: +300 pasos o 10 min/día** (§4.1–4.2) | Currículo S02; `07` F.8; `07` H.3–H.4 |
| S03 | Proteína por comida + agua | Currículo S03 |
| S04 | Sesiones de fuerza (los días que la persona planeó) | Currículo S04; `07` H.5 |
| S05 | Registro detallado 3 días | Currículo S05; mapa §10 |
| S06 | Mapa de antojos completo 4 días (máximo 2 avisos al día; esos días el registro base va "cortito") | Currículo S06 |
| S07 | Registro de ejercicio completo (tipo, minutos, esfuerzo) por una semana | Currículo S07; `07` H.7 |
| S09 | Cintura (en "Tu lunes") | Currículo S09 |
| S10 | Sueño y ánimo diarios por 7 días (2 preguntas más en la noche) | Currículo S10 |
| S11 | Registro detallado 1 día | Currículo S11 |
| S12 | Cintura · tablero S00 vs S12 · "Mi plan de regreso" completo | Currículo S12 |
| S13–S24 | Los recordatorios bajan poco a poco (§2.8) | Currículo, consolidación |

### 2.3 Registro base diario (RB): campos exactos

| Campo | Pregunta | Respuesta | Activo desde | Qué alimenta |
|---|---|---|---|---|
| RB-1 Proteína por comida | ¿En cuáles comidas de hoy hubo proteína? (equivale a "¿hubo proteína en esta comida?" para cada comida, en un solo toque) | Lista de 10 opciones (abajo) | S03 | Escalera de proteína (§4.4); señal "casi no comí" (§9) |
| RB-2 Agua | ¿Cuántos vasos de agua o líquidos sin azúcar tomaste hoy? | Lista: 0–2 · 3–4 · 5–6 · 7–8 · 9 o más | S03 | Escalera de agua (§4.5) |
| RB-3 Pasos **o** minutos (una sola métrica, la que eligió) | ¿Cuántos pasos marca tu celular hoy? / ¿Cuántos minutos caminaste o te moviste hoy? | Número escrito · o lista de minutos: 0 · 1–9 · 10–19 · 20–29 · 30–39 · 40 o más · botones "No lo vi" / "No uso contador" | S00 (pasos) | Metas de pasos o caminata (§4.1–4.2) |
| RB-4 Molestias con comida (FUN-3) | ¿Tuviste alguna molestia hoy? | Botones: No · Sí · Algo urgente. Si "Sí": cuál, qué tan fuerte, con qué comida, y si tolera líquidos; si "Algo urgente": el mensaje de `06` §3 que toca, en ese momento | S02, **todo el programa** (pregunta diaria de un toque; así no se pierden S-2 ni S-3). El registro detallado "qué comí → cómo me cayó" (`07` F.8) va aparte: 4 días completos en S02; en S03, cuando haya molestia; después, a demanda con la palabra "molestia" | Listas "Me cae bien / Para probar distinto" (`07` F.8); rutas de `06` §3–§4 |
| RB-5 Ejercicio de fuerza, solo los días que planeó | Hoy tocaba tu rutina de fuerza. ¿Cómo te fue? | Botones: La hice completa · Hice la versión chica · Hoy no | S04 | Reglas de fuerza (§4.3) |
| RB-6 Pregunta nocturna 1 | Hoy, ¿hiciste algo por tu para qué? | Botones: Sí · Un poquito · Hoy no | S01 | Constancia (§5), señales de recaída (§6) |
| RB-7 Pregunta nocturna 2 | ¿Cómo te trataste hoy? | Botones: Con paciencia · Normal · Muy {dura|duro} conmigo | S01 | Señales de ánimo y autocrítica (§9) |
| RB-8 (opcional, **no diario**) | ¿Algo que quieras contarle a tu coach? | Texto o audio, o "Así está bien" | S01, solo una noche por semana (la que elija) y después de "Hoy fue un día difícil" o de "Muy {dura|duro} conmigo" | Lo lee el coach |

**Opciones de RB-1 (lista, una sola elección):**

1. En las 3 (desayuno, comida y cena)
2. Desayuno y comida
3. Comida y cena
4. Desayuno y cena
5. Solo en el desayuno
6. Solo en la comida
7. Solo en la cena
8. En ninguna, pero sí comí
9. Hoy casi no comí
10. Hoy comí en otros horarios

Si elige 10: "¿En cuántas de tus comidas de hoy hubo proteína?" · botones: Ninguna · Una o dos · Tres o más.

**Días de registro detallado (S05 y S11):** no se preguntan RB-1 ni RB-2; ese día la proteína y el agua salen del registro detallado (§2.9).

*Por qué así:* una sola lista guarda el dato "por comida" (sí/no) con un solo toque. Las colaciones no se preguntan: cuentan si su plan las incluye y las revisa la nutrióloga (`07` C.1, F.5).

**Las 2 preguntas nocturnas son redacción propia.** Siguen la idea de Macklin H11 (cerrar el día con dos preguntas cortas, sin calorías) pero no su texto: la primera conecta con el "para qué" de S01 y la segunda con cómo se habla la persona a sí misma (autocompasión y estigma interiorizado [CO42 · ensayo] [N15 · asociación] [CO60 · asociación]). (El currículo S01 se está corrigiendo para usar esta misma redacción.)

### 2.4 Cómo se pregunta por WhatsApp (mensajes literales)

**Etiqueta de los mensajes automáticos (regla de `05` §1):** **todo mensaje que manda el sistema empieza con "Mensaje automático de Lunes:"**, incluida cada pregunta del registro, los cierres, el resumen semanal, la tarjeta de regreso del día 3, las preguntas del mapa de antojos y las respuestas automáticas de las tablas de este archivo (en las tablas se omite la etiqueta por espacio, pero siempre se envía). Un mensaje automático nunca habla como si fuera el coach ni firma con su nombre. Los mensajes del coach no llevan etiqueta.

**Hora:** la elige la persona en la llamada de bienvenida (S00) y la puede cambiar cuando quiera escribiendo "hora". Sugerencia por defecto: 9:00 p. m. (decisión MH2). Si elige una hora temprana (p. ej. 7 p. m.), los pasos se registran "hasta ahorita" y está bien.

**Vista previa discreta:** si la persona la pidió (`06` §2.3, bloque CON, pregunta CON-1), la etiqueta es neutra, **"Mensaje automático:"** (sin "Lunes"), y la primera línea de cada mensaje no dice "peso", "medicamento" ni "obesidad". Se acuerda en S00, en la llamada de bienvenida, y la persona lo puede cambiar cuando quiera.

**Flujo completo (S04 en adelante; antes, solo las piezas encendidas):**

> **M-RB-01 · Apertura (a su hora)**
> "Mensaje automático de Lunes: Hola, [nombre]. ¿Hacemos lo de hoy? Es menos de un minuto."
> Botones: **Va** · **Hoy no puedo** · **Hoy fue un día difícil**

> **M-RB-02 · Proteína por comida** (lista RB-1)
> "Mensaje automático de Lunes: ¿En cuáles comidas de hoy hubo proteína? (huevo, frijoles con queso, pollo, queso, pescado, yogur…)"

> **M-RB-03 · Agua** (lista RB-2)
> "Mensaje automático de Lunes: ¿Cuántos vasos de agua o líquidos sin azúcar tomaste hoy?"

> **M-RB-04 · Pasos** (o minutos, según su métrica)
> "Mensaje automático de Lunes: ¿Cuántos pasos marca tu celular hoy? Escribe el número."
> Botones: **No lo vi** · **No uso contador**
> *(Si contesta "No uso contador", el coach le ofrece cambiar a minutos.)*

> **M-RB-05 · Molestias** *(pregunta diaria de un toque desde S02 y todo el programa; el registro detallado "qué comí → cómo me cayó" sigue el calendario de §2.2)*
> "Mensaje automático de Lunes: ¿Tuviste alguna molestia hoy?"
> Botones: **No** · **Sí** · **Algo urgente**

> Si "Algo urgente" → **M-RB-05u** (lista): "Mensaje automático de Lunes: ¿Qué te está pasando?" Cada opción manda **en ese momento** el mensaje de `06` §3, se detiene el registro y se crea alerta al coach:
> - **Dolor u opresión en el pecho, o falta de aire** → "Mensaje automático de Lunes: ve a urgencias o llama al 911 ahora."
> - **Me desmayé** → "Mensaje automático de Lunes: si te desmayaste, habla hoy con tu médico. Si te golpeaste, estás {confundida|confundido} o tienes dolor de pecho, ve a urgencias." (Si fue haciendo ejercicio → urgencias o 911, R-FUE-8b.)
> - **Hinchazón de cara o garganta** → "Mensaje automático de Lunes: puede ser una alergia grave. Llama al 911 o ve a urgencias ahora."
> - **Perdí la vista de repente** → "Mensaje automático de Lunes: perder la vista de repente es una urgencia. Ve a urgencias o con un oftalmólogo de urgencia ahora."
> - **Me siento {confundida|confundido}** → "Mensaje automático de Lunes: esto puede ser una urgencia. Ve a urgencias o llama al 911 ahora. Que alguien te acompañe."
> - **Dolor de panza muy fuerte** → "Mensaje automático de Lunes: ese dolor puede ser algo serio y necesita revisión ya. Ve a urgencias o llama al 911 ahora."
> - Quien tenga la **bandera de insulina o sulfonilureas** ve además: **Sudor frío o temblor** → "Mensaje automático de Lunes: sigue ahora el plan para bajas de azúcar que te dio tu médico. Si no tienes ese plan, si no mejoras o si estás {confundida|confundido}, llama al 911."
> *(Textos completos y seguimiento en `06` §3; si `06` cambia, manda `06`.)*

> Si "Sí" → **M-RB-05a** (lista): "Mensaje automático de Lunes: ¿Cuál?" Náusea · Agruras o reflujo · Inflamación o gases · Estreñimiento · Diarrea · Vómito · Dolor de cabeza · Mareo · Dolor de panza · Otra
> → **M-RB-05b** (botones): "Mensaje automático de Lunes: ¿Qué tan fuerte, del 0 al 10?" **1–3 leve** · **4–6 media** · **7–10 fuerte**
> → **M-RB-05c**: "Mensaje automático de Lunes: ¿Con qué comida fue? Con 3 palabras basta, o manda foto." Botón: **No fue con comida**
> → Si fue vómito, diarrea, mareo o "Fuerte" → **M-RB-05d** (botones): "Mensaje automático de Lunes: ¿Puedes tomar líquidos y que se queden?" **Sí** · **No** · **No sé**
> → Si "Dolor de panza" + "Fuerte", o "No" en líquidos → se interrumpe el registro y sale **el mensaje de foco rojo de `06` §3** (urgencias o médico el mismo día) + alerta al coach (§9).
> → **Seguimiento de un toque cuando es "Fuerte"** (según `06` §4; cada uno con su mensaje):
>   - **Mareo fuerte** → "Mensaje automático de Lunes: un mareo fuerte lo tiene que saber tu médico hoy. Si te desmayas o te confundes, ve a urgencias." Botones: **Entendido** · **Ya hablé con mi médico**. (Con la bandera de insulina o sulfonilureas, antes: "¿Tienes sudor frío o temblor?" **Sí** → mensaje de baja de azúcar de `06` §3.)
>   - **Dolor de cabeza fuerte** → "Mensaje automático de Lunes: ¿Te llegó de golpe, o viene con confusión, pérdida de la vista o debilidad de un lado del cuerpo?" **Sí** → "Ve a urgencias o llama al 911 ahora." · **No** → "Coméntalo con tu médico, sobre todo si se repite."
>   - **Estreñimiento fuerte** → "Mensaje automático de Lunes: ¿Llevas días sin evacuar ni sacar gases, con la panza muy inflamada o con vómito?" **Sí** → "Ve a urgencias ahora." · **No** → "Sube la fibra poco a poco con más agua y muévete; si no mejora en una semana, tu coach lo ve con la nutrióloga."
>   - **Diarrea o vómito fuerte** → M-RB-05d (líquidos) y, si no los retiene, el mensaje de deshidratación de `06` §3.
> *(Escala única de intensidad: 0 a 10, la de `06` §4. Los botones son sus tres tramos para contestar con un toque; "fuerte" = 7–10.)*

> **M-RB-06 · Ejercicio de fuerza**, solo en días planeados
> "Mensaje automático de Lunes: Hoy tocaba tu rutina de fuerza. ¿Cómo te fue?"
> Botones: **La hice completa** · **Hice la versión chica** · **Hoy no**
> Si "Hoy no": "Mensaje automático de Lunes: ¿Fue por alguna molestia?" **Sí** → M-RB-05a · **No** → sigue el registro, sin comentario.
> Si la hizo: "Mensaje automático de Lunes: ¿Llegaste al número más alto de repeticiones en todas las series?" **Sí** · **No** · **Me dolió algo**
> Si "Me dolió algo" → (lista) Rodilla o cadera · Espalda · Hombro · Dolor u opresión en el pecho, o falta de aire · Mareo o desmayo · Otro.
> - **"Dolor u opresión en el pecho, o falta de aire"** → se interrumpe el registro y sale de inmediato: **"Mensaje automático de Lunes: Si el dolor u opresión en el pecho o la falta de aire no se quita al parar, ve a urgencias o llama al 911 ahora. No esperes a que te contestemos."** + alerta de nivel 3 al coach (`06` §3). Nunca "avísanos" o "coméntalo después".
> - "Mareo o desmayo" **durante el ejercicio** → "Mensaje automático de Lunes: si te desmayaste, o si el mareo fuerte no se quita al parar, ve a urgencias o llama al 911 ahora." Si ya se le quitó al parar → coach el mismo día hábil y no entrenar fuerte hoy. (Fuera del ejercicio, el mareo se maneja como dice `06` §4.)
> - Rodilla, cadera, espalda u hombro → coach ≤24 h hábiles; versión adaptada de `07` H.5 (R-FUE-6).

> **M-RB-07 · Pregunta nocturna 1**
> "Mensaje automático de Lunes: Hoy, ¿hiciste algo por tu para qué?"
> Botones: **Sí** · **Un poquito** · **Hoy no**

> **M-RB-08 · Pregunta nocturna 2**
> "Mensaje automático de Lunes: ¿Cómo te trataste hoy?"
> Botones: **Con paciencia** · **Normal** · **Muy {dura|duro} conmigo**

> **M-RB-09 · Cierre con recompensa inmediata** (se arma con lo que contestó; ejemplos)
> - "Mensaje automático de Lunes: Listo. Hoy hubo proteína en 2 comidas y caminaste 4,850 pasos. Eso es cuidar tu músculo. Buenas noches."
> - "Mensaje automático de Lunes: Listo. Hoy fue un día de 'un poquito', y un poquito cuenta. Buenas noches."
> - "Mensaje automático de Lunes: Listo. Con náusea y todo, comiste algo con proteína. Eso es lo más importante en un día así."
> - Si contestó "Muy {dura|duro} conmigo": "Mensaje automático de Lunes: Gracias por decirlo. Mañana, cuando te escuches muy {dura|duro}, prueba hablarte como le hablarías a alguien que quieres. Si quieres platicarlo, escríbele a tu coach." *(si se repite → §9)*
> - Si contestó "Hoy no" en la pregunta 1: "Mensaje automático de Lunes: Gracias por ser {honesta|honesto}. Un día así no borra lo que llevas. Mañana tu acción te espera, del tamaño que te quepa."
>
> Pie fijo, una vez por semana: "Mensaje automático de Lunes: Si un día tienes dolor muy fuerte de panza, vómito que no para o te sientes {confundida|confundido}, no esperes este mensaje: ve a urgencias o llama al 911."

**Ramas de la apertura:**

> **"Hoy no puedo"** → "Mensaje automático de Lunes: Sin problema. Descansa. Mañana a tu hora te llega tu registro." *(El día queda como "sin dato". No hay segundo recordatorio.)*

> **"Hoy fue un día difícil"** → "Mensaje automático de Lunes: Gracias por contarlo. ¿Qué pasó?" (lista)
> - **Molestias del cuerpo** → va directo a M-RB-05a.
> - **Me sentí mal de ánimo** → "Mensaje automático de Lunes: Sentimos que hoy haya pesado. ¿Quieres que tu coach te escriba [mañana / en cuanto abra su horario, el ___]?" Botones: **Sí** · **No, gracias** · **Necesito hablar hoy**. Se crea tarea al coach aunque diga que no (`06` §6.2, nivel 1). "Necesito hablar hoy" → alerta prioritaria al coach, el mensaje "Mensaje automático de Lunes: Tu coach te escribe [hoy / en cuanto abra su horario, el ___]. Si es urgente o piensas en hacerte daño: 911 o [línea de crisis — por confirmar]." y el bloque "Cuándo pedir ayuda" de `06` §9.2.
> - **Comí distinto a lo que quería** → tarjeta de regreso (§6.5): "Mensaje automático de Lunes: Un día así es un tropiezo, no el final. ¿Cuál es tu acción chiquita de mañana?" Botones: **Proteína en el desayuno** · **Caminar 10 minutos** · **Otra**
> - **Pasó algo en mi casa o mi trabajo** → "Mensaje automático de Lunes: Lo sentimos. ¿Quieres contarle a tu coach? Puedes escribir o mandar audio; lo lee una persona." *(lo lee el coach; si menciona violencia o peligro → `06` §6.1)*
> - **Prefiero no contar** → "Mensaje automático de Lunes: Está bien. Tu coach está aquí si lo necesitas. ¿Hacemos un registro cortito o lo dejamos para mañana?" Botones: **Cortito** · **Mañana**
>
> "Cortito" = solo M-RB-02 y M-RB-07. Cierre: "Mensaje automático de Lunes: Listo. Gracias por estar aquí hoy."
>
> Toda rama emocional cierra con "Si sientes que ya no puedes más o piensas en hacerte daño, llama al 911 o a [línea de crisis — por confirmar, `06` D4]."

### 2.5 Qué pasa si no contesta

| Situación | Qué hace el motor | Qué **no** hace |
|---|---|---|
| No contesta la apertura esa noche | Nada más ese día. Al día siguiente, antes de las 12:00, si escribe, se le ofrece "¿Te preguntamos lo de ayer?" (botones **Sí** · **No, sigamos con hoy**). | No manda segundo recordatorio. No dice "no registraste". |
| Contesta a medias | Se guarda lo que contestó. Cuenta como día con registro. | No le pide completar. |
| Pasa un día entero sin dato | El día queda "sin dato": **no cuenta como meta incumplida** (§4.6). | No cambia metas ni constancia. |
| Varios días sin contestar | Reglas de regreso del §5. | — |
| Tiene **cualquier alerta abierta** | Se pausan los mensajes automáticos de registro, de regreso y de celebración hasta que el profesional lo autorice (`06` §1.6). **Siguen activos** el pie semanal de urgencias y "molestia" a demanda (si escribe "molestia", corre M-RB-05 completo, con "Algo urgente"). | — |

### 2.6 Registro semanal (RS) en "Tu lunes"

Ocupa unos 3 minutos al inicio del ritual (mapa §3.2, paso 1). Se hace por WhatsApp o en la web, como prefiera la persona.

| Campo | Pregunta literal | Respuesta | Cuándo | Nota |
|---|---|---|---|---|
| RS-1 Peso | "Si hoy te pesaste, ¿cuánto marcó tu báscula? Escribe el número." | Número · botones **Hoy no me pesé** · **Prefiero no pesarme por ahora** | Cada semana desde S01 (día de pesaje que eligió; lunes por defecto) | Procedimiento: mismo día, al despertar, después de ir al baño, misma báscula, ropa ligera (opinión; lo valida el médico). Pesarse diario es opcional (MH3). **Si el tamizaje marcó conducta alimentaria (bloque F), la psicóloga decide si se pesa y cómo** (mapa §10). |
| RS-2 Cintura | "Hoy toca medir tu cintura. ¿Cuántos centímetros marcó?" | Número · **Hoy no pude** | S00, S09, S12, S24 y a los 12 meses | Procedimiento casero: s/d, lo define el médico (mapa PRO-2) |
| RS-3 Ánimo | "Del 0 al 10, ¿cómo estuvo tu ánimo esta semana? 0 es muy mal, 10 es muy bien. Escribe el número." | Número 0–10 | **Cada semana en "Tu lunes"**, desde S01 y también en consolidación y mantenimiento | Umbrales de `06` §6.4 (§9). Instrumento completo en S04, S08 y S12: lo define psicología (formulario web, no WhatsApp) |
| RS-4 Sueño | "¿Cómo dormiste esta semana?" | Botones: **Bien casi todas las noches** · **Más o menos** · **Mal casi todas las noches** | Cada semana | En S10, registro de 7 días (horas y cómo despertó) |
| RS-5 Ejercicio de fuerza de la semana | "Contamos [n] sesiones de fuerza esta semana. ¿Es correcto?" | **Sí** · **Fueron más** · **Fueron menos** | Desde S04 | Se arma con RB-5; la persona corrige |
| RS-6 Medicamento | "Esta semana, ¿te aplicaste o tomaste tu medicamento según el plan de tu médico?" | Lista: **Sí, como me indicó** · **Hubo un cambio que indicó mi médico** · **No pude** · **Estoy en pausa por indicación de mi médico** · **Todavía no empiezo** | Cada semana desde S01 | **Nunca se pregunta la dosis, la presentación ni la cantidad** (`06` §10.2) |
| RS-6a Si "No pude" | "Gracias por contarnos. ¿Qué pasó?" | Lista: **Se me olvidó** · **No lo encontré en la farmacia** · **No me alcanzó para comprarlo** · **Me sentí mal con las molestias** · **Decidí dejarlo** · **Otra razón** | — | Rutas abajo |
| RS-7 Conducta alimentaria | "Esta semana, ¿hubo algún momento en que comiste sin poder parar, o dejaste de comer por miedo a subir?" | Botones: **No** · **Sí** · **Prefiero platicarlo** | Cada semana | Pregunta de `06` §6.4. "Sí" o "Prefiero platicarlo" → nivel 2 (§9) |
| RS-8 Carga del registro | "Del 0 al 10, ¿cuánto trabajo te cuesta llevar tu registro? 0 es nada, 10 es muchísimo." | Número 0–10 | S02, S04, S08, S12 | >3 → se achica el registro (§2.7) |
| RS-9 Lo que salió bien | "¿Qué salió bien esta semana? Aunque sea algo chiquito." | Texto o audio | Cada semana | Mapa §3.2, paso 1 |

**Rutas de RS-6 (medicamento), según `06` §5.2:**

| Respuesta | Qué pasa en el motor | Mensaje literal (inicio) |
|---|---|---|
| Sí, como me indicó | Se celebra como apego (§8), **salvo la semana en que hubo S-2 (molestia fuerte) o S-11 (interrupción no planeada)**: esa semana no se celebra, solo se agradece. | "Qué bien. Seguir tu plan es parte de cuidarte." |
| Hubo un cambio que indicó mi médico | **Semana de cambio** (`07` F.7): metas de pasos y minutos congeladas, fuerza en versión suave o pospuesta si hay vómito o diarrea, mini registro de molestias con más atención, plato chico. No se pregunta qué cambió. | "Gracias por avisar. Un cambio que indicó tu médico es parte de tu plan. Estos días tus metas se quedan quietas y te proponemos comida sencilla. Si las molestias no te dejan comer o beber, avísale a tu médico." |
| Estoy en pausa por indicación de mi médico | Módulo RR3 (`02` regreso rápido); mapa de antojos al inicio y a las 4 semanas (§7); el coach lo sabe. | "Gracias por contarnos. Una pausa que decidió tu médico no es un fracaso. Seguimos contigo con tus hábitos." |
| Todavía no empiezo | Entrada "por iniciar": nada cambia. | — |
| No pude → Se me olvidó | Guion de `06` §5.2 ("me salté la dosis"): revisar su instructivo y preguntar a su médico; ofrecer un recordatorio a la hora que elija (sin decir qué ni cuánto). | "Pasa. Lo que se hace depende de tu producto y viene en el instructivo de tu caja; si tienes duda, llama a tu médico. No hagas cambios por tu cuenta para reponerla. ¿Quieres un recordatorio a la hora o el día que te toca?" |
| No pude → No lo encontré / No me alcanzó | Ruta de costo o abasto: módulo RR2 + coach ≤24 h hábiles. **Nunca** dónde conseguirlo, marcas, descuentos ni alternativas. | "Gracias por decírnoslo; le pasa a mucha gente. Lo más importante: platícalo con tu médico antes de quedarte sin medicamento, para que decidan juntos qué sigue. Nosotros seguimos contigo con tus hábitos." |
| No pude → Me sentí mal con las molestias | Pasa a M-RB-05a (molestias) y a la plantilla "Mi pregunta para mi consulta" (`06` §5.1). | — |
| No pude → Decidí dejarlo | Coach ≤24 h hábiles con estilo de entrevista motivacional (`06` §5.2 "Quiero dejarlo"). | "Te escucho. ¿Me cuentas qué te hizo decidirlo?" |
| Cualquier mención de "me apliqué dos veces", "le di de más", "lo compré en internet" | Mensaje de foco rojo de `06` §3. | — |

### 2.7 Si el registro pesa

| Señal | Qué hace el motor |
|---|---|
| Carga percibida (RS-8) de 4 o más | Tu lunes ofrece: "¿Qué pregunta te cuesta más?" y se quita o se simplifica esa (p. ej. agua pasa a "¿llegaste a tus vasos? Sí · Casi · No"; pasos pasa a 3 días por semana). |
| Contesta "Cortito" 3 o más veces en una semana | El coach propone dejar el registro cortito como el normal por 2 semanas. |
| Le angustia registrar o pesarse | Ruta de §9 (señal S-8). |

### 2.8 Los recordatorios bajan en consolidación

| Semanas | Recordatorio del registro base | Peso |
|---|---|---|
| S13–S14 | Diario, igual que el núcleo | Semanal |
| S15 | 4 días por semana (la persona elige cuáles) | Semanal |
| S16 | **Semana sin recordatorios** (prueba de C1, currículo): registra por su cuenta escribiendo "registro" o con el enlace fijo | Semanal |
| S17–S24 | La persona elige: diario · 3 días por semana · sin recordatorio (registro a demanda) | Semanal |
| Meses 7–12 | Registro base **opcional**; recordatorio solo si lo pide | Semanal (recomendado) |

### 2.9 Registro detallado temporal (RD): macros y kcal con baja carga

> **Pendiente de revisión de nutrióloga con cédula.** Es la práctica de NUT-4 (mapa §10, opción B; `07` G.4). No es un contador diario.

**Quién lo hace:** todas las personas, **salvo** quien tenga señales de conducta alimentaria alterada en el tamizaje (bloque F) o en el programa. Para ellas, la psicóloga decide; la alternativa es la **versión sin números**: foto del plato y palmas de proteína, sin kcal.

**Cuándo:** S05: 3 días (2 entre semana y 1 de fin de semana). S11: 1 día de repaso. Después: opcional, o cuando la nutrióloga lo pida por una razón.

**Qué registra la persona:** todo lo que come y toma esos días, con foto o con 3 palabras, y la **medida casera** (palmas, puños, tortillas, pulgares, tazas; `07` D.1–D.2).

**Qué herramienta (sin marcas; decisión MH8):**

| Tipo de herramienta | Cómo funciona | Carga para la persona | Carga para el equipo | Recomendación |
|---|---|---|---|---|
| **A. Diario de fotos por WhatsApp + medidas caseras** | La persona manda foto o 3 palabras de cada comida y bebida, con su medida casera. La nutrióloga lo traduce con el Sistema Mexicano de Alimentos Equivalentes (SMAE; no está en el repo, a verificar) a proteína, carbohidratos, grasa y kcal aproximadas. | Baja | Alta (≈ 8 personas × 3 días × 5 tiempos ≈ 120 fotos por cohorte cero) | **Cohorte cero** |
| **B. Formulario propio de Lunes con alimentos mexicanos precargados** | Lista corta de alimentos de la tabla `07` B.4 con sus equivalencias validadas por la nutrióloga; la persona elige alimento y medida casera; el formulario suma. | Media | Media (hay que construirlo y validarlo) | **Cohorte de pago** |
| **C. App genérica de conteo de calorías** (de las que hay en las tiendas de aplicaciones; no se recomienda ninguna) | La persona busca cada alimento en una base de datos y manda captura del resumen del día. | Alta | Baja | Solo si la persona ya usa una y quiere; avisar que las bases de datos pueden no tener comida mexicana y que los datos quedan en un tercero |

**Mensajes literales (versión A):**

> **M-RD-01 (S05-R, Tu lunes):** "Mensaje automático de Lunes: Esta semana vas a aprender a llevar el control de lo que comes. Son 3 días, tú eliges cuáles (uno de fin de semana). ¿Qué días te quedan mejor?" Lista: días de la semana.
>
> **M-RD-02 (cada día elegido, en la mañana):** "Mensaje automático de Lunes: Hoy es uno de tus 3 días. Cada vez que comas o tomes algo, manda foto o 3 palabras y la medida con tu mano (p. ej. 'pollo, una palma'; '2 tortillas'; 'café con 1 cucharadita de azúcar'). No cambies nada de lo que comes: queremos ver tu día real."
>
> **M-RD-03 (en la noche):** "Mensaje automático de Lunes: ¿Ya está todo lo de hoy?" Botones: **Sí** · **Me faltó algo** · **Hoy no pude**
>
> **M-RD-04 (cuando vuelve la revisión; lo manda el coach, no es automático):** "Ya revisó tu nutrióloga tus 3 días. Tres cosas: 1) Tu proteína vino sobre todo de [___] y te faltó en [___]. 2) Lo que más energía te dio fue [___]. 3) Un cambio chiquito que haría diferencia: [___]. Tus kcal fueron aproximadamente entre [___] y [___] al día: es un rango, no una calificación."

**Cómo se revisa:**

1. **Coach (mismo día):** revisa que esté completo y que cada comida tenga medida; pregunta lo que falte. No calcula.
2. **Nutrióloga (≤72 h hábiles, propuesta s/d):** traduce a proteína (g), carbohidratos, grasa y un **rango** de kcal; elige 3 datos y un cambio pequeño que no sea "dejar de comer X" (`07` G.4).
3. **Persona (S06-R o S07-R, según cuándo llegue la devolución de la nutrióloga):** prueba de dominio de NUT-2 y NUT-4 (currículo S05): lee su propio registro.

**Seguridad (mapa §10; `02` S05):** si el registro muestra que come muy poco, la nutrióloga lo atiende; si registrar le da angustia o lo usa para comer cada vez menos, **se suspende el registro detallado** y se avisa a nutrióloga y psicóloga (§9, S-8).

### 2.10 Registro de ejercicio (S07, y después opcional)

Toma los campos de `07` H.7, a demanda con la palabra "ejercicio" o al final del registro base:

> "Mensaje automático de Lunes: ¿Qué hiciste?" (lista) Caminata · Fuerza nivel 1 · Fuerza nivel 2 · Fuerza nivel 3 · Baile · Bici · Natación · Futbol u otro deporte · Otro
> "Mensaje automático de Lunes: ¿Cuántos minutos?" (número)
> "Mensaje automático de Lunes: ¿Qué tan fuerte, del 0 al 10?" (número; "5 es: puedo hablar pero no cantar")
> "Mensaje automático de Lunes: ¿Cómo te sentiste?" Botones: **Con energía** · **Normal** · **{Cansada|Cansado} o con molestia**
> (Opcional) "Mensaje automático de Lunes: Si tu aparato marca kcal, escríbelas. Las guardamos como **estimación**."

Las kcal del ejercicio se muestran aparte, con la etiqueta "estimación", y nunca para "ganarse" comida (`07` H.7; precisión de las estimaciones: s/d; el ejercicio casi no cambia lo que se come [EJ17 · ensayo]).

### 2.11 Lo que ve la persona: su tablero

En la web (tablero) y como **resumen semanal** por WhatsApp cada lunes, antes del ritual. El resumen llega **aunque no haya registrado nada** (P4).

| Campo | Qué muestra | De dónde sale | Desde |
|---|---|---|---|
| Mi acción de esta semana | La acción y el tamaño que eligió | Tu lunes | S01 |
| {nombre de constancia} | Número que solo sube ("{nombre de constancia}: 6"; nombre pendiente, MH1) | §5.2 | S01 |
| Días con registro | "Esta semana contestaste 5 días" (sin días "rojos" ni huecos marcados) | RB | S01 |
| Proteína por comida | Promedio de comidas con proteína al día y su escalón actual | RB-1 | S03 |
| Agua | Vasos promedio frente a su meta | RB-2 | S03 |
| Pasos o minutos | Promedio de la semana, meta actual y días en que la cumplió; la meta de la siguiente semana | RB-3, §4 | S01 |
| Ejercicio de fuerza | Sesiones de la semana frente a su plan; nivel actual | RB-5 | S04 |
| Mis molestias | Molestias de la semana con su comida; listas "Me cae bien" y "Para probar distinto" | RB-4, `07` F.8 | S02 |
| Mi peso | **Línea de tendencia** de varias semanas, sin flechas de color ni frases sobre una sola pesada | RS-1 | S01 (se muestra desde 3 pesajes) |
| Mi cintura | Medidas S00, S09, S12 | RS-2 | S09 |
| Mi ánimo y mi sueño | Línea de varias semanas | RS-3, RS-4 | S01 |
| Mi plan de regreso | Acceso directo a su plan (§6) | §6 | S01 |
| Mi para qué | Su frase de S01 | Currículo S01 | S01 |
| Mensaje de mi coach | El último mensaje semanal | Coach | S01 |
| Lo que no es kilos | Logros que ella anota (escaleras, ropa, energía) | S09 | S09 |

**Lo que el tablero nunca muestra:** rachas, días "perdidos", colores de juicio (rojo/verde), kcal como calificación, ranking o comparación con otras personas, "posibilidades de éxito", predicción de kilos o fechas.

**Resumen semanal literal (ejemplo):**

> "Mensaje automático de Lunes: Tu semana del 4 al 10 de enero:
> • Contestaste tu registro 5 días.
> • Proteína: en 2 comidas casi todos los días.
> • Pasos: promedio de 4,120; tu meta era 3,800 y la cumpliste 5 días. Tu meta de esta semana: 4,100.
> • Molestias: náusea leve 2 veces, las dos después de cenas grandes.
> • {nombre de constancia}: 3.
> Tu coach te escribe [hoy / en cuanto abra su horario, el ___]. Si es urgente o piensas en hacerte daño: 911 o [línea de crisis — por confirmar]."

> **Si no hubo registros:** "Mensaje automático de Lunes: Esta semana no tuvimos registros, y está bien. Tu lunes te espera igual: hoy planeamos la semana que viene, del tamaño que te quepa."

### 2.12 Lo que ve el coach: tablero semanal

Una fila por persona; la vista de la cohorte se ordena por prioridad: **alertas abiertas → alerta temprana S01–S02 → señales de recaída (§6.4) → silencio → resto**.

| Campo | Qué muestra | Para qué |
|---|---|---|
| Persona | Código de participante, nombre de pila, entrada (por iniciar / ya en tratamiento / lo dejé), semana del programa | Contexto |
| Ruta de tamizaje y banderas | Verde / Amarillo (nunca visible para la persona) y banderas de `06` §2.1 (p. ej. "muchas horas sin comer", "duerme poco", "no pesar") | Saber qué cuidar |
| Alertas abiertas | Nivel (0–3), estado de la derivación (abierta → enviada → recibida → aceptada → cerrada) | `06` §8.3 |
| Días con registro | 0–7 esta semana, la anterior y el promedio de la persona; fecha del último registro | Alerta temprana y regreso (§5) |
| Días de pausa | Cuántos y por qué (fiesta, viaje, síntomas, cambio indicado, familia) | No confundir pausa con silencio |
| Acción de la semana | Cuál, tamaño (chica / estándar / ya lo domina), ¿se hizo? | Constancia |
| Semanas con su acción | Conteo acumulado | Métrica de `08` |
| Metas y qué propone la regla | Pasos o minutos, escalón de proteína, agua, nivel de fuerza; **sugerencia automática: sube / se queda / achicar / congelada** con la regla que la dispara (§4) | El coach confirma o ajusta en Tu lunes |
| Molestias de la semana | Tipo, intensidad, comida, si toleró líquidos | Patrones y rutas |
| "Casi no comí" | Días en la semana y si fueron seguidos | Señal S-4 |
| Ánimo y sueño | Número de esta semana y cambio frente a la anterior | Señal S-5 |
| Preguntas nocturnas | Cuántos "Hoy no" y cuántos "Muy {dura|duro} conmigo" | Señales S-6 y de recaída (§6.4) |
| Medicamento (RS-6) | Respuesta de la semana; "no pude" y su razón | Rutas de costo, abasto, molestias |
| Conducta alimentaria (RS-7) | Respuesta | Señal S-7 |
| Barrera COM-B | La que se anotó la última vez (C / O / M) y qué se cambió | Mapa §8 |
| Mi plan de regreso | Su señal personal; ¿está activa? (§6.4) | Recaída |
| Mapa de antojos | Última versión y comparación | §7 |
| Carga percibida | Último valor | P5 |
| Próximo paso del coach | Lo que el coach se compromete a hacer | Seguimiento |

---

## 3. Acciones diarias y semanales

> **Pendiente de revisión profesional** (nutrióloga en lo de comida, médico en movimiento, psicóloga en S06, S08, S10 y S12).

### 3.1 Cómo funcionan

- Cada semana tiene **una acción entre semana** y **una acción de fin de semana** (las del currículo). La persona elige el tamaño en "Tu lunes".
- **Tres tamaños:**
  - **Estándar:** la del currículo.
  - **Versión chica:** para días o semanas difíciles. **Cuenta igual** para "semanas con tu acción" (§5.2). No hace subir la meta (§4).
  - **Si ya lo dominas:** para quien ya lo hacía o lo logró fácil; nunca es obligatoria.
- En un día difícil la persona puede cambiar a la versión chica **ese mismo día** escribiendo "chica" o desde la rama "Hoy fue un día difícil".
- Si la acción no salió una semana, el siguiente lunes se aplican las preguntas COM-B (mapa §8) y se ajusta el tamaño (§4.7).

### 3.2 Catálogo por semana

| Semana | Acción estándar (entre semana) | Versión chica | Si ya lo dominas | Fin de semana | Qué se registra |
|---|---|---|---|---|---|
| **S00** | Contar pasos 3 días sin cambiar nada; contestar el mapa de antojos corto | 1 día de pasos y 1 respuesta del mapa | — (solo es observar) | — | RB-3, mapa corto |
| **S01** | Contestar las 2 preguntas nocturnas 5 noches; mirar sus pasos (línea base) | Solo la pregunta 1, 3 noches | Anotar además, en una frase, qué le ayudó ese día | Guardar su "para qué" donde lo vea (fondo del celular, el refri); contárselo a alguien si quiere | RB-3, RB-6, RB-7 |
| **S02** | Registrar molestias con la comida 4 días; tener a la mano el instructivo oficial de su presentación; marcar 2 dudas para su médico | Registrar solo cuando haya molestia; ubicar dónde está su instructivo | *(ya en tratamiento)* Empezar su lista "me cae bien" con lo que ya sabe | Revisar dónde guarda su medicamento y las fechas de su siguiente aplicación y su siguiente consulta (sin cantidades) | RB-4 (forma completa) |
| **S03** | Proteína un escalón arriba de su punto de partida, 5 días (§4.4); botella de agua a la vista | Proteína solo en el desayuno; un vaso de agua al despertar | Proteína en las 3 comidas y, si su plan la incluye, colación con proteína | En la comida familiar del domingo, servirse primero la proteína y en plato chico | RB-1, RB-2 |
| **S04** | 2 sesiones de fuerza nivel 1; meta de pasos o minutos ≥5 días | 1 sesión con 3 ejercicios × 1 serie; o 3 "snacks de ejercicio" en el día (`07` H.6; en M2 solo la versión suave) | Nivel 2 (2–3 sesiones) si ya entrenaba y su tamizaje lo permite. **En ruta M3:** sin fuerza ni snacks vigorosos; la acción es seguir caminando como ya lo hace y llevar a su consulta la pregunta del visto bueno (§4.0) | Una caminata con alguien (parque, mercado, plaza) | RB-3, RB-5 |
| **S05** | 3 días de registro detallado; 2 sesiones de fuerza (nivel 1; 3 solo si ya pasó a nivel 2, R-FUE-4) | 1 día de registro detallado solo con fotos; 1 sesión de fuerza | Leer su propio registro antes de que lo devuelva la nutrióloga; subir un escalón de fuerza (§4.3) | El tercer día de registro detallado | RD, RB-5 |
| **S06** | Mapa de antojos 4 días; nombrar el antojo cuando sube ("El antojo sube y baja"), al menos una vez | Mapa 2 días | Esperar a que el antojo baje una vez, si quiere (nunca como primer paso; H3) | Incluir un día de fin de semana en el mapa | Mapa completo (§7) |
| **S07** | Armar la despensa y comprar con lista; leer 3 etiquetas de cosas que sí compra; registrar el ejercicio de la semana | Lista con 5 cosas; 1 etiqueta; registrar 1 sesión | Preparar 2 cosas por adelantado (frijoles de olla, pollo cocido); comparar 3 pares de productos | Cocinar una receta del plan base, sola o con la familia | Registro de ejercicio (§2.10) |
| **S08** | Escribir una frase si-entonces para la siguiente reunión; atrapar y reescribir 2 frases-pretexto propias | 1 frase-pretexto | Plan para 2 reuniones; practicar en voz alta su respuesta a "sírvete más" | Vivir la reunión familiar con su plan y contarlo el lunes | Texto en Tu lunes |
| **S09** | Medir su cintura; escribir 3 preguntas y la descripción de su apetito para su consulta (sin dosis) | 1 pregunta para la consulta | Llevar su tablero o su mapa de antojos a la consulta | Anotar 3 cambios que no son kilos | RS-2, plantilla de consulta |
| **S10** | Misma hora de dormir 5 noches; registro de sueño y ánimo 7 días | 3 noches; solo el ánimo semanal | Dejar el celular fuera del cuarto 30 min antes de dormir | Una actividad que la calme y no sea comida, con alguien | Sueño y ánimo diarios |
| **S11** | Escribir su plan de comida de 3 días (lo revisa la nutrióloga) | Plan de 1 día | Plan de 7 días; repaso de 1 día de registro detallado (opcional) | La prueba de actividad de la semana (de "4 semanas, 4 pruebas"), con alguien | RD (1 día, opcional), registro de ejercicio |
| **S12** | Completar "Mi plan de regreso" y su plan "si algo cambia"; releer su para qué | "Mi plan de regreso" con los renglones 1, 4, 6 y 7 (4 renglones) | Compartir su plan con alguien de confianza | Celebrar a su manera lo que logró | Mi plan de regreso |
| **C1 (S13–S16)** | Mantener sus 3 anclas con menos recordatorios; repetir el mapa de antojos | Mantener 1 ancla | S16 completa sin recordatorios | Moverse el fin de semana | RB con menos avisos |
| **C2 (S17–S20)** | Actualizar su plan "si algo cambia" ante un viaje, vacaciones o cambio de horario | Elegir una sola cosa que no suelta en vacaciones | Plan para la siguiente temporada (Semana Santa, verano) | — | Mi plan de regreso |
| **C3 (S21–S24)** | Elegir su propia ancla nueva y su sistema de registro para el mantenimiento | Mantener lo que ya tiene | Diseñar su propio "Tu lunes" mensual | — | Lo que elija |

### 3.3 Conducta ancla por fase

Una conducta nueva por fase, atada a algo que **ya pasa** en el día. Las anclas se acumulan: la de la fase anterior sigue, con menos recordatorios [CO39 · ensayo] [CO35 · ensayo]. La persona escoge el momento exacto; abajo van ejemplos.

| Fase | Conducta ancla | Momento que ya existe (ejemplos) | Frase si-entonces de ejemplo | Por qué esta |
|---|---|---|---|---|
| **Todo el programa (apoyo)** | Contestar el registro | Lavarse los dientes en la noche | "Si me lavo los dientes en la noche, entonces contesto mi registro." (currículo S01-R) | Sostiene el automonitoreo |
| **Fase 1 · Arranque (S03–S04)** | **Proteína primero** en el plato | Servirse el desayuno; sentarse a la mesa | "Si me sirvo de comer, entonces pongo primero la proteína." (currículo S03-R) | Con GLP-1, la proteína es lo que más se queda corto [NU01 · opinión (consenso)] [NU02 · opinión (consenso)] |
| **Fase 2 · Construir (S05–S08)** | **Rutina de fuerza** en días fijos | Llegar a casa del trabajo; después de dejar a los hijos en la escuela | "Si es lunes, miércoles o viernes y llego a casa, entonces hago mi rutina antes de cambiarme." | La fuerza conserva músculo [EJ23 · ensayo]; se comprueba en S08 (EJE-1) |
| **Fase 3 · Sostener (S09–S12)** | **Caminata diaria atada a un momento fijo** | Después de la comida fuerte; al bajar del transporte; al sacar al perro | "Si termino de comer, entonces salgo a caminar." (currículo S04-R) | Quien mantiene suele seguir activo [CO59 · asociación]; ejercicio y mantenimiento tras suspender [EJ02 · ensayo] |
| **Consolidación** | La que la persona elija | La que ella diga | La escribe ella | Autonomía [CO56 · asociación] |

**Fines de semana y vacaciones:** rompen la rutina [CO40 · asociación]. Cada ancla tiene un **plan B de fin de semana** que la persona escribe en Tu lunes ("el sábado mi momento es después del mercado").

**Automaticidad:** se mide al inicio y al final de cada fase con la pregunta o escala que defina `08` (instrumento: s/d en el repo).

---

## 4. Reglas de progresión

> **Pendiente de revisión profesional** (médico: pasos, caminata, fuerza; nutrióloga: proteína y agua). Todas las reglas son **opinión** (parámetros de diseño), salvo donde se cita otra cosa. La regla "+300 pasos al cumplir" **no es una decisión de Carlo**: es el ejemplo de `00-empieza-aqui/encargo.md` y un ajuste observado en Noom [encargo.md · opinión (ejemplo del encargo)] [lo-determinante §5.7 · opinión]; es compatible con la evidencia, pero no está probada como regla. Deben coincidir con `07` H.3–H.5.

**Reglas comunes a todas las metas:**

- **Primero la ruta de movimiento** (§4.0): en M3 no sube ninguna meta de movimiento; en M2 la fuerza llega solo a nivel 2.

- **Semana que cuenta:** de lunes a domingo; la regla se aplica en "Tu lunes" y el coach la confirma o ajusta.
- **Días congelados** (no cuentan ni a favor ni en contra): vómito, diarrea o molestia "fuerte"; enfermedad; calor extremo; día de pausa (§5.3); días de un cambio que indicó su médico (`07` F.7).
- **Días sin dato** (no contestó): tampoco cuentan en contra.
- **Si en la semana hay 3 o más días congelados, de pausa o sin dato → la meta se queda igual.** Ni sube ni baja.
- Con 1 o 2 días congelados o sin dato, "cumplir" es cumplir en todos los días válidos menos uno (p. ej. 6 días válidos → 5).

### 4.0 Antes de cualquier meta: la ruta de movimiento del tamizaje (`06` §2.3, bloque E)

El tamizaje de S00 da a cada persona una **ruta de movimiento** (independiente de la ruta de entrada). El motor la aplica antes que cualquier otra regla [EJ27 · opinión (consenso)] [EJ28 · opinión (consenso)]:

| Ruta | Quién (resumen de `06`) | Pasos y minutos | Fuerza | "Snacks de ejercicio" (`07` H.6) |
|---|---|---|---|---|
| **M1 · Todo** | Sin limitaciones relevantes | Todas las reglas de §4.1–4.2 | Niveles 1, 2 y 3 (§4.3) | Sí, incluida la versión vigorosa |
| **M2 · Adaptado** | Presión controlada, artrosis, neuropatía sin heridas, otras precauciones de `07` H.9 | Todas las reglas de §4.1–4.2, con las precauciones de su condición | **Solo niveles 1 y 2, en versión adaptada** (`07` H.5) | Solo la versión suave (pausas activas) |
| **M3 · Visto bueno médico primero** | Enfermedad del corazón, síntomas al esfuerzo, inactividad con diabetes, enfermedad renal o cardiaca, presión descontrolada, retinopatía sin tratar, heridas en los pies | **Progresión congelada:** sigue caminando como ya lo hace; las metas no suben | **Sin fuerza** | **No** |

- **Cambio de ruta:** M3 pasa a M2 o M1 solo cuando la persona confirma que su médico dio el visto bueno (y, si es posible, qué le indicó). El coach lo anota; desde ese lunes se aplica la línea base y R-PAS-2 / R-MIN-1.
- **Bajar de ruta:** si durante el programa aparece una señal de esfuerzo (dolor u opresión en el pecho, falta de aire fuera de lo normal, mareo o desmayo), la persona pasa a **M3** tras la atención de urgencias o de su médico (R-FUE-8).
- Mensaje literal para M3 (del coach): "Por ahora tu meta es seguir moviéndote como ya lo haces. Cuando tu médico te dé el visto bueno, armamos tu plan para subir poco a poco. ¿Quieres que preparemos la pregunta para tu consulta?"

### 4.1 Pasos (`07` H.3)

| Regla | Si… | Entonces… |
|---|---|---|
| R-PAS-1 Línea base | Es S00 o S01 | Se cuentan los pasos sin cambiar nada: **7 días en S01, más los días que haya de S00** (igual que `07` H.3). Línea base = promedio diario de esos días (mínimo 4 con dato; si hay menos, se alarga una semana). |
| R-PAS-2 Primera meta | Empieza **S02** | Meta = línea base **+300 pasos/día** de promedio. En S02–S03 se muestra solo como dato en el cierre del registro ("tu meta de esta semana: 3,500"); S04-L2 explica cómo leerla. |
| R-PAS-3 Subir | Cumplió la meta ≥5 de 7 días | La meta de la semana siguiente sube **+300**. |
| R-PAS-4 Mantener | Cumplió 3–4 días | La meta se queda igual. Mensaje: "Esta semana tu meta se queda igual. Vamos bien." |
| R-PAS-5 Revisar | Cumplió ≤2 días en 1 semana | Se queda igual y en Tu lunes se hacen las 3 preguntas COM-B. |
| R-PAS-6 Achicar | Cumplió ≤2 días **dos semanas seguidas** | Conversación con el coach. Opciones que elige la persona: bajar 300, cambiar a minutos, mover la caminata a otro momento. Nunca castigo. |
| R-PAS-7 Congelar | Síntomas, enfermedad, calor extremo, pausa o semana de cambio indicado por su médico | La meta se congela (§4, reglas comunes). |
| R-PAS-8 Techo | Llega a **10,000 pasos/día (menores de 60)** u **8,000 (60 o más)** | La meta se mantiene; subir más es opcional. Meta intermedia razonable: ~7,000. [EJ25 · asociación] [EJ26 · asociación] |
| R-PAS-9 Regreso | Vuelve después de ≥2 semanas sin datos de pasos | Su meta es **la última que sí cumplió**, no la última que tenía. La persona puede pedir otra. |
| R-PAS-10 Sin contador | No tiene celular con contador ni podómetro | Usa minutos (§4.2). |

*Para Carlo:* con +300 por semana, alguien que arranca en 3,000 pasos llega a ~6,000 hacia S12 si cumple todas las semanas. Subir más rápido para quien arranca muy bajo es la opción I-6 (b) de `07` (no probada).

### 4.2 Minutos de caminata (`07` H.4, opción B recomendada; decisión abierta 4)

| Regla | Si… | Entonces… |
|---|---|---|
| R-MIN-0 Línea base | Es S00 o S01 y su métrica es minutos | Se anotan los minutos que ya camina, sin cambiar nada. |
| R-MIN-1 Inicio | Empieza **S02** y su métrica es minutos | **Como acción chica en S02–S03:** 10 min/día (pueden ser 2 ratos de 5), igual que `07` H.4. No sube en esas semanas. |
| R-MIN-2 Subir | **Desde S04** (lección de caminata), cumplió ≥5 de 7 días | **+5 min/día** la semana siguiente. |
| R-MIN-3 Meta del núcleo | Llega a **30 min/día, 5 días** (150 min/semana) | Se mantiene hasta S12 [EJ13 · ensayo (guía OMS)]. |
| R-MIN-4 Meta de mantenimiento | Ya está en consolidación y mantiene 30 min | Sigue subiendo +5 por semana cumplida hasta **40 min/día** (~280 min/semana), la cifra que escribió Carlo. Más de 250 min/semana se asocia con mejor mantenimiento [EJ11 · opinión (consenso)]. |
| R-MIN-5 Mantener / revisar / achicar / congelar | Igual que pasos (R-PAS-4 a R-PAS-7) | Igual que pasos. |
| R-MIN-6 Qué cuenta | Baile, bici, natación, la clase del parque | Cualquier aeróbico moderado cuenta ("puedes hablar pero no cantar"; regla práctica, s/d de fuente) (`07` H.4). |

**Una sola métrica:** la persona elige pasos **o** minutos; no se suman como dos metas (`07` H.4). Puede cambiar en Tu lunes.

### 4.3 Ejercicio de fuerza (`07` H.5)

Niveles: **1 · Arranque** (2 días/semana, 1–2 series de 8–12) · **2 · Constancia** (2–3 días, 2–3 series de 10–15) · **3 · Avance** (3 días, 3 series de 8–15 con más carga o más lento). Con las versiones adaptadas de `07` H.5 según su tamizaje.

| Regla | Si… | Entonces… |
|---|---|---|
| R-FUE-0 Antes de empezar | Su ruta de movimiento es **M3** | **Sin rutina de fuerza ni "snacks de ejercicio" vigorosos** hasta el visto bueno de su médico; mientras, solo caminar como ya lo hace (§4.0). |
| R-FUE-0b Ruta M2 | Su ruta de movimiento es **M2** | Solo **niveles 1 y 2**, en su versión adaptada (`07` H.5); el nivel 3 no se ofrece salvo que su médico lo autorice. |
| R-FUE-1 Inicio | Es S04 | Nivel 1, 2 sesiones por semana, en los días que eligió. |
| R-FUE-2 Subir dentro del nivel | Completó el número más alto de repeticiones en todas las series, con buena técnica, **2 sesiones seguidas** (RB-5: "Sí") | Sube **una sola cosa**: más repeticiones, una serie más, más carga (un litro de agua ≈ un kilo) o más lento. (`07` H.5) |
| R-FUE-3 Subir de nivel | Ya hace el máximo de series y repeticiones de su nivel **y** cumplió sus sesiones 2 semanas seguidas **y** no reportó dolor | Se le **ofrece** el siguiente nivel. La persona decide. (opinión, s/d) |
| R-FUE-4 Frecuencia | Está en S05 o después **y ya pasó a nivel 2** | Se ofrece pasar de 2 a 3 sesiones por semana (currículo S05). En nivel 1 son siempre 2 por semana (`07` H.5). |
| R-FUE-5 Mantener | Hizo 1 sesión en la semana, o contestó "No" a las repeticiones, o dijo que le costó mucho | Se queda igual. |
| R-FUE-6 Bajar | Dolor de articulación que no se quita; regreso después de ≥2 semanas sin fuerza; se enfermó | Baja una cosa o un nivel; la persona puede volver a subir con R-FUE-2. |
| R-FUE-7 Pausa | Día con vómito o diarrea; semana de cambio indicado por su médico | No entrenar fuerte ese día; versión suave o se pospone (`07` F.7, H.5). |
| R-FUE-8 Parar y ruta | **Dolor u opresión en el pecho o falta de aire que no se quita al parar** | Para y **urgencias o 911 de inmediato** (`06` §3). No es "avisa a tu coach". Después, ruta de movimiento M3 hasta que su médico dé el visto bueno. |
| R-FUE-8b Parar y ruta | **Desmayo, o mareo fuerte que no se quita al parar**, durante el ejercicio | Para y **urgencias o 911**. Después, ruta M3 hasta el visto bueno de su médico. (Fuera del ejercicio aplica `06` §4.) |
| R-FUE-8c Parar y ruta | Con insulina o sulfonilureas: sudor frío, temblor o confusión | Para; protocolo de baja de azúcar de su médico y mensaje de `06` §3. |
| R-FUE-9 Revisar | 0 sesiones dos semanas seguidas | Coach con COM-B; se ofrece la versión chica o cambiar el momento del ancla. |

**Criterio de EJE-1 (currículo S08):** ≥2 sesiones por semana en 3 de las 4 semanas S05–S08.

### 4.4 Proteína: escalera de comidas

> Pendiente de nutrióloga. El motor solo cuenta **sí/no por comida**; cuántas palmas van en cada comida lo define la nutrióloga (`07` C.3).

| Regla | Si… | Entonces… |
|---|---|---|
| R-PRO-1 Punto de partida | Es S03 | Se toma el promedio de los primeros 3 días de RB-1 (o la respuesta I1 del tamizaje). |
| R-PRO-2 Escalera | — | **Escalón 1:** proteína en 1 comida (su ancla, normalmente el desayuno) → **Escalón 2:** en 2 comidas → **Escalón 3:** en las 3 comidas principales. |
| R-PRO-3 Subir | Cumplió su escalón ≥5 de 7 días | Sube un escalón la semana siguiente. |
| R-PRO-4 Mantener | Cumplió 3–4 días | Se queda en su escalón. |
| R-PRO-5 Días de poca hambre | Náusea o poca hambre | **Plato chico cuenta** si tuvo proteína, aunque sea media palma (`07` B.7). |
| R-PRO-6 Al llegar a 3 | Ya está en el escalón 3 | Se mantiene. "Si ya lo dominas": proteína en colaciones o palmas según su plan (regla de las 4 horas de `07` F.5, pendiente de nutrióloga). |
| R-PRO-7 Ruta | "Hoy casi no comí" 2 días seguidos, o 3 en la semana | Señal S-4 (§9): nutrióloga. No se sube ni se baja nada. |

### 4.5 Agua

> Pendiente de nutrióloga y médico. Meta por defecto: **8 vasos (más de 2 litros)** [NU02 · opinión (consenso)] (`07` F.3). **Con enfermedad del corazón o del riñón, la meta la pone su médico y el motor no la sube.**

| Regla | Si… | Entonces… |
|---|---|---|
| R-AGU-1 Punto de partida | Es S03 | Promedio de los primeros 3 días de RB-2. |
| R-AGU-2 Subir | Cumplió su meta ≥5 de 7 días y aún no llega a 8 | +1 vaso al día la semana siguiente (opinión). |
| R-AGU-3 Mantener | Cumplió 3–4 días o ya llegó a 8 | Se queda igual. |
| R-AGU-4 Días de más agua | Reporta diarrea, vómito, calor o ejercicio | Mensaje, no meta: "Hoy tu cuerpo necesita más líquido: sorbos durante el día." [NU02 · opinión (consenso)] |
| R-AGU-5 Señal simple | — | Se enseña "orina oscura = falta agua" (currículo S03-L4). |

### 4.6 Lo que nunca hacen las reglas

- Nunca bajan una meta como castigo ni de forma automática: bajar siempre lo decide la persona con su coach.
- Nunca cuentan un día sin registro como día incumplido.
- Nunca suben dos metas a la vez si la persona dice que va justa; en Tu lunes puede pedir "esta semana no subas nada".
- Nunca usan el peso para subir o bajar metas.
- Nunca suben una meta en una semana de cambio indicado por su médico.

### 4.7 Qué pasa al NO cumplir (escalera hacia abajo, sin castigo)

| Cuánto tiempo | Qué pasa | Quién |
|---|---|---|
| 1 semana | La meta se queda igual. En Tu lunes: "¿Qué se atravesó?" y las 3 preguntas COM-B. | Ritual |
| 2 semanas seguidas | La versión chica pasa a ser la estándar por 2 semanas; conversación con el coach. | Coach |
| 3 semanas seguidas | El coach propone cambiar la acción (otro momento, otro tipo) o **pausar esa conducta y elegir otra** que a la persona le parezca más fácil. | Coach + persona |

**Qué se ofrece según la barrera (mapa §8) [CO53 · marco]:**

| Barrera | Ejemplo | Cambio en el motor |
|---|---|---|
| **Capacidad** (no sabía / su cuerpo no la dejó) | "No sé hacer la sentadilla", "con la náusea no puedo" | Tarjeta "a fondo" o video; versión adaptada; si es síntoma → ruta de salud, no motivación |
| **Oportunidad** (tiempo, lugar, dinero, apoyo) | "Salgo de noche del trabajo", "no hay dónde caminar" | Achicar; cambiar el momento; "snacks de ejercicio"; caminar en la casa o el pasillo; versión económica |
| **Motivación** (no le importa esa semana / se le olvida) | "Se me olvida", "no le veo caso" | Atar a una señal nueva y nueva frase si-entonces [CO46 · ensayo]; recordatorio a su hora; volver a "mi para qué". Si "no le veo caso" suena a desesperanza → `06` §6.3 |

**Mensaje literal (Tu lunes, acción que no salió):**

> "Mensaje automático de Lunes: Esta semana tu acción no salió como querías, y eso nos da información, no una calificación. ¿Qué crees que se atravesó?"
> Botones: **No supe cómo / mi cuerpo no me dejó** · **No tuve tiempo o lugar** · **Se me olvidó o no tenía ganas**

---

## 5. Días perdidos sin castigo

> **Pendiente de revisión de psicóloga con cédula** (mensajes de regreso). Los tiempos son propuesta operativa (s/d).

### 5.1 Lo que no existe en Lunes

- **No hay rachas.** No hay contador de días seguidos que se pierda ni "congelaciones" que administrar.
- No hay puntos, monedas ni niveles por registrar.
- No hay "llevas 3 días sin entrar", ni "no te rindas", ni "sigue abriendo Lunes", ni mensajes de retención mezclados con consejo de salud (`limites.md` §4; `04-benchmark-noom/…` §3.12 #9).
- Las lecciones esperan: si no entró el miércoles, el jueves le toca la del miércoles (mapa §4.4).

### 5.2 Mecánica de constancia propia: "semanas con tu acción" (nombre pendiente, MH1)

- **Qué cuenta:** una semana cuenta si la persona hizo su acción de la semana **en cualquier tamaño** (la chica cuenta igual):
  - acciones diarias: al menos **3 días** con la acción (opinión);
  - acciones de una vez (medir la cintura, hacer la despensa, escribir el plan): hacerla una vez.
- **Cómo se ve:** un número que **solo sube** y no tiene que ser seguido: "{nombre de constancia}: 7" (el nombre visible es la variable de MH1; internamente, "semanas con tu acción"). Si una semana no cuenta, el número simplemente no sube; nada se reinicia y no se marca un hueco.
- **Por qué así:** coincide con la métrica propuesta "semanas con su acción cumplida" (60 % en 8 de 12) [lo-determinante §9 · opinión], así que la persona ve el mismo número que el equipo evalúa (`08`).
- **Hitos que se celebran:** 4, 8 y 12 semanas con su acción, y cada regreso (§8).

### 5.3 Días y semanas de pausa

| Qué | Quién la marca | Cuánto | Qué cambia |
|---|---|---|---|
| **Día de pausa** (fiesta, viaje corto, síntomas, día de cambio indicado por su médico, algo familiar) | La persona, escribiendo "pausa" o con la rama "Hoy no puedo" | Hasta 2 días por semana por su cuenta (MH7) | Ese día no hay registro; las metas lo cuentan como congelado; los contadores de silencio (§5.4) se detienen |
| **Semana de pausa** (vacaciones, enfermedad, duelo, mudanza, temporada) | La persona con su coach | La que haga falta; el coach la revisa cada semana | Sin recordatorios de registro; metas congeladas; esa semana no se cuenta en "semanas con tu acción" ni a favor ni en contra; Tu lunes sigue disponible si quiere |
| **Semana de cambio indicado por su médico** | Automática al contestar RS-6 | La que dure | Metas congeladas; comida sencilla (`07` F.7) |

**Mensaje literal al pedir pausa:**

> "Mensaje automático de Lunes: Listo, hoy es día de pausa. Disfruta o descansa. Mañana a tu hora te llega tu registro, si quieres."
> Para una semana (lo manda el coach, no es automático): "Acordamos pausa hasta el [fecha]. No te voy a mandar recordatorios. Si necesitas algo, aquí estoy. El [fecha] te pregunto cómo quieres seguir."

Toda pausa por síntomas recuerda: "Si los síntomas no te dejan comer o beber, avísale hoy a tu médico."

### 5.4 Si deja de registrar: mensajes a 1, 3, 7, 14 y 30 días

**Cuándo cuenta "sin registrar":** días sin registro base **ni** mensaje de la persona, **sin** pausa avisada. Los mensajes salen en días hábiles; los automáticos, a la hora que ella eligió; los del coach, en horario del coach. **La escalera es la de `05-acompanamiento-humano.md` §5.3** (decisión del orquestador): máximo **4 mensajes del coach (R-1 a R-4) en 30 días**, y después **se detiene**. Los textos literales de los mensajes del coach están en `05` §5.3; aquí solo se resume qué dice cada uno.

| Días sin registrar | Quién | Mensaje |
|---|---|---|
| **1** | Sistema | Nada especial. Llega la apertura normal del día. Si escribe antes de las 12:00, se le ofrece registrar el día anterior (§2.5). |
| **3** | Sistema (tarjeta de regreso) **+ coach** (R-1 de `05`, ≤24 h hábiles) | Tarjeta literal: "Mensaje automático de Lunes: estos días no hemos sabido de ti, y está bien: la vida pasa. Tu lección te espera donde la dejaste, sin prisa. Si quieres retomar, con una palabra basta." Botones: **Retomo hoy** · **Necesito una pausa** · **Quiero platicar con mi coach**. Desde aquí se apagan los recordatorios automáticos de lección (`05` §5.3). Después, el coach saluda sin presión (R-1). |
| **7** | **Coach** (R-2) | Mensaje personal: le importa cómo está; tres opciones que están bien: retomar en chiquito, pausar o dejar el programa. Si hay algo de su salud que le preocupe, que lo diga. |
| **14** | **Coach** (R-3) | Su lugar sigue ahí: seguir desde donde se quedó, saltar con un resumen (RR4), pausar o salir; oferta de llamada de 10 min si la acordó. Se avisa a supervisión. |
| **30** | **Coach** (R-4, el último) | Último mensaje "por ahora": cómo volver ("volver"), cómo pedir que no le escriban ("ALTO") y cómo darse de baja ("baja"). **Aquí se detiene la escalera.** Estado: "inactiva". |
| **Después de 30** | Nadie | **No hay más mensajes de reenganche.** La puerta queda abierta: la persona puede volver cuando quiera escribiendo "volver" (se activa RR4, `02`). **Única excepción:** en la **medición de 6 meses** se le invita **una sola vez**, solo si dio el consentimiento de evaluación (`06` §10.1, consentimiento 5), con la etiqueta "Evaluación de Lunes" y como algo opcional. |

**Siempre:**

- Si la persona escribe **"ALTO"** o pide que no le escriban, se detiene todo de inmediato (también la invitación de los 6 meses) y se confirma: "Mensaje automático de Lunes: listo, ya no te escribiremos. Si un día quieres volver, escribe 'volver'. Recuerda que tu tratamiento lo sigues viendo con tu médico."
- Ningún mensaje menciona pagos, suscripción, "ya pagaste" ni promociones (`limites.md` §4).
- **Al volver se celebra el regreso, no se repasa la ausencia** (lo escribe el coach): "¡Qué gusto leerte! Empecemos con algo chiquito: ¿cuál es tu acción de hoy?"

### 5.5 Reglas de reenganche (para `05-acompanamiento-humano.md`)

| Regla | Se dispara si… | Qué pasa | Quién · cuándo (propuesta, s/d) | Se detiene si… |
|---|---|---|---|---|
| **RE-1 Silencio de 3 días** | 3 días sin registro ni mensaje, sin pausa | Tarjeta de regreso automática (etiquetada) + R-1 del coach | Coach ≤24 h hábiles | Contesta o pide pausa |
| **RE-2 Silencio después de una señal** | Deja de contestar después de: molestia "fuerte", "No" en líquidos, ánimo ≤3, rama "me sentí mal de ánimo", 3 o más "Muy {dura|duro} conmigo", o un mensaje negativo en el chat | **No se espera a los 3 días:** el coach escribe al día hábil siguiente y pregunta cómo está; si la señal era de salud, pregunta directo si ya la vio su médico | Coach ≤24 h hábiles (≤4 h si la señal fue de nivel 2) | Contesta; o el caso pasa a `06` |
| **RE-3 Alerta temprana (S01–S02)** | En S01 o S02: **≤3 días con registro en la semana**, o **2 días seguidos sin registro** | Mensaje personal del coach + oferta de llamada de 10 min; COM-B; se ofrece el registro "cortito" | Coach ≤24 h hábiles | Vuelve a registrar ≥4 días |
| **RE-4 Silencio de 7 días** | 7 días | Mensaje personal del coach (R-2 de `05`) | Coach en su siguiente día hábil | Contesta, pausa o "ALTO" |
| **RE-5 Silencio de 14 días** | 14 días | R-3 de `05`: opciones (retomar, brincar con resumen, pausa, salir); si tenía ruta Amarillo o una señal previa, aviso a supervisión | Coach; supervisión semanal (`06` §8.4) | Contesta, pausa o "ALTO" |
| **RE-6 Último mensaje** | 30 días | R-4 de `05`; la escalera **se detiene** | Coach | — (no hay más mensajes) |
| **RE-6b Invitación de evaluación** | Medición de 6 meses, si sigue inactiva y dio el consentimiento de evaluación | Una sola invitación, opcional, etiquetada "Evaluación de Lunes" | Equipo de evaluación (`08`) | Nunca se repite; no se manda si pidió "ALTO" o "baja" |
| **RE-7 Quiere irse** | Dice que quiere dejar el programa | Se respeta. Una pregunta opcional ("¿nos cuentas qué no te funcionó? nos ayuda a mejorar") y un recordatorio de seguridad (sigue con su médico; focos rojos van a urgencias). Sin ofertas para retenerla | Coach | — |
| **RE-8 Alerta abierta** | Tiene **cualquier alerta abierta** (`06` §1.6) | **Se apagan** RE-1 a RE-6b; decide el profesional a cargo | Profesional | El profesional autoriza |

**Respaldo de la alerta temprana:** en un programa digital, los patrones de peso a 16 semanas se relacionaron con el registro temprano [N18 · asociación] (solo se revisó el resumen; no prueba causa: quien registra temprano puede ser quien ya iba mejor). El benchmark resume que la constancia en la semana 2 separa a quienes bajan de quienes rebotan, pero ese detalle no se pudo verificar en el repo (§12.2). **Por qué se usa igual:** una caída temprana del registro suele ser la primera señal de una barrera (síntomas, tiempo, carga) que el coach puede atender pronto; el costo de escribir de más es bajo.

---

## 6. Plan de recaída ("Mi plan de regreso")

*Nombre que ve la persona: **"Mi plan de regreso"**; palabra clave: **REGRESO**. Los niveles SOS-0 a SOS-3 (§6.5) son solo códigos internos.*

> **Pendiente de revisión de psicóloga con cédula.** Es psicoeducación y planeación, no terapia. Respaldo: lo que predice mantener son conductas que bajan lo que se come, suben la actividad y vigilan el balance [CO58 · asociación], sobre todo más actividad física [CO59 · asociación]; la TCC ayuda a bajar y mantener [CO16 · ensayo], pero una TCC diseñada contra el rebote no lo evitó a 3 años [CO17 · ensayo]. El modelo de prevención de recaídas de Marlatt no está en el índice (s/d). "Mi plan de regreso" **no promete** evitar el rebote.

### 6.1 Tropiezo y recaída, en palabras de la persona

> **Un tropiezo** es un día o unos días que no salieron como querías: la comida de la posada, una semana sin caminar porque te enfermaste, una noche de pan dulce frente a la tele. Le pasa a todo el mundo. **No borra lo que llevas.** Se vuelve al día siguiente con tu acción chiquita.
>
> **Una recaída** es cuando pasan varias semanas en que te vas alejando de tus hábitos y empiezas a pensar "ya se echó a perder todo" o "el lunes empiezo". Tampoco es el final: es la señal para abrir **Mi plan de regreso** y pedir apoyo. Mientras más pronto, más fácil.
>
> **Un cambio o una pausa de tu medicamento que indicó tu médico no es tropiezo ni recaída.** Es parte de tu plan.

### 6.2 Plantilla de "Mi plan de regreso"

| Renglón | Pregunta | Ejemplo (persona inventada para ilustrar) |
|---|---|---|
| 1. **Mi señal** | ¿Cuál es la primera señal de que me estoy alejando? | "Dejo de pesarme y me salto el desayuno." |
| 2. **Qué hago** | Cuando veo mi señal, ¿qué hago? | "Abro este plan y vuelvo a mi versión chica por una semana." |
| 3. **A quién aviso** | ¿A quién le aviso? | "A mi coach, escribiéndole 'REGRESO'. Y a mi hermana, que camina conmigo." |
| 4. **Mi primera acción chiquita** | ¿Qué es lo más fácil que puedo hacer hoy mismo? | "Un huevo con salsa en el desayuno y caminar 10 minutos después de comer." |
| 5. **Lo que me digo** (desde S08) | ¿Qué frase me ayuda a volver sin regañarme? | "Un mal fin de semana no borra tres meses." |
| 6. **Si algo cambia** (desde S12) | Si el costo, el abasto, un viaje o un cambio que indique mi médico mueve mi tratamiento, ¿qué hago? | "Lo platico con mi médico antes de quedarme sin medicamento y sigo con mi proteína, mi caminata y mi lunes." |
| 7. **Cuándo es más que un tropiezo** | ¿Cuándo pido ayuda de una persona? | "Si llevo dos semanas triste o sin ganas, o siento que como sin poder parar: le digo a mi coach que quiero hablar con la psicóloga." |

Cierre fijo de la plantilla: "Si un día piensas en hacerte daño o sientes que ya no puedes más, no esperes: llama al 911 o a [línea de crisis — por confirmar, `06` D4]."

### 6.3 Cómo se arma a lo largo del programa

| Momento | Qué se completa | Cómo (literal) |
|---|---|---|
| **S01-R (Tu lunes)** | Renglones 1 y 3 | "Todos tenemos una señal de que nos estamos alejando: dejar de pesarse, saltarse comidas, dejar de contestar, decir 'el lunes empiezo'. ¿Cuál crees que es la tuya?" · "Si pasa, ¿a quién quieres que le avisemos o con quién quieres hablar? Puede ser solo tu coach." · Se acuerda: "Si dejo de contestar 3 días, mi coach me escribe" (RE-1). |
| **S04-R** | Renglón 4 (primera versión) | "¿Cuál es tu acción más chiquita, la que puedes hacer aunque el día esté muy pesado?" |
| **S08 (L5 y Tu lunes)** | Renglones 2 y 5; se agregan sus frases-pretexto como señales | "¿Qué haces el día después de un tropiezo?" · "Escríbela como te la diría alguien que te quiere." |
| **S12 (llamada de cierre)** | Plan completo, renglones 1–7, con 2–3 señales y el plan "si algo cambia" (TRA-1, TRA-4) | El coach lo revisa con la persona; queda fijo en su tablero y como tarjeta en WhatsApp. |
| **S20, S24 y cada 3 meses** | Revisión | "¿Tu señal sigue siendo la misma? ¿Te funcionó tu plan alguna vez?" |

**Cómo se usa:** la persona escribe **"REGRESO"** en cualquier momento → recibe su propio plan ("Tu plan dice: …") y se crea tarea al coach.

### 6.4 Qué detecta el sistema

Umbrales **propuestos (opinión, s/d)**; los ajusta la supervisión con los datos de la cohorte cero.

| Señal | Umbral propuesto | Nivel de respuesta (§6.5) |
|---|---|---|
| Su **señal personal** aparece (la reporta ella o el coach la ve en el registro; p. ej. "dejo de pesarme" = 2 lunes sin peso) | Según su plan | SOS-1 |
| **2 semanas seguidas sin su acción** | 2 semanas que no suben el contador, sin pausa | SOS-1 |
| Caída del registro | Menos de la mitad de su promedio de días por 2 semanas | SOS-1 |
| "Hoy no" en la pregunta nocturna 1 | 4 o más noches de 7 | SOS-1 |
| **Peso que sube varias semanas** | 3 pesajes semanales seguidos más altos que el anterior (umbral a validar por el médico) | SOS-1 (coach, con curiosidad y sin alarma; si hay cambio o pausa del medicamento, es lo esperado y se dice) |
| **Mapa de antojos que se vuelve a llenar** | Más momentos de antojo que en su mapa anterior (§7) | SOS-1 + preparar su consulta (H12) |
| **Interrupción del medicamento** no planeada | "No pude" 2 semanas seguidas, o "decidí dejarlo", o costo o abasto | SOS-2 + ruta de `06` §5.2 |
| Pausa del medicamento **indicada por su médico** | RS-6 | RR3 (no es recaída) |
| Frases de todo-o-nada ("ya lo eché a perder", "el lunes empiezo", "ya qué") | En el chat o en Tu lunes | SOS-0 (tarjeta H7) → SOS-3 si suena a desesperanza |
| 14 días sin registrar | §5.4 | RE-5 |

### 6.5 Respuesta escalonada

| Nivel | Cuándo | Qué pasa | Mensaje literal (inicio) |
|---|---|---|---|
| **SOS-0 · Su propio plan** | Tropiezo; frase de todo-o-nada; la persona escribe "REGRESO" | Tarjeta automática con **su** plan y la tarjeta de regreso (reestructurar después de un tropiezo, con preguntas propias: **¿Qué me estoy diciendo? ¿Es del todo cierto? ¿Qué me diría alguien que me quiere?**) [CO16 · ensayo] | "Tu plan dice que cuando pasa esto, lo primero es: [renglón 4]. ¿Lo hacemos hoy?" |
| **SOS-1 · Coach** | Cualquier señal de §6.4 marcada SOS-1 | Mensaje personal del coach (≤24 h hábiles); COM-B; la versión chica pasa a estándar; se ofrece un módulo de regreso rápido (RR1 meseta, RR4 volver) | "Vi que estas semanas han estado pesadas. ¿Te late que abramos juntos tu plan de regreso?" |
| **SOS-2 · Coach + llamada + profesional** | 2 señales SOS-1 a la vez, o interrupción del medicamento no planeada | Llamada de 15 min con el coach; revisión del plan; nutrióloga si el tema es comida; "platícalo con tu médico" si es medicamento (RR2) | "¿Tienes 15 minutos esta semana para platicar por teléfono? Quiero entender qué cambió y ajustar el plan contigo." |
| **SOS-3 · Ruta de `06`** | Desesperanza, ánimo bajo persistente, atracones, compensación | `06` §6.2 nivel 2 o 3 | Según `06` |

---

## 7. Mapa de antojos

> **Pendiente de revisión de psicóloga con cédula.** Técnica de Macklin H2 (cuándo, dónde, con quién y haciendo qué aparece el antojo, y desde cuándo), con preguntas y redacción propias. Respaldo: los hábitos viejos regresan con su contexto y hay que trabajar las señales [CO37 · opinión] [CO38 · opinión]; las citas de Macklin (Berthoud, Carr) no están en el índice (s/d).

### 7.1 Cuándo se hace

| Momento | Versión | Días | Para qué |
|---|---|---|---|
| **S00** | Corta (hora, dónde, haciendo qué) | 3 | Punto de partida. En "por iniciar" suele salir lleno; en "ya en tratamiento" puede salir casi vacío, y eso también es información |
| **S06** | Completa | 4 (uno de fin de semana) | NUT-1: distinguir hambre del cuerpo y antojo |
| **Consolidación C1 (S13–S16)** | Completa | 3–4 | Comparar con S00 y S06; ver qué momentos siguen |
| **Pausa o cambio indicado por su médico; "lo dejé"** | Completa | 3–4 al inicio y otra vez a las 4 semanas | Ver si el mapa "se vuelve a llenar" (esperable, no fracaso) y llevarlo a la consulta |
| **A demanda** | Una entrada | — | La persona escribe "antojo" cuando quiera |

### 7.2 Cómo se pregunta por WhatsApp

**Carga del mapa:** máximo **2 avisos al día**, a las horas que elija la persona (p. ej. 5 p. m. y 9 p. m.), y unos **5 toques por entrada**. Los días de mapa, el registro base va en su versión **"cortito"** (solo M-RB-02 y M-RB-07, más molestias si las hay).

> **M-MAP-01:** "Mensaje automático de Lunes: ¿Tuviste algún antojo desde la última pregunta?"
> Botones: **Sí** · **No** · **No me acuerdo**

Si "Sí":

> **M-MAP-02 · ¿A qué hora, más o menos?** (lista) Al despertar · Media mañana · Hora de la comida · Tarde · Noche · Ya en la cama
> **M-MAP-03 · ¿Dónde estabas?** (lista) En mi casa · En el trabajo · En el camino o el transporte · En la calle o la tiendita · En una reunión o fiesta · Otro
> **M-MAP-04 · ¿Con quién?** *(opcional; solo si la persona quiere detallar)* Botones: **{Sola|Solo}** · **Con mi familia** · **Con otras personas**
> **M-MAP-05 · ¿Qué estabas haciendo o sintiendo?** (lista) Viendo la tele o el celular · Trabajando · Acababa de comer · {Aburrida|Aburrido} · {Estresada|Estresado} o {enojada|enojado} · {Cansada|Cansado} · Triste · Celebrando · Otro
> **M-MAP-06 · ¿Qué se te antojó?** *(opcional)* "Con 2 o 3 palabras." (p. ej. "pan dulce", "algo salado", "refresco")
> **M-MAP-07 · ¿Desde cuándo te pasa en ese momento?** *(solo la primera vez que aparece ese momento)* Botones: **Es nuevo** · **Desde hace meses** · **Desde hace años**

Desde S06 se agregan:

> **M-MAP-08 · ¿Era hambre del cuerpo o antojo?** Botones: **Del cuerpo** · **Antojo** · **No sé**
> **M-MAP-09 · ¿Qué pasó después?** *(opcional)* (lista) Lo comí y lo disfruté · Lo comí casi sin darme cuenta · Esperé y se me pasó · Hice otra cosa · Otro

Cierre: "Mensaje automático de Lunes: gracias. Un antojo no es un error: es información sobre tu día."

**Toques por entrada:** S00 (corta): M-MAP-01, 02, 03 y 05 (4 toques). S06 y después: M-MAP-01, 02, 03, 05 y 08 (5 toques); M-MAP-04, 06 y 09 son opcionales y M-MAP-07 solo la primera vez que aparece ese momento.

**Lo que no se hace:** no se califica ningún antojo, no se celebra "no tuve antojos" como logro, no se pregunta por calorías. Si una respuesta dice "comí sin poder parar" o algo parecido → `06` §6.1 (nivel 2).

### 7.3 Qué se le devuelve a la persona

Al terminar los días, en Tu lunes:

> "Mensaje automático de Lunes: Tu mapa de esta semana: tus antojos aparecieron sobre todo **en la tarde**, **en tu casa**, **viendo el celular**, y casi siempre de **pan dulce**. Te pasa **desde hace años**. ¿Te hace sentido?"

Y cuando hay un mapa anterior: "En diciembre tuviste 9 momentos de antojo en 3 días; ahora, 4. El de la tarde sigue ahí." Es una comparación descriptiva, no un puntaje.

### 7.4 Cómo se lleva a la consulta (H12, sin dosis)

> **Plantilla "Mi apetito para mi consulta"** (la llena la persona con el coach; se suma a "Mi pregunta para mi consulta" de `06` §5.1):
> - Estas semanas, el antojo aparece sobre todo a esta hora: ___, en este lugar: ___, y dura más o menos: ___.
> - Comparado con [mes], está: igual · más · menos.
> - Mi hambre del cuerpo (la de "ya toca comer") está: igual · más · menos.
> - Lo que he probado: ___.
> - Mi pregunta para mi médico: ___.

**Regla:** Lunes no relaciona el mapa con la dosis ni sugiere subirla, bajarla o pausarla (`limites.md` §1; H12). Si la persona escribe "¿entonces me subo la dosis?", el coach usa el guion de `06` §5.2 ("¿Ya subo la dosis?"): "Si subir o no lo decide tu médico. Lo que sí podemos hacer es llevarle tu mapa: eso le ayuda mucho."

---

## 8. Recompensas y celebración

### 8.1 Qué se celebra

| Sí se celebra | No se celebra |
|---|---|
| Hacer la acción, en cualquier tamaño | Kilos bajados |
| Registrar, aunque sea "cortito" | Comer "poquito" o "casi nada" |
| **Volver** después de una ausencia | Días seguidos sin fallar |
| Pedir ayuda o usar su plan de regreso | No tener antojos |
| Seguir el plan de su médico, **incluido un cambio o pausa que él indicó** | Ganarle a otras personas |
| Pruebas de dominio superadas (explicó con sus palabras, armó su plan) | Bajar de talla como meta |
| Subir de nivel de fuerza o de escalón de proteína | — |
| Logros que no son kilos: subir escaleras sin cansarse, jugar con los hijos o nietos, la ropa, la energía | — |

Si la persona celebra sus kilos, el coach reconoce la emoción y la lleva a la conducta: "¡Qué gusto que te sientas así! ¿Qué hiciste estas semanas que crees que te ayudó?" No se amplifica el número.

### 8.2 Cómo se celebra

| Cuándo | Cómo | Ejemplo literal |
|---|---|---|
| **Inmediato** (cada registro) | Cierre que nombra lo que sí hizo (M-RB-09). Banco de frases propias que rotan para no sonar a robot | "Hoy hubo proteína en las 3 comidas. Tu músculo te lo agradece." |
| **Semanal** (Tu lunes) | Resumen con 3 cosas que sí hizo + mensaje del coach con algo **concreto** de su semana | "Me encantó que el domingo te sirvieras primero el pollo en la comida con tu familia. Eso es justo lo difícil." |
| **Hitos** | 4, 8 y 12 semanas con su acción; cierre de fase; primera sesión de fuerza; primer regreso | "{nombre de constancia}: 8. No seguidas, ni perfectas: tuyas." |
| **Regreso** | Al volver tras una ausencia | "¡Qué gusto leerte! Volver es lo más importante que se aprende aquí." |
| **Cierre del núcleo (S12)** | Celebración que la persona elige (acción de fin de semana) + llamada con el coach | "¿Cómo quieres celebrar lo que hiciste en estas 12 semanas?" |

**Lo que no hay:** puntos canjeables, monedas, tarjetas de regalo, insignias de racha, niveles con "posibilidades de éxito", tablas de posiciones, premios por invitar amigos, regalos de marcas (`04-benchmark-noom/…` §3.4; `limites.md` §6). **En grupo** (si se usan grupos de 8): solo se celebra lo que la persona acepte compartir, **nunca su peso**, y nunca se compara a una persona con otra.

### 8.3 Criterios de diseño: autonomía, competencia y relación

En 19 revisiones sistemáticas, el uso sostenido de apps de salud se relacionó con autonomía, competencia y relación [CO67 · asociación]. La motivación propia sostiene el control de peso a mediano plazo [CO56 · asociación] [CO57 · ensayo] y pesa más el tipo de motivación que la cantidad [CO65 · opinión].

| Criterio | Qué significa | Cómo lo cumple el motor |
|---|---|---|
| **Autonomía** (relevancia, flexibilidad) | Que sea suyo y le sirva | Elige hora, tamaño, ancla, pasos o minutos, días de fuerza y de pausa; puede saltarse cualquier pregunta; las acciones se ligan a su "para qué" |
| **Competencia** (facilidad, soporte) | Que sienta que puede | Botones, menos de 1 minuto, metas graduales [CO54 · ensayo], versión chica, retroalimentación inmediata que se entiende, tarjetas "a fondo" cuando no sabe cómo |
| **Relación** (aval clínico, pares) | Que no esté sola | Un coach que la conoce por su nombre y escribe cosas concretas; nutrióloga y médico revisan lo clínico; persona de confianza opcional en su plan de regreso; grupo opcional |

---

## 9. Señales del motor que abren rutas de 06

> **Pendiente de revisión del médico responsable y de la psicóloga con cédula.** Este archivo **no** define los protocolos: los define `06`. Aquí solo se dice qué dato del motor dispara qué ruta. Umbrales propuestos (s/d) salvo donde se cita `06`.

| # | Señal en el motor | Dónde se capta | Umbral propuesto | Qué recibe la persona | Ruta y nivel (`06`) | Quién · tiempo |
|---|---|---|---|---|---|---|
| S-1 | **Foco rojo en el registro**: dolor de panza fuerte; no retiene líquidos; vómito repetido; confusión; dolor u opresión en el pecho o falta de aire que no se quita al parar (siempre **urgencias o 911**, nunca "avísanos") | RB-4, RB-5, chat | Una vez | El mensaje de foco rojo de `06` §3, **en ese momento**; se detiene el registro | §3: urgencias o médico el mismo día · nivel 3 o 2 | Coach ≤15 min en horario; médico responsable ≤1 h (`06` §8.1) |
| S-2 | Molestia **fuerte** (sin foco rojo) | RB-4 | Una vez | "Gracias por avisar. Si no puedes tomar líquidos, habla hoy con tu médico. Tu coach te escribe [hoy / en cuanto abra su horario, el ___]. Si es urgente o piensas en hacerte daño: 911 o [línea de crisis — por confirmar]." | §4 · nivel 1–2 | Coach ≤4 h hábiles |
| S-3 | La **misma molestia** varios días o empeorando | RB-4 | 3 días o más en la semana | Plantilla "Mi pregunta para mi consulta" | §4 · nivel 1; nutrióloga ajusta comida; médico en próxima consulta | Coach en Tu lunes; nutrióloga ≤72 h hábiles |
| S-4 | **Comer casi nada** | RB-1 opción 9, o "En ninguna" con "casi no comí" en el chat | 2 días seguidos o 3 en la semana (`07` F.1: 2–3 días) | "Nos preocupa que estos días hayas comido muy poco. ¿Cómo te sientes? ¿Mareo o debilidad?" | §4 "poco apetito" · nutrióloga; **médico** si hay mareo, debilidad o baja muy rápida; **psicología** si es por miedo a subir; **urgencias** si hay confusión | Coach ≤24 h hábiles; nutrióloga ≤24 h |
| S-5 | **Ánimo bajo varios días** | RS-3; en S10, ánimo diario | ≤3/10 dos semanas seguidas, o caída de 4 puntos (`06` §6.4) | "Gracias por ser {honesta|honesto} con tu ánimo. ¿Quieres platicar con tu coach esta semana?" + bloque "Cuándo pedir ayuda" | §6 · nivel 1–2 | Coach ≤24 h hábiles; psicóloga si se repite |
| S-6 | **Autocrítica que se repite** | RB-7 "Muy {dura|duro} conmigo" | 4 noches o más de 7, o 2 semanas | Coach escribe con estilo de entrevista motivacional | §6.1 "autoestima" · nivel 1 (2 si viene con desesperanza) | Coach ≤24 h hábiles |
| S-7 | **Atracón o restricción por miedo** | RS-7; mapa de antojos; chat | Una vez | "Gracias por contarlo. Le pasa a mucha gente y tiene tratamiento. Tu coach te escribe [hoy / en cuanto abra su horario, el ___]. Si es urgente o piensas en hacerte daño: 911 o [línea de crisis — por confirmar]." + "Cuándo pedir ayuda" | §6 · nivel 2 | Coach ≤4 h hábiles; psicóloga ≤72 h (≤24 h si hay compensación o restricción severa) |
| S-8 | **Angustia al registrar o pesarse** | Lo dice la persona; RS-8 alto con malestar; varios pesos en un día; usa el registro detallado para comer cada vez menos | Una vez | "Gracias por decirlo. Tu registro es para ayudarte, no para que la pases mal. Por ahora quitamos [el peso / el registro detallado] y lo platicamos con [la psicóloga / la nutrióloga]." | Mapa §10; `02` S04 y S05 · nivel 1–2 | Coach ≤24 h hábiles; psicóloga o nutrióloga |
| S-9 | **Peso que baja muy rápido** | RS-1 | **Umbral: s/d en el repo; lo define el médico responsable.** Mientras tanto, solo si la persona dice que le asusta o viene con debilidad o mareo | No se celebra. "¿Cómo te has sentido de energía? ¿Estás comiendo y tomando suficiente?" | §4 "poco apetito"; nutrióloga y médico | Coach ≤24 h hábiles |
| S-10 | **Error o duda de dosis** ("me apliqué dos veces", "¿cuántos clics?"), producto de internet | Chat, RS-6 | Una vez | Mensaje de `06` §3 o guion de §5.2 | §3 / §5 | Según `06` |
| S-11 | **Interrupción no planeada del medicamento** (costo, abasto) | RS-6a | Una vez | Mensaje de RS-6 | §5.2 ruta de costo; RR2 | Coach ≤24 h hábiles |
| S-12 | **Frases de malestar** en texto libre o audio (lista de `06` §6.1) | RB-8, chat, Tu lunes | Una vez | Según `06` | §6.1–§6.2; **crisis §7** si hay riesgo de vida | Según `06` |
| S-13 | **Baja de azúcar** (con insulina o sulfonilureas) al hacer ejercicio | RB-5 | Una vez | Mensaje de `06` §3 | §3 | Según `06` |
| S-14 | **Silencio después de una señal** | §5.5 RE-2 | — | Mensaje del coach | — | Coach ≤24 h hábiles |
| S-15 | Embarazo, cirugía, violencia mencionados | Chat | Una vez | Según `06` | §3, §6 | Según `06` |

**Reglas:**

- Las palabras clave ayudan, no filtran: **una persona lee todos los mensajes** dentro del tiempo de respuesta (`06` §6.1).
- Ningún dato del motor se usa para regañar: "comiste poco", "subiste", "no caminaste" nunca aparecen como reproche.
- Con **cualquier alerta abierta**, se pausan los mensajes automáticos de registro, de regreso y de celebración para esa persona (`06` §1.6). Se mantienen el pie semanal de urgencias y "molestia" a demanda.

---

## 10. Datos mínimos y privacidad

> **Pendiente de revisión de abogado sanitario** (`limites.md` §5: datos de salud = datos sensibles, consentimiento expreso; aviso de privacidad; consentimiento de telesalud). Se aplican las reglas de `06` §10.

### 10.1 Qué recoge el motor y para qué

| Dato | Para qué (si no cambia una meta, una ruta o una conversación, no se pide) | Canal | Quién lo ve |
|---|---|---|---|
| Proteína por comida, agua, pasos o minutos, ejercicio de fuerza | Metas y progresión | WhatsApp o web | Persona, coach, nutrióloga |
| Molestias con comida | Listas "me cae bien" y rutas de `06` | WhatsApp o web | Persona, coach, nutrióloga; médico responsable si hay alerta |
| Preguntas nocturnas, ánimo, sueño, conducta alimentaria (RS-7) | Constancia, plan de regreso y rutas | WhatsApp o web | Persona, coach; psicóloga si hay ruta |
| Peso y cintura | Tendencia y evaluación | WhatsApp o web (la persona elige; puede pedir **solo web**) | Persona, coach, médico responsable; nunca en grupo |
| Medicamento según el plan (RS-6) | Apego y rutas de costo, abasto o molestias | WhatsApp o web | Persona, coach |
| Registro detallado (fotos de comida) | Práctica de NUT-4 | WhatsApp (versión A) | Persona, coach, nutrióloga |
| Mapa de antojos | NUT-1, plan de regreso, consulta | WhatsApp o web | Persona, coach; psicóloga si hay ruta |
| Mi plan de regreso | Recaída | Web + tarjeta en WhatsApp | Persona, coach |

Todo se guarda por **código de participante**, con permisos por rol (`06` §10.1). El plazo de conservación lo define el abogado. El uso de datos para evaluar el programa lleva **consentimiento aparte** (`06` §10.1, consentimiento 5).

### 10.2 Qué **no** se pide por WhatsApp

- **Dosis**, presentación, número de clics o unidades, fotos de la receta o de la pluma (`06` §10.2).
- Los **tamizajes** de ánimo, riesgo y conducta alimentaria: van en el formulario web seguro (S00, S04, S08, S12).
- **Fotos del cuerpo**, "antes y después", fotos en ropa interior o de la báscula con la persona.
- Capturas de apps de salud que muestren otros datos: se pide **escribir el número** de pasos; si manda captura, que sea recortada.
- Estudios de laboratorio, expedientes, identificaciones, CURP, datos bancarios, domicilio (salvo crisis, `06` §10.2).
- En las fotos de comida: pedir que no salgan caras de otras personas.
- En **grupos**: nada del motor (peso, molestias, medicamento, ánimo).

### 10.3 Cuidados

- Vista previa discreta si la persona la pidió (`06` bloque CON, pregunta CON-1): las primeras palabras de cada mensaje son neutras.
- El coach usa la cuenta de trabajo de Lunes; no reenvía ni hace capturas.
- Si la persona usa una app genérica de conteo (RD versión C), se le avisa que esos datos quedan en un tercero.

---

## 11. Decisiones para Carlo

| # | Decisión | Opciones | Mi recomendación |
|---|---|---|---|
| **MH1** | **Nombre de la mecánica de constancia** | A: "Semanas con tu acción" (claro; es el mismo nombre de la métrica de `08`) · B: "Lunes que sí" ("Llevas 6 lunes que sí": une la marca con "el lunes empiezo… y sí empezó") · C: "Mis semanas" | **B para lo que ve la persona y A como nombre interno de la métrica.** B convierte el nombre de la marca en algo que la persona va juntando sin poder perderlo. Si te parece que se confunde con el ritual "Tu lunes", **A**. |
| **MH2** | **Hora del registro diario** | A: la elige la persona (sugerencia 9:00 p. m.) · B: hora fija para todos · C: dos momentos (mediodía y noche) | **A.** Autonomía y menos mensajes. C duplica interrupciones sin dato que lo justifique. |
| **MH3** | **Peso semanal o diario** (mapa D9) | A: semanal en Tu lunes, diario opcional · B: diario para todos · C: cada 15 días | **A.** Pesarse diario o semanal dentro de un programa da resultados parecidos [CO48 · ensayo] y pesarse diario no causó daño psicológico [CO49 · asociación] [CO50 · ensayo]. En mantenimiento se puede ofrecer el pesaje diario a quien quiera: con un programa redujo el rebote [CO52 · ensayo]. Con conducta alimentaria alterada decide la psicóloga. |
| **MH4** | **¿Cuándo empieza la meta de pasos o minutos?** (el orquestador ya lo dejó en S02 para que coincida con `07` H.3–H.4; falta tu visto bueno) | A: S02, línea base en S00–S01 (como está escrito) · B: S04, cuando el currículo enseña movimiento | **A**, con un mensaje sencillo ("tu meta de esta semana: 3,500") y la explicación completa en S04-L2. Da 11 semanas de progresión en lugar de 9 y +300 es poco. Si prefieres no sumar nada en la semana de síntomas, **B**. |
| **MH5** | **Umbral de la alerta temprana (S01–S02)** | A: ≤3 días con registro en la semana · B: 2 días seguidos sin registro · C: cualquier día sin registro | **A o B, lo que pase primero.** C satura al coach y se siente como vigilancia. |
| **MH6** | **Mensajes por inactividad** (misma decisión que A8 de `05`) | A: escalera de `05` §5.3 (día 1 nada; día 3 tarjeta automática + coach; coach a los 7, 14 y 30 días, máximo 4 mensajes; luego se detiene; una sola invitación en la medición de 6 meses) · B: más corta (se detiene a los 14 días, 3 mensajes del coach) · C: contacto mensual indefinido de "puerta abierta" después de los 30 días · D: recordatorio diario | **A.** Detecta temprano sin perseguir y tiene fin claro. **C no recomendada:** sin fecha de fin se vuelve retención disfrazada y llena el teléfono de quien ya decidió irse. D es justo lo que no queremos. |
| **MH7** | **Días de pausa** | A: la persona marca hasta 2 días por semana sola; semanas de pausa con su coach · B: sin límite · C: solo el coach los marca | **A.** Le da control sin que la pausa se vuelva la regla sin que nadie lo note. |
| **MH8** | **Herramienta del registro detallado de macros y kcal** | A: diario de fotos por WhatsApp + medidas caseras, revisado por la nutrióloga · B: formulario propio con alimentos mexicanos · C: app genérica de conteo | **A en la cohorte cero** (6–8 personas, poca carga para ellas); **construir B para la cohorte de pago**; C solo si la persona ya usa una. |
| **MH9** | **¿La versión chica cuenta como "semana con tu acción"?** | A: sí · B: no, solo la estándar | **A.** Si la chica no cuenta, los días difíciles vuelven a sentirse como fracaso. La chica no hace subir metas, así que no se "regala" progreso. |
| **MH10** | **¿Recordatorio si no contesta esa noche?** | A: ninguno · B: uno, una hora después | **A.** Menos carga; se puede registrar a la mañana siguiente. |
| **MH11** | **Agua en vasos o sí/no** (mapa §10, `07` y este motor ya cuentan vasos en rangos; queda tu visto bueno) | A: rangos de vasos (un toque) · B: "¿llegaste a tu meta? Sí · Casi · No" | **A**, y pasar a B para quien diga que le pesa (§2.7). |

**Lo que necesito de cada profesional (cuando estén confirmados):**

- **Médico responsable:** umbral de "peso que baja muy rápido" (S-9) y de "peso que sube varias semanas" (§6.4); procedimiento de pesaje y de cintura en casa; validar reglas de pasos, caminata y fuerza (§4.1–4.3) y las señales S-1 a S-3 y S-13; tiempos de respuesta.
- **Nutrióloga con cédula:** escalera de proteína y palmas por comida (§4.4); meta y escalera de agua (§4.5); traducción del registro detallado con el SMAE y cuántas personas puede revisar por semana (§2.9); umbral de "casi no comí" (S-4).
- **Psicóloga con cédula:** las 2 preguntas nocturnas y sus respuestas automáticas (§2.3–2.4); quién se pesa y quién hace el registro detallado si hay conducta alimentaria alterada; mensajes de regreso (§5.4); "Mi plan de regreso" (§6); mapa de antojos (§7); umbrales de S-5 a S-8.

---

## 12. Notas de fuentes y errores encontrados

Para el orquestador (registrar en `preguntas-y-decisiones.md`). Ya se quitaron los puntos resueltos: 07 usa "Proteína" y "Para probar distinto", manda a urgencias por dolor de pecho y pone las metas desde S02; el currículo se está corrigiendo.

1. **Registro detallado: semana distinta.** `07-nutricion-y-movimiento.md` G.4 pone la práctica de 3 días "en semana 3 o 4"; el mapa (§10) y el currículo (S05) la ponen en S05. Este motor sigue a S05.
2. **Alerta temprana sin ID.** `04-benchmark-noom/como-funciona-noom-y-como-replicarlo.md` §4.2 dice que "los datos de Noom muestran que la constancia en el registro de la semana 2 separa a quienes bajan de peso de quienes caen en efecto yoyo", sin citar artículo. El más cercano en la matriz es N18 (registro temprano y trayectorias a 16 semanas; solo cribado de resumen, asociación). El detalle "semana 2" y "efecto yoyo" no se pudo verificar en el repo.
3. **"+300 pasos" citado como decisión de Carlo.** `07` H.3 cita la regla como `[Carlo 2026-11-19 · decisión de Carlo]`, pero las notas del 19-nov no mencionan +300: aparece como ejemplo ("p. ej.") en `00-empieza-aqui/encargo.md` y como ajuste de Noom en `lo-determinante.md` §5.7. Aquí y en `07` H.3 se cita como opinión (ejemplo del encargo).
4. **Mini registro de molestias: frecuencia distinta.** `07` F.8 pide registrar todas las comidas principales en "semanas 1–3"; el currículo S02 pide 4 días. Unificado (orquestador, 2026-11-25) en `02`, `04`, `07` y `08`: la pregunta diaria de un toque ("¿Tuviste alguna molestia hoy? No · Sí · Algo urgente") va todo el programa; el registro detallado "qué comí → cómo me cayó" va 4 días completos en S02; en S03, cuando haya molestia; después, a demanda con la palabra "molestia" (§2.2).
5. **Agua: sí/no o vasos.** Resuelto: el mapa §10 ya dice vasos en rangos de un toque, como `07` F.3 y este motor (RB-2). Falta el visto bueno de Carlo (MH11).
6. **Benchmark: rachas con días de descanso.** `04-benchmark-noom/…` §4.2 ("Motor diario") propone rachas con días de descanso y "1 punto" por tres acciones. Este motor no usa rachas ni puntos (`limites.md` §4); usa "semanas con tu acción" y días de pausa sin contador. Informativa.
7. **Intensidad de síntomas.** Unificado: la escala única es la de 0 a 10 de `06` §4 (es la que va a la consulta y la que usan `05` y `06`). En WhatsApp se contesta con tres botones de un toque que son sus tramos: 1–3 leve · 4–6 media · 7–10 fuerte (§2.4); `07` F.8 usa los mismos.
8. **Mismos códigos para dos cosas en `06`.** Resuelto: las preguntas de consentimiento ahora son el bloque CON (CON-1 a CON-4); las rutas de movimiento siguen como M1/M2/M3.
9. **Sin fuente en el repo (s/d):** precisión de las kcal de aparatos; umbral de pérdida de peso rápida; procedimiento casero de cintura; instrumento de automaticidad; tiempos de respuesta; modelo de Marlatt; principio de recompensa inmediata (solo Macklin H11, sin estudio en el índice); "puedes hablar pero no cantar".
