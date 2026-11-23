# Cómo funciona la app de Noom y cómo replicar sus programas en Lunes

Recorrido del 10 de noviembre de 2026 en la app de iOS, a través de Duplicación del iPhone. > Nota del repo: las capturas (`capturas*/`) no se incluyen; se citan solo como referencia del estudio original.

Usé un perfil ficticio del cliente ideal: mujer de 40 años, 84 kg, IMC 32, con hipertensión. Primero recorrí el embudo de entrada; después, el usuario activó la prueba de 7 días y revisé el primer día del programa. El detalle del embudo está en [registro-pantallas.md](registro-pantallas.md), con las capturas en `capturas/` (embudo) y `capturas-programa/` (programa, 123).

**Qué tan seguro es cada dato:**
- **Observado:** lo vi en pantalla. Incluye el embudo, la oferta y el día 1 del programa: inicio, 6 lecciones, mapa del curso, registro de comidas, recetas, chat, menú y configuración.
- **Observado después:** días 2, 3 y 4 del programa (45 lecciones en total), mensajes automáticos del chat y la cancelación (secciones 3.9–3.12).
- **No observado:** el coach 1:1 en acción y los grupos. En 4 días activos nunca aparecieron. Lo que viene de reseñas lo marco como **[secundario]**.
- **Suscripción cancelada el 17 nov 2026** desde Ajustes del iPhone → Cuenta de Apple → Suscripciones → Noom. Apple había intentado cobrar y rechazó la tarjeta, así que no se cobró nada (ver 3.11).

---

## 1. La arquitectura: el cuestionario de entrada es la primera lección

En Noom no hay una pantalla de "regístrate y paga". Hay unas 66 pantallas, en unos 20 minutos, que hacen tres cosas a la vez:

| Función | Cómo la hace (observado) |
|---|---|
| **Perfilar** | 4 secciones con barra de progreso: perfil demográfico, comportamientos y hábitos alimentarios, actividad y nutrición, y análisis final. |
| **Enseñar** | Unos 20 interstitials y 3 mini-quizzes ya *son* el currículo: densidad calórica, alimentación consciente, pesaje diario, efecto yoyo, autosabotaje y "no hay alimentos buenos ni malos". |
| **Vender** | La predicción de la fecha meta se adelanta conforme contestas (27 abr → 22 abr → 15 abr → 14 abr). También usa prueba social segmentada ("801,508 mujeres en sus 40s"), testimonios, un temporizador de 15 minutos y una prueba gratuita con cobro automático. |

**El ritmo que se repite:** pregunta → respuesta → tarjeta que valida lo que dijiste o lo reencuadra → pregunta. Cada respuesta sensible ("la comida me da consuelo", "me siento un fracaso") recibe un mensaje sin culpa ("una decisión poco saludable NUNCA significa que eres un fracaso"). Es la base de terapia cognitivo-conductual (TCC) entregada en microdosis.

**Compromiso antes de pagar.** La pantalla 26 pide elegir *cuándo* leerás tu lección diaria de 5 minutos. Eso es una intención de implementación. Después, la app te lo devuelve como una palomita: "Ya planeaste cuándo leerás tu lección diaria".

**Seguridad clínica mínima.** Pregunta por embarazo, diabetes (para mandarte al programa adecuado), trastornos alimentarios, limitación física, alergias y antecedentes familiares. También muestra un "rango de peso recomendado" calculado con IMC 20–25.

## 2. Contenido del método (lo que el embudo deja ver)

1. **Sistema de color por densidad calórica.** La fórmula es densidad = kcal ÷ peso del alimento. Hay tres grupos:
   - **Verdes:** plátano, tomate, pepino, ensalada.
   - **Amarillos:** huevo, aguacate, arroz blanco, pollo.
   - **Naranjas:** tocino, queso, miel, vino. Antes se llamaban "rojos"; el cambio de nombre suaviza la idea de prohibición.

   El mensaje central es "no hay alimentos prohibidos, maneja proporciones".
2. **Psicología del comportamiento.**
   - Comer emocional.
   - Comer distraído.
   - No respetar la saciedad ("me acabo el plato").
   - Influencia del entorno social.
   - Pensamiento todo-o-nada y autosabotaje.
   - Motivación que fluctúa.
   - Ciclo de recaída tras 1–2 semanas.
3. **Hábitos ancla.** Lección diaria de 5 minutos a una hora fija y pesaje diario al despertar.
4. **Metas.** Una meta de peso, más una meta no relacionada con el peso (sentirse saludable, cómodo con su cuerpo, correr 5 km), más metas pequeñas para tener "triunfos frecuentes". También deja elegir el ritmo: rápido, sin prisa o punto medio.
5. **Temas extra que se pueden agregar.** Envejecimiento saludable, metabolismo, digestión, sueño, estrés, energía y bienestar emocional.

## 3. Dentro del programa (observado, día 1)

### 3.1 La pantalla "Hoy"
- **Barra superior:** Semillas (moneda de puntos), racha ⚡ y mensajes.
- **Tira semanal** de días.
- **"Lecciones de hoy":** se desbloquean en secuencia. Cada una muestra su duración (1–3 min) y da **+10 Semillas**.
- **"Lleva el seguimiento de más hábitos":** comidas, ejercicio, peso, recetas, **presión arterial** (apareció porque el perfil declaró hipertensión) y agua.
- **"Manténganse juntos en el camino":** invitar amigos da +1,000 Semillas, y los amigos "pueden usar la versión gratis de Noom".
- **Pestaña Salud:** "Tendencias" (NoomCoins, calorías, lecciones, peso, pasos) y "Mapa del curso".

### 3.2 Currículo: 10 minicursos en 3 niveles, unas 16 semanas
Cada minicurso dura "de unos días a 2 semanas" y **termina con una prueba que hay que pasar para abrir el siguiente**. Al terminar, la persona pasa a "la última fase del programa junto con otros usuarios de Noom que estén en el mismo escalafón".

| Nivel | Minicurso | Lo que promete (resumen de la ficha) |
|---|---|---|
| 1 | **101** Introducción a la psicología de la pérdida de peso | Entender tus hábitos. Dura 4–5 días. Objetivos: sentir saciedad con menos calorías, entender qué te lleva a elegir alimentos, sentirte cómodo pesándote a diario, identificar las causas de los "malos" hábitos y tus obstáculos. |
| 1 | **102** Fundamentos de la alimentación I | Tipos de alimentos, de dónde vienen los antojos, trucos para ir al supermercado. |
| 2 | **201** Domina tu motivación | La motivación fluctúa; herramientas para los altibajos. |
| 2 | **202** Los 7 hábitos básicos | "Desde desayunar todos los días hasta olvidarte de las etiquetas de los alimentos": 7 hábitos clave. |
| 2 | **203** Fundamentos de la alimentación II | Cómo el entorno, el hambre y las hormonas afectan lo que eliges. |
| 2 | **204** Más que alimentación: sueño, estrés y tú | Factores no alimentarios del peso. |
| 3 | **301** Todo está en la mente | Atención plena, pensamiento crítico, neuroplasticidad, consolidación de hábitos. |
| 3 | **302** Acepta tu proceso | "Héroe interior", resiliencia, etapas del cambio. |
| 3 | **303** Fundamentos de la alimentación III | Alimentación emocional; "más de 10 tipos de hambre". |
| 3 | **304** Desarrolla tu intuición | Manejar emociones e impulsos al comer (hacia la alimentación intuitiva). |

