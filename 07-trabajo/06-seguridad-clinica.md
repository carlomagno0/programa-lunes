# Seguridad clínica del programa Lunes

Estado: `listo para revisión de Carlo` · `pendiente de revisión profesional (médico responsable y psicóloga con cédula)` (lo nutricional del §4, también nutrióloga con cédula) · Fecha: 2026-11-23 · Entregable 6 de `00-empieza-aqui/encargo.md`

> **Todo este documento es PROPUESTA.** Nada de aquí se usa con pacientes hasta que lo validen el médico responsable de Lunes (lo clínico) y la psicóloga con cédula (lo emocional, conducta alimentaria y crisis). Los tiempos de respuesta son propuestas operativas, no evidencia (s/d). No contiene dosis, ajustes, conversiones ni recomendaciones de marca.

---

## Resumen para Carlo

- **Qué es:** las reglas de seguridad del programa: a quién dejamos entrar y con qué condiciones, qué hacemos con cada foco rojo del medicamento, qué decimos de los síntomas esperados, cómo contestamos preguntas de dosis sin dar dosis, qué hacemos ante malestar emocional y ante una crisis, y cómo se escala a una persona.
- **Idea central:** Lunes no es urgencias y lo dice en todos lados; toda señal de riesgo tiene dueño, tiempo de respuesta y registro; el bot nunca resuelve una alerta solo.
- **Lo que hice:** convertí la tabla de alarma de la investigación (4.10), los límites (§3) y los criterios del informe Noom (§5 y §6) en preguntas concretas de entrada, mensajes modelo, guiones y un esquema de escalamiento con 4 niveles.
- **Lo que no pude cerrar (falta en el repo):** el número de una línea de crisis de salud mental, las versiones validadas en español mexicano de los cuestionarios (SCOFF, BES, PHQ-2/PHQ-9) y quiénes son el médico responsable y la psicóloga aliada. Quedan como **[por confirmar]**.
- **Lo que necesito que decidas:** 12 puntos en el §11. Los más urgentes antes del 14-dic: médico responsable, psicóloga aliada, horario de cobertura, línea de crisis y si entran personas con insulina o sulfonilureas a la cohorte cero.

---

## Cómo leer este documento

- **Citas:** `[ID · tipo]`. Tipos: `ensayo`, `asociación`, `marco`, `opinión` (se aclara si es consenso), `regulatorio`, `decisión de Carlo`, `s/d`. Los IDs se verificaron en `03-evidencia/papers/pubmed-2026-11-20/indice.tsv`. Al final hay un anexo con cada ID, su nivel y el tipo que se escribió.
- **Reglas internas** del repo se citan por archivo, entre paréntesis (p. ej. `limites.md` §3, informe Noom §6 = `03-evidencia/noom/informe-programa-noom.md`).
- **Rutas de entrada Verde / Amarillo / Rojo:** es un **semáforo de triaje clínico solo para el equipo**. La persona nunca ve un color ni una etiqueta. No tiene nada que ver con clasificar comida (Lunes no usa colores de comida de Noom; `limites.md` §6).
  - **Verde:** entra al programa general.
  - **Amarillo:** entra con una condición (visto bueno de su médico, protocolo especial o valoración por psicología) o con un aviso al coach.
  - **Rojo:** no entra al protocolo general; se le ofrece una ruta asistencial (con su médico, psicología o urgencias). No es un "no para siempre" (informe Noom §5).
- **Mensaje modelo:** texto para la persona, en español de México, pendiente de revisión profesional. Se puede ajustar el tono; no el contenido clínico.
- **[por confirmar]:** dato que no está en el repo y que no se inventa.

---

## 1. Principios

### 1.1 Lunes no es urgencias, y lo dice

El canal de acompañamiento no se ofrece como urgencias. Ante síntomas posiblemente graves se activa atención médica urgente y se registra el traspaso; no se espera la respuesta del coach (informe Noom §6; `limites.md` §3).

Dónde se dice (propuesta): bienvenida, aviso de privacidad, descripción del perfil de WhatsApp, mensaje fuera de horario, bloque "Cuándo pedir ayuda" (§9) y en el tamizaje (con teach-back, §2.2).

> **Mensaje modelo (bienvenida):** "Lunes te acompaña con tu tratamiento, pero no es un servicio de urgencias. Si tienes una emergencia médica o piensas en hacerte daño, llama al 911 o ve a urgencias. Tu coach te responde en horario [por confirmar]."

> **Si Carlo decide no tener guardia para nivel 3 (D3):** se agrega a la bienvenida y al consentimiento (CON-3), dicho de forma explícita: "Fuera de nuestro horario [por confirmar] **nadie de Lunes lee los mensajes**, ni siquiera si escribes que estás en peligro. En ese caso llama al 911 o a [línea de crisis — por confirmar]." Es un riesgo que Carlo acepta por escrito (ver D3).

### 1.2 Primero una persona; la automatización solo ayuda

- El acompañamiento principal es humano: coach supervisado por psicología y nutrición (propuesta de `decisiones.md`).
- Lo automático en la cohorte cero se limita a **plantillas fijas aprobadas**: mensaje fuera de horario, mensaje de urgencias cuando se detecta un foco rojo, recordatorios y avisos al equipo. No diagnostica, no da terapia, no ajusta tratamiento y **no cierra una alerta**: toda alerta automática crea una tarea para una persona (informe Noom §6; `limites.md` §3).
- Ningún chatbot conversa con la persona sobre síntomas, ánimo o medicamento sin una persona detrás (ver Decisión D11).

### 1.3 Lunes acompaña; no trata

- Lunes da **acompañamiento conductual** y **psicoeducación**. "Terapia" solo la da psicología con cédula. El coach no hace psicoterapia ni diagnóstico (`limites.md` §2).
- Lunes no receta, no vende y no ajusta medicamento. Coordina con el médico y la nutrióloga que la persona ya tenga; nunca los contradice.
- La adherencia es **seguir el plan acordado con su médico**. Una pausa o un cambio que indicó el médico no es fracaso (`limites.md` §1). No se premia seguir con el medicamento a costa de efectos adversos o de no poder pagarlo (informe Noom §6).

### 1.4 Ante la duda, se sube de nivel

Si el coach no sabe si algo es grave, lo trata como el nivel de arriba y pregunta a supervisión. Es preferible una derivación de más que una de menos. *Criterio operativo propuesto (s/d).*

### 1.5 Nada sin ruta