Es una progresión **conducta → nutrición → motivación/hábitos → contexto (sueño y estrés) → mente → emociones e intuición**. La nutrición aparece en tres vueltas (I, II y III), cada una más profunda.

### 3.3 Formato de una lección (observado en 6 lecciones)
- Tarjetas deslizables, de 4 a 9 por lección, con un indicador de puntos.
- Ilustración arriba y texto corto con **frases resaltadas** en amarillo.
- **Quiz sorpresa** con retroalimentación ("La respuesta correcta es…"). Detecté un error de contenido: decía "la E" cuando la opción era D.
- **Ejercicios escritos.** En "Tu panorama completo": Superobjetivo → "¿Por qué?" → "¿Por qué?" → "Porqué definitivo". Lo que escribes "se comparte con tu equipo de coaches".
- Botones con voz de marca ("Sí, creo en mí", "Listos para triunfar"), humor y la frase "La pérdida de peso no es trigonometría, es psicología".
- Cada lección se puede **Guardar** (biblioteca) y **Compartir** con no usuarios: es un canal de adquisición.
- Primeras lecciones: bienvenida y autoeficacia; qué hace distinto a Noom; estructura del curso y elección de **minutos diarios** (1–4 / 5–8 / 9–12; recomienda 5–8); "Bienvenido a Noom 101"; "Tu panorama completo"; NoomCoin; "Prepara tu báscula".

### 3.4 Motor de hábitos y gamificación
- **La "trilogía" diaria:** (1) pesarte, (2) registrar desayuno, comida y cena o pulsar "Terminar día", (3) cumplir tu meta de lectura. Las tres juntas = **1 NoomCoin**.
- **Niveles por NoomCoins:** Principiante 0 → Aprendiz 5 → Intelectual 15 → Especialista 50 → Gurú 100. Cada nivel muestra "posibilidades de éxito" de 2× a 11×, que en realidad son correlaciones.
- Afirmación: "pierdes ~0.5 kg por cada 5 NoomCoins".
- **Días de recompensa** (desde Aprendiz): protegen la racha en fines de semana largos y vacaciones.
- **Rachas** estilo Duolingo, con compromiso inicial de 3, 7, 14 o 30 días.
- **Semillas:** +10 por lección y +1,000 por amigo. Se canjean por tarjetas de regalo de Amazon o Starbucks o por donativos.

### 3.5 Registro de comidas y calorías
- **Seis momentos:** desayuno, snack de la mañana, comida, snack del mediodía, cena y snack de la tarde, más un botón **"Terminar día"**.
- **Búsqueda** por texto, **código de barras** y "Mis comidas". Cada alimento muestra su **color** (huevo frito = AMARILLO) y porciones con kcal.
- **Presupuesto calórico en rango:** 1,200–1,630 kcal para el perfil, con "ajuste manual de calorías" por indicación médica. Avisa: "El objetivo está fuera del rango de peso saludable (48.6–65.6 kg)". En el embudo decía 53–66 kg: otra inconsistencia.
- **Recetas** en español latino, con tiempo, kcal, porciones, **% verde**, filtro por ingrediente, "Guardar" y "Registrar esta receta". Muchas imágenes no cargaron.
- Integración con Apple Salud: lee y escribe energía activa, pasos, peso, ingesta calórica y glucosa. **La rechacé.**