Ninguna pregunta, quiz, opción de respuesta o lección que pueda destapar malestar o riesgo se publica sin su ruta diseñada (`limites.md` §3; hueco de Noom: `04-benchmark-noom/…` §3.12 #6).

### 1.6 Seguridad antes que retención

- Si hay una alerta abierta, se apagan para esa persona los mensajes automáticos de "¡no te rindas!" o de reenganche hasta que el profesional lo autorice.
- No se mezclan mensajes de cobro o permanencia con consejos de salud (`limites.md` §4).

### 1.7 Quién decide qué

| Quién | Decide | No decide |
|---|---|---|
| **Médico tratante de la persona** | Diagnóstico, medicamento, dosis, cambios, pausas, laboratorios, si puede hacer ejercicio con su condición | — |
| **Médico responsable de Lunes** [por confirmar, D1] | Criterios de entrada, revisión de casos amarillos, contenido clínico, mensajes de foco rojo, protocolo de hipoglucemia, supervisión de incidentes | El tratamiento de la persona (eso es del médico tratante) |
| **Psicóloga con cédula aliada** [por confirmar, D2] | Instrumentos de tamizaje emocional y de conducta alimentaria, protocolo de crisis, recibe derivaciones, da terapia si corresponde, supervisa al coach en lo emocional | Medicamento |
| **Nutrióloga con cédula** | Planes de alimentación, riesgo nutricional, ajustes por síntomas | Medicamento |
| **Coach** | Acompaña metas y hábitos, valida, documenta, **deriva** y da seguimiento | Nada clínico: no diagnostica, no interpreta estudios, no opina de dosis |
| **La persona** | Si participa, qué comparte, si autoriza contactar a su médico o a su contacto de emergencia | — |
| **Carlo** | Operación: quién cubre qué, horarios, presupuesto, cuándo se pausa el reclutamiento | Lo que corresponde a cada profesional |

Ningún nombre de persona se asigna aquí a un rol clínico. Una persona puede cubrir dos roles si tiene competencia y tiempo (informe Noom §6).

---

## 2. Tamizaje de entrada (semana 0)

### 2.1 Cómo se aplica (propuesta)

1. **Formulario web seguro**, no el chat de WhatsApp (ver §10). Unos 10–12 minutos. Cada pregunta trae su "por qué te preguntamos". **Orden:** primero el bloque CON (consentimiento, canal, contacto de emergencia y ciudad o municipio), después A a L.
2. **Revisión humana antes de aceptar:** el médico responsable revisa los bloques clínicos; la psicóloga, los bloques F (conducta alimentaria) y G (ánimo). Ningún resultado amarillo o rojo se decide solo por el formulario.
3. **Respuesta inmediata cuando hace falta:** si alguien marca ideas de hacerse daño o un síntoma de alarma *actual*, el formulario muestra en ese momento el mensaje de crisis o de urgencias (§3 y §7) y crea una alerta urgente. No espera a la revisión.
4. **Salidas del tamizaje:** (a) ruta de entrada (Verde/Amarillo/Rojo), (b) ruta de movimiento (§2.3, bloque E), (c) banderas para el coach (p. ej. "muchas horas sin comer", "duerme poco").
5. **Repetición:** preguntas breves de ánimo y conducta alimentaria en las semanas 4, 8 y 12 (en el ritual "Tu lunes", §6.4) y cada vez que cambie el tratamiento (inicio, pausa, cambio de medicamento). *Calendario propuesto, s/d.*
6. **Llamada de bienvenida** de 15–20 minutos con el coach (y con la psicóloga si hubo amarillo en F o G). En la cohorte cero (6–8 personas) se propone que todas tengan esta llamada (D5).

Base: el tamizaje inicial de hábitos, disparadores emocionales, conducta alimentaria alterada e inseguridad alimentaria lo piden los consensos de nutrición con GLP-1 [NU01 · opinión (consenso)] [NU03 · opinión (consenso)]; `limites.md` §3 pide tamizar conducta alimentaria, depresión, riesgo suicida, embarazo o lactancia, desnutrición y enfermedad descompensada.

### 2.2 Teach-back de la regla de oro (al final del tamizaje)

Antes de entrar, la persona contesta con sus palabras:

> "Imagina que un día tienes un dolor de panza muy fuerte que no se quita. ¿Qué harías?"

Respuesta esperada (cualquier forma de decirlo): ir a urgencias o llamar al 911, no esperar al chat. Si contesta "le escribo a mi coach", se le explica otra vez y se vuelve a preguntar. *Teach-back como técnica: [AHRQ · opinión]; ID no ubicado en el índice; se usa como recomendación, s/d de ensayo.*

### 2.3 Preguntas por bloque

> Lenguaje de paciente. Las respuestas son de opción cuando se puede. Mensajes "por qué te preguntamos" pendientes de revisión.

#### Bloque CON (va primero en el formulario, antes del bloque A). Consentimiento, canal, contacto de emergencia y ciudad

*Antes se llamaba "bloque M" (M1–M4). Se renombró a CON-1…CON-4 para no confundirlo con las rutas de movimiento M1/M2/M3 (bloque E) ni con el bloque C (embarazo).*

Se contesta antes de cualquier pregunta de salud: sin consentimiento no se recaba ningún dato sensible, y el contacto de emergencia y la ciudad tienen que existir antes de que una respuesta de riesgo (p. ej. G2) dispare el protocolo de crisis.

| # | Pregunta | Por qué te preguntamos | Qué ruta activa | Fuente |
|---|---|---|---|---|
| CON-1 | ¿El celular donde recibirás los mensajes es solo tuyo? ¿Prefieres que los mensajes no digan "Lunes" en la vista previa? | "Tus datos de salud son tuyos. Queremos que nadie más los vea sin tu permiso." | Informa privacidad (§10). | `limites.md` §5 |
| CON-2 | ¿A quién podemos avisar solo en caso de emergencia? (nombre y teléfono; opcional pero recomendado) | "Lo que nos cuentas es confidencial, con una excepción: **si creemos que tu vida está en riesgo** y no logramos que recibas ayuda, podemos avisar a esta persona [y, si el abogado lo valida, llamar al 911 por ti]. Tú decides si nos das este contacto." | No cambia ruta. Consentimiento expreso de uso que explica la excepción a la confidencialidad (§10; D12). | Propuesta; s/d en el repo |
| CON-3 | Consentimiento expreso para tratar datos de salud y para acompañamiento a distancia (incluye: Lunes no es urgencias, horario de cobertura y, si no hay guardia, que fuera de horario nadie lee los mensajes, §1.1) | — | Sin consentimiento no se entra. | LFPDPPP (datos sensibles) y LGS art. 71 Septies (`limites.md` §5) |
| CON-4 | ¿En qué ciudad o municipio vives? | "Si un día necesitas ayuda urgente, nos sirve para orientarte a servicios cerca de ti." | No cambia ruta. Solo ciudad o municipio, no domicilio (§10). | Propuesta; s/d en el repo |

#### Bloque A. Datos básicos y estado del medicamento

| # | Pregunta | Por qué te preguntamos (mensaje para la persona) | Qué ruta activa | Fuente |
|---|---|---|---|---|
| A1 | ¿Cuántos años tienes? | "Este programa está hecho para adultos. Así cuidamos que lo que te damos sea para ti." | Verde: 30–55. Fuera de 30–55 (18–29 o 56+): Amarillo o Rojo según D10 (revisa médico responsable). Rojo: menor de 18 → no entra; se orienta a su médico. | ICP (`decisiones.md`, confirmada); informe Noom §5 |
| A2 | ¿Cuánto pesas y cuánto mides? (si no sabes exacto, aproximado) | "Nos ayuda a ver tu punto de partida. No es para juzgarte: el peso es un dato más." | Verde: IMC ≥30, o ≥27 con otra enfermedad. Amarillo: IMC calculado por debajo → el médico responsable revisa la indicación antes de aceptar; nunca se le dice "no tienes suficiente obesidad". Si además hay restricción o conductas de compensación (bloque F) → Rojo. | ICP (`lo-determinante.md` 2.3); el IMC no sustituye la valoración clínica (informe Noom §5) |
| A3 | ¿En qué momento estás con tu medicamento? · Voy a empezar · Ya lo uso · Lo dejé · Todavía no tengo receta pero quiero empezar | "Cada momento necesita cosas distintas. Así te damos lo que te sirve ahora." | Verde: "voy a empezar" con receta o "ya lo uso" con médico (bloque B). Amarillo: "lo dejé" → entra a la ruta de pausa/después del medicamento si su médico lo sabe (D7). Rojo: "quiero empezar sin receta" → Lunes no receta; se orienta a buscar médico. | Dos entradas: informe Noom §5; `04-benchmark-noom/…` §4.1 |
| A4 | ¿Cuál medicamento usas o te indicaron? (lista por molécula: semaglutida inyectable, semaglutida en tableta, tirzepatida, liraglutida, otro, no sé) | "Cada medicamento tiene su propio instructivo. Saber cuál es nos ayuda a mandarte la información correcta." | Verde: cualquiera indicado por su médico. Amarillo: "no sé" → se le pide revisar su caja o receta. | 4.12.1 de la investigación [RG05 · regulatorio]–[RG10 · regulatorio] |
| A5 | ¿En qué etapa va tu plan? · Empezando · Mi médico me está subiendo poco a poco · Ya estoy en una etapa estable · En pausa | "Los síntomas y el hambre cambian según la etapa. **No te preguntamos tu dosis**: eso lo maneja tu médico." | Solo informa al coach (anticipar síntomas). **No se pide el número de dosis por el canal** (§10). | Los efectos digestivos son más frecuentes al subir de dosis [ME13 · ensayo] [ME64 · opinión (consenso)] |
| A6 | ¿Usas al mismo tiempo más de un medicamento de este tipo (incluida una insulina que ya venga combinada)? | "Algunas combinaciones no se recomiendan. Tu médico es quien lo confirma." | Verde: no. Amarillo: sí o no sé → el médico responsable revisa y se pide confirmación de su médico tratante antes de entrar. | La IPP mexicana contraindica el uso junto con otros agonistas de GLP-1 [RG11 · regulatorio] |

#### Bloque B. Médico tratante y plan vigente

| # | Pregunta | Por qué te preguntamos | Qué ruta activa | Fuente |
|---|---|---|---|---|
| B1 | ¿Quién te indicó el medicamento? · Médico (especialidad) · Me lo recomendaron, sin consulta · Lo decidí yo | "Lunes acompaña, pero quien trata tu enfermedad es tu médico. Necesitamos saber que tienes a alguien a quien acudir." | Verde: médico. Rojo: sin consulta o por su cuenta → no entra al protocolo general; se orienta a buscar médico y se le puede ofrecer lista de espera. | Prescriptor identificable y plan vigente (informe Noom §5) |
| B2 | ¿Puedes contactar a tu médico si tienes una duda o un síntoma? · Sí, rápido · Sí, pero tarda · No | "Si algo pasa, queremos que sepas a quién llamar." | Verde: sí. Amarillo: "tarda" o "no" → el coach arma con la persona un plan de "a dónde voy si no localizo a mi médico" antes de la semana 1. | Informe Noom §6 (definir quién atiende cada alerta) |
| B3 | ¿Cuándo es tu próxima consulta? | "Te ayudamos a llegar a tu consulta con tus preguntas listas." | Verde: tiene cita o seguimiento regular. Amarillo: sin cita ni plan de seguimiento → entra con la condición de agendar consulta (plazo a definir con el médico responsable). | Informe Noom §5 |
| B4 | ¿Nos autorizas a enviarle a tu médico un resumen de cómo vas (solo si tú quieres)? · Sí · No · Después | "Es opcional. Sirve para que tu médico y Lunes vayan en la misma dirección." | No cambia la ruta. Consentimiento aparte y por escrito (§10; D9). | `limites.md` §2 y §5 |

#### Bloque C. Embarazo, lactancia y anticoncepción

| # | Pregunta | Por qué te preguntamos | Qué ruta activa | Fuente |
|---|---|---|---|---|
| C1 | ¿Estás embarazada o crees que podrías estarlo? | "Estos medicamentos no se usan en el embarazo. Si es tu caso, lo primero es hablar con tu médico." | Rojo: sí o "no sé" → no entra al protocolo general; mensaje de foco rojo "embarazo" (§3) y médico lo antes posible. | Contraindicación en la IPP mexicana [RG11 · regulatorio] [RG13 · regulatorio]; datos en embarazo limitados [ME56 · asociación] [ME57 · asociación]; informe Noom §5 |
| C2 | ¿Estás dando pecho? | Igual que arriba. | Rojo: sí → médico; no entra al protocolo general. | [RG11 · regulatorio] [RG13 · regulatorio] [ME57 · asociación] |
| C3 | ¿Estás buscando embarazarte o lo piensas en los próximos meses? | "Si planeas un embarazo, tu médico tiene que planearlo contigo, porque el medicamento se suspende antes. Nosotros no decidimos eso." | Amarillo: sí → entra solo si su médico ya lo sabe y hay plan; el coach la ayuda a preparar la pregunta para su consulta. No se dan plazos ni indicaciones. | La IPP indica suspender antes de un embarazo planeado [RG11 · regulatorio] |
| C4 | ¿Usas pastillas anticonceptivas? | "Uno de estos medicamentos puede hacer que la pastilla funcione menos. Tu médico te dice si necesitas algo más." | Amarillo (solo si usa tirzepatida o no sabe cuál usa): se le pide confirmarlo con su médico; el coach verifica en la semana 1 que lo preguntó. Verde: otros casos. | Tirzepatida bajó la absorción de anticonceptivos orales [ME12 · asociación] [ME10 · opinión]; la IPP de semaglutida inyectable no prevé ese efecto [RG11 · regulatorio] |
| C5 | ¿Tomas medicamento para la tiroides? | "Algunos medicamentos en tableta cambian cómo se absorbe. Tu médico lo revisa." | Amarillo (si usa semaglutida en tableta): confirmar con su médico. | [ME10 · opinión] |

#### Bloque D. Diabetes y medicamentos que bajan el azúcar

| # | Pregunta | Por qué te preguntamos | Qué ruta activa | Fuente |
|---|---|---|---|---|
| D1 | ¿Tienes diabetes? · No · Prediabetes · Tipo 2 · Tipo 1 · No sé | "Si tienes diabetes, hay cosas extra que cuidar con la comida y el ejercicio." | Verde: no / prediabetes / tipo 2 sin insulina ni sulfonilureas. Amarillo: "no sé" → pedir último estudio a su médico. Rojo (cohorte cero): tipo 1 → necesidades complejas; ruta con su médico (D6). | Necesidades complejas requieren protocolo o derivación (informe Noom §5) |
| D2 | ¿Usas insulina? | "La insulina junto con estos medicamentos puede bajar demasiado el azúcar. Necesitamos un plan con tu médico." | Amarillo o Rojo según D6. Si entra: visto bueno por escrito de su médico, plan de "bajas de azúcar" que le dio su médico, glucómetro y protocolo de hipoglucemia (§3). | Hipoglucemia solo con insulina o sulfonilureas [EJ28 · opinión (consenso)] [ME59 · opinión]; la IPP indica más riesgo con insulina o sulfonilurea y que Wegovy no se evaluó con insulina [RG11 · regulatorio]; `limites.md` §2–3 |
| D3 | ¿Tomas pastillas para el azúcar? ¿Cuáles? (ejemplos por molécula: metformina, glibenclamida, glimepirida, otra, no sé) | "Algunas pastillas, como la glibenclamida o la glimepirida, también pueden bajar mucho el azúcar." | Verde: solo metformina u otras sin riesgo de hipoglucemia. Amarillo/Rojo: sulfonilurea → igual que D2. "No sé" → Amarillo: confirmar con su médico. | [EJ28 · opinión (consenso)] [RG11 · regulatorio] |
| D4 | ¿Te ha pasado en los últimos meses que te baje el azúcar (sudor frío, temblor, confusión)? | "Si ya te ha pasado, queremos que tengas a la mano el plan de tu médico." | Amarillo: sí → médico responsable revisa; plan de hipoglucemia obligatorio. | [EJ28 · opinión (consenso)] |
| D5 | ¿Tu médico te ha dicho que tu diabetes está descontrolada? | "Si el azúcar está muy alta, hay ejercicios que conviene posponer." | Rojo: descontrolada y sin plan médico → enfermedad descompensada; ruta con su médico. Amarillo: en ajuste con su médico. | Glucosa muy alta con cetonas: no empezar ejercicio [EJ28 · opinión (consenso)]; enfermedad descompensada fuera del protocolo general (informe Noom §5) |
| D6 | Si tienes diabetes: ¿te han revisado los ojos en el último año? ¿Te dijeron que tienes retinopatía? | "Cuando el azúcar baja rápido, la retina se puede afectar en quien ya tiene retinopatía. Tu oftalmólogo lo vigila." | Amarillo: retinopatía → aviso al médico tratante; ruta de movimiento adaptada (E). | Empeoramiento temprano de retinopatía [ME52 · ensayo] [ME53 · asociación]; [RG11 · regulatorio] |

#### Bloque E. Otras condiciones (deciden el plan de movimiento)

El tamizaje antes de hacer ejercicio se basa en: actividad actual, síntomas o enfermedad cardiovascular, metabólica o renal, y la intensidad que se quiere hacer [EJ27 · opinión (consenso)]. Las respuestas definen una **ruta de movimiento**, independiente de la ruta de entrada:

- **M1, plan base:** sin condiciones de riesgo.
- **M2, plan adaptado:** con las precauciones de la tabla 2.5 de la investigación (lo diseña el entregable 7 con el médico).
- **M3, visto bueno médico primero:** solo caminar como ya lo hace hasta que su médico lo autorice. Quien es inactivo y tiene diabetes, enfermedad cardiaca o renal necesita valoración médica antes de hacer más que caminar rápido [EJ27 · opinión (consenso)] [EJ28 · opinión (consenso)].

| # | Pregunta | Por qué te preguntamos | Ruta | Fuente |
|---|---|---|---|---|
| E1 | ¿Cuánto te mueves en una semana normal? (casi nada / camino un poco / hago ejercicio algunos días / casi diario) | "Empezamos desde donde estás, no desde donde 'deberías' estar." | Informa el plan. Inactivo + E2–E4 → M3. | [EJ27 · opinión (consenso)] |
| E2 | ¿Tienes alguna enfermedad del corazón, o te han dicho que tienes insuficiencia cardiaca? | "Con el corazón, el ejercicio se planea con tu cardiólogo." | M3. Ruta de entrada Amarillo (visto bueno médico). | Cardiopatía: prescripción individual con cardiología (tabla 2.5; EJ30 sin resumen, s/d) |
| E3 | Al caminar, subir escaleras o hacer esfuerzo, ¿te duele el pecho, te falta mucho el aire, sientes el corazón muy acelerado o te mareas? | "Son señales que tu médico tiene que revisar antes de que subas el esfuerzo." | M3. Si pasa en reposo o ahora mismo → foco rojo, urgencias (§3). | [EJ27 · opinión (consenso)] |
| E4 | ¿Tienes enfermedad de los riñones? | "Cambia cuánta proteína y cuánta agua te conviene, y cómo hacer fuerza." | M2 o M3 según su médico. Amarillo: la meta de proteína y líquidos la pone su médico o nutrióloga. | [EJ28 · opinión (consenso)]; líquidos y proteína con enfermedad renal los define el médico [NU02 · opinión (consenso)]; `limites.md` §2 |
| E5 | ¿Tienes presión alta? ¿Está controlada? | "El ejercicio ayuda a bajarla, pero hay que evitar ciertos esfuerzos." | Controlada → M2. Descontrolada → M3 y Amarillo. | [EJ28 · opinión (consenso)] [EJ29 · ensayo] |
| E6 | ¿Sientes adormecidos, con hormigueo o ardor los pies? ¿Tienes alguna herida en los pies? | "Si hay neuropatía, elegimos ejercicios que cuiden tus pies." | M2 (preferir bici, silla, agua; revisar pies a diario). Herida abierta → M3 y médico. | [EJ28 · opinión (consenso)] [EJ33 · opinión] |
| E7 | ¿Te duelen las rodillas, la cadera o la espalda al moverte? | "Hay ejercicios de fuerza que ayudan al dolor; los elegimos contigo." | M2. | Artrosis: el ejercicio está recomendado [EJ31 · ensayo] |
| E8 | ¿Te han operado de los ojos hace poco o tienes retinopatía sin tratar? | "Algunos ejercicios con mucho esfuerzo no te convienen por ahora." | M3 y oftalmólogo. | [EJ28 · opinión (consenso)] |
| E9 | ¿Has tenido pancreatitis, piedras en la vesícula o problemas de tiroides? ¿Alguien en tu familia ha tenido cáncer medular de tiroides? | "Son antecedentes que tu médico revisa para tu tratamiento. Te preguntamos para tenerlos en cuenta, no para decidir por él." | Amarillo: cualquier "sí" o "no sé" → el médico responsable lo revisa y se pide confirmación del médico tratante. | La IPP mexicana contraindica con antecedente personal o familiar de cáncer medular de tiroides o MEN 2 [RG11 · regulatorio]; pancreatitis rara [ME43 · ensayo]; vesícula [ME41 · ensayo]; tiroides incierto [ME46 · asociación] [ME47 · ensayo] |

#### Bloque F. Conducta alimentaria

> **Instrumento a definir por psicología.** Se propone usar instrumentos validados como **SCOFF** (tamizaje breve de trastornos de la conducta alimentaria) y la **escala de atracón BES**, que el repo menciona como ejemplos (`limites.md` §3; `04-benchmark-noom/…` §3.10). **Sus ítems no están en el repo y no se reproducen aquí.** Versión validada en español de México: **s/d**. Licencia de uso de BES: **s/d**. Mientras psicología decide, estas preguntas puente (redacción propia, no son ítems de ningún instrumento) sirven solo para la cohorte cero y siempre con llamada de psicología si algo sale positivo.

| # | Pregunta puente | Por qué te preguntamos | Qué ruta activa | Fuente |
|---|---|---|---|---|
| F1 | En los últimos 3 meses, ¿te ha pasado comer mucha comida en poco rato y sentir que no podías parar? ¿Qué tan seguido? | "Le pasa a mucha gente y tiene tratamiento. Si te pasa, queremos que tengas el apoyo correcto, no solo lecciones." | Verde: nunca o rara vez. Amarillo: a veces o seguido → valoración por psicóloga en las semanas 0–2; el coach lo sabe. Rojo: casi diario con mucho malestar → psicología antes de entrar al protocolo general. | Atracón: la TCC aumenta la abstinencia; es motivo de derivar a psicología [CO19 · ensayo]; §3.3 de la investigación |
| F2 | ¿Alguna vez te has provocado el vómito, usado laxantes o diuréticos, o dejado de comer por días para controlar tu peso? | "Mucha gente lo hace para controlar su peso y puede hacerte daño, sobre todo con este medicamento. Si te ha pasado, te acompañamos con una especialista." | Rojo si es actual (último mes) → psicología y médico; no entra al protocolo general. Amarillo si fue en el pasado → psicóloga valora. | Trastorno alimentario activo fuera del protocolo general (informe Noom §5); tabla 4.10 [NU01 · opinión (consenso)] [NU14 · asociación] |
| F3 | ¿Te da miedo comer porque piensas que vas a subir de peso? | "Con el medicamento ya comes menos. Comer muy poco por miedo te puede quitar músculo y energía." | Amarillo: sí, a veces → psicóloga valora. Rojo: sí, con comer casi nada (bloque I) → psicología y médico. | [NU01 · opinión (consenso)]; comer casi nada: deficiencias [NU23 · asociación] |
| F4 | ¿Te han diagnosticado alguna vez un trastorno de la conducta alimentaria (anorexia, bulimia, atracón)? ¿Estás en tratamiento? | "Si ya tienes un equipo que te atiende, queremos coordinarnos con él." | Amarillo: diagnóstico pasado o actual en tratamiento estable → psicóloga valora y se coordina con su tratante. Rojo: actual sin tratamiento. | Informe Noom §5 |

Nota: con GLP-1 la conducta alimentaria suele mejorar o quedar igual y los atracones bajan, pero hay pocos datos sobre trastornos de la conducta alimentaria [NU14 · asociación]. Por eso se tamiza al entrar y se repite.

#### Bloque G. Ánimo y riesgo suicida

> **Instrumento a definir por psicología.** Se propone **PHQ-2** como tamizaje breve y **PHQ-9** si sale positivo, usando la **pregunta 9 del PHQ-9 como bandera** de riesgo suicida (cualquier respuesta distinta de "nunca" activa el protocolo de crisis, §7). **Los ítems no están en el repo y no se reproducen aquí.** Versión validada en español de México: **s/d en el repo**. Lo define y aplica psicología.

| # | Pregunta puente (redacción propia) | Por qué te preguntamos | Qué ruta activa | Fuente |
|---|---|---|---|---|
| G1 | En las últimas 2 semanas, ¿qué tan seguido te has sentido triste, sin ganas o sin esperanza? | "El ánimo y el peso se influyen mutuamente. Si estás pasando por un momento difícil, queremos que tengas apoyo de una especialista." | Verde: nunca o pocos días. Amarillo: más de la mitad de los días → PHQ-9 y psicóloga valora; el coach lo sabe. | Depresión y obesidad se relacionan en ambos sentidos (Luppino 2010, citado en Macklin H8; no está en el índice: s/d de ID); programa de peso + solución de problemas mejoró IMC y depresión [CO20 · ensayo] |
| G2 | ¿Has tenido pensamientos de quitarte la vida o de hacerte daño? · No · Sí, en el pasado · Sí, en las últimas semanas · Sí, ahora | "Te lo preguntamos a todas las personas. Si te pasa, no estás sola ni solo, y hay ayuda inmediata." | "Sí, ahora" → **pantalla de crisis automática (§7.5, mensaje de nivel 3)** en ese momento + alerta urgente a la guardia (D3), al coach y a la psicóloga. "Últimas semanas" → protocolo de crisis (§7) el mismo día, con la pantalla de crisis también visible. "En el pasado" → Amarillo, psicóloga valora antes de la semana 1. | No hay aumento de ideas suicidas con GLP-1 en ensayos ni cohortes [ME50 · ensayo] [ME51 · asociación] [CO07 · ensayo] (CO07 excluyó a personas con enfermedad psiquiátrica mayor), pero la salud mental se vigila (tabla 4.8); `limites.md` §3 |
| G3 | ¿Estás en tratamiento con psicología o psiquiatría ahora? | "Si ya tienes a alguien, nos coordinamos; no lo sustituimos." | Verde/Amarillo: depresión estable en tratamiento **no es exclusión automática**; psicóloga valora si Lunes puede acompañar con seguridad. | Informe Noom §5 |
| G4 | En casa, ¿te sientes en peligro o alguien te lastima, te amenaza o controla lo que comes? | "Tu seguridad es primero. Si algo así pasa, te ayudamos a buscar apoyo." | Sí con peligro inmediato → 911 (§7). Sí sin peligro inmediato → psicóloga y recurso de apoyo [por confirmar] (§6). | s/d en el repo; propuesta a validar por psicología |

#### Bloque H. Moduladores (lo que sube el antojo o baja el autocontrol)

Basado en la herramienta H8 de Macklin (técnica, no texto). Cada modulador que salga alto **se atiende o se deriva**, no se "resuelve" con una lección (`herramientas-macklin-2026-11-20.md` H8).

| # | Pregunta | Por qué te preguntamos | Qué ruta activa | Fuente |
|---|---|---|---|---|
| H1 | ¿Cuántas horas duermes en una noche normal? ¿Roncas fuerte o te dicen que dejas de respirar {dormida|dormido}? | "Dormir poco sube el hambre y los antojos. Los ronquidos fuertes pueden ser algo que tu médico debe revisar." | Verde. Bandera al coach si duerme poco. Ronquido fuerte o pausas → sugerir mencionarlo en su consulta (H12 de Macklin). | Sueño corto y hormonas del apetito (Spiegel 2004, citado en Macklin H8; s/d de ID en el índice) |
| H2 | Del 0 al 10, ¿cuánto estrés has tenido este mes? | "El estrés es de los disparadores más comunes para comer sin hambre." | Verde. Bandera al coach si ≥7. Si el estrés viene con ánimo bajo → bloque G. | Macklin H8 (Yau y Potenza 2013; s/d de ID) |
| H3 | ¿Cuántos días a la semana tomas alcohol y cuántas copas en un día que tomas? | "El alcohol puede empeorar las molestias del estómago y afecta tu plan. Con diabetes, también el azúcar." | Verde: poco. Amarillo: consumo alto → médico tratante lo sabe; instrumento breve de alcohol a definir por médico/psicología (s/d). | Minimizar alcohol [NU02 · opinión (consenso)]; [NU07 · ensayo] (guía de hígado graso) |
| H4 | ¿Pasas muchas horas sin comer porque no te da hambre? | "Con el medicamento pasa mucho. Luego llega un antojo fuerte en la noche o te sientes sin energía." | Bandera al coach → comidas regulares con proteína (entregable 7). Si llega a comer casi nada → bloque I. | Macklin H8; con GLP-1 se come 16–39 % menos [NU08 · opinión] [NU18 · asociación] |
| H5 | ¿Pasas la mayor parte del día {sentada|sentado}? | "Nos ayuda a planear movimiento que quepa en tu día." | Informa el plan de movimiento. | [EJ27 · opinión (consenso)] |

#### Bloque I. Comer muy poco y riesgo de desnutrición

| # | Pregunta | Por qué te preguntamos | Qué ruta activa | Fuente |
|---|---|---|---|---|
| I1 | En un día normal, ¿cuántas veces comes algo con proteína (huevo, frijoles, pollo, queso, pescado, carne)? | "Con poca hambre, lo primero que se queda corto es la proteína, y con ella el músculo." | Verde. Bandera a nutrióloga si casi nunca. | Proteína para conservar masa magra [NU02 · opinión (consenso)] |
| I2 | ¿Hay días en que casi no comes nada? | "Comer muy poco puede causarte falta de vitaminas, cansancio y, en casos raros, problemas serios." | Amarillo: varios días a la semana → nutrióloga valora en semana 1. Rojo: casi diario + mareo, debilidad o confusión → médico (y foco rojo Wernicke si hay confusión o alteración de la vista o al caminar, §3). | Deficiencias 12.7 % a 6 meses (en personas con diabetes tipo 2) [NU23 · asociación]; Wernicke, raro, casi siempre con vómito o comer muy poco [NU26 · asociación] |
| I3 | En el último mes, ¿has bajado mucho de peso muy rápido, o te sientes débil o {mareada|mareado} casi todos los días? | "Queremos que bajes de peso cuidando tu músculo y tu energía." | Amarillo → médico tratante lo sabe; nutrióloga. Con vómito frecuente → foco rojo deshidratación (§3). | [NU01 · opinión (consenso)] [NU22 · asociación] |
| I4 | En el último mes, ¿te ha faltado dinero para comprar comida? | "Así adaptamos el plan a lo que sí tienes a la mano. No te vamos a pedir comprar cosas caras." | Amarillo: sí → la nutrióloga adapta el plan; el coach lo sabe. | Inseguridad alimentaria en la evaluación inicial [NU01 · opinión (consenso)] |

#### Bloque J. Cirugía y procedimientos

| # | Pregunta | Por qué te preguntamos | Qué ruta activa | Fuente |
|---|---|---|---|---|
| J1 | ¿Tienes programada una cirugía, una endoscopía o algún procedimiento con sedación en los próximos meses? | "Con este medicamento el estómago se vacía más lento. El equipo que te opere tiene que saber que lo usas." | Amarillo: sí → mensaje de foco rojo "cirugía" (§3); el coach confirma antes de la fecha que ya avisó a su equipo quirúrgico y a su médico. | Riesgo de aspiración; avisar siempre [NU37 · opinión (consenso)] |

#### Bloque K. Origen del medicamento

| # | Pregunta | Por qué te preguntamos | Qué ruta activa | Fuente |
|---|---|---|---|---|
| K1 | ¿Dónde consigues tu medicamento? · Farmacia con receta · Me lo da mi médico o clínica · Internet o redes sociales · Lo preparan en una farmacia ("compuesto") · Viene en frasco/vial para jeringa · Otro · No sé | "Hay productos falsos o sin registro que pueden hacerte daño. No te vamos a regañar: queremos que estés {segura|seguro}." | Verde: farmacia con receta o su médico. Rojo: internet, redes, "compuesto", vial sin registro, precio muy bajo o textos en otro idioma → no entra al protocolo del medicamento hasta tener plan con su médico y producto regulado; se explica el riesgo sin culpa y se ofrece ruta asistencial (D8). Amarillo: "no sé" → revisar caja, lote y caducidad con el coach (tabla §5.3). | En México solo con receta, en farmacia; alertas por tirzepatida ilegal y Ozempic falsificado [RG01 · regulatorio]–[RG04 · regulatorio]; productos no regulados con más errores y contaminación [ME60 · asociación] [ME61 · asociación] [ME62 · asociación] |

#### Bloque L. Alergias y reacciones previas

| # | Pregunta | Por qué te preguntamos | Qué ruta activa | Fuente |
|---|---|---|---|---|
| L1 | ¿Has tenido una reacción alérgica fuerte a algún medicamento (hinchazón de cara, dificultad para respirar)? ¿A este medicamento? | "Si ya te pasó, tu médico tiene que saberlo." | Amarillo: alergia a un GLP-1 → médico responsable y médico tratante antes de entrar. | Hipersensibilidad es contraindicación en la IPP [RG11 · regulatorio] [RG13 · regulatorio] |

### 2.4 Resumen de rutas de entrada

| Ruta | Quién | Qué pasa |
|---|---|---|
| **Verde** | Sin banderas clínicas ni emocionales relevantes; médico identificable; producto regulado | Entra al programa general. Ruta de movimiento M1 o M2. |
| **Amarillo** | Insulina/sulfonilureas (si D6 lo permite), enfermedad renal, cardiaca, retinopatía, hipertensión descontrolada, anticonceptivo oral con tirzepatida, búsqueda de embarazo con plan médico, tamizaje positivo leve en F o G, ideas de daño en el pasado, comer muy poco algunos días, cirugía próxima, sin cita médica cercana | Entra con condición: visto bueno escrito de su médico, valoración por psicóloga o nutrióloga en semanas 0–2, o protocolo especial. El coach tiene la bandera visible. |
| **Rojo** | Embarazo o lactancia, menor de edad, trastorno de la conducta alimentaria activo o con conductas de compensación actuales, desnutrición relevante, enfermedad descompensada, ideas de daño actuales, sin médico tratante, medicamento de origen no regulado, diabetes tipo 1 (cohorte cero) | No entra al protocolo general. Se ofrece ruta asistencial (su médico, psicología, urgencias) y, si aplica, lista de espera. Mensaje cálido, sin juicio: "por ahora lo más seguro para ti es…". |

> **Mensaje modelo (Rojo):** "Gracias por contarnos con tanta confianza. Por lo que nos dices, lo más seguro para ti ahora es [atenderte con tu médico / con una psicóloga] antes de empezar un programa como Lunes. No es un 'no' para siempre. Si quieres, te ayudamos a preparar lo que vas a platicar en esa consulta y te escribimos en [plazo] para ver cómo vas."

### 2.5 Criterios de inclusión y exclusión del piloto (PROPUESTA)

Adaptado del informe Noom §5. Lo confirma el médico responsable; el IMC no sustituye la valoración clínica.

**Inclusión (todas):**
1. Adulto de 30 a 55 años en México (ICP confirmado; ver D10 para otras edades).
2. Diagnóstico de obesidad hecho por un médico (IMC ≥30, o ≥27 con comorbilidad).
3. En tratamiento con GLP-1 o GLP-1 + GIP, o con indicación de iniciarlo, por un **médico tratante identificable**, con plan vigente.
4. Medicamento con registro sanitario, comprado con receta en farmacia o dado por su médico/clínica.
5. Consentimiento expreso por escrito (datos sensibles y acompañamiento a distancia).
6. Acceso a WhatsApp y web, y puede leer mensajes en español (con apoyo de audio si hace falta).

**No entran al protocolo general (se ofrece ruta asistencial):**
1. Embarazo, lactancia o menor de edad.
2. Trastorno de la conducta alimentaria activo, o conductas de compensación actuales (vómito provocado, laxantes, ayunos de días).
3. Desnutrición relevante o comer casi nada con síntomas.
4. Enfermedad descompensada (p. ej. diabetes muy descontrolada sin plan, presión muy alta sin control).
5. Ideas actuales de hacerse daño (se atiende primero la crisis, §7).
6. Sin médico tratante, o medicamento de origen no regulado.

**Entran solo con protocolo explícito y supervisión (si no existe el protocolo, se deriva):** insulina o sulfonilureas, enfermedad renal, cardiopatía, retinopatía, necesidades complejas (informe Noom §5). Ver D6.

**No son exclusiones automáticas:** diabetes tipo 2, depresión estable en tratamiento, discapacidad. Se evalúa si Lunes puede acompañar con seguridad y accesibilidad (informe Noom §5).

**Registrar siempre:** invitados, no elegibles, rechazos y motivos, y cuántos entran por "voy a empezar" y por "ya lo uso" (informe Noom §7).

---

## 3. Focos rojos del medicamento

> **Pendiente de revisión del médico responsable.** Basado en la tabla 4.10 de `03-evidencia/investigacion-pubmed-glp1-2026-11-20.md` y en `limites.md` §3. Los mensajes no dan dosis ni indicaciones de tratamiento: dicen a dónde ir.

**Regla para el coach:** cuando llega una de estas señales, el coach **no investiga, no opina y no espera a un profesional para decir "ve a urgencias"**. Primero manda el mensaje modelo; después avisa y registra.

**Tipos de acción:**
- **Urgencias:** llamar al 911 o ir a urgencias ya.
- **Médico el mismo día:** hablar hoy con su médico tratante; si no lo localiza, ir a urgencias o a una consulta médica hoy.
- **Médico en próxima consulta:** no es urgente, pero tiene que comentarlo pronto (en días, no en meses).
- **Coach:** acompañamiento y contenido.

| Señal que reporta la persona | Mensaje modelo de Lunes | Acción | Seguimiento (quién · cuándo, propuesta) | Fuente |
|---|---|---|---|---|
| **Dolor de panza muy fuerte que no se quita**, con o sin vómito, que puede irse a la espalda | "Ese dolor puede ser algo serio y necesita revisión ya. Por favor ve a urgencias o llama al 911 ahora. Avísales que usas [nombre de la molécula]. Cuando puedas, cuéntanos cómo estás." | **Urgencias** | Coach avisa al médico responsable ≤1 h · coach escribe a las 24 h y a las 72 h · registro de incidente | Pancreatitis, rara [ME43 · ensayo] [ME59 · opinión] [ME64 · opinión (consenso)]; [RG11 · regulatorio] |
| **Dolor en la parte alta derecha de la panza**, fiebre, piel u ojos amarillos | "Esto lo tiene que ver un médico hoy. Si tienes fiebre o te ves {amarilla|amarillo}, ve a urgencias ahora. Si no, llama hoy a tu médico." | **Médico el mismo día**; **urgencias** si hay fiebre o color amarillo | Coach confirma ≤24 h que la vieron · aviso al médico responsable el mismo día | Vesícula [ME41 · ensayo] [NU35 · ensayo] |
| **Vómito o diarrea que no se quitan**, no retiene líquidos, orina poco u oscuro, mareo | "Puedes estar deshidratándote, y eso afecta tus riñones. Habla hoy con tu médico. Si estás {confundida|confundido}, te desmayas o no puedes tomar nada, ve a urgencias ahora. Mientras, toma líquidos a sorbos pequeños si los toleras." | **Médico el mismo día**; **urgencias** si hay confusión o desmayo | Coach confirma ≤24 h · aviso al médico responsable el mismo día | Deshidratación y riesgo renal [NU01 · opinión (consenso)] [ME64 · opinión (consenso)]; la IPP advierte del riesgo [RG11 · regulatorio] |
| **Confusión, alteración de la vista o al caminar** después de vomitar mucho o de comer muy poco | "Esto puede ser una urgencia. Ve a urgencias o llama al 911 ahora. Que alguien te acompañe. Diles que usas [molécula] y que has comido muy poco o vomitado." | **Urgencias** | Igual que dolor fuerte · después, nutrióloga y médico revisan el plan | Wernicke por falta de tiamina, raro [NU26 · asociación] |
| **Pérdida de la vista de repente**, sin dolor, en un ojo | "Perder la vista de repente es una urgencia. Ve a urgencias o con un oftalmólogo de urgencia ahora." | **Urgencias / oftalmología** | Coach escribe a las 24 h · aviso al médico responsable ≤1 h | Muy rara e incierta [ME48 · asociación] [ME49 · asociación] |
| **Baja de azúcar** (solo con insulina o sulfonilureas): sudor frío, temblor, confusión (lista completa a validar por el médico) | "Sigue ahora el plan para bajas de azúcar que te dio tu médico. Si no tienes ese plan, si no mejoras, o si estás {confundida|confundido}, llama al 911. Si alguien más lee esto y la persona no responde o no puede tragar, llamen al 911 y no le den nada de comer ni de beber." | **Protocolo de hipoglucemia de su médico**; **urgencias** si hay confusión, desmayo o no mejora | Coach avisa a su médico tratante (con consentimiento) y al médico responsable el mismo día · revisión del plan de hipoglucemia | [EJ28 · opinión (consenso)] [ME59 · opinión] [RG11 · regulatorio]. "No dar nada por boca si no responde": primeros auxilios generales, s/d en el repo; validar con médico |
| **Hinchazón de cara, labios o garganta**, dificultad para respirar, ronchas en mucho del cuerpo | "Puede ser una alergia grave. Llama al 911 o ve a urgencias ahora." | **Urgencias** | Aviso al médico responsable ≤1 h · coach escribe a las 24 h | Alergia o anafilaxia [ME59 · opinión]; angioedema y anafilaxia en la IPP [RG11 · regulatorio] |
| **Bulto en el cuello**, ronquera que no se quita, dificultad para tragar | "Esto tu médico lo tiene que revisar pronto. Agenda consulta esta semana y cuéntale lo que notas." | **Médico en próxima consulta** (en días) | Coach pregunta a los 7 días si ya tiene cita | Tiroides, asociación incierta [ME46 · asociación] [ME47 · ensayo] |
| **Visión borrosa que empeora** (en quien tiene diabetes y retinopatía) | "Con diabetes, los cambios en la vista los tiene que revisar tu oftalmólogo pronto. Agenda cita esta semana. Si pierdes la vista de repente, ve a urgencias." | **Médico/oftalmólogo en próxima consulta** (en días); urgencias si es súbito | Coach pregunta a los 7 días | [ME52 · ensayo] [ME53 · asociación] |
| **Embarazo** (prueba positiva o sospecha) o decide buscar embarazo | "Gracias por avisarnos. Habla con tu médico lo antes posible, de preferencia antes de tu siguiente aplicación, para que te diga qué hacer. No decidas cambios por tu cuenta." | **Médico el mismo día o al día siguiente** | Coach confirma ≤48 h que habló con su médico · sale del protocolo general mientras tanto (§2.4) | [RG11 · regulatorio] [RG13 · regulatorio] [ME56 · asociación] [ME57 · asociación] |
| **Cirugía, endoscopía o sedación** programada | "Avísale al equipo que te va a operar y a tu médico que usas [molécula], con tiempo. Ellos te dicen qué hacer antes del procedimiento." | **Médico en próxima consulta** (antes del procedimiento) | Coach confirma antes de la fecha que ya avisó | Riesgo de aspiración [NU37 · opinión (consenso)] |
| **Compró en internet, redes, tianguis, "compuesto"**, vial para jeringa, precio muy bajo, empaque en otro idioma, lote o caducidad que no coinciden | "No te vamos a regañar: entendemos que el precio pesa. Pero esos productos pueden no tener el medicamento o estar contaminados. Si tienes dudas de tu producto, no lo uses y platícalo con tu médico. Si ya lo usaste y te sientes mal, ve con tu médico hoy." | **Médico** (mismo día si hay síntomas; si no, próxima consulta); denuncia sanitaria si es sospechoso | Coach da seguimiento en 7 días · si el motivo es costo, se abre la ruta de costo (§5.2) | [RG01 · regulatorio]–[RG04 · regulatorio] [ME60 · asociación] [ME61 · asociación] [ME62 · asociación] |
| **Se aplicó de más o dos veces** ("salió una gota y me la volví a poner", "le di de más al selector") | "Gracias por decirlo. Llama hoy a tu médico y cuéntale exactamente qué pasó. Si vomitas mucho, no retienes líquidos, te sientes {confundida|confundido} o (con insulina o sulfonilureas) te baja el azúcar, ve a urgencias." | **Médico el mismo día**; urgencias si hay síntomas fuertes | Coach confirma ≤24 h · se repasa la técnica con el instructivo (§5.3) | Errores de dosis documentados, sobre todo no intencionales [ME85 · asociación] [ME88 · asociación] [ME89 · asociación] |
| **Desmayo**, mareo fuerte al pararse | "Si te desmayaste, habla hoy con tu médico. Si te golpeaste, estás {confundida|confundido} o tienes dolor de pecho, ve a urgencias." | **Médico el mismo día**; urgencias según síntomas | Coach confirma ≤24 h | Hipotensión y síncope asociados en cohorte [ME35 · asociación]; hipotensión en la IPP [RG11 · regulatorio] |
| **Desmayo, o mareo fuerte que no se quita al parar, durante el ejercicio** | "Si te desmayaste haciendo ejercicio, o si el mareo fuerte no se quita al parar, ve a urgencias o llama al 911 ahora. No esperes a que te contestemos." | **Urgencias** | Aviso al médico responsable ≤1 h · coach escribe a las 24 h · no vuelve a entrenar hasta que su médico lo revise; pasa a ruta M3 (`04` R-FUE-8b, M-RB-06) | Señal de tamizaje del plan de movimiento [EJ27 · opinión (consenso)]; no es efecto del fármaco, es seguridad del plan de movimiento |
| **Dolor de pecho o falta de aire** en reposo o al hacer poco esfuerzo | "Ve a urgencias o llama al 911 ahora." | **Urgencias** | Aviso al médico responsable ≤1 h · coach escribe a las 24 h | Señal de tamizaje cardiovascular [EJ27 · opinión (consenso)]; no es efecto del fármaco, es seguridad del plan de movimiento |
| **Tristeza intensa, ideas de hacerse daño** | Ver protocolo de crisis (§7). | **Ruta de crisis** | §7 | [CO07 · ensayo] (CO07 excluyó a personas con enfermedad psiquiátrica mayor) [ME50 · ensayo] |
| **Atracones, comer casi nada por miedo, vomitar a propósito** | Ver §6. | **Psicología y médico** | §6 | [NU01 · opinión (consenso)] [NU14 · asociación] |

**Reporte de reacciones adversas:** la persona y su médico pueden reportar a COFEPRIS (VigiRam o farmacovigilancia@cofepris.gob.mx) y hacer denuncia sanitaria por producto sospechoso [RG01 · regulatorio]–[RG04 · regulatorio]. Lunes lo informa; no reporta en nombre de la persona sin decisión del médico responsable (D-pendiente con abogado).

---

## 4. Síntomas esperados

> **Pendiente de revisión profesional.** Lo médico: médico responsable. **Lo de comida e hidratación: para revisión de nutrióloga con cédula.** No hay indicaciones de dosis: si un síntoma molesta, la persona lo platica con su médico, que decide si ajusta el tratamiento.

**Cómo se usa:** es la base de la lección de síntomas y de las respuestas del coach. La persona puede registrar "síntoma + qué comí + qué tan fuerte, del 0 al 10" (es la **escala única de intensidad** del programa; en WhatsApp se contesta con tres botones de un toque: **1–3 leve · 4–6 media · 7–10 fuerte**, `04` §2.4) (función "reporte de síntomas con las comidas" de las notas de Carlo); el coach revisa la semana y ayuda a preparar la pregunta para la consulta (técnica H12 de Macklin).

**Dato general:** náusea, vómito, diarrea y estreñimiento son los efectos más comunes, casi siempre leves a moderados, sobre todo al inicio y cuando el médico sube el tratamiento [ME13 · ensayo] [ME64 · opinión (consenso)]. Los umbrales exactos de "cuántas horas o días" para pasar a una persona son **s/d** en el repo: los fija el médico responsable.

| Síntoma | Qué es esperable | Qué puede hacer la persona (comida e hidratación; sin dosis) · *para revisión de nutrióloga con cédula* | Cuándo pasa a una persona | Fuente |
|---|---|---|---|---|
| **Náusea, asco** | Frecuente al inicio y en los cambios de tratamiento; suele mejorar con el tiempo | Porciones pequeñas y más seguido; comer despacio; parar al sentirse {satisfecha|satisfecho}; cocina sencilla (al vapor, hervido, horno: caldo de pollo, verduras cocidas, huevo cocido); evitar fritos, grasa y picante fuerte mientras dure; evitar refrescos y bebidas con gas; líquidos a sorbos entre comidas | **Coach** si dura varios días o le impide comer (nutrióloga ajusta) y se prepara la pregunta para su médico. **Médico el mismo día** si no retiene líquidos | [NU02 · opinión (consenso)] [NU16 · opinión]; tabla 1.5 |
| **Vómito** | Puede pasar alguna vez | Pausar la comida sólida; líquidos a sorbos pequeños y frecuentes; cuando tolere, comida sencilla en poca cantidad | **Médico el mismo día** si se repite, no retiene líquidos u orina poco/oscuro (riesgo renal). **Urgencias** si hay dolor fuerte, confusión o desmayo (§3) | [NU01 · opinión (consenso)] [RG11 · regulatorio] |
| **Diarrea** | Frecuente, sobre todo al inicio | Hidratación (agua, caldos); comidas sencillas; evitar grasa e irritantes mientras dure; el manejo es individual | **Médico el mismo día** si hay signos de deshidratación (sed intensa, orina poca u oscura, mareo) o sangre | [NU02 · opinión (consenso)]; tabla 1.5 |
| **Estreñimiento** | Frecuente | Subir la fibra poco a poco (frijoles de olla, nopales, verduras, fruta con cáscara, avena) con más agua; moverse a diario; fibra en suplemento solo si la indica su médico o nutrióloga | **Coach/nutrióloga** si no mejora en una semana. **Médico** si pasan varios días sin evacuar con dolor. **Urgencias si no evacúas ni sacas gases y tienes la panza muy inflamada, dolor o vómito** (obstrucción intestinal, listada como reacción adversa) | [NU02 · opinión (consenso)] [NU48 · ensayo] (fibra); tabla 1.5; obstrucción intestinal [RG11 · regulatorio] |
| **Eructos y gases** | Comunes | Comer despacio y masticar bien; evitar bebidas con gas y popote; no acostarse justo después de comer; identificar qué alimentos los empeoran (registro de síntomas) | **Coach** si molestan mucho. Si vienen con dolor fuerte → foco rojo (§3) | Eructo y flatulencia en la IPP [RG11 · regulatorio]; [NU02 · opinión (consenso)] [NU16 · opinión] |
| **Reflujo, agruras** | Riesgo pequeño y real | Cenas ligeras y temprano; no acostarse ni hacer ejercicio intenso justo después de comer; porciones pequeñas; evitar lo que lo empeore (grasa, picante, alcohol, café si le cae mal) | **Médico en próxima consulta** si es frecuente. **Médico pronto** si cuesta tragar | +4 por 1,000 [ME41 · ensayo]; [NU16 · opinión] |
| **Dolor de cabeza** | Descrito en la ficha; causa y duración s/d en el repo | Tomar agua suficiente; no pasar muchas horas sin comer; dormir bien | **Médico en próxima consulta** si es frecuente. **Urgencias** si es súbito y muy fuerte, o viene con confusión, pérdida de la vista o debilidad de un lado | Cefalea en la IPP [RG11 · regulatorio]; manejo: s/d |
| **Mareo** | Puede venir de comer poco, de deshidratación o de presión baja | Líquidos suficientes; comidas regulares aunque no haya hambre; levantarse despacio | **Coach** si es leve y pasa. **Médico el mismo día** si es fuerte o con desmayo. Con insulina o sulfonilureas → pensar en baja de azúcar (§3) | Mareo e hipotensión en la IPP [RG11 · regulatorio]; [ME35 · asociación]; tabla 2.5 |
| **Cansancio** | Puede venir de comer muy poco, de poca proteína, de deshidratación o de dormir mal | Proteína en cada comida; comidas regulares; líquidos; revisar sueño (bloque H) | **Médico en próxima consulta** si dura semanas (él decide si pide laboratorios). **Médico pronto** si viene con debilidad marcada, confusión o falta de aire | Fatiga en la IPP [RG11 · regulatorio]; deficiencias [NU23 · asociación] |
| **Caída de cabello** | Suele ser temporal; más con pérdida de peso rápida | Proteína suficiente y comida variada; no empezar suplementos por su cuenta | **Médico en próxima consulta** (decide si revisa laboratorios). **Coach** para el impacto emocional (imagen corporal, §6) | [ME55 · asociación]; pérdida de cabello en la IPP [RG11 · regulatorio] |
| **Moretón o dolor donde se inyecta** | Puede pasar, leve | Rotar el sitio dentro de la misma zona; aguja nueva cada vez; seguir el instructivo de su producto | **Médico el mismo día** si el enrojecimiento crece, está caliente, sale pus o hay fiebre. **Urgencias** si hay hinchazón de cara o dificultad para respirar (§3) | Reacciones en la zona de inyección en la IPP [RG11 · regulatorio] [RG13 · regulatorio]; rotación y aguja nueva [RG11 · regulatorio] [RG14 · regulatorio] |
| **Poco apetito, comer muy poco** | Esperable: con GLP-1 se come bastante menos | Comer aunque no haya hambre, en horarios fijos; **proteína primero** (huevo, frijoles, pollo, queso fresco, yogur natural); porciones pequeñas; si no le cabe una comida, dividirla; líquidos entre comidas | **Nutrióloga** si come menos de 2 veces al día varios días o casi no come proteína. **Médico** si hay debilidad, mareo o baja muy rápida. **Psicología** si come poco por miedo a subir (§6). **Urgencias** si hay confusión o alteración de la vista o al caminar (§3) | Se come 16–39 % menos [NU08 · opinión] [NU18 · asociación]; proteína [NU02 · opinión (consenso)]; comer casi nada [NU23 · asociación] [NU26 · asociación] |
| **Cambios en la menstruación** | Aparecen en dudas de pacientes; relación s/d en el repo | — | **Médico en próxima consulta**; si usa anticonceptivo oral y tirzepatida, recordar la pregunta C4 | s/d (tema de `05-pacientes-mexico/`, no es evidencia) |

---

## 5. Preguntas sobre dosis y medicamento

> **Pendiente de revisión del médico responsable.** Regla 1: nunca dosis, ajustes, conversiones (mg, mL, clics, unidades) ni comparación de marcas (`limites.md` §1).

### 5.1 Guion base en 3 pasos (para todas)

1. **Validar:** "Es una muy buena pregunta / tiene todo el sentido que te lo preguntes."
2. **Explicar quién decide y por qué:** "Eso lo decide tu médico, porque depende de tu cuerpo, de tu producto y de cómo vas. Si te diéramos un número podríamos equivocarnos y hacerte daño."
3. **Ofrecer preparar la pregunta:** "¿La preparamos {juntas|juntos} para tu consulta? Te dejo una nota con lo que te está pasando, desde cuándo y qué quieres preguntar."

**Plantilla "Mi pregunta para mi consulta"** (la llena la persona con el coach):
- Qué me está pasando (con mis palabras):
- Desde cuándo, qué tan seguido, qué tan fuerte (0–10):
- Qué he probado:
- Mi pregunta:
- Lo que me preocupa:

Se apoya en la técnica H12 de Macklin (describir el apetito con palabras concretas para el médico) sin tomar sus relaciones con dosis.

### 5.2 Guiones por pregunta

| Lo que pregunta la persona | Mensaje modelo | Qué más hace el coach | Fuente |
|---|---|---|---|
| **"¿Cuántos clics le doy?" / "¿Cuántas unidades?"** | "Te entiendo, en los grupos se habla mucho de eso. Contar clics para sacar una parte de la dosis no lo respalda ningún fabricante ni autoridad, y se han documentado errores de dosis cuando la pluma o el vial se usan fuera de su instructivo. La cantidad la define tu médico, y cómo se marca la dosis que te indicó viene en el instructivo de tu producto. ¿Preparamos la pregunta para tu consulta?" | Repasa el instructivo oficial (§5.3). Si ya lo hizo y tiene síntomas → foco rojo "se aplicó de más" (§3) | Contar clics no lo respalda ningún fabricante ni autoridad [ME83 · opinión]; errores de dosis con pluma o vial fuera del instructivo [ME85 · asociación] [ME88 · asociación]. Ninguna fuente documenta errores causados específicamente por contar clics (s/d) |
| **"¿Ya subo la dosis?" / "Ya no me hace efecto"** | "Es normal que el hambre cambie con el tiempo. Si subir o no lo decide tu médico. Lo que sí podemos hacer es anotar cómo es tu hambre: a qué hora regresa, dónde, cuánto dura. Eso le ayuda mucho a tu médico." | Plantilla de consulta + mapa de antojos (H2/H12 de Macklin). Revisa expectativas y mesetas con la lección correspondiente | Mesetas: el apetito sube al bajar de peso [ME65 · opinión] [ME66 · ensayo] (4.6b); H12 Macklin |
| **"Me salté la dosis, ¿qué hago?"** | "{Tranquila|Tranquilo}, pasa. Lo que se hace depende de cada producto y viene en el instructivo de tu caja. Ojo: en internet circula la regla de Estados Unidos, que es distinta a la de México. Revisa tu instructivo y, si tienes duda, llama a tu médico. No hagas cambios por tu cuenta para 'reponerla'." | Pregunta si quiere ayuda para encontrar la sección en su instructivo (en la farmacia también le pueden ayudar a ubicarla; la indicación es del instructivo y de su médico). Ofrece un recordatorio semanal. Si se olvidan varias seguidas → que lo platique con su médico antes de seguir | La regla depende del producto [RG11 · regulatorio]–[RG16 · regulatorio]; la etiqueta de EE. UU. difiere de la IPP mexicana [RG17 · regulatorio] (4.12.3) |
| **"¿Qué es la dosis dorada? ¿Me la puedo poner?"** | "Lo que queda en la pluma no es una dosis: es el margen que la pluma necesita para funcionar bien. El fabricante de una de estas plumas pide no sacarlo con jeringa, y la ficha europea dice que lo que sobra no es una dosis completa. Además, no sabes cuánto es y, al pincharlo, puede contaminarse. Si te preocupa quedarte sin medicamento, platícalo con tu médico." | Si el motivo es costo → ruta de costo (abajo) | Mensaje propuesto en 4.12.5. No sacarlo con jeringa: [RG19 · regulatorio (fabricante)]; el sobrante no es una dosis completa: [RG16 · regulatorio]. Contaminación y "medicamento vencido" si se junta líquido de plumas viejas: razonamiento a partir de la ficha [RG11 · regulatorio], s/d de estudio |
| **"Lo compré en internet / en redes / me lo venden más barato"** | "Gracias por la confianza; no te vamos a juzgar. COFEPRIS ha encontrado productos falsos sin medicamento, o con otro medicamento y con bacterias. Revisa: que tenga receta y venga de farmacia, que el lote y la caducidad de la caja coincidan con los de la pluma, que los textos estén en español y que el líquido sea transparente. Si algo no cuadra, no lo uses y platícalo con tu médico." | Si ya lo usó y tiene síntomas → foco rojo (§3). Pregunta el motivo; si es costo → ruta de costo. Informa la denuncia sanitaria | [RG01 · regulatorio]–[RG04 · regulatorio] [ME60 · asociación] [ME61 · asociación] |
| **"¿Cuál es mejor, X o Y?" / "¿Me cambio?"** | "Entiendo que quieras lo mejor para ti. En Lunes no comparamos ni recomendamos medicamentos. Esa indicación la valora tu médico; si ya te lo indicó, llévale tus dudas. Sí te puedo explicar cómo funcionan en general y ayudarte a llevar tus preguntas: qué te importa más (molestias, costo, pluma o tableta)." | Plantilla de consulta. Información general por molécula solo con fuente (contenido del currículo). **Contexto para el coach, no mensaje para la persona:** en México un medicamento de semaglutida está autorizado solo para diabetes tipo 2 [RG04 · regulatorio]. Si la persona ya lo usa por indicación de su médico, el coach no lo cuestiona: "esa indicación la valora tu médico; si tienes dudas, llévaselas" | `limites.md` §1; indicación autorizada [RG04 · regulatorio] [RG12 · regulatorio] |
| **"Ya no puedo pagar la siguiente pluma"** | "Gracias por decírmelo; le pasa a mucha gente y es de las razones más comunes para dejar el tratamiento. Lo más importante: platícalo con tu médico **antes** de quedarte sin medicamento, para que decidan juntos qué sigue. Nosotros seguimos contigo con tus hábitos, sea cual sea el plan." | Abre la **ruta de interrupción por costo** (propuesta del Método Lunes): plan con el médico, refuerzo de proteína, fuerza y rutina. Advierte no comprar en redes. **No** sugiere marcas, farmacias, descuentos ni productos más baratos | Costo, razón principal de abandono [CO10 · asociación]; más costo de bolsillo, más abandono [CO08 · asociación] |
| **"Quiero dejarlo"** | "Te escucho. ¿Me cuentas qué te está haciendo pensar en dejarlo?" (escuchar: molestias, costo, resultados, miedo). Después: "Es una decisión que vale la pena tomar con tu médico. Lo que sabemos es que al suspenderlo el cuerpo tiende a recuperar parte del peso, por eso conviene planearlo. Si tu médico y tú deciden pausar o cambiar, no es un fracaso: es parte de tu plan, y Lunes sigue contigo." | Estilo entrevista motivacional (preguntar antes de informar, H9). Si el motivo es un síntoma → §4. Si es costo → ruta de costo. Si es ánimo o "no le veo caso" → §6 | Rebote al suspender [CO05 · ensayo] [ME36 · ensayo] [ME37 · ensayo]; la entrevista motivacional mejora el apego a medicamentos [CO27 · ensayo]; adherencia = plan acordado (`limites.md` §1) |
| **"¿Me lo puedes recetar? ¿Dónde lo consigo?"** | "Lunes no receta ni vende medicamentos. Quien te lo puede indicar es un médico. Si no tienes, te ayudamos a preparar qué preguntar en tu primera consulta." | No recomienda médicos ni farmacias concretas (D-pendiente: si Lunes tendrá directorio de médicos aliados) | `limites.md` §1; LGS 257–258 (citado en `limites.md`) |
| **"¿Puedo tomar alcohol / este suplemento / este otro medicamento?"** | "Buena pregunta para tu médico, porque depende de lo que tomas y de tu salud. Lo que sabemos en general es que el alcohol puede empeorar las molestias del estómago." | Plantilla de consulta | [NU02 · opinión (consenso)] |

### 5.3 Información de aplicación que Lunes SÍ puede compartir

Siempre con la frase **"según el instructivo de tu producto"** y la invitación a leer el suyo. Viene de las IPP mexicanas y de COFEPRIS (4.12.6). No incluye dosis.

| Tema | Qué se puede decir | Fuente |
|---|---|---|
| Antes de abrir | En refrigerador, lejos del congelador. No congelar. No usar si se congeló | [RG11 · regulatorio]–[RG14 · regulatorio] |
| Después de abrir | Cada producto tiene un tiempo de uso después del primer uso; pasado ese tiempo se desecha aunque quede líquido. *(Referencia para el coach: Wegovy y Ozempic 6 semanas; Saxenda y Victoza 1 mes; Mounjaro 30 días (fuente no mexicana: RG19; IPP mexicana s/d).)* El coach **siempre** remite al instructivo del producto de la persona. | [RG11 · regulatorio]–[RG14 · regulatorio] [RG19 · regulatorio (fabricante)] |
| Luz | Guardar la pluma con la tapa puesta | [RG11 · regulatorio] [RG12 · regulatorio] [RG13 · regulatorio] |
| Agujas | Aguja nueva en cada aplicación; quitarla después de inyectar y guardar la pluma sin aguja (evita bloqueos, contaminación, fugas y errores) | [RG11 · regulatorio] [RG12 · regulatorio] [RG13 · regulatorio] |
| Uso personal | La pluma es de una sola persona, aunque se cambie la aguja | [RG11 · regulatorio] [RG14 · regulatorio] [RG17 · regulatorio] |
| Dónde se aplica | Bajo la piel del abdomen, muslo o parte de arriba del brazo; rotar el sitio dentro de la misma zona | [RG11 · regulatorio] [RG13 · regulatorio] [RG14 · regulatorio] |
| Cuándo | Los semanales, el mismo día de cada semana. Los diarios, de preferencia a la misma hora | [RG11 · regulatorio] [RG13 · regulatorio] [RG16 · regulatorio] |
| Revisar antes de aplicar | Líquido transparente e incoloro; lote y caducidad iguales en caja y pluma; pluma sin alteraciones | [RG02 · regulatorio] [RG03 · regulatorio] [RG11 · regulatorio] |
| Dónde comprar | Solo con receta, en farmacia establecida. Nunca en redes sociales, internet o tianguis, ni si el precio es muy bajo o los textos no están en español | [RG01 · regulatorio]–[RG04 · regulatorio] |
| Producto sospechoso | No usarlo; si ya se usó, ir con el médico; hacer la denuncia sanitaria | [RG01 · regulatorio]–[RG03 · regulatorio] |
| Reacciones adversas | Se pueden reportar a COFEPRIS (VigiRam o farmacovigilancia@cofepris.gob.mx) | [RG01 · regulatorio]–[RG04 · regulatorio] [RG11 · regulatorio] |

La capacitación en el uso de la pluma reduce errores [ME93 · asociación]. Lunes refuerza el instructivo (técnica, purga según el instructivo, rotación y calendario), nunca lo sustituye.

---

## 6. Señales de malestar emocional y conducta alimentaria

> **Pendiente de revisión de psicóloga con cédula.** Ella define instrumentos, frases, niveles y tiempos finales. El coach no diagnostica ni da terapia.

### 6.1 Frases y respuestas que activan una ruta

Ejemplos de redacción propia (no son citas de pacientes). Cubren las tres que Noom ignoró (`04-benchmark-noom/…` §3.9–3.10, §3.12 #6).

| Tema | Frases o respuestas (ejemplos) | Nivel mínimo |
|---|---|---|
| Pide ayuda profesional | "creo que necesito terapia", "necesito hablar con alguien", "¿tienen psicóloga?" | 2 |
| Autoestima y desesperanza | "no creo en mí", "no sirvo para nada", "soy un fracaso", "me odio", "me doy asco" | 1 (sube a 2 si se repite o viene con desesperanza) |
| Desesperanza | "no le veo caso", "para qué", "ya no puedo más", "nada va a cambiar" | 2 (el coach pregunta directo si se refiere al programa o a la vida, §6.3) |
| Atracón | "como compulsivamente", "comí sin poder parar", "me atasqué de comida y no pude detenerme", "lo hago a escondidas" | 2 |
| Compensación | "me provoqué el vómito", "tomé laxantes para compensar", "no comí nada en dos días para bajar" | 2 (3 si hay mareo fuerte, desmayo o confusión) |
| Restricción por miedo | "me da miedo comer", "si como voy a subir", "prefiero no comer" | 2 |
| Ánimo bajo | "estoy muy triste casi todos los días", "ya no disfruto nada", "no me dan ganas de levantarme" | 2 |
| Ansiedad | "no puedo dormir de la angustia", "siento que me ahogo" | 1–2 |
| Imagen corporal | "no me reconozco", "me veo y me siento peor", "me da vergüenza que me vean" | 1 (2 si angustia mucho o se aísla) |
| Riesgo de vida | "quiero desaparecer", "mejor ni despertar", "estarían mejor sin mí", "pienso en matarme", "me corté", "me lastimé a propósito" | **3 → crisis (§7)** |
| Violencia | "mi pareja me pega", "me amenaza", "me controla lo que como", "en mi casa me gritan por mi peso" | 2; **3 si hay peligro inmediato** |
| Emociones esperables | "me frustré porque no bajé esta semana", "me sentí culpable por el pan dulce", "comí por aburrimiento" | 0–1 |

**Regla:** las listas de palabras son una ayuda, no un filtro. Se escapan frases. Por eso una persona lee **todos** los mensajes dentro del tiempo de respuesta (§8).

### 6.2 Niveles y qué hace cada quien (propuesta)

| Nivel | Ejemplos | Sistema automático (si lo hay) | Coach | Deriva a | Tiempo máximo (propuesta, s/d) |
|---|---|---|---|---|---|
| **0 · Autocuidado con contenido** | Frustración por meseta, culpa por un antojo, hambre emocional ocasional | Tarjeta que valida sin culpa y ofrece la herramienta de la lección (p. ej. reestructuración después de un tropiezo, Macklin H7) | Lo revisa en el check-in semanal | — | Revisión semanal |
| **1 · Coach** | "no creo en mí", imagen corporal que pesa, ansiedad leve, malestar que se repite | Tarjeta que valida + "¿Quieres que tu coach te escriba?" Crea tarea para el coach aunque diga que no (con respeto: "solo quería saber cómo estás") | Valida, pregunta con estilo de entrevista motivacional, explora si hay desesperanza; ofrece contacto con psicóloga si se repite | Psicóloga si se repite 2 semanas o empeora | Coach ≤24 h hábiles |
| **2 · Profesional** | Pide terapia, atracones, compensación sin síntomas físicos graves, miedo a comer, ánimo bajo casi diario, desesperanza sin ideas de daño, violencia sin peligro inmediato | Tarjeta que valida + mensaje de que alguien del equipo le escribirá hoy + bloque "Cuándo pedir ayuda" (§9). Alerta prioritaria al coach | Responde el mismo día; valida; pregunta directo por ideas de hacerse daño; ofrece y abre la derivación con su consentimiento; avisa a supervisión | **Psicóloga aliada** [por confirmar]; **médico tratante** si hay comer casi nada, compensación o síntomas físicos; nutrióloga para el plan | Coach ≤4 h hábiles · derivación abierta el mismo día · psicóloga primer contacto ≤72 h hábiles (≤24 h si hay compensación, restricción severa o desesperanza) |
| **3 · Crisis / urgencias** | Ideas de suicidio, autolesión, plan, violencia con peligro inmediato, compensación con desmayo o confusión | Pantalla/mensaje de crisis con 911 y línea de crisis [por confirmar] + alerta urgente a coach y psicóloga de guardia + se pausan mensajes automáticos | Protocolo de crisis (§7) | **911 / urgencias**; psicóloga el mismo día | Inmediato: mensaje automático en segundos; coach ≤15 min en horario; supervisión ≤1 h |

Base: toda respuesta que suene a malestar abre una ruta: validar, ofrecer recurso o contacto humano y avisar al acompañante (`limites.md` §3). La TCC ayuda en comer emocional y atracón, pero el atracón y el comer emocional intenso se mandan a psicología [CO18 · ensayo] [CO19 · ensayo]. Programas de peso con solución de problemas mejoraron la depresión [CO20 · ensayo]. TCC con psicóloga por plataforma digital: ensayo pequeño (70 mujeres, 8 semanas) [N35 · ensayo].

### 6.3 Cómo pregunta el coach cuando hay duda

Ante "no le veo caso", "ya no puedo más" o similares, el coach **pregunta directo**. Preguntar por el suicidio no lo provoca y permite ayudar (criterio estándar en salud mental; s/d en el repo; lo valida psicología).

> "Gracias por contármelo. Cuando dices que no le ves caso, ¿te refieres al programa o a tu vida en general? A veces, cuando alguien se siente así, piensa en quitarse la vida. ¿Te ha pasado?"

- Si dice que es por el programa → nivel 1–2 (expectativas, mesetas, plan).
- Si dice que sí ha pensado en quitarse la vida → nivel 3, protocolo de crisis.

### 6.4 Cómo se detecta en cada parte del programa

| Dónde | Cómo se detecta | Qué cambia en el diseño |
|---|---|---|
| **Lecciones** | Cada pregunta emocional tiene opciones marcadas como "sensibles" (p. ej. "creo que necesito ayuda profesional", "como sin poder parar") que ramifican al nivel que corresponda | Ninguna opción sensible lleva a la misma pantalla que las demás (hueco de Noom, `04-benchmark-noom/…` §3.9). Las lecciones no se pueden repetir para sumar puntos |
| **Quizzes** | Las preguntas sobre emociones o sobre sí {misma|mismo} **no tienen respuesta correcta ni incorrecta** | Un "no realmente" a "¿crees en ti?" nunca cuenta como error (Noom lo hizo, §3.10): ramifica a nivel 1 |
| **Ritual "Tu lunes"** (check-in semanal, propuesta) | Ánimo de 0 a 10; "¿cómo te trataste esta semana?"; "¿hubo algún momento en que comiste sin poder parar o dejaste de comer por miedo?"; tamizaje breve de ánimo y conducta alimentaria en semanas 4, 8 y 12 (instrumento de psicología) | Ánimo ≤3/10 dos semanas seguidas, o una caída de 4 puntos → nivel 1–2 (umbral propuesto, s/d). Cualquier respuesta de riesgo → nivel 3 |
| **Chat (WhatsApp)** | Lista de frases (§6.1) como alerta prioritaria; además, una persona lee todo | Mensajes de voz: se escuchan, no se transcriben solo con máquina para decidir riesgo |
| **Registro y actividad** | Deja de registrar o de entrar después de un mensaje negativo; registros de "casi no comí" repetidos; vómito repetido en el registro de síntomas | El reenganche lo hace el coach con un mensaje humano, no una plantilla de "¡no te rindas!" |
| **Grupos** (si se usan, propuesta de grupos de 8) | Una señal de nivel 2–3 en el grupo | El moderador responde en el grupo con algo breve y cálido, y **sigue por privado**. No se discute el caso en el grupo |

---

## 7. Protocolo de crisis (riesgo suicida o de daño)

> **Pendiente de revisión y aprobación de psicóloga con cédula.** Ningún coach atiende una crisis sin haber practicado este protocolo con casos simulados antes de la cohorte cero.

### 7.1 Pasos del coach

1. **Responde ya.** No deja el mensaje en visto ni lo pasa a "después". Si está fuera de horario, el mensaje automático ya salió (§7.5).
2. **Agradece y valida.** Sin juzgar, sin sermonear.
3. **Pregunta directo:** ¿piensa en quitarse la vida o en hacerse daño?, ¿ahora?, ¿tiene un plan?, ¿tiene a la mano con qué hacerlo?, ¿ya hizo algo?, ¿está con alguien?
4. **Si hay riesgo inmediato** (plan, medios a la mano, ya se hizo daño o está en peligro ahora):
   - Le pide llamar al **911** o ir a urgencias **ahora**, de preferencia {acompañada|acompañado}.
   - Le pide que se aleje de lo que podría usar para hacerse daño, si puede hacerlo con seguridad.
   - Con el consentimiento dado en la entrada (CON-2), ofrece avisar a su contacto de emergencia; si no hay respuesta y el riesgo es inminente, sigue lo que defina el abogado y la psicóloga (D12).
   - Se queda en contacto (mensaje o llamada) mientras llega ayuda, si puede.
   - Avisa **en ese momento** a la psicóloga de guardia o a supervisión [por confirmar].
5. **Si hay ideas pero no riesgo inmediato:**
   - Le da la línea de crisis [por confirmar] y el 911 por si cambia.
   - Abre derivación a la psicóloga aliada **el mismo día** y le avisa a la persona cuándo la van a contactar.
   - Llena con la persona el **plan de seguridad mínimo** (abajo).
   - **No cierra la conversación** hasta que la persona confirme que tiene ese plan, o hasta pasarla directamente a la psicóloga.

   **Plan de seguridad mínimo** (pendiente de psicología; s/d en el repo). El coach lo escribe con las palabras de la persona y se lo manda por escrito:
   1. **Mis señales de alarma:** qué pienso, siento o hago cuando empiezo a estar peor.
   2. **A quién puedo llamar o con quién puedo estar hoy:** nombre y teléfono de una o dos personas.
   3. **Alejar los medios:** qué voy a guardar, entregar a alguien o sacar de casa hoy.
   4. **Si no puedo mantenerme a salvo:** 911 y [línea de crisis — por confirmar].
   5. **Siguiente contacto:** día y hora concreta en que Lunes me vuelve a escribir (p. ej. "hoy a las 7 p. m.") y cuándo me contacta la psicóloga.
6. **Registra el incidente** (§7.4) en cuanto la persona esté atendida.
7. **Pausa** los mensajes automáticos de motivación, reenganche y cobro para esa persona hasta que la psicóloga lo libere.
8. **Seguimiento:** coach a las 24 h y a las 72 h; psicóloga define el siguiente. Se revisa en la supervisión semanal.
9. **Cuida al coach:** después de una crisis, plática breve con supervisión el mismo día o al siguiente.

### 7.2 Frases modelo

- "Gracias por decírmelo. Me importa lo que te está pasando."
- "A veces, cuando alguien se siente así, piensa en quitarse la vida. ¿Lo has pensado?"
- "¿Has pensado cómo lo harías? ¿Tienes eso cerca?"
- "¿Estás con alguien ahora mismo?"
- "Lo que me cuentas es una emergencia y mereces ayuda ahora. Por favor llama al 911 o pide a alguien de confianza que te lleve a urgencias. ¿Puedes hacerlo ahorita? Sigo aquí contigo."
- "¿Quieres que le avisemos a [contacto de emergencia]?"
- "No tienes que cargar con esto sin ayuda. Hoy mismo te va a contactar [psicóloga aliada — por confirmar]. Si en algún momento sientes que no puedes mantenerte a salvo, llama al 911 o a [línea de crisis — por confirmar]."

### 7.3 Qué NO hacer

- No dejarlo para después, no responder con una plantilla ni con un bot.
- No minimizar ("échale ganas", "no es para tanto", "piensa en tu familia").
- No juzgar, regañar, discutir ni moralizar (tampoco con argumentos religiosos).
- No prometer guardar el secreto: "si tu vida está en riesgo, voy a buscar ayuda para ti".
- No dar terapia ni intentar "resolver" el problema de fondo.
- No preguntar de forma que empuje a decir que no ("¿no estarás pensando en hacer una tontería, verdad?").
- No prometer que "todo va a estar bien".
- No quedarse con la información sin avisar a supervisión.
- No hablar del caso en el grupo ni con nadie fuera del equipo que lo atiende.
- No seguir con contenido del programa ni con recordatorios como si nada.

### 7.4 Registro del incidente (campos mínimos)

Se guarda en el registro seguro del equipo, **no en WhatsApp**. Por código de participante, no por nombre.

| Campo | Ejemplo de contenido |
|---|---|
| Código de participante, fecha y hora de la señal | — |
| Canal (lección, quiz, "Tu lunes", chat, grupo, llamada) | — |
| Señal (lo mínimo necesario, sin copiar conversaciones completas) | — |
| Nivel asignado y por quién | — |
| Acciones y hora de cada una (mensaje, 911, contacto de emergencia, derivación) | — |
| A quién se avisó y **confirmación de recepción** | — |
| Resultado (atendida en urgencias, contacto con psicóloga, sin respuesta…) | — |
| Seguimiento a 24 h y 72 h | — |
| Cierre, quién cierra y aprendizaje para el protocolo | — |

### 7.5 Fuera de horario

**Todo** mensaje que llegue fuera de horario recibe una respuesta automática, no solo los que tienen palabras de riesgo:

> "Hola, recibimos tu mensaje. En este momento no hay nadie de Lunes en línea; te respondemos [día y hora, por confirmar]. Lunes no es un servicio de urgencias. Si tienes una emergencia médica o piensas en hacerte daño, llama al **911** o ve a urgencias. Línea de crisis de salud mental: [por confirmar por psicología/Carlo — s/d en el repo]."

**Respuesta automática de crisis (distinta):** si el mensaje tiene una frase de nivel 3 (§6.1), o si en el formulario se marca G2 "Sí, ahora", sale **en lugar** del mensaje anterior:

> "Lo que nos escribes nos importa mucho. ¿Estás a salvo en este momento? Si estás en peligro o piensas hacerte daño, llama **ahora** al **911** o a [línea de crisis — por confirmar por psicología/Carlo, s/d en el repo]. Busca ahora a alguien de confianza que esté contigo. [Si hay guardia: Ya avisamos a nuestra persona de guardia y te va a contactar en cuanto pueda.] [Si no hay guardia: Fuera de horario nadie de Lunes lee los mensajes; te escribimos al abrir, (día y hora).]"

Al mismo tiempo, la alerta llega **al momento** al teléfono de guardia de nivel 3 (D3). Quien está de guardia sigue §7.1. Si Carlo decide no tener guardia, el primer mensaje del coach al abrir es para esa persona, y el riesgo queda aceptado por escrito y avisado en la bienvenida y el consentimiento (§1.1, CON-3, D3).

### 7.6 Líneas de ayuda

- **911:** número nacional de emergencias en México. *Dato general dado por el orquestador; no aparece en el repo; confirmar antes de publicar.*
- **Línea de crisis de salud mental:** [por confirmar por psicología/Carlo — s/d en el repo].
- **Apoyo por violencia:** [por confirmar por psicología/Carlo — s/d en el repo].
- Antes de la cohorte cero, la psicóloga **llama a cada línea** para comprobar que funciona y en qué horario (D4).

---

## 8. Escalamiento

### 8.1 Niveles y tiempos (propuesta)

| Nivel | Quién | Ejemplos | Tiempo de respuesta propuesto (s/d) |
|---|---|---|---|
| **0 · Autocuidado con contenido** | La persona, con lecciones y herramientas | Síntomas leves esperados (§4), emociones esperables | — (revisión semanal del coach) |
| **1 · Coach** | Coach | Dudas de hábitos, síntomas leves que se repiten, preguntas de dosis (guion §5), malestar leve | ≤24 h hábiles |
| **2 · Profesional** | Nutrióloga, psicóloga aliada, médico tratante (y médico responsable de Lunes para revisar) | Síntoma que pide "médico el mismo día" o "próxima consulta", tamizaje positivo, atracón, compensación, ánimo bajo, embarazo, cirugía, producto no regulado | Coach: mismo día (≤4 h hábiles). Derivación abierta el mismo día. Profesional: ≤24 h si es "mismo día" o riesgo nutricional/emocional alto; ≤72 h hábiles en lo demás |
| **3 · Urgencias / crisis** | 911, urgencias; psicóloga de guardia; médico responsable | Focos rojos de urgencias (§3), crisis (§7) | Inmediato: mensaje automático; coach ≤15 min en horario; aviso a médico responsable o psicóloga ≤1 h |

### 8.2 Flujo

```
Señal (tamizaje, lección, quiz, "Tu lunes", chat, llamada)
        │
        ▼
¿Es urgencia o crisis? ──sí──► Mensaje 911/urgencias YA (auto + coach)
        │                       └► aviso a médico responsable / psicóloga ≤1 h
        no                      └► registro + seguimiento 24 h y 72 h
        ▼
¿Necesita profesional? ──sí──► Coach valida y abre derivación el mismo día
        │                       └► estado: abierta → recibida → aceptada → cerrada
        no                      └► coach da seguimiento hasta el cierre
        ▼
Coach (≤24 h hábiles) ──► contenido + plan + "pregunta para tu consulta"
        │
        ▼
Supervisión semanal revisa todo
```

### 8.3 Estados de cada derivación

| Estado | Qué significa | Quién lo cambia | Alarma si… (propuesta) |
|---|---|---|---|
| **Abierta** | El coach registró la necesidad y la persona dio su consentimiento | Coach | — |
| **Enviada** | Se mandó al profesional con el resumen mínimo | Coach | — |
| **Recibida** | El profesional **confirmó que la recibió** | Profesional | No se confirma en 4 h hábiles (nivel 2) o 1 h (nivel 3) → el coach llama y avisa a supervisión |
| **Aceptada** | El profesional tomó el caso y dijo cuándo contacta a la persona | Profesional | No hay contacto con la persona en el tiempo del nivel → supervisión reasigna |
| **Cerrada** | Se resolvió o se pasó al médico tratante; se anota el resultado | Profesional + coach | Ninguna derivación se cierra sin resultado anotado |
| **Rechazada / no localizable** | La persona no aceptó o no responde | Coach | Se registra; si era nivel 2–3, supervisión decide los siguientes pasos |

Base: cada derivación con estado abierto/aceptado/cerrado y confirmación de recepción; revisión semanal de incidentes, errores de comprensión y tiempos (informe Noom §6).

### 8.4 Supervisión semanal de incidentes (propuesta)

- **Quién:** médico responsable + psicóloga + coach(es); Carlo como dueño de la operación.
- **Qué se revisa:** todas las alertas de la semana, derivaciones abiertas, tiempos de respuesta contra lo propuesto, "casi incidentes", errores de comprensión (teach-back fallido), mensajes del bot que salieron mal, y cambios al protocolo.
- **Indicadores** (informe Noom §7): **100 %** de alertas críticas con activación y traspaso según protocolo; cero derivaciones sin confirmación de recepción.
- **Regla de pausa:** un incidente grave posiblemente relacionado con el programa, o una falla de respuesta en nivel 3, **pausa el reclutamiento** hasta revisión clínica (informe Noom §7).
- **Antes de la cohorte cero:** quién atiende cada alerta, quién suple y en qué horario (informe Noom §6), y un simulacro con al menos un caso de cada nivel.

---

## 9. "Cuándo pedir ayuda" en las lecciones

### 9.1 Reglas

- **Siempre** al final de toda lección emocional (ánimo, imagen corporal, hambre emocional, tropiezos, estigma) y de toda lección de síntomas o del medicamento (`limites.md` §3; hueco de Noom §3.12 #6).
- También en: la lección de qué pasa al dejar el medicamento, la de costo/interrupción, la de comer con poco apetito y la de bienvenida.
- Visible, no escondido al final de un texto largo. En WhatsApp va la versión corta (formato en tres niveles, técnica H13 de Macklin).
- Los placeholders se llenan antes de publicar: [psicóloga aliada], [línea de crisis], [horario].

### 9.2 Bloque estándar para lecciones emocionales (texto modelo)

> **Cuándo pedir ayuda**
> Lo que sientes importa. Escríbele a tu coach si esto te pesa casi todos los días, si ya no disfrutas lo que antes te gustaba, si comes sin poder parar o si te da miedo comer. Te ponemos en contacto con [psicóloga aliada — por confirmar].
> Si piensas en hacerte daño, no esperes: llama al **911** o a [línea de crisis — por confirmar].
> Lunes no es un servicio de urgencias.

**Versión corta (WhatsApp), cuando la manda el coach:** "Si esto te pesa mucho, escríbeme y te conecto con nuestra psicóloga. Si piensas en hacerte daño, llama al 911. Lunes no es urgencias."

**Versión corta cuando va en una lección o mensaje automático** (voz "nosotros"; igual que `03-lecciones/README.md`): "Si esto te pesa mucho, escríbele a tu coach y te conectamos con nuestra psicóloga. Si piensas en hacerte daño, llama al 911. Lunes no es urgencias."

### 9.3 Bloque estándar para lecciones de síntomas y medicamento (texto modelo)

> **Cuándo pedir ayuda**
> **Ve a urgencias o llama al 911** si tienes: dolor u opresión en el pecho, o falta de aire en reposo o con poco esfuerzo; dolor de panza muy fuerte que no se quita (aunque se vaya a la espalda); hinchazón de cara o garganta o te cuesta respirar; confusión; pérdida de la vista de repente; te desmayas; o no evacúas ni sacas gases y tienes la panza muy inflamada, dolor o vómito.
> **Habla hoy con tu médico** si: vomitas o tienes diarrea y no retienes líquidos; orinas poco u oscuro; tienes dolor en la parte alta derecha de la panza, fiebre o piel u ojos amarillos; o te aplicaste de más.
> **Cuéntale a tu coach** todo lo demás: te ayudamos a preparar la pregunta para tu consulta.
> Lunes no es un servicio de urgencias.

**Versión corta (WhatsApp):** "Dolor u opresión en el pecho, dolor de panza muy fuerte que no se quita, hinchazón de cara, falta de aire, confusión o pérdida de la vista: 911 o urgencias. Vómito que no para o no retienes líquidos: tu médico hoy."

Fuentes de los síntomas del bloque: tabla 4.10 [ME43 · ensayo] [ME41 · ensayo] [NU01 · opinión (consenso)] [NU26 · asociación] [ME48 · asociación] [ME59 · opinión]; obstrucción intestinal [RG11 · regulatorio].

---

## 10. Privacidad mínima en el canal

> **Pendiente de revisión de abogado sanitario** (`limites.md`: "No es asesoría legal").

### 10.1 Reglas

- **Datos de salud = datos sensibles** (LFPDPPP 2025): consentimiento **expreso y por escrito**, y aviso de privacidad antes del tamizaje (`limites.md` §5).
- **Consentimiento específico de telesalud** (LGS art. 71 Septies, `limites.md` §5).
- **Consentimientos separados** (propuesta): (1) tratamiento de datos de salud; (2) acompañamiento a distancia; (3) contactar a su médico tratante (opcional, B4); (4) contacto de emergencia (opcional, CON-2); (5) uso de datos para evaluar el programa (opcional).
- **Capturar el mínimo:** solo lo que cambia una ruta o el plan. Ejemplo: se pregunta la etapa del tratamiento, no la dosis (A5).
- **Registro seguro por código de participante**, con permisos por rol, plazo de conservación y plan de incidentes (informe Noom §6).
- El coach usa una cuenta de trabajo de Lunes, no su WhatsApp personal; no hace capturas de pantalla ni reenvía conversaciones fuera del equipo.
- Coordinación con su médico tratante solo con consentimiento (B4).

### 10.2 Qué NO se pide ni se manda por WhatsApp (propuesta)

- Los cuestionarios de tamizaje (conducta alimentaria, ánimo, riesgo suicida): van en el formulario web seguro.
- Número de dosis, recetas, fotos de estudios de laboratorio o expedientes.
- Identificaciones, CURP, datos bancarios.
- Fotos del cuerpo, "antes y después" o fotos en ropa interior (tampoco se piden por otro canal para fines del programa).
- Diagnósticos de otras personas de la familia más allá de lo que pide el tamizaje (E9).
- Domicilio, salvo en una crisis y solo si hace falta para mandar ayuda.
- En **grupos**: nada clínico (síntomas personales detallados, tamizajes, medicamento de cada quien). El moderador lleva cualquier tema clínico a privado.

### 10.3 Cuidados del canal

- Preguntar si el celular es solo suyo y si quiere vista previa discreta (CON-1).
- En temas de violencia, preguntar primero: "¿es seguro que te escriba por aquí?".
- Explicar en el aviso de privacidad que WhatsApp es un servicio de un tercero y qué se guarda fuera de él (detalle para el abogado).

---

## 11. Decisiones para Carlo

| # | Decisión | Opciones | Recomendación |
|---|---|---|---|
| **D1** | **Médico responsable de Lunes** (revisa amarillos, contenido clínico, protocolo de hipoglucemia, incidentes) | (a) Tú como médico responsable de la cohorte cero, con un médico suplente nombrado. (b) Un médico aliado externo por honorarios. (c) Arrancar sin médico responsable. | **(a)** para la cohorte cero (6–8 personas), con suplente y horario definidos; **(b)** antes de la cohorte de pago. **(c) no:** sin médico responsable no se recluta. |
| **D2** | **Psicóloga con cédula aliada** | (a) Por honorarios, con horas fijas a la semana y disponibilidad para derivaciones el mismo día. (b) Convenio con una institución o red. (c) Arrancar sin psicóloga y solo derivar a servicios externos. | **(a)**, contratada antes del 14-dic. Sin ella no hay quién defina instrumentos ni protocolo de crisis; **(c) no** cumple `limites.md` §3. |
| **D3** | **Horario de cobertura y guardia de nivel 3** | (a) Lunes a viernes, horario de oficina [por definir], sin guardia. (b) Lunes a sábado, horario extendido, sin guardia. (c) Horario (a) o (b) **más un teléfono de guardia solo para alertas de nivel 3** (psicóloga o médico responsable, por turnos) que recibe la alerta automática al momento, 7 días. | **(c) para la cohorte cero**: con 6–8 personas la carga de guardia es baja y cierra el hueco de que una crisis fuera de horario no la atienda nadie. Nunca prometer acompañamiento 24/7; la guardia es solo para nivel 3. **Si eliges (a) o (b):** queda escrito como un riesgo que tú aceptas, y se dice de forma explícita en la bienvenida y en el consentimiento que fuera de horario nadie lee los mensajes (§1.1, M3). |
| **D4** | **Línea de crisis de salud mental** (y de apoyo por violencia) | (a) Que la psicóloga elija y verifique una línea nacional y una local, y las pruebe. (b) Solo 911. | **(a)**: confirmar número, horario y costo antes de publicar cualquier lección emocional. El 911 se incluye siempre. |
| **D5** | **Instrumentos de tamizaje** | (a) Versiones validadas en español de SCOFF, BES y PHQ-2/PHQ-9 que elija psicología (revisar licencia de BES). (b) Solo las preguntas puente de este documento. (c) Entrevista con psicóloga a todas las personas. | **(a) + (c)** en la cohorte cero: instrumentos cortos más una llamada de 15–20 min con psicóloga para cada persona (son 6–8). Las preguntas puente solo sirven mientras tanto. |
| **D6** | **Insulina o sulfonilureas en la cohorte cero** | (a) No entran; se derivan y se les ofrece lista de espera. (b) Entran con visto bueno escrito de su médico, plan de hipoglucemia de su médico, glucómetro y protocolo revisado por el médico responsable. (c) Entran sin condición. | **(a)** en la cohorte cero; **(b)** desde la cohorte de pago, cuando el protocolo esté escrito y probado. **(c) no.** |
| **D7** | **Personas que dejaron el medicamento** ("lo dejé") | (a) No entran al piloto. (b) Entran a una ruta "después del medicamento" si su médico lo sabe. | **(b)** si el mapa del programa incluye esa ruta; si no, (a) con lista de espera. Conviene decidirlo junto con el mapa. |
| **D8** | **Medicamento de origen no regulado** | (a) Rojo: no entran hasta tener producto regulado con su médico. (b) Entran al contenido de hábitos, sin acompañamiento del medicamento. | **(a)**, explicando el riesgo sin juicio. Lunes no puede acompañar con seguridad el uso de un producto que COFEPRIS señala como riesgo. |
| **D9** | **Contacto con el médico tratante** | (a) Solo la persona lleva la información. (b) Lunes manda un resumen con consentimiento. | **(b) opcional** (opt-in): ayuda a coordinarse y no contradecir. |
| **D10** | **Edad** | (a) Solo 30–55 (ICP). (b) Adultos 18+ con revisión del médico responsable fuera de 30–55. | **(a)** en la cohorte cero, para que la muestra sea homogénea; (b) después. |
| **D11** | **Bot o asistente automático** | (a) Solo plantillas fijas aprobadas (fuera de horario, foco rojo, recordatorios). (b) Asistente conversacional con revisión humana. | **(a)** en la cohorte cero. Automatizar solo lo probado y con un responsable de calidad (informe Noom §6). |
| **D12** | **Contacto de emergencia y llamada al 911 por la persona** | (a) El coach solo pide a la persona llamar. (b) Con consentimiento previo, el coach puede avisar al contacto de emergencia. (c) Además, el coach puede llamar al 911 si el riesgo es inminente. | **(b) + (c) como objetivo**, sujeto a validación legal (abogado sanitario y psicóloga) **lista antes del 14-dic**. El consentimiento CON-2 explica la excepción a la confidencialidad cuando la vida está en riesgo. Si la validación no está a tiempo, la cohorte cero arranca con (b) y sin (c). |
| **D13** | **¿El médico responsable de Lunes orienta cuando la persona no localiza a su médico?** (casos "médico el mismo día") | (a) No: siempre "ve a urgencias o a una consulta". (b) Sí, como orientación de a dónde ir, sin tratar. | **(a)** en la cohorte cero, para no confundir roles; revisar con la experiencia. |

---

## Anexo A. Fuentes citadas (verificadas en `indice.tsv`)

| ID | Autor y año | Nivel en el repo | Tipo escrito |
|---|---|---|---|
| CO05 | Wilding 2022 | N2 | ensayo |
| CO07 | Wadden 2024 | N2 | ensayo |
| CO08 | Do 2024 | N3 | asociación |
| CO10 | Gasoyan 2025 | N4 | asociación |
| CO18 | Smith 2023 | N1 | ensayo |
| CO19 | Brownley 2016 | N1 | ensayo |
| CO20 | Ma 2019 | N2 | ensayo |
| CO27 | Palacio 2016 | N1 | ensayo |
| EJ27 | Riebe 2015 | GB | opinión (consenso) |
| EJ28 | Kanaley 2022 | GB | opinión (consenso) |
| EJ29 | Pescatello 2019 | N1 | ensayo |
| EJ31 | Kolasinski 2020 | GA | ensayo (guía con método sistemático) |
| EJ33 | Mendes 2013 | N5 | opinión |
| ME10 | Min 2025 | N5 | opinión |
| ME12 | Skelley 2024 | N3 | asociación |
| ME13 | Wilding 2021 | N2 | ensayo |
| ME35 | Xie 2025 | N3 | asociación |
| ME36, ME37 | Berg 2025; Wu 2025 | N1 | ensayo |
| ME41 | Chiang 2025 | N1 | ensayo |
| ME43 | Wen 2025 | N1 | ensayo |
| ME46 | Bezin 2023 | N3 | asociación |
| ME47 | Hu 2022 | N1 | ensayo |
| ME48, ME49 | Lampsas 2026; Cai 2025 | N3 | asociación |
| ME50 | Ebrahimi 2025 | N1 | ensayo |
| ME51 | Ueda 2024 | N3 | asociación |
| ME52 | Vilsbøll 2018 | N2 | ensayo |
| ME53 | Buckley 2025 | N3 | asociación |
| ME55 | Gupta 2026 | N4 | asociación |
| ME56, ME57 | Cesta 2024; Ozbek 2026 | N3 | asociación |
| ME59 | Long 2024 | N5 | opinión |
| ME60, ME61, ME62 | McCall 2026; Ashraf 2024; Zinzi 2026 | N4 | asociación |
| ME64 | Gorgojo-Martínez 2022 | GB | opinión (consenso) |
| ME83 | Infante 2026 | N5 | opinión |
| ME85, ME88, ME89, ME93 | Lambson 2023; Muschler 2025; Ho 2025; Fujioka 2015 | N4 | asociación |
| NU01 | Mozaffarian 2025 | GB | opinión (consenso) |
| NU02 | Sievenpiper 2026 | GB | opinión (consenso) |
| NU03 | Dobbie 2026 | GB | opinión (consenso) |
| NU07 | EASL-EASD-EASO 2024 | GA | ensayo (guía con método sistemático) |
| NU08 | Christensen 2024 | N5 | opinión |
| NU14 | Jebeile 2026 | N3 | asociación |
| NU16 | Gentinetta 2024 | N5 | opinión |
| NU18 | Spreckley 2026 | N3 | asociación |
| NU22 | Urbina 2026 | N3 | asociación |
| NU23 | Scott Butsch 2025 | N3 | asociación |
| NU26 | Lev 2026 | N4 | asociación |
| NU35 | Zeng 2023 | N1 | ensayo |
| ME65 | Hall 2024 | N5 | opinión |
| ME66 | Polidori 2016 | N2 | ensayo |
| N35 | (matriz Noom) | s/n (ECA según la matriz) | ensayo |
| NU37 | El-Boghdadly 2025 | GB | opinión (consenso) |
| NU48 | Reynolds 2019 | N1 | ensayo |
| RG01–RG18 | COFEPRIS, IPP México, EMA, FDA | REG | regulatorio |
| RG19 | Lilly | FAB | regulatorio (fabricante) |

Sin ID en el índice (se dejan como s/d de ID): teach-back (AHRQ), Luppino 2010, Spiegel 2004, Yau y Potenza 2013 (citados en Macklin H8). N35 está en `03-evidencia/noom/matriz-evidencia-papers-noom.tsv`.

## Anexo B. Errores o huecos en las fuentes detectados al escribir

Para que el orquestador los registre en `07-trabajo/preguntas-y-decisiones.md`:

1. `03-evidencia/investigacion-pubmed-glp1-2026-11-20.md` 4.8 (fila Embarazo) dice "no se usa durante el embarazo según fichas técnicas (no revisadas aquí)". La IPP mexicana de Wegovy (RG11) y la de Saxenda (RG13) **sí** están en el repo y contraindican embarazo y lactancia; RG11 además contraindica el uso con otros agonistas de GLP-1 y con antecedente personal o familiar de cáncer medular de tiroides o MEN 2. La nota está desactualizada.
2. La misma investigación, 4.12.5, cita `GLP-1 México/glp1-mexico/cerebro.md`, ruta que no existe en el repo; el equivalente es `05-pacientes-mexico/necesidades-pacientes-glp1-mexico.md`.
3. Nombre del orforglipron: México lo registra como "Foundayz" (RG10) y la etiqueta de EE. UU. (RG18) dice "Foundayo". Verificar si son el mismo producto con nombres distintos o un error de transcripción.
4. `04-benchmark-noom/como-funciona-noom-y-como-replicarlo.md` §4.2 propone un "semáforo de densidad verde/amarillo/naranja adaptado a México", que choca con `limites.md` §6 (no usar el sistema de colores de Noom). Este documento usa Verde/Amarillo/Rojo solo como triaje interno, nunca visible para la persona ni para comida.
5. `limites.md` §3 pide tamizar con instrumentos como BES y SCOFF, pero el repo no tiene sus ítems, versiones validadas en español de México ni licencias. Tampoco hay ninguna línea de crisis ni el número 911 en el repo. Hueco, no error.
6. `lo-determinante.md` 4.8 resume N35 como "apoyo humano con TCC > app sola a 8 semanas"; la matriz lo describe como TCC aplicada por psicóloga clínica en plataforma digital (RCT abierto, 70 mujeres). Es TCC por psicóloga, no coaching: no debe usarse como respaldo del coach.