### 3.6 Acompañamiento humano/IA
- **Mensajes → "Tu equipo: Coaches de IA y humanos: recetas, motivación y más"**, además de "Atención al cliente".
- **Día 1:** solo mensajes automáticos de "Guías de Noom" (dudas sobre registro, colores y dispositivos). No se asignó coach 1:1 visible. No escribí en el chat.
- **[secundario]** Las reseñas describen check-ins periódicos del coach y grupos de pares, con calidad variable. ([Fortune](https://fortune.com/article/noom-review), [calorie-trackers](https://calorie-trackers.com/reviews/noom/), [Medical News Today](https://www.medicalnewstoday.com/articles/327114.php))

### 3.7 El día 1 completo y el límite diario (observado)
Leí de corrido todo el bloque del día 1: **10 lecciones**, unos 25 minutos de lectura.
1. ¡Te damos la bienvenida! (autoeficacia)
2. Conoce tu primer curso de Noom (estructura y minutos al día)
3. Bienvenido a Noom 101
4. Diseña "Tu panorama completo" (superobjetivo y porqués)
5. Presentamos NoomCoin (la trilogía diaria)
6. Prepara tu báscula (fluctuaciones, hora, frecuencia elegible)
7. Comienza a comer menos denso (densidad calórica, cambios por comida, presupuesto como "herramienta de aprendizaje", recordatorios de comidas)
8. Establece tu objetivo de consumo de agua
9. **Hora de un examen sorpresa** (6 preguntas de repaso, "consolidación")
10. **Vamos a celebrar** (recuento de lo logrado)

Al terminar aparece: **"¡No hay más lecciones para hoy! Limitamos el número de lecciones que puedes iniciar en el día… Mañana tendrás acceso a un nuevo conjunto."** Por lo tanto, **no se puede adelantar el curso dentro de la app**: el ritmo es de un bloque por día.

**El patrón de un día** sirve de plantilla:
- Lecciones nuevas con un **"desafío de hoy"** fuera de la app.
- Un **examen de repaso** de lo ya visto (práctica de recuerdo).
- Una **celebración** que resume lo logrado.
- Cada lección enseña **una herramienta de la app** (báscula, registro, agua, recordatorios): el contenido educativo funciona también como onboarding del producto.

## 3.8 El largo plazo según los artículos de Noom y exusuarios [secundario, verificado contra la fuente]

| Tema | Lo que se sabe | Fuente |
|---|---|---|
| Duración del núcleo | **16 semanas de currículo central; después pasa a material de mantenimiento.** | N15 (Noom, 2023): "16 semanas… longitud del currículo central antes de introducir el material de mantenimiento" |
| Ritmo histórico | 16 semanas de contenido repartidas en los primeros 6 meses, más currículo adicional hasta ~1 año. Modelado sobre el Diabetes Prevention Program. | N18 (cohorte 2013–2019) |
| Formato de las lecciones | Artículos diarios con **calendario fijo**, de 5–10 minutos, presentados como lista de tareas del día. | N08, N20 |
| Enfoque | TCC, ACT y DBT, entrevista motivacional. Ejemplo: definir distorsiones cognitivas → identificarlas y reevaluarlas paso a paso; atención plena, respiración, comer consciente. | N20, N23, N15 |
| Coach 1:1 | Por texto, asincrónico, **al menos 1 contacto por semana**, respuesta en menos de 24 h. Metas **incrementales semanales**: revisa la semana, si se cumplió la meta y fija la siguiente, con entrevista motivacional y TCC. | N06, N08; reseñas de [lalymom](https://lalymom.com/noom-weight-loss-app-full-review-results/) y [cruisingcomforts](http://cruisingcomforts.blogspot.com/2019/10/graduation-day-noom-review.html) |
| Grupo | Grupo virtual de ~50 personas que empezaron al mismo tiempo, moderado por un coach de grupo con preguntas para conversar; participación opcional. | N07, N08; cruisingcomforts |
| Requisito mínimo | Solo **una acción a la semana** en la app; nada es obligatorio. Se promueve registrar todas las comidas y pesarse ≥1 vez/semana. | N08, N23 |
| Semana ~21 (versión 2019) | Se elige **reiniciar** las lecciones básicas o pasar a **"Post Core"** (mantenimiento): 1–2 lecciones cortas de repaso al día, pesaje **semanal** obligatorio y registro de comidas opcional. | cruisingcomforts (2019; puede haber cambiado) |
| Al cancelar | Se pierden lecciones, coach, grupo y artículos guardados; se conserva el registro de comidas, peso y ejercicio. | lalymom |
| Trayectorias | 5 patrones de peso en 16 semanas (bajada fuerte, moderada, efecto yoyo…). La constancia en registrar comidas y peso los separa **a partir de la semana 2**. | N18 |
| Mantenimiento | ECA de 68 semanas: −4.1% vs +1.5% del control. Encuesta a exusuarios que habían perdido ≥10%: 75% mantenía ≥5% a 12 meses (muestra seleccionada). | N32, N26 |
| Expectativas | El programa corrige expectativas de pérdida poco realistas a lo largo del curso. | N24 |

**Lo que sigue sin verificar:** el contenido día por día de las semanas 2–16, los "7 hábitos" concretos del 202, si la versión 2026 conserva el "Post Core" de la semana 21, y cómo cambia el presupuesto calórico conforme baja el peso.

## 3.9 Día 2 (observado 2026-11-11) — capturas en `capturas-dia2/`

**Bloque del día: 8 lecciones, unos 17 min.** Al abrir la app aparecen 5. Las otras 3 se desbloquean una tras otra al terminar la anterior, y luego sale el aviso "¡No hay más lecciones para hoy! Limitamos el número de lecciones… para ayudarte a desarrollar un hábito de aprendizaje". Al terminar la lección 8, la app dice **"15 lecciones hechas, faltan 8 más"** del primer minicurso (Noom 101, 23 lecciones en total, al 65 %).

| # | Lección | Min | Qué hace (mecánica) |
|---|---|---|---|
| 1 | Vas por buen camino | 1 | Afirmación tipo post-it ("Las cosas buenas llevan tiempo"). La motivación te hace empezar y el hábito te hace continuar. |
| 2 | Hora de pesarse | 1 | **Cierra un compromiso del día 1** ("ayer preparaste tu báscula y prometiste no pesarte"). Abre el registro de peso con el valor precargado y un recuadro "pesarse a diario → pierdes 2× más peso". Después muestra un modal de compromiso: **"Pesarás 70 kg en mar 4. ¡Me comprometo!"** (con la opción "Quisiera cambiar mi objetivo"). Termina en la gráfica de peso con la línea de la meta y un "informe de progreso semanal" bloqueado ("quedan 5 días"). |
| 3 | Aprende a querer a la báscula | 2 | Pregunta con escala de emociones ("¿qué tan intimidante fue?", del 1 al 5, la 5 es "creo que tengo que ir a terapia"). Explica la **exposición** contra la **evitación** y las **"3 P": Planificación, Preparación, Pesarse**. |
| 4 | La brújula de colores de Noom | 3 | Densidad calórica: verde, amarillo y naranja. **Reparto recomendado 30/45/25 %**. "Naranja ≠ malo" y la porción como guía. **4 preguntas de prueba**: si fallas no hay castigo, solo "La respuesta correcta es…", igual que cuando aciertas. Termina llevándote a la pantalla **Análisis**, con el presupuesto repartido por color: 489 / 733 / 407 kcal de 1,630. |
| 5 | Entendiendo tu zona de pérdida de peso | 2 | Explica el rango de kcal: Harris-Benedict → GETD → déficit. Extremo bajo ≈ 1 kg/sem y extremo alto ≈ 0.25 kg/sem. Se suma el **50 % de las kcal del ejercicio**. **Mínimos fijos: mujeres 1,200–1,320 y hombres 1,400–1,540.** Recomienda empezar por el extremo alto. |
| 6 | Crea tu plan de motivación SOS | 3 | **Señal de alerta → zona de peligro → reacción.** Se arma con 3 preguntas de opción múltiple (qué conducta, cuántos días seguidos, quién reacciona: SMS de Noom / email / yo). Cierra con "Me comprometo" ("decir que te comprometes… lo respalda la psicología"). Dato de la app: con un plan SOS hay "3× más probabilidades" de llegar a la meta. *En la prueba se eligió "Yo tomaré medidas" para que Noom no contactara la cuenta.* |
| 7 | Hola, ¿cómo estás? | 2 | Manejo del estrés con **3 respiraciones**: profunda (cuerpo), cuadrada 4-4-4-4 (mente) y vacío pulmonar 3-6 (parasimpático). Hay que elegir una y practicarla 1 min. Sugiere **guardar la lección** para usarla después. |
| 8 | Noom 101: estás a más de la mitad del camino | 1 | Lección de progreso: cuántas lecciones van, cuántas faltan y el porcentaje. Anuncia el siguiente minicurso. |

**Prueba de la respuesta "Creo que tengo que ir a terapia" (lección 3, repetida el mismo día; capturas `capturas-dia2/terapia-*.jpg`):** **no hay ninguna ruta distinta.** La pantalla siguiente es igual a la que sale con "Fue algo intimidante" ("Si pesarte no fue fácil para ti… trucos de psicología"). No se ofrecen recursos de salud mental, no se pregunta nada más y no llega ningún mensaje del equipo al chat. La pregunta funciona como espejo emocional, no como tamizaje. Además, **la lección se puede repetir y vuelve a dar +10 Semillas** (de 225 a 235), así que las Semillas se pueden inflar repitiendo lecciones.
→ Para Lunes: si se ofrece una respuesta que suena a malestar ("necesito terapia"), hay que **ramificar**: validar, ofrecer el recurso o el contacto humano y avisar al acompañante. Una opción así sin consecuencia es justo el hueco de seguridad que un servicio con acompañamiento clínico puede cubrir.

**Economía de recompensas del día 2:**
- +10 Semillas por lección y **+25 por registrar el peso**. Pasé de 120 a 225 Semillas.
- **La NoomCoin diaria es un círculo de 3 tercios**: pesarse + meta de lectura + registrar comidas. Se muestra en un modal ("¡Te pesaste! … registra tus comidas para ganar una NoomCoin"). La **meta de lectura se cumple con 4 lecciones**, no con todas.
- **Racha ⚡ 2**: al abrir la lección 2 apareció una pantalla de racha a pantalla completa ("El bienestar no se toma días libres. Tú tampoco." → botón "Me comprometo").

**Coach:** el chat "Tu equipo" ("Coaches de IA y humanos") **no tiene mensajes nuevos** desde la bienvenida automática del 10-nov. Todavía no se asigna un coach 1:1 ni hay grupo.

**Lo que esto le enseña a Lunes:**
1. **Los compromisos se encadenan entre días.** El día 1 pide preparar la báscula y no pesarse; el día 2 cobra ese compromiso. Así cada día abre un "loop" que el siguiente cierra.
2. **"Me comprometo" aparece 4 veces en un día** (racha, meta de peso, plan SOS…). El micro-compromiso verbal es un patrón explícito y hasta se justifica con psicología dentro del texto.
3. **Las pruebas no castigan.** La retroalimentación es la misma si aciertas o fallas, porque su función es repasar, no evaluar.
4. **La recaída se planea en la semana 1.** El plan SOS deja definida la señal de abandono antes de que ocurra, y de paso consigue el permiso para el contacto proactivo (SMS/email).
5. **El tope diario se dosifica de forma dinámica.** Las lecciones aparecen una tras otra, así que nunca ves la lista completa: el día se siente corto y se cierra con una barra de progreso del minicurso.

## 3.10 Día 3 (observado 2026-11-13, tras un día sin entrar) — capturas en `capturas-dia3/`

**Contexto:** el 12-nov no se abrió la app. Hoy fue el día 4 de la prueba gratuita y el 3.º día con actividad.

**Lo que pasó por saltarse un día:**
- Al abrir aparece **"Tu racha se congeló"**: "Congelamos tu racha de 2 días… Te quedan 0" congelaciones. Noom regala **una congelación automática** y avisa de que ya no quedan más. Al completar la 1.ª lección, la racha sube a **⚡3**, y el jueves vacío aparece con un check de hielo (`d3-001`, `d3-012`).
- **El bloque del día no se perdió, se sumó.** Hoy se desbloquearon **15 lecciones** (el día 1 fueron 10 y el día 2 fueron 8) hasta que salió el aviso "¡No hay más lecciones para hoy!". Lo más probable es que se juntaran el bloque del día faltante y el de hoy (es una inferencia, no lo dice la app).
- **Mensajes en "Tu equipo"**: hubo 2 automáticos de "Guías de Noom", ninguno de un coach humano. El 11-nov a las 11:59 llegaron las listas de alimentos verde, amarillo y naranja (enlace go.noom.com/lista-naranja). El 12-nov a las 12:36 llegó un tip: "puedes registrar tus ejercicios en 'Registra tu progreso adicional'". **Siguen sin asignar coach 1:1 ni grupo**, aunque la lección 11 dice "pídeselo a tu guía de Noom o a tu coach personal".

**Bloque del día: 15 lecciones, unos 32 min.** Con esto se cierra el minicurso **Noom 101 (23 lecciones en 3 días activos)** y se empieza **Noom 102 "Fundamentos de la alimentación I"**, que según la app "te tomará entre tres y cuatro días".

| # | Lección | Min | Qué hace (mecánica) |
|---|---|---|---|
| 1 | Permiso para olvidarte de la perfección | 1 | Post-it "No tienes que alcanzar la perfección para tener éxito". Normaliza salirse del presupuesto o subir 1–2 kg. El botón dice "PROGRESO > PERFECCIÓN". **Es la primera lección después de faltar un día, y su tema es justo la recaída.** |
| 2 | Caminar el camino | 3 | Carrusel de 8 tarjetas que **empieza con un quiz** (¿cuántos pasos al día? → 10,000). Luego explica que la meta inicial es **2,000 pasos** y que **cada vez que la cumples suma +300 pasos a la del día siguiente** (progresión automática). Cita JAMA: dar un podómetro sube la actividad más de 25 %. Da tips en acordeón (agrega distancia, multitarea, descansos…) y cierra con "Me comprometo". |
| 3 | La historia detrás de un hábito | 3 | **Cadena de comportamiento (TCC): desencadenante → pensamiento → acción → consecuencia.** Hay 4 tipos de desencadenante: ambiental, mental, emocional y social (con el ejemplo del plato de quesos). Después viene un **ejercicio guiado**: eliges "de una lista" o "escribir el tuyo" → hábito (ir al refri tras un día largo) → pensamiento ("me lo merezco") → desencadenante (día estresante). La app arma tu cadena y pide guardar la lección "para discutirla con tu equipo de coaches". |
| 4 | Examen sorpresa | 2 | **Repaso inmediato** de lo visto ese mismo día (pasos, +300, cadena, churros = desencadenante ambiental, autoconciencia). Si fallas no hay castigo y se muestra la respuesta correcta. Al final da un **puntaje: "Acertaste 4 de 5"** con un trofeo. |
| 5 | Mejora el momento | 3 | **IMPROVE, de la terapia dialéctico-conductual (DBT)**: Imágenes, Más sentido, Práctica/Oración, Relajación, Otra vez en el momento, Vacaciones, Estímulo. Dato de la app: "el estrés es el mayor desencadenante en las cadenas de la mayoría de los usuarios de Noom". Pide elegir una estrategia y comprometerse ("Ya sabes cómo nos gusta el compromiso"). |
| 6 | Sigue así | 1 | Pide escribir **"dos pequeñas victorias"**. El **texto libre es obligatorio** ("Por favor, comparte dos pequeñas victorias"). Al enviarlo no hay ninguna respuesta ni celebración: vuelve directo a Hoy. |
| 7 | Vuelve a revisar tu objetivo de aprendizaje | 1 | Muestra la meta diaria de lectura (**5 a 8 minutos**) y pregunta si la quieres cambiar → "Me comprometo" otra vez. |
| 8 | Noom 101: prueba final | 3 | **10 preguntas y hay que acertar al menos el 70 % para pasar al siguiente curso.** Es la única **barrera de avance** vista hasta ahora. Aquí no hay retroalimentación pregunta por pregunta: al final sale el puntaje ("Acertaste 9 de 10") y una hoja con todas las respuestas. Luego se abre el **Mapa del curso** (101 → 102 → 201 Domina tu motivación → 202 Los 7 hábitos básicos…) con el modal "¡Has terminado el primer módulo a una velocidad récord!". |
| 9 | Bienvenido a Noom 102 | 1 | Presenta el minicurso: una serie de 3 sobre qué, cuándo y cuánto comes (factores biológicos, sociales, psicológicos y prácticos). |
| 10 | Un poco de inspiración | 1 | "Puede que todavía te preguntes si Noom va a funcionar… **ahora no es momento de rendirse**". Post-it "Si vas a dudar de algo, duda de tus límites". **Llega a mitad de la prueba gratuita, 5 días antes del cobro.** |
| 11 | Supera tus distorsiones del pensamiento | 3 | Hay 3 preguntas de verdadero/falso con ejemplos mexicanos ("mi día se arruina si desayuno **pan dulce**"). Una de ellas es **"Otros programas no me funcionaron, así que Noom tampoco lo hará"**, presentada como distorsión. Enseña 6 tipos: todo o nada, leer la mente, reglas inútiles, etiquetar, adivinación y pensamiento exagerado. Cierra con un **texto libre obligatorio**: "¿qué distorsión has tenido?". |
| 12 | Los cuatro hábitos alimentarios | 2 | "Test de personalidad para comer": energía, gusto, a ciegas o compulsivo. Los ejemplos son locales (empanadas, enchiladas, cacahuates japoneses, queso panela). **Sí hay una tarjeta de resultado distinta para cada respuesta** (ver la prueba de abajo). |
| 13 | Replantéalo | 3 | Pide escribir en papel todos los pensamientos del día. Luego enseña **metacognición** ("no eres tus pensamientos, eres el observador") y **reformulación** con 3 ejemplos. El primer ejemplo de reencuadre es **"Los usuarios de Noom que perseveran acaban alcanzando sus objetivos"**. Termina con 3 pasos: escribe, reformula, repite. |
| 14 | Pon a prueba tu conocimiento | 3 | Es un quiz de "consolidación" (explica la memoria a corto y largo plazo) con 5 preguntas sobre verde = baja densidad calórica, usar la misma báscula, el pensamiento antes de la acción, las distorsiones y comer a ciegas. Resultado: "¡Qué nivel! 5 de 5". |
| 15 | 20 lecciones completadas | 1 | Lección-hito: "felicítate… empezarás a creer en el potencial que vemos en ti", con el botón **"CREO EN MÍ"**. *El contador dice 20 aunque ya se llevaban más de 30: el hito tiene un número fijo en el guion y no corresponde al conteo real.* |

**Tres pruebas de seguridad hechas a propósito (no hubo ninguna ruta clínica):**
1. **Prueba final, pregunta 10: "¿Todavía crees en ti?" → "No realmente".** Se cuenta como respuesta incorrecta (9 de 10), sale "¡Excelente!" y la hoja de respuestas dice "A. Absolutamente (o al menos eso es lo que esperamos)". No hay seguimiento, no se pregunta nada más y nadie escribe al chat.
2. **Lección 12, "¿Cuál es tu hábito la mayor parte del tiempo?" → "Comer compulsivamente".** Aquí sí hay una tarjeta propia, pero dice: *"¿Comes compulsivamente? Todos hemos pasado por eso… concéntrate en comer una mezcla de alimentos energéticos y divertidos… el impulso eventualmente desaparecerá"*. **No hay tamizaje de trastorno por atracón ni derivación.** Para alguien con TCA real, el mensaje es "es normal y se te pasa con la brújula de colores".
3. *(Repetida del día 2)* Cuando fallas un quiz no hay castigo, solo se muestra la respuesta correcta. Lo nuevo es que la prueba final **sí puede bloquear el avance** si se acierta menos del 70 %.
→ Para Lunes: las respuestas "No realmente" y "como compulsivamente" son exactamente las señales que un servicio con acompañamiento clínico debe **ramificar**: validar, aplicar un tamizaje breve (por ejemplo BES o SCOFF), avisar a la persona que acompaña y, si aplica, derivar.

**Calidad del contenido (lectura con criterio clínico):**
- **10,000 pasos**: la lección 2 lo justifica con los 150 min/semana de actividad moderada y con que "es un número que siempre queda bien". La cifra de 10,000 no viene de una guía clínica. Aun así, la mecánica real (empezar en 2,000 y sumar 300 cada vez que se cumple) sí es una progresión bien diseñada.
- **"Pesarte diario disminuye la ansiedad"** es la respuesta correcta en la prueba final. Se presenta como hecho universal, pero en personas con preocupación por el peso o con TCA el pesaje diario puede aumentar la ansiedad.
- **Marco psicológico explícito**: TCC (cadena de comportamiento, distorsiones, reformulación), DBT (IMPROVE) y metacognición. La app dice "no por nada somos psicólogos", y **los nombres de las técnicas se enseñan al usuario** (aprende la palabra "metacognición").
- **Localización a México real**: churros, pan dulce, panela, enchiladas, cacahuates japoneses. No es una traducción literal del inglés.

**Economía del día 3:**
- Semillas: de 235 a **435** (+200). Fueron +10 por lección y un **+60 en la primera lección** (probablemente un bono por recuperar la racha; la pantalla solo mostró "+10 por completar una lección").
- **La meta de lectura se cumplió con 3 lecciones** ("¡Has conseguido tu objetivo de lectura! Registra tus comidas y pésate para ganar una NoomCoin"). No se registró comida ni peso, así que no hubo NoomCoin.
- "Me comprometo" apareció 4 veces (racha, pasos, IMPROVE, objetivo de aprendizaje), más "Es un trato" y "Creo en mí".

**Lo que esto le enseña a Lunes:**
1. **Saltarse un día no castiga, recupera.** Hay una congelación de racha gratis, el bloque perdido se acumula y la 1.ª lección del regreso trata sobre la imperfección. El diseño asume que habrá recaídas y convierte el regreso en una victoria.
2. **Un ritmo de minicursos con "examen final" da sensación de avance real.** Hay un mapa visible (101 → 102 → 201…), un tope del 70 % y un "terminaste a velocidad récord". Así, a mitad de la prueba gratuita la persona ya "aprobó un módulo".
3. **El contenido de retención está metido como psicología.** Mientras dura la prueba aparecen "¿todavía te preguntas si Noom va a funcionar?", "otros programas no me funcionaron, así que Noom tampoco" (presentado como distorsión) y "los usuarios de Noom que perseveran lo logran" (como reencuadre). Funciona como freno a la cancelación sin parecer marketing. Lunes debe decidir con cuidado dónde está la línea ética.
4. **El texto libre obligatorio sin respuesta es un desperdicio.** Noom pide "dos victorias" y "tu distorsión" y no hace nada con eso. En Lunes, ese texto debería llegarle a la persona que acompaña: ahí está el valor de tener humanos.
5. **Las metas progresivas automáticas (+300 pasos al cumplir) son fáciles de copiar** sin necesidad de app: una regla simple en WhatsApp ("cumpliste 3 días → subimos 300").

## 3.11 Día 4 (observado 2026-11-17, último día de la prueba) — capturas en `capturas-dia4/`

**Contexto:** no se abrió la app del 14 al 16 de noviembre (3 días). Hoy, martes 17, era el día de cobro.

**Al abrir la app:**
- **Primero aparece Apple, no Noom:** "Problema de facturación… actualiza tu forma de pago" (`d4-002`). Apple ya había intentado cobrar la renovación y la tarjeta fue rechazada.
- **La racha se perdió sin aviso.** Ya no quedaban congelaciones (se gastó la única el 13-nov). El contador pasó a ⚡0 sin pantalla de "perdiste tu racha". Al terminar la 1.ª lección subió a ⚡1 con la pantalla "Me comprometo" de siempre (`d4-022`). Comparado con el día 3, el castigo es silencioso: no hay culpa, solo un reinicio.
- **Reporte semanal:** "6 días para recibir tu reporte de progreso semanal" (`d4-003`). La semana se reinicia en lunes y el reporte llega solo si se registran datos todos los días.
- **Invitar amigos a pantalla completa** justo después de la racha: "+1,000 Semillas… ¡Ahora tus amigos pueden usar la versión gratis de Noom!", pidiendo acceso a los contactos (`d4-024`). La cerré.

**Chat "Tu equipo" (3 mensajes nuevos, todos de "Guías de Noom" y todos automáticos)** (`d4-006` a `d4-010`):

| Fecha | Mensaje | Lectura |
|---|---|---|
| vie 13-nov 12:57 | "El otro día probé una de las recetas del blog, sándwich de pollo, y estaba tan rico…" + enlace al blog | Plantilla escrita **en primera persona, como si fuera una persona real**, aunque es un mensaje masivo. |
| dom 15-nov 11:07 | "Muchas personas me preguntan por herramientas para el manejo del estrés…" + enlace a blog | Mismo tono personal y enlace a contenido genérico. |
| dom 15-nov 12:40 | "Durante los procesos de cambio es normal encontrar desafíos… ¿cómo puede ayudarte tu coach a retomar tus metas el día de hoy?" | **Mensaje de reenganche** que llega tras 2 días sin abrir la app. Es la única "reacción" a la inactividad en toda la prueba. |

Nunca escribió un coach con nombre. No hubo grupo. No llegó nada por la inactividad del 16-nov ni por el cobro rechazado.

**Bloque del día: 12 lecciones, unos 28 min** (después aparece "¡No hay más lecciones para hoy!", `d4-183`). Sigue Noom 102.

| # | Lección | Min | Qué hace (mecánica) |
|---|---|---|---|
| 1 | Un poco de inspiración | 3 | Testimonio de "Daniela" (−7 kg en 16 semanas) con **foto de antes y después**. Su consejo para escépticos: **"Convéncete de que lo intentarás por lo menos un mes"** (`d4-016`, `d4-019`). **Es la 1.ª lección del día de cobro.** El título se repite con el de la lección 10 del día 3, pero el contenido es distinto. |
| 2 | Conoce a tus guías | 2 | Afirma: **"Nuestros guías son coaches reales, son personas que están a tu lado"** y "suelen responder en un plazo de 24 horas" (`d4-027`, `d4-037`). Pide marcar en qué quieres apoyo (opción múltiple: comidas, movimiento, motivación, "retomar el rumbo"…) (`d4-031`). Explica que los guías "te contactarán de forma periódica" y que puedes pedir que no lo hagan. **Contrasta con lo observado: el chat dice "Coaches de IA y humanos" y en 8 días solo hubo plantillas.** |
| 3 | Domina tus antojos | 3 | El gusto por lo dulce, salado o condimentado "se adquiere" y se puede desaprender. Hay un quiz sobre qué antojo cuesta más dejar y **la tarjeta siguiente cambia según la respuesta**: con "comida reconfortante" sugiere pizza de portobello, alitas de coliflor y enchiladas de calabaza (`d4-048`). Cierra con "¿Tenemos un trato?". |
| 4 | Saca provecho de tus desencadenantes sociales | 3 | Los desencadenantes sociales pueden ser positivos (tu pareja cocina sano, elogios) o negativos (presión social, juicios del suegro, la familia en el sofá). Ejercicio: identifica uno de ayer, clasifícalo y conviértelo de negativo a positivo. |
| 5 | Controla tu salud mental y emocional | 2 | **9 ideas:** descanso, autoabrazo, diario, experiencias positivas, límites (noticias, redes), contacto con amigos, revaluar metas, afirmaciones ("soy fuerte") y **"Solo manténte presente… sigue abriendo Noom todos los días"** (`d4-069` a `d4-080`). **No menciona ayuda profesional, líneas de crisis ni cuándo buscar a un psicólogo.** La idea 9 convierte la retención en un consejo de salud mental. |
| 6 | Hora de una prueba | 2 | Quiz de repaso con 4 preguntas y retroalimentación igual si aciertas o fallas. Resultado "¡Qué nivel! 4 de 4" (`d4-095`). Una respuesta "correcta" es **"Falso: no se nace con un paladar dulce"** (`d4-091`). Ver la nota de calidad abajo. |
| 7 | Noom 102: la graduación está cerca | 1 | "Vas a más de la mitad de Noom 102… muchas personas abandonan a la primera dificultad, pero tú no." Usa la **anticipación** ("imagina cómo estarás dentro de ocho lecciones") (`d4-099`). Es otro gancho de retención el día del cobro. |
| 8 | Establece un objetivo SMART | 3 | Explica las siglas SMART con el ejemplo de reducir refresco a 4 latas por semana durante 3 semanas. Eliges un área (nutrición, psicología o ejercicio) y **la plantilla cambia según el área** (`d4-117`). "**Si tienes un coach personal**, pronto te ayudará a establecer objetivos SMART semanales" (`d4-111`): el coach es condicional. **El hueco "\_\_\_\_\_ veces" nunca se llena ni se guarda.** |
| 9 | Desglosa tu objetivo calórico | 3 | Harris-Benedict → GETD → **déficit de 500 kcal** (≈ casi 1 kg/semana). Se devuelve la mitad de las kcal del ejercicio. Mínimos fijos de 1,200–1,320 kcal (mujeres) y 1,400–1,540 (hombres). Excluye el embarazo; en lactancia pide consultar al médico. Si tienes hambre, suma 100–200 kcal. **"Menos no es mejor":** comer por debajo del rango da fatiga, dolor de cabeza y metabolismo lento (`d4-134` a `d4-142`). Permite ajuste manual si lo indica un médico o nutriólogo. **No menciona medicamentos (GLP-1) como razón para ajustar.** |
| 10 | Haz que tu presupuesto calórico rinda | 2 | Un **árbol de 2 preguntas** (¿comes mucho o picas? ¿día ocupado o tranquilo?) te clasifica, por ejemplo "come sobre la marcha → 2 comidas y 3 snacks". Recomienda 250–350 kcal por comida y 100–250 por snack, y da un menú de ejemplo de **1,460 kcal** (`d4-150` a `d4-159`). |
| 11 | Prioridades, prioridades | 3 | **Método "321 DRE":** 3 retos importantes → 2 de largo plazo → 1 de menor estrés. Ejemplo con "Jorge" en trabajo remoto (`d4-170` a `d4-174`). Vuelve a decir que una meta de estrés (respirar 1 min al día) cuenta para bajar de peso. |
| 12 | Muévete para conseguir más calorías | 1 | 300 kcal de bici = +150 kcal de presupuesto. "Es matemáticas. Y ciencia." Te manda a registrar ejercicio. |

**Calidad del contenido (lectura con criterio clínico):**
- **"No se nace con un paladar dulce" es falso** como afirmación absoluta. La preferencia por lo dulce es innata desde el nacimiento; lo que se aprende es la intensidad y el contexto. La propia lección dice "tenemos una predisposición", así que se contradice.
- **La lección 10 no cuadra con la 9.** Con 2 comidas y 3 snacks, el rango sugerido va de **800 a 1,450 kcal**, y el extremo bajo queda por debajo del mínimo de 1,200 que la lección anterior dice que Noom "no permite". Además, el menú de ejemplo es de **3 comidas y 3 snacks**, no el patrón que la app te acaba de asignar.
- **Traducción:** el menú usa "Almuerzo" y luego "Comida" y no tiene "Cena". En México, "comida" es la del mediodía, así que confunde.
- **Lo bien hecho:** "menos no es mejor" y el ajuste por indicación médica son exactamente los mensajes que necesita alguien con GLP-1 que come muy poco, aunque Noom Weight nunca pregunta por el fármaco.
- **Personalización real pero ligera:** 3 lecciones ramifican según la respuesta (antojo, área SMART, patrón de comidas). Las demás son iguales para todos.

**Economía del día 4:**
- Semillas: de 435 a **555** (+120: 12 lecciones × 10).
- **La meta de lectura se cumplió con 2 lecciones** (el día 3 fueron 3 y el día 2, 4). El umbral parece bajar o depender de los minutos. No se registró peso ni comida, así que la NoomCoin quedó en 1/3. Total de la prueba: **1 NoomCoin**.
- **Pestaña Salud** (`d4-184`): "35 lecciones completadas en los últimos 7 días" (8 el 11-nov, 15 el 13-nov y 12 hoy) y "Peso: sin cambios en los últimos 7 días" (solo un registro, 84 kg).

**La cancelación (`d4-192`, `d4-198` a `d4-200`):**
1. **Dentro de Noom:** Menú → Configuración → Cuenta → "Administrar suscripción" abre una vista web: "VENCE EL 17 NOV · Noom Weight · Pagar con … a través de iTunes · puedes administrar tu suscripción directamente desde la App Store". **Noom no permite cancelar desde su app**: manda a Apple. *(La captura `d4-192` muestra el correo de la cuenta.)*
2. **En Ajustes del iPhone → Cuenta de Apple → Suscripciones:** Noom ya aparecía en **"Inactivas · Se venció el 17 de noviembre"**, en rojo: "Tu forma de pago ha sido rechazada… Actualizar forma de pago", con el botón **"Cancelar prueba gratuita"**.
3. Se tocó Cancelar → "Confirmar cancelación: la suscripción se cancelará de forma inmediata" → **Cancelar suscripción**.
4. **Resultado:** "Cancelaste tu suscripción. La suscripción finalizó el 17 de noviembre." No hubo encuesta de salida ni oferta de retención de Noom, porque Apple gestiona la baja.
- **No se cobró nada:** el cargo de USD 159.99 se intentó y la tarjeta lo rechazó. Sin la cancelación, Apple habría reintentado el cobro en cuanto se actualizara la forma de pago.
- Ni el chat ni la app reaccionaron al cobro rechazado.

**Lo que esto le enseña a Lunes:**
1. **El día del cobro, el contenido empuja a quedarse:** "inténtalo al menos un mes" (lección 1), "muchos abandonan, tú no" y "imagina dentro de 8 lecciones" (lección 7), y "sigue abriendo Noom todos los días" (lección 5). Es eficaz, pero mezcla retención con consejo de salud. Lunes debe separar las dos cosas.
2. **La promesa de "coaches reales" sin coach visible es el mayor hueco de confianza** que se observó. Si Lunes promete un humano, debe aparecer con nombre en la semana 1 y responder la primera vez que la persona escribe.
3. **El reenganche por inactividad es barato y Noom lo hace poco:** un solo mensaje después de 2 días. Lunes puede hacerlo mejor con WhatsApp humano el día 2 sin actividad y llamada el día 5.
4. **Una lección de "salud mental" sin ruta a un profesional es un riesgo.** En Lunes, cualquier contenido emocional debe cerrar con "cuándo pedir ayuda" y el contacto de la psicóloga aliada.
5. **Los árboles de decisión cortos (2 preguntas → patrón de comidas) son fáciles de copiar** en un bot o un formulario, pero hay que cuadrar los números con el presupuesto real de cada persona.

## 3.12 Lo aprendido en los 4 días de programa (síntesis con evidencia)

| # | Hallazgo | Evidencia |
|---|---|---|
| 1 | **El producto real son lecciones diarias con tope**, no el coach. 45 lecciones en 4 días activos (10/8/15/12); el tope se anuncia con "¡No hay más lecciones para hoy!". Los días saltados se acumulan. | 3.7, 3.9, 3.10, 3.11; `d4-183`, `d4-184` |
| 2 | **No hubo coach 1:1 ni grupo en 8 días.** Solo hubo 6 mensajes automáticos de "Guías de Noom", escritos en primera persona como si fueran de una persona, mientras las lecciones afirman "coaches reales… responden en 24 h". | 3.6, 3.10, 3.11; `d4-006`–`d4-010`, `d4-027`, `d4-037` |
| 3 | **Base explícita de psicología conductual:** cadena de comportamiento, distorsiones, reformulación y metacognición (TCC); IMPROVE (DBT); SMART; 321 DRE; plan SOS. Los nombres de las técnicas se enseñan al usuario. | 3.9–3.11 |
| 4 | **Nutrición = densidad calórica (verde/amarillo/naranja) + presupuesto calórico** con Harris-Benedict, un déficit de 500 kcal y mínimos de 1,200/1,400. | 2, 3.5, 3.9, 3.11 |
| 5 | **Motor de hábitos:** racha con 1 congelación gratis, NoomCoin = peso + comidas + lectura, Semillas canjeables y reporte semanal condicionado a registrar a diario. Faltar no se castiga con culpa: la racha se reinicia en silencio y la 1.ª lección del regreso habla de la imperfección. | 3.4, 3.10, 3.11; `d4-003`, `d4-022` |
| 6 | **Seguridad clínica débil:** "creo que tengo que ir a terapia", "no creo en mí" y "como compulsivamente" no abren ninguna ruta, y la lección de salud mental no menciona ayuda profesional. | 3.9, 3.10, 3.11; `d4-069`–`d4-080` |
| 7 | **Errores de contenido recurrentes:** quiz con la letra equivocada, rango de peso distinto entre el embudo y la app, contador de "20 lecciones" falso, "no se nace con paladar dulce" y rango de kcal por comida por debajo del mínimo. | 3.3, 3.5, 3.10, 3.11 |
| 8 | **Muy buena localización a México** (churros, pan dulce, panela, enchiladas, cacahuates japoneses), con fallas puntuales (almuerzo/comida/cena). | 3.10, 3.11 |
| 9 | **Retención metida en el contenido**, concentrada en la mitad de la prueba y en el día de cobro: "no te rindas", "inténtalo un mes", "sigue abriendo Noom". | 3.10, 3.11; `d4-016`, `d4-019`, `d4-099` |
| 10 | **Nada específico para GLP-1** en Noom Weight: no pregunta por medicamentos y el ajuste de calorías solo menciona ejercicio, lactancia, hambre o indicación médica. Esto confirma el espacio para Lunes. | 3.11 lección 9; 5 |
| 11 | **Cancelar no se puede dentro de Noom:** manda a la App Store, sin encuesta ni oferta de retención. El cobro automático se ejecuta el día 7 de la prueba. | 3.11; `d4-192`, `d4-198`–`d4-200` |

## 4. Cómo replicarlo en Lunes (copiar la mecánica, no los textos)

Los textos, ilustraciones y la marca de Noom tienen derechos de autor. Lo que sí se puede replicar es la **arquitectura**, que además coincide con el [pivote conductual de Lunes](../02-programa-lunes/pivote-conductual-2026-11-05.md).

### 4.1 Embudo de entrada de Lunes (unas 30 pantallas, no 66)
| Bloque | Qué preguntar | Qué enseñar después (interstitial propio) |
|---|---|---|
| Perfil clínico | Sexo, edad, talla/peso, comorbilidades, **estado del GLP-1 (voy a empezar / ya lo uso / lo dejé)**, prescriptor, embarazo, TCA | "Por qué preguntamos" en cada pregunta; derivación si hay TCA, embarazo o diabetes sin médico. |
| Conducta | Comer emocional, comer distraído, saciedad, todo-o-nada, entorno familiar mexicano (comidas de fin de semana, "sírvete más") | Reencuadre sin culpa en cada respuesta "sí". |
| GLP-1 específico | Náusea, poco apetito, miedo a perder músculo, miedo al rebote | Microlecciones: proteína primero, porciones pequeñas, fuerza 2×/semana, plan de salida del fármaco. |
| Compromiso | ¿A qué hora harás tu lección? ¿Qué día te pesas? ¿Meta que no sea de peso? | Te lo devuelves como palomitas en el plan final. |
| Plan | Predicción **honesta** (rango, no una fecha que se adelanta sola), qué incluye y precio claro | Evitar el temporizador falso y la fecha inconsistente (Noom dijo "14 abr" y luego "6 mar"): eso daña la confianza de un público clínico. |

### 4.2 El programa (12 semanas, ya propuesto el 5 nov)
- **Lección diaria de 5 minutos** a la hora elegida: tarjetas, un quiz con retroalimentación inmediata y una acción del día.
- **Semáforo de densidad adaptado a México.** Verde: nopales, jícama, pepino, frijol de olla. Amarillo: tortilla de maíz, huevo, pollo, arroz. Naranja: pan dulce, chicharrón, refresco, queso Oaxaca. Con GLP-1, agregar una **capa de proteína por comida**, porque el riesgo principal es perder músculo, no comer de más.
- **Registro mínimo:** peso diario o 3 veces por semana, proteína y síntomas del GLP-1. No hace falta un contador de calorías completo para el piloto.
- **Persona responsable:** coach por WhatsApp con un guion de TCC y escalamiento a médico, nutrióloga o psicóloga (tu Business Model Canvas ya define esos aliados).
- **Bloques de temas:** semanas 1–2 fundamentos y densidad; 3–4 hambre/saciedad con GLP-1; 5–6 comer emocional y pensamientos; 7–8 entorno y familia; 9–10 fuerza y proteína; 11–12 mantenimiento y plan de salida del fármaco.

**Currículo de Lunes calcado de la *estructura* de Noom (minicursos con prueba de paso y tres niveles), con contenido propio para GLP-1:**

| Nivel | Minicurso Lunes | Equivalente en Noom | Por qué cambia |
|---|---|---|---|
| 1 Arranque | L101 Tu cuerpo con GLP-1: qué hace y qué no | 101 | Expectativas realistas, autoeficacia y "superobjetivo + porqué". |
| 1 | L102 Comer con poco apetito: proteína primero | 102 | Con GLP-1 el riesgo es comer muy poco o perder músculo, no los antojos. |
| 2 Hábitos | L201 Síntomas y motivación (náusea, estancamiento) | 201 | Las bajas de motivación vienen de efectos adversos y mesetas. |
| 2 | L202 Los 5 hábitos ancla (pesarte, proteína, agua, fuerza, lección) | 202 | Una trilogía propia, en lugar de "registrar todo". |
| 2 | L203 La mesa mexicana: familia, fiestas, fines de semana | 203 | El entorno social y cultural de México. |
| 2 | L204 Sueño, estrés y movimiento de fuerza | 204 | Agrega fuerza explícita para conservar músculo. |
| 3 Mente | L301 Pensamientos y autosabotaje (TCC) | 301/302 | Conserva la base de TCC. |
| 3 | L302 Hambre emocional cuando el fármaco calla el hambre física | 303 | Distingue el hambre que el GLP-1 no apaga. |
| 3 | L303 Plan de mantenimiento y de salida del fármaco | 304 | **Ausente en Noom Weight**; es la diferencia central de Lunes. |

**El largo plazo de Lunes, copiando la arquitectura temporal de Noom:**
- **Bloque diario con tope:** 3–5 lecciones al día, sin poder adelantar. El tope crea hábito y evita leerlo todo de golpe y abandonar. Cada bloque cierra con un desafío para hacer fuera de la app.
- **Repaso con examen** al final de cada semana y celebración de lo logrado.
- **Coach semanal:** revisar la semana → ¿se cumplió la meta? → meta incremental siguiente, con respuesta en menos de 24 h.
- **Fases:** núcleo de 12 semanas → elección entre **repetir** (si la persona no llegó a su meta) o pasar a **mantenimiento**. Mantenimiento = 1 lección corta de repaso al día, pesaje semanal y registro opcional, y se prolonga más allá de la suspensión del GLP-1.
- **Alerta temprana:** los datos de Noom muestran que la constancia en el registro de la semana 2 separa a quienes bajan de peso de quienes caen en efecto yoyo. Lunes debe activar al coach si cae el registro en las semanas 1–2.

**Motor diario (adaptado de la "trilogía" de Noom):** tres acciones = 1 punto: (1) peso, (2) proteína en ≥3 comidas o "terminar día", (3) lección. Rachas con "días de descanso" para fiestas y vacaciones. Evita prometer "×11 posibilidades": muestra el progreso real de la persona.

### 4.3 Herramientas para montarlo rápido (sin app propia)
- **Embudo:** Typeform o Tally con lógica condicional e interstitials como pantallas de "declaración". Calcular IMC y rango con variables.
- **Lecciones diarias:** WhatsApp Business más un flujo de n8n que manda la tarjeta a la hora elegida, o un curso en Notion o Kajabi.
- **Registro:** Google Form diario o bot de WhatsApp → hoja de cálculo; tablero semanal para el coach.

## 5. Preguntas abiertas
- **Contestado (17 nov):** las lecciones de los días 2–4 (45 en total, Noom 101 completo y la mayor parte de 102) y el flujo de cancelación.
- **Sin resolver (la prueba terminó):** los 7 hábitos concretos de 202, y si el coach 1:1 y el grupo existen en la práctica. En 8 días no aparecieron; habría que escribir al chat o pagar para comprobarlo.
- **Abierto:** si Noom muestra otra ruta para quien usa GLP-1. Este perfil no lo declaró, porque Noom Weight no pregunta por medicamentos; Noom Med es otro embudo.
- **Contestado:** embudo completo, precio en México, currículo de 10 minicursos, formato de lección, gamificación (NoomCoins, Semillas, rachas, niveles), registro de comidas con colores, presupuesto calórico, recetas y canales de coaching.
