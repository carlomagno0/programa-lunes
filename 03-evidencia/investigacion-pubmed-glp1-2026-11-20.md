# GLP-1: medicina, nutrición, ejercicio y conducta. Investigación en PubMed

Fecha de búsqueda: 20 de noviembre de 2026. Fuente: PubMed (NCBI) y textos de acceso abierto de PubMed Central.

> **Pendiente de revisión profesional.** Lo médico y lo de ejercicio va a revisión del médico; lo de nutrición, de nutrióloga con cédula; lo de conducta, de psicóloga con cédula. Este documento resume evidencia para el equipo. No es contenido para pacientes. Las dosis de la Parte 4 son solo referencia clínica y no se usan en el programa (regla 1).

## Qué hay aquí y cómo leerlo

- **252 artículos** en cuatro bloques: medicina y fármaco (96: incluye 16 sobre mesetas y 16 sobre aplicación, errores de dosis y "microdosis"), nutrición (55), ejercicio (34) y conducta (67). Además hay un documento de referencia de la OMS (`RF01`) sin nivel de evidencia. Cada artículo tiene un ID: `ME01`, `NU01`, `EJ01`, `CO01`…
- **20 documentos regulatorios de México y de otros países** (`RG01`–`RG20`, carpeta `regulatorio/`): alertas y listas de registros de COFEPRIS, la parte pública de las IPP mexicanas, fichas de la EMA y la FDA e información del fabricante. Responden qué está aprobado, cómo viene, cómo se aplica, qué hacer si se olvida una dosis y qué es la "dosis dorada" (4.12).
- **Los 9 documentos que reunió el equipo** (antes en `papers/externos/`, carpeta que ya no existe) están en el índice, clasificados y movidos a esta carpeta con su ID: 8 artículos (NU01, EJ02, CO05, CO30, CO36, CO65, CO66, CO67) y la clasificación de la OMS (RF01, en `referencia/`). No hay duplicados.
- **121 artículos con PDF**, todos en `papers/pubmed-2026-11-20/{medicina,nutricion,ejercicio,conducta}/`: 113 de PubMed Central y 8 que reunió el equipo. Los otros 131 no son de acceso abierto. Quedan citados con PMID y DOI. Los 20 documentos regulatorios están todos guardados en `regulatorio/` (PDF o texto).
- **Índice completo**: `papers/pubmed-2026-11-20/indice.tsv`. Por artículo trae nivel de evidencia, peso, justificación del nivel, PMID, DOI, PMCID, licencia, ruta del PDF y huella SHA-256.
- **Nivel de lectura**: de todos se leyó el resumen de PubMed. Además se leyó por secciones el texto completo de 7 documentos clave: NU01, NU02, NU04, NU16, EJ28, CO08, ME64 y ME65. No es una revisión sistemática.

## Cómo se calificó la evidencia

Cada artículo tiene un **nivel** (según su diseño) y un **peso** (cuánto cuenta para recomendar). La escala está adaptada de Oxford CEBM. Las guías se separan según si usaron un método sistemático como GRADE.

| Nivel | Qué es | Peso habitual | Cómo se usa aquí |
|---|---|---|---|
| **N1** | Revisión sistemática o metaanálisis de ensayos aleatorizados | Alto (Medio si es heterogéneo, sin metaanálisis o con diseños mezclados) | Sostiene recomendaciones |
| **N2** | Ensayo clínico aleatorizado | Alto si es grande, fase 3 o con desenlaces duros. Medio si es pequeño, de mecanismo o un análisis secundario. Bajo si es piloto. | Sostiene recomendaciones |
| **GA** | Guía de práctica clínica con método sistemático (GRADE o revisión sistemática) | Alto | Sostiene recomendaciones |
| **GB** | Consenso o posición de expertos (Delphi, sociedades) sin GRADE | Medio | Útil cuando no hay ensayos; se dice que es consenso |
| **N3** | Cohortes, metaanálisis de estudios observacionales, revisiones sistemáticas de diseños mixtos | Medio | Asociación, no causa. Sirve para riesgos y vida real. |
| **N4** | Farmacovigilancia, estudios sin grupo control, cualitativos, encuestas | Bajo | Solo señales o experiencia de pacientes |
| **N5** | Revisión narrativa, opinión, ciencia básica, estudios de mecanismo | Bajo | Solo contexto o para explicar el mecanismo; **nunca sostiene una recomendación por sí sola** |
| **REG** | Documento oficial de una autoridad sanitaria (alerta, lista de registros) o ficha autorizada (IPP) | Alto si es de México; medio si es de otro país | Fuente obligatoria para qué está aprobado, presentaciones y cómo se aplica. **No es evidencia de eficacia** |
| **FAB** | Información del fabricante (respuestas médicas no promocionales, comunicados) | Medio para datos del dispositivo; bajo para lo demás | Detalles de la pluma que la ficha no trae |

**Distribución (252 artículos):** 89 de peso alto (N1 46, N2 33, GA 10), 83 de peso medio y 80 de peso bajo (N5 48, N4 29, N2 piloto 2, N3 pequeño 1). **Documentos regulatorios (20):** REG 18 (15 de México con peso alto, 3 de otros países con peso medio) y FAB 2. El documento RF01 de la OMS no se califica: es vocabulario, no evidencia. Los de peso bajo se quedan porque responden preguntas que no tienen otra evidencia (mecanismo, señales de seguridad, experiencia de pacientes). En el texto se marcan como tales.

**Regla de lectura:** cada afirmación cita sus IDs, y su nivel está en las fichas. Cuando una recomendación descansa solo en N4–N5 o en consenso (GB), se dice explícitamente (*débil* o *consenso*).

## Lo más importante en 15 puntos

**Medicina**

1. **Eficacia sólida y medida.** En ensayos fase 3, la semaglutida baja ~15 % del peso y la tirzepatida ~20 % a 68–72 semanas. En comparación directa, la tirzepatida bajó más (−20.2 % vs −13.7 %) (ME13, ME15, ME17, ME23). En la vida real el resultado es menor (CO11). *N1–N2, peso alto.*
2. **Beneficios más allá del peso, en poblaciones concretas:** −20 % de eventos cardiovasculares en obesidad con enfermedad cardiovascular (ME27), protección renal (ME28, ME31), insuficiencia cardiaca con FE preservada (ME29, ME30), hígado graso con inflamación (ME33), apnea (ME32) y prevención de diabetes (ME16). *N1–N2, peso alto.*
3. **El rebote es la regla al suspender:** se recupera la mitad de lo perdido en ~7.5 meses y casi todo en ~15 (ME36–ME38, CO04–CO06). **No hay evidencia de "reeducación celular"**: el cuerpo guarda memoria de la obesidad (ME39, ME40). *N1 para el rebote; N4–N5 para el porqué.* **Las mesetas durante el tratamiento** se explican sobre todo porque **el apetito sube al bajar de peso** (~95–100 kcal/día por kilo perdido) y el fármaco lo frena solo en parte (ME65, ME66; tabla 4.6b). *N2 medio y N5.*
4. **Seguridad:** los efectos digestivos son frecuentes y casi siempre leves. Hay riesgo pequeño y real de vesícula y reflujo (ME41). La pancreatitis es rara (ME43). No hay aumento de suicidio (ME50, ME51) ni de cáncer en ensayos (ME44). Las señales de tiroides y de pérdida de visión súbita son inciertas (ME46–ME49). Los productos no regulados son un riesgo propio (ME60–ME62). *N1 para lo frecuente; N3–N4 para señales raras.*
5. **Hay datos de alarma definidos** que deben abrir una ruta a una persona o a urgencias (tabla 4.10).

**Además (México, aplicación del medicamento):** en México están registrados Victoza, Saxenda, Trulicity, Ozempic, Rybelsus, Wegovy inyectable, Mounjaro, Foundayz y Wegovy tabletas. **Ozempic solo está autorizado para diabetes tipo 2.** Los inyectables semanales vienen en plumas multidosis, y cada presentación corresponde a una dosis. "Contar clics" y la "dosis dorada" (sacar con jeringa el líquido que sobra en la pluma) no están respaldados por ninguna ficha ni estudio. Los errores de dosis con jeringas y viales están documentados. La regla de dosis olvidada se toma de la IPP mexicana, porque difiere de la de EE. UU. (4.12). *REG para lo regulatorio; N4–N5 para los riesgos.*

**Nutrición**

6. **Con GLP-1 se come 16–39 % menos** (NU08, NU18; ensayos NU09–NU13). El reto es **comer suficiente y de calidad**. *N2, peso medio.*
7. **Proteína primero:** 1.2–1.5 g/kg/día en la fase de pérdida (NU02, consenso). Más proteína conserva masa magra y es la única estrategia que ayudó a no recuperar peso (NU41, NU42, NU47). *Consenso para la cifra; N1 para el efecto.*
8. **Líquidos >2 L/día y fibra ≥25–30 g/día subiéndola poco a poco** (NU02, consenso; NU48, N1). Síntomas digestivos: porciones pequeñas, comer despacio, evitar grasa, picante, alcohol y gas (NU02, consenso; NU16, débil).
9. **Riesgo de deficiencias** (vitamina D, hierro, calcio, B12, tiamina): 12.7 % con diagnóstico a 6 meses (NU23, N3). Lunes detecta y deriva; el médico decide laboratorios.
10. **Ninguna dieta "con nombre" gana** (NU45, NU46, NU49, N1). Sí ayudan menos ultraprocesados (NU53), cambiar bebidas azucaradas (NU54) y los reemplazos de comida (NU51). *N1–N2.*

**Ejercicio**

11. **150–300 min/semana de aeróbico + fuerza 2–3 veces por semana** (EJ13, GA). La fuerza evita casi la mitad de la pérdida de masa libre de grasa (EJ23, N1). Ejercicio + GLP-1 conserva mejor el resultado al suspender (EJ01, N2 alto; EJ02, N2 medio). La evidencia directa es casi toda con liraglutida.
12. **Las precauciones dependen de la comorbilidad** (retinopatía, neuropatía, riñón, hipertensión, insulina o sulfonilureas, cardiopatía). Tamizar antes de empezar (EJ27, EJ28; consenso).

**Conducta**

13. **El abandono es el gran problema:** 36–65 % lo deja al año (CO08, CO09; N3). La causa principal fue el costo (CO10, N4), seguida de los efectos secundarios.
14. **Respaldo alto:** automonitoreo con revisión (CO48, CO52), planes si-entonces para agregar conductas (CO45), hábitos estilo 10TT/DSD (CO29, CO35), ACT (CO41, CO42) y TCC (CO16). La entrevista motivacional mejora el apego a medicamentos (CO27), pero no añade pérdida de peso (CO25). *N1–N2.*
15. **No hay ensayos de estas herramientas en personas que usan GLP-1.** Es el hueco que Lunes puede llenar, y también su riesgo.

---

## Parte 1. Nutrición

### 1.1 Qué cambia en la forma de comer con GLP-1

| Hallazgo | Fuente | Confianza |
|---|---|---|
| Semaglutida bajó 24 % la energía consumida en comidas libres; menos hambre y antojos; menor preferencia por comida alta en grasa. El gasto en reposo (ajustado por masa magra) no cambió. | NU09 | Ensayo cruzado, n=30 |
| Con dosis de obesidad: 35 % menos energía en la comida libre, más saciedad, mejor control al comer. El vaciamiento gástrico casi no cambió al ajustar por peso. | NU10 | Ensayo, n=72 |
| Tirzepatida: ~525 kcal menos en una comida a 3 semanas; menos antojos, menos tendencia a comer de más y menos reactividad a la comida del entorno. No cambió la restricción voluntaria. | NU11 | Ensayo fase 1, n=114 |
| A 2 años, semaglutida mantuvo mejor control de antojos (salados, dulces) que placebo. | NU12 | Ensayo (subanálisis) |
| A 60 semanas la reducción de lo que se come persiste (~240–290 kcal menos en la comida de laboratorio). | NU13 | Ensayo, n=120 |
| Conducta alimentaria: en la mayoría mejora o queda igual. Los atracones bajan con liraglutida y semaglutida. Hay pocos datos sobre trastornos de la conducta alimentaria. | NU14 | Revisión rápida, 25 estudios |
| Menos activación cerebral ante comida muy calórica; posible efecto sobre la recompensa. | NU15 | Revisión sistemática |
| Se come 16–39 % menos. Casi ningún estudio midió **qué** se come. | NU08, NU18 | Revisión |

**Para Lunes:** el "ruido de comida" baja de verdad, pero eso no enseña a comer bien. Hace falta enseñar calidad, proteína y horarios mientras el apetito está bajo. Este es un argumento de evidencia, no una promesa.

### 1.2 Requerimientos base (adultos con obesidad en tratamiento con GLP-1)

| Qué | Meta propuesta | Fuente | Confianza | Nota |
|---|---|---|---|---|
| Proteína, fase de pérdida | 1.2–1.5 g/kg de peso actual/día (≈25–30 % de la energía en 1,600 kcal) | NU02 | Consenso Delphi | Otros textos dan 1.0–1.5 g/kg de peso ajustado o 80–120 g/día. No hay una cifra única. |
| Proteína, propuesta clínica reciente | ≥1.2 g/kg; hasta 1.6 g/kg sin enfermedad renal; ~0.3–0.4 g/kg por comida | NU21 | Revisión (débil, N5) | Con enfermedad renal la cifra la pone el médico o la nutrióloga. |
| Proteína por comida | ≥25–30 g por comida | NU44 | Revisión (débil, N5) | Útil para el mensaje "proteína en cada comida". |
| Proteína, mantenimiento | ≥0.8 g/kg/día; adultos mayores ≥1.0–1.2 | NU02, NU43 | Consenso | PROT-AGE: 1.2–1.5 g/kg con enfermedad; limitar si la filtración renal es <30. |
| Fibra | ≥25 g/día mujeres, ≥30 g/día hombres, ≥35 g/día con diabetes (≈14 g por 1,000 kcal); mezclar fuentes; subir poco a poco | NU02, NU48 | Consenso + metaanálisis | El mayor beneficio en desenlaces se vio con 25–29 g/día (NU48). |
| Líquidos | >2 L/día; 2–4 L o ~35 mL/kg según clima y actividad; más con diarrea, vómito, ejercicio o ayuno; orina oscura = falta de agua | NU02 | Consenso | Con insuficiencia cardiaca o renal, la meta la pone el médico. |
| Energía mínima | s/d | NU21 propone "pisos" de energía, pero el resumen no da la cifra | — | No poner un número sin revisar el texto con la nutrióloga. |
| Alcohol | Minimizar | NU02, NU07 | Consenso / guía | Empeora el apego y aporta calorías vacías. Con hígado graso, desalentarlo (NU07). |
| Micronutrientes en riesgo | Hierro, calcio, magnesio, zinc, vitaminas A, D, E, K, B1, B12 y C | NU01, NU22, NU24 | Consenso + revisión | Multivitamínico según deficiencias e ingesta (NU25). Lo decide el médico. |
| Suplementos | Proteína en polvo si no se llega a la meta; creatina o HMB solo como posible apoyo con fuerza | NU25 | Revisión narrativa (débil, N5) | No recomendar marcas (regla 1). |

### 1.3 Estrategias con mejor respaldo

| Estrategia | Qué dice la evidencia | Fuente | Confianza |
|---|---|---|---|
| Evaluación inicial antes de empezar | Hábitos, disparadores emocionales, conducta alimentaria alterada, inseguridad alimentaria y conocimiento culinario | NU01 | Consenso |
| Acompañamiento con nutrióloga | Se recomienda en todos los consensos. Solo 3 de 12 estudios con semaglutida o tirzepatida incluyeron profesionales de nutrición. | NU02, NU18 | Consenso; brecha |
| Patrón de dieta: el que la persona sostenga | Baja en carbohidratos ≈ baja en grasa a 6 meses. Mediterránea, DASH, vegetariana, nórdica y baja en carbohidratos mejoran la salud metabólica. | NU45, NU46, NU05 | Metaanálisis; guía |
| Más proteína | Más pérdida de grasa, menos pérdida de masa magra y del gasto en reposo; previene recuperar peso | NU41, NU42, NU47 | Metaanálisis |
| Reemplazos de comida | −1.4 kg a 1 año vs otras dietas; hasta −6 kg con más apoyo | NU51, NU55 | Metaanálisis |
| Ayuno intermitente / horario restringido | No supera a reducir porciones al día; a ≥24 semanas casi no hay diferencias | NU49, NU50 | Metaanálisis; ensayo |
| Menos ultraprocesados | +508 kcal/día con dieta ultraprocesada a libre demanda | NU53 | Ensayo (n=20, internados) |
| Cambiar refresco por bebida sin calorías o agua | −0.31 IMC mientras dura | NU54, NU52 | Metaanálisis |
| Guía mexicana | Nutrición personalizada y culturalmente aceptable; "snacks de ejercicio" (≥3 al día) cuando falta tiempo; usar elementos de entrevista motivacional | NU04 | Guía GRADE (México, 2024) |

### 1.4 Qué limitar o evitar (y con qué respaldo)

| Alimento o conducta | Por qué | Fuente | Confianza |
|---|---|---|---|
| Comida grasosa, frita o muy condimentada, sobre todo al subir de dosis | Empeora náusea, dispepsia y vaciamiento lento | NU02, NU16 | Consenso / revisión |
| Comidas grandes; comer rápido; seguir comiendo ya satisfecho | Náusea y vómito | NU02, NU16 | Consenso |
| Refrescos y bebidas con gas | Náusea y dispepsia | NU02 | Consenso |
| Alcohol | Apego, calorías, hígado. GLP-1 podría reducir el consumo (NU39, NU40), pero esto no es indicación. | NU02, NU07 | Consenso; ensayo pequeño |
| Bebidas azucaradas | Aumentan peso en ensayos con adultos | NU52 | Metaanálisis |
| Ultraprocesados | Se come más sin darse cuenta | NU53 | Ensayo |
| Acostarse o ejercicio intenso justo después de comer | Reflujo y náusea | NU16 | Revisión (débil, N5) |
| Comer "casi nada" | Deficiencias, pérdida de músculo, casos raros de Wernicke | NU22, NU23, NU26 | Asociación |

**Tensión a resolver con la nutrióloga:** NU16 sugiere cenas con poca fibra (sin integrales ni leguminosas de noche) para la náusea. NU02 pide fibra alta para el estreñimiento. La forma práctica de conciliarlas: **fibra en desayuno y comida, cena ligera**, y ajustar según el síntoma de cada persona.

### 1.5 Síntoma → qué puede hacer la persona → cuándo pasa a una persona

| Síntoma | Ajuste en la forma de comer | Cuándo escalar |
|---|---|---|
| Náusea | Porciones pequeñas y frecuentes, comer despacio, cocina sencilla (al vapor, horno, hervido), evitar grasa y picante | Si no tolera líquidos |
| Estreñimiento | Fibra gradual con más agua; psyllium si no alcanza con la dieta | Varios días sin evacuar con dolor |
| Diarrea | Hidratación; manejo individual | Signos de deshidratación |
| Vómito | Hidratación; avisar | Vómito persistente: siempre a médico (riesgo renal por deshidratación, NU01) |
| Dolor abdominal fuerte | — | Siempre a médico (vesícula: NU35, NU36, NU38; páncreas) |
| Confusión, alteración visual o al caminar, tras vómito o comer muy poco | — | Urgencia médica (Wernicke, raro: NU26) |
| Antes de cirugía o sedación | Decirle al equipo que usa GLP-1 | Lo maneja el médico (NU37) |

Fuentes: NU02, NU16, NU01. *Consenso/revisión.* Las decisiones de dosis las toma solo el médico.

### 1.6 Masa magra: cuánto se pierde y si importa

- Del peso perdido, ~25 % es masa magra con tirzepatida (NU27) y con GLP-1 en general (NU28). Semaglutida y tirzepatida son las que más grasa quitan, pero también las que menos preservan masa magra en proporción (NU28). *Ensayo + metaanálisis en red.*
- La interpretación está dividida. Por resonancia, el cambio parece **adaptativo**: proporcional al peso perdido y con músculo de mejor calidad (NU29, NU33). Otros autores lo comparan con 20 años de envejecimiento muscular (NU30). *Revisión.*
- En vida real (SEMALEAN, 106 pacientes) la masa magra bajó al inicio y luego se estabilizó. La fuerza de prensión **mejoró** y la obesidad sarcopénica bajó de 49 % a 33 % (NU31). *Cohorte.*
- Grupo de mayor riesgo: adultos mayores y obesidad sarcopénica (NU34, EJ34).
- **Para Lunes:** proteína + fuerza para todos, prioridad en mayores de 60 y en quien ya tiene poca fuerza. No asustar con "vas a perder músculo".

### 1.7 Fichas de nutrición

| ID | Estudio | Tipo | Qué aporta | Nivel | Peso | PDF |
|---|---|---|---|---|---|---|
| NU01 | Mozaffarian 2025, Obesity (Silver Spring) | Asesoría ACLM/ASN/OMA/TOS | Prioridades de nutrición con GLP-1: evaluación inicial, efectos digestivos, deficiencias, músculo y hueso, apego. Abandono 50–67 % al año. Su PDF es la versión publicada en Obesity Pillars. | GB | Medio | sí |
| NU02 | Sievenpiper 2026, Obes Pillars | Consenso Delphi, 52 enunciados | La guía más concreta: proteína, fibra, líquidos, alcohol, actividad, manejo de síntomas, apoyo de nutrióloga. | GB | Medio | sí |
| NU03 | Dobbie 2026, Lancet Diabetes Endocrinol | Consenso EASO/EFAD/ECPO | Nutrición, función física y aspectos psicológicos (identidad, recompensa, vida social); tamizaje psicológico. | GB | Medio | no (PMID/DOI) |
| NU04 | Chávez-Manzanera 2024, Curr Obes Rep | Guía mexicana GRADE | Primera guía mexicana rigurosa: 20 recomendaciones y 20 de buena práctica, no estigmatizante, con pacientes en el panel. | GA | Alto | sí |
| NU05 | Hassapidou 2023, Obes Facts | Posición EASO, terapia nutricional | Nutrióloga en equipo; metas de salud, no solo de peso; varios patrones válidos. | GA | Alto | sí |
| NU06 | Wharton 2020, CMAJ | Guía canadiense | Guía de referencia de obesidad. Sin resumen ni PDF abierto; no leída en esta ronda. | GA | Alto | no (PMID/DOI) |
| NU07 | European Association for the Study of the Liver 2024, Diabetologia (EASO) | Guía de hígado graso (MASLD) | Bajar de peso, cambiar la dieta, ejercicio y desalentar el alcohol; incretinas si están indicadas. | GA | Alto | sí |
| NU08 | Christensen 2024, Obes Pillars | Revisión | Se come 16–39 % menos; casi no se sabe la composición de la dieta. | N5 | Bajo | sí |
| NU09 | Blundell 2017, Diabetes Obes Metab | Ensayo cruzado | −24 % de energía; menos antojos y preferencia por grasa. | N2 | Medio | sí |
| NU10 | Friedrichsen 2021, Diabetes Obes Metab | Ensayo | −35 % de energía en la comida libre; más saciedad. | N2 | Medio | sí |
| NU11 | Martin 2025, Nat Med | Ensayo fase 1 | Tirzepatida: −525 kcal; menos reactividad a la comida. | N2 | Medio | sí |
| NU12 | Wharton 2023, Obesity (Silver Spring) (STEP 5) | Ensayo (subanálisis) | Control de antojos sostenido a 2 años. | N2 | Medio | no (PMID/DOI) |
| NU13 | Tronieri 2026, Am J Clin Nutr | Ensayo, 60 semanas | Efecto sobre lo que se come persiste a largo plazo. | N2 | Medio | sí |
| NU14 | Jebeile 2026, Obes Rev | Revisión rápida | Conducta alimentaria mejora o queda igual; pocos datos sobre trastornos de la conducta alimentaria. | N3 | Medio | no (PMID/DOI) |
| NU15 | Badulescu 2024, Physiol Behav | Revisión sistemática | Efecto sobre recompensa y señales de comida. | N3 | Medio | no (PMID/DOI) |
| NU16 | Gentinetta 2024, Diabetes Metab Syndr Obes | Revisión con herramienta práctica | "Plato" para la cena y consejos conductuales para síntomas digestivos. | N5 | Bajo | sí |
| NU17 | Ben-Porat 2025, Adv Nutr | Revisión | Riesgos para la calidad de la dieta: ultraprocesados, deficiencias, conducta alimentaria. | N5 | Bajo | sí |
| NU18 | Spreckley 2026, Obes Rev | Revisión de alcance | 12 estudios; masa magra hasta 40 % de lo perdido; casi nadie midió proteína. | N3 | Medio | sí |
| NU19 | de Paulo 2026, Diabetes Obes Metab | Revisión sistemática de ensayos (16) | Síntomas digestivos dosis-dependientes; masa magra proporcional; ningún ensayo midió hueso. | N1 | Medio | sí |
| NU20 | Zambrano-Villacres 2026, Nutrients | Revisión | Marco "nutrición primero": proteína, horarios, agua, fibra, síntomas, fuerza, plan de mantenimiento. | N5 | Bajo | sí |
| NU21 | Arslan 2026, Clin Nutr ESPEN | Revisión | Metas de proteína por kg y por comida; panel de laboratorio; ajustes para mayores, enfermedad renal y veganos. | N5 | Bajo | no (PMID/DOI) |
| NU22 | Urbina 2026, Clin Obes | Revisión | Vitamina D, hierro (ferritina 26–30 % menor), calcio, B1 y B12. | N3 | Medio | no (PMID/DOI) |
| NU23 | Scott Butsch 2025, Obes Pillars | Cohorte retrospectiva, 461 mil | 12.7 % con deficiencia a 6 meses; analiza si una visita a nutrióloga hace diferencia. | N3 | Medio | sí |
| NU24 | Sibal 2025, Nutrients | Revisión | Propone monitoreo similar al de cirugía bariátrica. | N5 | Bajo | sí |
| NU25 | Johnson 2025, Obes Pillars | Revisión | Suplementos: multivitamínico según necesidad, proteína, creatina, HMB. | N5 | Bajo | sí |
| NU26 | Lev 2026, Clin Nutr | Farmacovigilancia | 15 casos de Wernicke asociados a GLP-1, casi todos con vómito o comer muy poco. | N4 | Bajo | no (PMID/DOI) |
| NU27 | Look 2025, Diabetes Obes Metab (SURMOUNT-1) | Ensayo (DXA) | 75 % grasa / 25 % masa magra de lo perdido. | N2 | Medio | sí |
| NU28 | Karakasis 2025, Metabolism | Metaanálisis en red | ~25 % de lo perdido es masa magra. | N1 | Alto | no (PMID/DOI) |
| NU29 | Neeland 2024, Diabetes Obes Metab | Revisión | Masa magra ≠ músculo; cambio probablemente adaptativo. | N5 | Bajo | no (PMID/DOI) |
| NU30 | Mechanick 2025, Obes Rev | Revisión | Estrategias contra la pérdida muscular: proteína, micronutrientes, fuerza. | N5 | Bajo | sí |
| NU31 | Alissou 2026, Diabetes Obes Metab (SEMALEAN) | Cohorte, 106 | Fuerza mejora; obesidad sarcopénica baja. | N4 | Bajo | sí |
| NU32 | Conte 2024, JAMA | Comentario | ¿Importa clínicamente la pérdida muscular? Sin resumen; no leído. | N5 | Bajo | no (PMID/DOI) |
| NU33 | Linge 2024, Circulation | Revisión | Cambio muscular adaptativo; precaución en mayores y prefrágiles. | N5 | Bajo | no (PMID/DOI) |
| NU34 | Chen 2025, Diabetes | Revisión | Obesidad sarcopénica en la era de incretinas. | N5 | Bajo | no (PMID/DOI) |
| NU35 | Zeng 2023, Front Endocrinol (Lausanne) | Metaanálisis | Tirzepatida: riesgo de vesícula y vías biliares. | N1 | Alto | sí |
| NU36 | Kushner 2025, Obesity (Silver Spring) (SELECT) | Ensayo | Seguridad a largo plazo: más abandono por síntomas digestivos (10 % vs 2 %); vesícula 2.8 % vs 2.3 %; autolesión igual. | N2 | Alto | sí |
| NU37 | El-Boghdadly 2025, Anaesthesia | Consenso | Manejo antes de cirugía y sedación (riesgo de aspiración). | GB | Medio | sí |
| NU38 | Smits 2021, Front Endocrinol (Lausanne) | Revisión | Seguridad de semaglutida: síntomas digestivos transitorios, cálculos biliares. | N5 | Bajo | sí |
| NU39 | Quddos 2023, Sci Rep | Observacional | Menos alcohol reportado en usuarios. | N4 | Bajo | sí |
| NU40 | Hendershot 2025, JAMA Psychiatry | Ensayo, n=48 | Semaglutida redujo el consumo por ocasión y el antojo de alcohol. | N2 | Medio | sí |
| NU41 | Wycherley 2012, Am J Clin Nutr | Metaanálisis | Más proteína: −0.8 kg, más grasa perdida, +0.4 kg de masa libre de grasa conservada. | N1 | Alto | no (PMID/DOI) |
| NU42 | Kim 2016, Nutr Rev | Revisión sistemática | Mayores de 50: más proteína conserva masa magra. | N1 | Alto | no (PMID/DOI) |
| NU43 | Bauer 2013, J Am Med Dir Assoc (PROT-AGE) | Posición | Proteína en mayores y excepción renal. | GB | Medio | no (PMID/DOI) |
| NU44 | Leidy 2015, Am J Clin Nutr | Revisión | 1.2–1.6 g/kg y 25–30 g por comida; el apego es lo que explica la diferencia. | N5 | Bajo | no (PMID/DOI) |
| NU45 | Ge 2020, BMJ | Metaanálisis en red, 121 ensayos | Dietas con nombre: diferencias pequeñas. | N1 | Alto | sí |
| NU46 | Naude 2022, Cochrane Database Syst Rev (Cochrane) | Revisión sistemática | Baja en carbohidratos ≈ balanceada. | N1 | Alto | sí |
| NU47 | van Baak 2019, Nutrients | Metaanálisis | Solo la proteína alta mostró prevenir recuperar peso. | N1 | Alto | sí |
| NU48 | Reynolds 2019, Lancet | Metaanálisis | Fibra 25–29 g/día: menor mortalidad y menos enfermedad. | N1 | Alto | no (PMID/DOI) |
| NU49 | Semnani-Azad 2025, BMJ | Metaanálisis en red, 99 ensayos | El ayuno intermitente no supera a la restricción continua (salvo un poco el de días alternos). | N1 | Alto | sí |
| NU50 | Liu 2022, N Engl J Med | Ensayo | Horario restringido + calorías = calorías solas. | N2 | Alto | no (PMID/DOI) |
| NU51 | Astbury 2019, Obes Rev | Metaanálisis | Reemplazos de comida funcionan. | N1 | Alto | sí |
| NU52 | Malik 2013, Am J Clin Nutr | Metaanálisis | Bebidas azucaradas y aumento de peso. | N1 | Medio | no (PMID/DOI) |
| NU53 | Hall 2019, Cell Metab | Ensayo | Ultraprocesados: +508 kcal/día. | N2 | Medio | no (PMID/DOI) |
| NU54 | Tobiassen 2024, Obes Rev | Metaanálisis | Sustituir bebidas azucaradas baja el IMC. | N1 | Alto | no (PMID/DOI) |
| NU55 | Min 2021, J Acad Nutr Diet | Metaanálisis | Reemplazos: más efecto si son ≥60 % de la energía. | N1 | Alto | no (PMID/DOI) |

---

## Parte 2. Ejercicio

### 2.1 Ejercicio junto con GLP-1: lo que hay en ensayos

| Hallazgo | Fuente | Confianza |
|---|---|---|
| Tras perder 13 kg con dieta, a 1 año la combinación ejercicio + liraglutida mantuvo −9.5 kg vs placebo y bajó el doble de grasa que cada uno solo. | EJ01 | Ensayo, n=195 |
| Un año después de suspender todo: la combinación conservó 5.1 kg más que la liraglutida sola. Quien hizo ejercicio supervisado tuvo 3.7 veces más probabilidad de mantener ≥10 %. | EJ02 | Ensayo, seguimiento |
| Hueso: con la combinación, la densidad de cadera y columna no bajó frente a placebo. La liraglutida sola sí la bajó frente al ejercicio. | EJ03 | Ensayo (secundario) |
| Síndrome metabólico, grasa abdominal e inflamación bajaron más con la combinación. | EJ04 | Ensayo (secundario) |
| Artrosis de rodilla: semaglutida −13.7 % de peso y menos dolor que placebo. | EJ07 | Ensayo, n=407 |
| Tirzepatida después de un programa intensivo de estilo de vida: −18.4 % adicional. | EJ08 | Ensayo |
| La fuerza supervisada por más de 10 semanas puede sumar ~3 kg de masa magra y ~25 % de fuerza; se propone como acompañante de las incretinas. | EJ05 | Revisión |

**Importante:** casi toda la evidencia directa es con **liraglutida** y del mismo grupo danés. Faltan ensayos de ejercicio con semaglutida o tirzepatida.

### 2.2 Plan base recomendado (adulto con obesidad sin contraindicaciones)

| Componente | Cantidad | Fuente | Confianza |
|---|---|---|---|
| Aeróbico moderado (caminar rápido, bici, nadar) | 150–300 min/semana (o 75–150 vigoroso) | EJ13, EJ10, NU02 | Guía OMS / ACSM |
| Fuerza (grandes grupos musculares, progresiva) | 2–3 sesiones/semana | NU02, EJ12, EJ13 | Guía / consenso |
| Menos tiempo sentado | Cortar periodos largos; en diabetes, ~3 min de movimiento cada 30 min mejora la glucosa | EJ13, EJ28 | Guía |
| Pasos | Beneficio que se aplana hacia 5,000–8,000 pasos/día (más en menores de 60) | EJ25, EJ26 | Metaanálisis de cohortes (asociación) |
| Si falta tiempo | "Snacks de ejercicio" ≥3 veces al día | NU04 | Guía mexicana |
| Para mantener lo perdido | >250 min/semana se asocia a mejor mantenimiento | EJ11 | Posición ACSM 2009 (estudios observacionales) |
| Equilibrio y flexibilidad | Sobre todo en mayores o con neuropatía | EJ28 | Consenso |
| 24 horas | Combinar sueño, movimiento ligero y moderado, y menos pantalla | EJ14 | Guía canadiense |

**Progresión:** empezar desde lo que la persona hace hoy. La subida gradual la marca el tamizaje (2.5). El ejemplo de las notas de Carlo (+300 pasos al cumplir) es compatible, pero no está probado como regla. *Opinión.*

### 2.3 Qué logra cada tipo de ejercicio

| Tipo | Peso | Grasa visceral | Masa magra / fuerza | Corazón y metabolismo | Fuente |
|---|---|---|---|---|---|
| Aeróbico moderado | Poco solo (−2 a −3 kg) | Baja | No la conserva | Mejora condición, presión, insulina | EJ12, EJ15 |
| Fuerza | Casi nada en el peso | Baja (sobre todo en hombres) | **Conserva masa magra (~+0.8 kg) y sube la fuerza** | Mejora insulina | EJ15, EJ16, EJ22, EJ20 |
| Combinado | Igual que el aeróbico | Baja | Mejor función física en mayores | El mejor balance | EJ24, EJ23 |
| Intervalos de alta intensidad | ≈ moderado con el mismo gasto | Baja (de los mejores) | No | Más condición; ahorra tiempo | EJ21, EJ20, EJ10 |

- No hay un tipo único "mejor" para el peso. Se recomienda **combinar** (EJ10).
- El ejercicio casi no aumenta el apetito: un poco más de hambre en ayunas, sin cambio relevante en lo que se come (EJ17).
- Mejora la calidad de vida, la autoeficacia y la motivación autónoma. No bajó la depresión (EJ18).
- Baja presión, resistencia a la insulina y grasa del hígado (EJ19).
- En adultos mayores a dieta, el combinado fue el que más mejoró la función física (EJ24).

### 2.4 Por qué el ejercicio es central con GLP-1

1. Protege el músculo durante la pérdida rápida (EJ23, EJ15, EJ05).
2. Ayuda a mantener lo perdido cuando el fármaco se suspende (EJ02). Es la pieza que Lunes puede dejar instalada aunque el tratamiento cambie.
3. Protege el hueso (EJ03).
4. Suma beneficio cardiometabólico más allá del peso (EJ04, EJ19, EJ09).
5. La AHA 2026: el ejercicio solo rara vez da ≥5 % de pérdida, pero **potencia** al fármaco y a la dieta (EJ09).

### 2.5 Precauciones y contraindicaciones según comorbilidad

**Antes de empezar (EJ27, ACSM).** El tamizaje se basa en tres cosas: (1) la actividad actual, (2) síntomas o enfermedad cardiovascular, metabólica o renal conocida, y (3) la intensidad que se quiere hacer. Quien es inactivo y tiene diabetes, enfermedad cardiaca o renal necesita valoración médica antes de hacer más que caminar rápido (EJ27, EJ28). *Consenso.*

| Condición | Precaución | Contraindicado o a médico | Fuente |
|---|---|---|---|
| Diabetes con insulina o sulfonilureas | Llevar carbohidrato rápido; mayor riesgo de hipoglucemia | Ajustes de dosis solo con médico | EJ28 |
| Diabetes con solo GLP-1 / metformina / estilo de vida | Riesgo mínimo de hipoglucemia; sin ajuste específico para GLP-1 | — | EJ28 |
| Glucosa >250 mg/dL con cetonas | No empezar a ejercitarse | Sí | EJ28 |
| Glucosa >300 mg/dL sin cetonas | Precaución, hidratarse, solo si se siente bien | — | EJ28 |
| Retinopatía proliferativa inestable o grave | Evitar alta intensidad, pesas pesadas, aguantar la respiración, cargar por encima de la cabeza y posturas con la cabeza abajo | Contraindicado con retinopatía sin tratar o cirugía ocular reciente; ver oftalmólogo | EJ28 |
| Neuropatía periférica | Preferir bici, silla, natación; revisar pies a diario; calzado adecuado; evitar terreno irregular | No nadar con úlceras abiertas | EJ28, EJ33 |
| Neuropatía autonómica | Usar esfuerzo percibido en vez de frecuencia cardiaca; cuidar hidratación y temperatura | Valoración cardiaca previa | EJ28 |
| Enfermedad renal | Evitar subidas fuertes de presión (pesas pesadas, alta intensidad), no aguantar la respiración | — | EJ28 |
| Hipertensión | Ejercicio dinámico moderado (caminar, bici); evitar pesas pesadas y aguantar la respiración. El ejercicio baja la presión. | Seguir indicaciones del médico | EJ28, EJ29 |
| Cardiopatía | Prescripción individual | Siempre con cardiología (guía ESC 2020 de referencia) | EJ30 (no leída; sin resumen) |
| Artrosis de rodilla o cadera | El ejercicio está recomendado con fuerza y reduce el dolor; tai chi y equilibrio también ayudan | — | EJ31, EJ32 |
| Adultos mayores u obesidad sarcopénica | Prioridad a fuerza y equilibrio; proteína suficiente | Valorar la función (prensión) | EJ34, EJ24, NU34 |
| Calor | Hidratarse; evitar horas de más calor y sol directo | — | EJ28 |
| **Propio del GLP-1** | Hidratación extra (NU02); no ejercicio intenso justo después de comer si hay náusea (NU16); vómito o diarrea = no entrenar fuerte ese día. *Inferencia de consensos, no ensayo.* | Mareo o desmayo: a médico | NU02, NU16 |

**Para Lunes:** en la evaluación inicial hacen falta unas preguntas de tamizaje (diabetes y qué medicamentos, retinopatía, neuropatía, riñón, corazón, presión, articulaciones, edad) que **deciden qué plan de movimiento se ofrece** y cuándo se manda a médico. Esto se diseña con el médico.

### 2.6 Fichas de ejercicio

| ID | Estudio | Tipo | Qué aporta | Nivel | Peso | PDF |
|---|---|---|---|---|---|---|
| EJ01 | Lundgren 2021, N Engl J Med | Ensayo | Ejercicio + liraglutida para mantener: mejor combinación. | N2 | Alto | no (PMID/DOI) |
| EJ02 | Jensen 2024, EClinicalMedicine | Ensayo (seguimiento) | Un año sin tratamiento: el ejercicio protege. | N2 | Medio | sí |
| EJ03 | Jensen 2024, JAMA Netw Open | Ensayo (secundario) | Hueso protegido con ejercicio. | N2 | Medio | sí |
| EJ04 | Sandsdal 2023, Cardiovasc Diabetol | Ensayo (secundario) | Síndrome metabólico e inflamación. | N2 | Medio | sí |
| EJ05 | Locatelli 2024, Diabetes Care | Revisión | Fuerza como complemento de las incretinas. | N5 | Bajo | no (PMID/DOI) |
| EJ06 | Codella 2025, Front Clin Diabetes Healthc | Revisión | Integrar fármaco y estilo de vida. | N5 | Bajo | sí |
| EJ07 | Bliddal 2024, N Engl J Med (STEP 9) | Ensayo | Artrosis de rodilla: menos dolor. | N2 | Alto | no (PMID/DOI) |
| EJ08 | Wadden 2023, Nat Med (SURMOUNT-3) | Ensayo | Tirzepatida tras un programa intensivo. | N2 | Alto | sí |
| EJ09 | Swift 2026, Circulation (AHA) | Declaración científica | Papel de la actividad física con fármacos; consejería. | GB | Medio | no (PMID/DOI) |
| EJ10 | Jakicic 2024, Med Sci Sports Exerc (ACSM) | Consenso | Ningún tipo es superior; multimodal; adaptar a cada persona. | GB | Medio | no (PMID/DOI) |
| EJ11 | Donnelly 2009, Med Sci Sports Exerc (ACSM) | Posición | 150–250 min modesto; >250 para mantener. | GB | Medio | no (PMID/DOI) |
| EJ12 | Oppert 2021, Obes Rev (EASO) | Guía | Qué ejercicio para qué objetivo. | GA | Alto | sí |
| EJ13 | Bull 2020, Br J Sports Med (OMS) | Guía | 150–300 min + fuerza; menos sedentarismo. | GA | Alto | sí |
| EJ14 | Ross 2020, Appl Physiol Nutr Metab (Canadá) | Guía 24 h | Sueño + movimiento + sedentarismo. | GA | Alto | no (PMID/DOI) |
| EJ15 | Bellicha 2021, Obes Rev | Revisión de revisiones | El ejercicio baja peso, grasa y grasa visceral; la fuerza conserva masa magra. | N1 | Alto | sí |
| EJ16 | van Baak 2021, Obes Rev | Metaanálisis | Condición física y fuerza por tipo. | N1 | Alto | sí |
| EJ17 | Beaulieu 2021, Obes Rev | Metaanálisis | El ejercicio casi no cambia lo que se come. | N1 | Medio | sí |
| EJ18 | Carraça 2021, Obes Rev | Metaanálisis | Calidad de vida y motivación. | N1 | Medio | sí |
| EJ19 | Battista 2021, Obes Rev | Metaanálisis | Presión −3/−2 mmHg, insulina, grasa del hígado. | N1 | Alto | sí |
| EJ20 | Chen 2024, Obes Rev | Metaanálisis en red | Grasa visceral: vigoroso e intervalos al frente. | N1 | Alto | no (PMID/DOI) |
| EJ21 | Guo 2023, Int J Environ Res Public Health | Metaanálisis | Intervalos ≈ o > moderado; ahorra tiempo. | N1 | Alto | sí |
| EJ22 | Khalafi 2021, Obes Rev | Metaanálisis | La fuerza reduce la grasa visceral. | N1 | Alto | no (PMID/DOI) |
| EJ23 | Deller 2026, Diabetes Obes Metab | Metaanálisis en red | El ejercicio evita ~46 % de la pérdida de masa libre de grasa durante la dieta; el mixto es el mejor. | N1 | Alto | sí |
| EJ24 | Villareal 2017, N Engl J Med | Ensayo | Mayores a dieta: el combinado es el mejor para la función. | N2 | Alto | no (PMID/DOI) |
| EJ25 | Paluch 2022, Lancet Public Health | Metaanálisis de cohortes | Pasos y mortalidad. | N3 | Medio | sí |
| EJ26 | Ding 2025, Lancet Public Health | Metaanálisis dosis-respuesta | ~7,000 pasos: −47 % de mortalidad vs 2,000. | N3 | Medio | no (PMID/DOI) |
| EJ27 | Riebe 2015, Med Sci Sports Exerc (ACSM) | Consenso | Tamizaje antes de empezar a hacer ejercicio. | GB | Medio | no (PMID/DOI) |
| EJ28 | Kanaley 2022, Med Sci Sports Exerc (ACSM) | Consenso | Diabetes tipo 2: tipos, horario y precauciones por complicación. | GB | Medio | no (PMID/DOI) |
| EJ29 | Pescatello 2019, Med Sci Sports Exerc | Revisión sistemática | Actividad física para prevenir y tratar la hipertensión. | N1 | Alto | no (PMID/DOI) |
| EJ30 | Pelliccia 2021, Eur Heart J (ESC) | Guía | Ejercicio en cardiopatía. No leída (sin resumen). | GA | Alto | no (PMID/DOI) |
| EJ31 | Kolasinski 2020, Arthritis Care Res (Hoboken) (ACR) | Guía | Artrosis: ejercicio y pérdida de peso con recomendación fuerte. | GA | Alto | no (PMID/DOI) |
| EJ32 | Fransen 2015, Cochrane Database Syst Rev (Cochrane) | Revisión sistemática | El ejercicio reduce dolor en artrosis de rodilla. | N1 | Alto | no (PMID/DOI) |
| EJ33 | Mendes 2013, Postgrad Med J | Revisión | Prevenir lesiones en diabetes tipo 2. | N5 | Bajo | no (PMID/DOI) |
| EJ34 | Donini 2022, Obes Facts (ESPEN/EASO) | Consenso | Definición y diagnóstico de obesidad sarcopénica. | GB | Medio | no (PMID/DOI) |

---

## Parte 3. Conducta, terapia cognitivo-conductual y apego al tratamiento

### 3.1 Qué cambia con GLP-1 para el trabajo conductual

- La terapia conductual intensiva sigue sumando junto al fármaco. En STEP 3, semaglutida + terapia intensiva dio −16 % vs −5.7 % con placebo + terapia (CO01). Con liraglutida en atención primaria: −7.5 % vs −4.0 % (CO02). *Ensayo.* Ojo: en estos ensayos la terapia estaba en ambos brazos, así que **no miden cuánto aporta la terapia por sí misma** con el fármaco.
- Wadden (CO03) propone que, con estos fármacos, el trabajo conductual deje de centrarse en *provocar* la pérdida (llevar la cuenta de calorías) y pase a **calidad de la dieta, actividad, composición corporal y mantenimiento**. *Revisión, opinión experta.* Coincide con el pivote conductual de Lunes.
- En personas sin enfermedad psiquiátrica conocida, semaglutida no empeoró la depresión ni aumentó la ideación suicida (CO07). *Ensayo, análisis post hoc.*

### 3.2 Apego al tratamiento con GLP-1

| Dato | Fuente | Confianza |
|---|---|---|
| Abandono: 26 % a 3 meses, 31 % a 6, 36.5 % a 12 (obesidad y/o diabetes). Más costo de bolsillo, más abandono. | CO08 | Cohorte, EE. UU. |
| Sin diabetes, 64.8 % lo deja al año (46.5 % con diabetes). Perder más peso y tener más ingreso se asocian a menos abandono. | CO09 | Cohorte, 125 mil |
| Razones: costo o seguro 47.6 %, efectos secundarios 14.6 %, desabasto 11.8 %, cambio a compuesto 2.4 %, poca pérdida 1.7 %. | CO10 | Revisión de expedientes, 288 |
| Tras suspender, en vida real: 19.6 % reinicia y 35 % recibe otro tratamiento. El peso a 1 año varió mucho entre personas. | CO11 | Cohorte, 7,938 |
| En ensayos, al cambiar a placebo se recuperan 2/3 del peso en un año (STEP 1) o se gana +6.9 % (STEP 4) o +14 % (SURMOUNT-4). | CO05, CO04, CO06 | Ensayo |
| Lo que dicen los pacientes: menos "ruido de comida"; el fármaco "no basta solo"; aguantan muchos efectos y trámites; el costo y el estigma pesan. | CO14, CO15 | Cualitativo / encuesta |
| Programa remoto con fármaco + acompañamiento: la inactividad física bajó de 15–22 % a 5–7 % en 12 meses. | CO13 | Observacional, sin control |
| Intervenciones para mejorar el apego a medicamentos en general: efectos modestos e inconsistentes. | CO22 | Revisión Cochrane |
| Las que más funcionan son las **basadas en hábitos y conducta** (más que las que solo informan), las cara a cara y las dirigidas al paciente. | CO23 | Metaanálisis, 771 ensayos |
| La entrevista motivacional mejora el apego a medicamentos (RR 1.17). | CO27 | Metaanálisis, 17 ensayos (sobre todo VIH) |

**Para Lunes:** el apego depende de dinero, efectos secundarios y abasto, no solo de motivación. Lunes no puede bajar precios. Sí puede: (1) preparar para los efectos digestivos (Parte 1) y ser la primera línea para detectarlos, (2) poner expectativas realistas para que "no bajé suficiente" no termine en abandono, (3) planear con el médico cualquier pausa o cambio, y (4) dejar instalados hábitos de comida y movimiento que sirvan si el fármaco se suspende (EJ02). Todo con la regla de no hablar de dosis.

### 3.3 Terapia cognitivo-conductual (TCC) en obesidad

| Hallazgo | Fuente | Confianza |
|---|---|---|
| TCC para cambiar el estilo de vida en obesidad y diabetes tipo 2: efecto **mediano y significativo** en bajar y mantener peso; en HbA1c, no significativo. | CO16 | Metaanálisis, 9 ensayos |
| Una TCC diseñada para evitar el rebote no lo evitó a 3 años; casi todas recuperaron el peso. | CO17 | Ensayo, n=150 |
| Intervenciones para comer emocional: −1.1 % de peso y menos comer emocional; la TCC fue la más prometedora. | CO18 | Metaanálisis, 34 estudios |
| Trastorno por atracón: la TCC aumenta la abstinencia de atracones. | CO19 | Revisión sistemática |
| Obesidad + depresión: programa de peso + terapia de solución de problemas mejoró el IMC (−0.7) y la depresión a 12 meses. | CO20 | Ensayo, n=409 |
| Mindfulness: efecto moderado en peso y grande en conducta alimentaria. | CO21 | Metaanálisis |
| **TCC en usuarios de GLP-1** | No encontré ensayos. | s/d |

**Lectura:** la TCC ayuda a bajar de peso y a manejar el comer emocional y el atracón, pero **no garantiza mantenimiento** (CO17). Con GLP-1 no hay datos. Lunes da herramientas breves de TCC como psicoeducación. La terapia la da psicología con cédula (regla 3). El atracón y el comer emocional intenso son motivo para mandar a psicología.

### 3.4 Las herramientas del método Lunes, una por una

Numeración igual a `00-empieza-aqui/lo-determinante.md` §4.

| # | Herramienta | Evidencia que encontré | Confianza | ¿Hay datos con GLP-1? |
|---|---|---|---|---|
| 4.1 | **COM-B** | Marco para diagnosticar capacidad, oportunidad y motivación, y elegir el tipo de intervención (CO53) | Marco | No |
| 4.2 | **Automonitoreo con revisión** | Registrar se asocia de forma constante con perder peso (CO47). Pesarse solo no basta, pero dentro de un programa suma −1.7 kg; pesarse diario o semanal da igual; con alguien a quien rendir cuentas, mejor (CO48). Pesarse a diario no causó daño psicológico (CO49, CO50). App + coach: −2.2 kg (CO51). En mantenimiento, pesarse diario con un programa cara a cara redujo el rebote (CO52). | Ensayo + metaanálisis | No |
| 4.3 | **Planes si-entonces** | Mejor para **agregar** comida sana (d=0.51) que para quitar la poco sana (d=0.29) (CO45). Aumentan la actividad física si se refuerzan (CO46). | Metaanálisis | No |
| 4.4 | **Hábitos: 10 Top Tips (10TT)** | Folleto en atención primaria: −0.87 kg a 3 meses vs atención habitual; a 24 meses ambos grupos igual; costo ~£23 por persona (CO29). Su efecto pasó por la autorregulación y la automaticidad (CO30). Tan costo-efectivo como la atención habitual (CO31). App piloto (CO32). | Ensayo | No |
| 4.4 | **Hábitos: Do Something Different (DSD)** | En Australia, 10TT (−3.3 kg) y DSD (−2.9 kg) superaron a la lista de espera al terminar y siguieron bajando a 12 meses (CO33). A los participantes les gustó que el foco fuera la vida diaria y no "la dieta" (CO34). El artículo original de DSD (Fletcher) **no está en PubMed**. | Ensayo pequeño (n=75) + cualitativo | No |
| 4.4 | **Hábitos en general** | Programas de hábitos: −1.4 kg vs control y 2.4 veces más probabilidad de perder ≥5 % (CO35). Ligar la conducta a una rutina o a una hora funciona igual; mediana de 59 días para llegar a la automaticidad (CO39). Al principio cuesta y luego se vuelve fácil; fines de semana y vacaciones rompen la rutina (CO40). Los hábitos viejos no desaparecen y regresan con el contexto: hay que trabajar las señales (CO37, CO38). | Metaanálisis + ensayo + cualitativo | No |
| 4.5 | **Motivación autónoma** | Mediadores del control de peso a mediano y largo plazo: motivación autónoma, autoeficacia y habilidades de autorregulación (CO56). Las intervenciones basadas en autodeterminación mejoran la motivación y la conducta (CO57). Importa más el *tipo* de motivación que la cantidad (CO65, débil). | Revisión sistemática + metaanálisis | No |
| 4.6 | **Entrevista motivacional** | En peso: efecto pequeño e inconsistente (CO24, CO26). El metaanálisis más grande (Annals 2022) **no** encontró beneficio extra frente a programas de igual intensidad (CO25). Versión breve en consulta: efecto pequeño (g≈0.19 a corto plazo) (CO28). Para **apego a medicamentos**: sí ayuda (CO27). La guía mexicana sugiere usar sus elementos (NU04). La revisión de Bischof (CO66) reporta un OR 1.55 en conductas de salud, pero es narrativa: esa cifra viene de un metaanálisis que no se revisó aquí. | Metaanálisis | No |
| 4.7 | **ACT (aceptación y compromiso)** | 13.3 % vs 9.8 % de pérdida a 12 meses vs tratamiento estándar; lo explicó la motivación autónoma y la aceptación de antojos (CO41). Metaanálisis: mejora el IMC, la flexibilidad psicológica y el estigma internalizado (CO42). Por teléfono: igual que el estándar a 12 meses (CO43). Con cambios del entorno, ayudó a personas afroamericanas (CO44). | Ensayo + metaanálisis | No |
| 4.8 | **TCC breve** | Ver 3.3 (CO16–CO21). | Metaanálisis | No |
| 4.9 | **Expectativas realistas** | El 1.7 % que abandona por "poca pérdida" (CO10) y la relación entre perder más y abandonar menos (CO09) respaldan prepararlo. No encontré ensayos de esta técnica sola. | Asociación | Indirecto |
| 4.10 | **Teach-back** | Mejora el conocimiento y, en un estudio con diabetes tipo 2, el apego a medicamento y dieta (CO62). | Revisión sistemática (12 estudios) | No |
| 4.11 | **Plan de recaída** | Lo que predice mantener: conductas que bajan lo que se come, suben la actividad y vigilan el balance (CO58). En los registros de quienes mantienen: comida sana en casa, desayunar, más verdura, menos azúcar y grasa, y sobre todo **más actividad física** (CO59). Las técnicas de cambio de conducta ayudan a bajar, pero no se vio efecto en mantener (CO55). El modelo de Marlatt no está en PubMed. | Revisión sistemática | No |
| 4.12 | **Engagement por motivación intrínseca** | En 19 revisiones sistemáticas, el uso de apps se sostiene con autonomía (relevancia, flexibilidad), competencia (facilidad de uso, soporte) y relación (aval clínico, pares). El 74 % de las revisiones no define engagement (CO67). | Revisión de revisiones | No |
| — | **Técnicas que mejor funcionan** | Metas, automonitoreo, retroalimentación, tareas graduales y objetos en el entorno (p. ej. podómetro) (CO54, CO55). | Metaanálisis | No |
| — | **Lenguaje sin estigma** | Interiorizar el estigma por el peso se asocia a peor salud mental y física (CO60). Consenso internacional para acabar con el estigma (CO61). | Revisión sistemática + consenso | — |
| — | **Programas base** | Programa de prevención de diabetes (DPP): el estilo de vida bajó 58 % la incidencia de diabetes (CO63). Look AHEAD: −4.7 % a 8 años; las conductas clave distinguieron a quien mantuvo (CO64). | Ensayo | No |

### 3.5 Qué implica para el diseño (propuestas, pendientes de que Carlo decida)

1. **Mantener las herramientas con mejor respaldo** como columna del método: automonitoreo con revisión humana, planes si-entonces para *agregar* conductas, hábitos ligados a señales (estilo 10TT/DSD), ACT para antojos y emociones, y TCC breve para "ya la regué".
2. **Usar la entrevista motivacional como estilo de conversación, sobre todo para el apego**, sin venderla como lo que hace bajar de peso (CO25 vs CO27).
3. **Mover el foco**, como propone Wadden (CO03): con GLP-1, menos "contar" y más proteína, calidad, fuerza y el plan para después.
4. **Atender las causas reales de abandono**: efectos secundarios (Parte 1) y expectativas. Para el costo y el desabasto, solo informar y mandar con el médico.
5. **Medir lo que Lunes quiere demostrar**: no hay estudios de estas herramientas en usuarios de GLP-1. Lunes podría generar esos datos (apego a 6 y 12 meses, fuerza, proteína, automaticidad), con consentimiento y aval ético.

### 3.6 Fichas de conducta

| ID | Estudio | Tipo | Qué aporta | Nivel | Peso | PDF |
|---|---|---|---|---|---|---|
| CO01 | Wadden 2021, JAMA (STEP 3) | Ensayo | Semaglutida + terapia conductual intensiva: −16 % vs −5.7 %. | N2 | Alto | no (PMID/DOI) |
| CO02 | Wadden 2020, Obesity (Silver Spring) (SCALE IBT) | Ensayo | Liraglutida + terapia intensiva en atención primaria: −7.5 % vs −4.0 %. | N2 | Alto | sí |
| CO03 | Wadden 2023, Curr Obes Rep | Revisión | Con los fármacos nuevos, el estilo de vida pasa de provocar la pérdida a calidad y mantenimiento. | N5 | Bajo | sí |
| CO04 | Rubino 2021, JAMA (STEP 4) | Ensayo | Al cambiar a placebo: +6.9 % vs −7.9 % con semaglutida. | N2 | Alto | no (PMID/DOI) |
| CO05 | Wilding 2022, Diabetes Obes Metab (STEP 1 ext.) | Ensayo (extensión) | Se recuperan 2/3 del peso a 1 año de suspender. | N2 | Medio | sí |
| CO06 | Aronne 2024, JAMA (SURMOUNT-4) | Ensayo | Al suspender tirzepatida: +14 % vs −5.5 %. | N2 | Alto | no (PMID/DOI) |
| CO07 | Wadden 2024, JAMA Intern Med | Ensayo (post hoc) | Sin señal de depresión ni ideación suicida con semaglutida. | N2 | Medio | sí |
| CO08 | Do 2024, JAMA Netw Open | Cohorte | Abandono de 36.5 % a 12 meses; el costo de bolsillo lo aumenta. | N3 | Medio | sí |
| CO09 | Rodriguez 2025, JAMA Netw Open | Cohorte, 125 mil | 64.8 % de abandono al año sin diabetes; perder más peso protege. | N3 | Medio | sí |
| CO10 | Gasoyan 2025, Obesity (Silver Spring) | Revisión de expedientes | Razones de abandono: costo 47.6 %, efectos 14.6 %, desabasto 11.8 %. | N4 | Bajo | sí |
| CO11 | Gasoyan 2026, Diabetes Obes Metab | Cohorte, 7,938 | Qué pasa en el año después de suspender en vida real. | N3 | Medio | sí |
| CO12 | Moiz 2026, EClinicalMedicine | Revisión | Mantener el peso tras suspender: factores fisiológicos, conductuales y del entorno. | N5 | Bajo | sí |
| CO13 | Richards 2025, JMIR Form Res | Observacional | Programa remoto + fármaco: la inactividad baja a 5–7 %. | N4 | Bajo | sí |
| CO14 | de Vere Hunt 2026, JAMA Netw Open | Cualitativo, 30 | Experiencia de pacientes: menos ruido de comida; el fármaco no basta solo. | N4 | Bajo | sí |
| CO15 | Naveed 2025, Diabetes Obes Metab | Encuesta, 1,659 | Barreras y motivadores; costo y estigma frenan. | N4 | Bajo | no (PMID/DOI) |
| CO16 | Kurnik Mesarič 2023, Sci Rep | Metaanálisis, 9 ensayos | TCC: efecto mediano en bajar y mantener peso. | N1 | Alto | sí |
| CO17 | Cooper 2010, Behav Res Ther | Ensayo, 3 años | TCC contra el rebote: no lo evitó. | N2 | Medio | no (PMID/DOI) |
| CO18 | Smith 2023, Int J Environ Res Public Health | Metaanálisis | Comer emocional: efecto pequeño; la TCC, lo más prometedor. | N1 | Medio | sí |
| CO19 | Brownley 2016, Ann Intern Med | Revisión sistemática | Atracón: la TCC aumenta la abstinencia. | N1 | Alto | no (PMID/DOI) |
| CO20 | Ma 2019, JAMA (RAINBOW) | Ensayo, 409 | Programa de peso + solución de problemas: mejoran el IMC y la depresión. | N2 | Alto | no (PMID/DOI) |
| CO21 | Carrière 2018, Obes Rev | Metaanálisis | Mindfulness: efecto moderado en peso. | N3 | Medio | no (PMID/DOI) |
| CO22 | Nieuwlaat 2014, Cochrane Database Syst Rev (Cochrane) | Revisión sistemática | Mejorar el apego a medicamentos: efectos inconsistentes. | N1 | Alto | no (PMID/DOI) |
| CO23 | Conn 2017, Prev Med | Metaanálisis, 771 ensayos | Hábitos y conducta > información para el apego. | N1 | Alto | no (PMID/DOI) |
| CO24 | Armstrong 2011, Obes Rev | Metaanálisis | Entrevista motivacional en peso: efecto pequeño. | N1 | Medio | no (PMID/DOI) |
| CO25 | Michalopoulou 2022, Ann Intern Med | Metaanálisis | Entrevista motivacional: sin beneficio extra en programas de peso. | N1 | Alto | no (PMID/DOI) |
| CO26 | Patel 2019, Prev Med | Revisión sistemática | Entrevista motivacional a distancia: mejor que nada, no mejor que otra intervención activa. | N1 | Medio | no (PMID/DOI) |
| CO27 | Palacio 2016, J Gen Intern Med | Metaanálisis | Entrevista motivacional mejora el apego a medicamentos (RR 1.17). | N1 | Alto | no (PMID/DOI) |
| CO28 | Beck 2023, Br J Health Psychol | Metaanálisis, 58 estudios | Versión breve en consulta: efecto pequeño. | N1 | Medio | sí |
| CO29 | Beeken 2017, Int J Obes (Lond) (10TT) | Ensayo, 537 | Folleto de 10 consejos: −0.87 kg a 3 meses; barato. | N2 | Alto | sí |
| CO30 | Kliemann 2017, Int J Behav Nutr Phys Act (10TT) | Ensayo (mediación) | Autorregulación y automaticidad explican el efecto. | N2 | Medio | sí |
| CO31 | Patel 2018, BMJ Open (10TT) | Costo-efectividad | Tan costo-efectivo como la atención habitual. | N2 | Medio | sí |
| CO32 | Kliemann 2019, JMIR Mhealth Uhealth (app 10TT) | Piloto | App de Top Tips: −4.5 kg en el brazo solo app. | N2 | Bajo | sí |
| CO33 | Cleo 2019, Int J Obes (Lond) (10TT y DSD) | Ensayo, 75 | Ambos > lista de espera; siguen bajando a 12 meses. | N2 | Medio | no (PMID/DOI) |
| CO34 | Cleo 2018, BMJ Open | Cualitativo | Gusta enfocarse en hábitos diarios, no en la dieta. | N4 | Bajo | sí |
| CO35 | Cleo 2020, J Behav Med | Metaanálisis | Programas de hábitos: −1.4 kg vs control. | N1 | Alto | no (PMID/DOI) |
| CO36 | Cleo 2017, J Hum Nutr Diet | Revisión narrativa | Hábitos y mantenimiento; describe 10TT, DSD y Transforming Your Life. | N5 | Bajo | sí |
| CO37 | Gardner 2021, Appetite | Revisión | Los hábitos viejos persisten; seis técnicas para romperlos. | N5 | Bajo | no (PMID/DOI) |
| CO38 | Gardner 2015, Health Psychol Rev | Revisión | Definición de hábito (señal → impulso). | N5 | Bajo | sí |
| CO39 | Keller 2021, Br J Health Psychol | Ensayo | Señal de rutina = señal de hora; mediana de 59 días. | N2 | Medio | no (PMID/DOI) |
| CO40 | Lally 2011, Psychol Health Med | Cualitativo, 10 | Cómo se vive formar un hábito. | N4 | Bajo | no (PMID/DOI) |
| CO41 | Forman 2016, Obesity (Silver Spring) | Ensayo, 190 | ACT: 13.3 % vs 9.8 % a 12 meses. | N2 | Alto | no (PMID/DOI) |
| CO42 | Chew 2023, Eat Weight Disord | Metaanálisis | ACT mejora el IMC, la flexibilidad y el estigma. | N1 | Alto | sí |
| CO43 | Bricker 2021, Transl Behav Med | Ensayo piloto | ACT por teléfono = estándar a 12 meses. | N2 | Bajo | no (PMID/DOI) |
| CO44 | Butryn 2017, Obesity (Silver Spring) (ENACT) | Ensayo | Aceptación + entorno: ayuda en personas afroamericanas. | N2 | Medio | sí |
| CO45 | Adriaanse 2011, Appetite | Metaanálisis | Si-entonces: mejor para agregar que para quitar. | N1 | Alto | no (PMID/DOI) |
| CO46 | Silva 2018, PLoS One | Metaanálisis | Si-entonces aumenta la actividad física. | N1 | Alto | sí |
| CO47 | Burke 2011, J Am Diet Assoc | Revisión sistemática | Registrar se asocia con perder peso. | N3 | Medio | no (PMID/DOI) |
| CO48 | Madigan 2015, Int J Behav Nutr Phys Act | Metaanálisis | Pesarse funciona dentro de un programa y con alguien a quien rendir cuentas. | N1 | Alto | sí |
| CO49 | Benn 2016, Health Psychol Rev | Metaanálisis | Pesarse no se asocia a malestar emocional. | N3 | Medio | sí |
| CO50 | Steinberg 2014, Am J Prev Med | Ensayo | Pesarse a diario es seguro. | N2 | Medio | no (PMID/DOI) |
| CO51 | Chew 2023, J Med Internet Res | Metaanálisis | App + coach: −2.2 kg. | N1 | Alto | sí |
| CO52 | Wing 2006, N Engl J Med | Ensayo | Autorregulación y pesaje diario reducen el rebote. | N2 | Alto | no (PMID/DOI) |
| CO53 | Michie 2011, Implement Sci | Marco | COM-B y la rueda del cambio de conducta. | N5 | Bajo | sí |
| CO54 | Samdal 2017, Int J Behav Nutr Phys Act | Metaanálisis | Técnicas eficaces: metas, automonitoreo, retroalimentación. | N1 | Alto | sí |
| CO55 | Preuhs 2026, Obes Rev | Metaanálisis | Las técnicas de conducta ayudan a bajar; sin efecto en mantener. | N1 | Alto | sí |
| CO56 | Teixeira 2015, BMC Med | Revisión sistemática | Mediadores: motivación autónoma, autoeficacia, autorregulación. | N3 | Medio | sí |
| CO57 | Ntoumanis 2021, Health Psychol Rev | Metaanálisis | Intervenciones de autodeterminación funcionan. | N1 | Medio | no (PMID/DOI) |
| CO58 | Varkevisser 2019, Obes Rev | Revisión sistemática | Qué predice mantener el peso. | N3 | Medio | sí |
| CO59 | Paixão 2020, Obes Rev | Revisión de registros | Qué hacen quienes mantienen; la actividad física es lo más constante. | N3 | Medio | no (PMID/DOI) |
| CO60 | Pearl 2018, Obes Rev | Revisión sistemática | El estigma internalizado daña la salud. | N3 | Medio | no (PMID/DOI) |
| CO61 | Rubino 2020, Nat Med | Consenso | Terminar con el estigma de la obesidad. | GB | Medio | sí |
| CO62 | Ha Dinh 2016, JBI Database System Rev Implement Rep | Revisión sistemática | Teach-back mejora conocimiento y apego. | N3 | Medio | no (PMID/DOI) |
| CO63 | Knowler 2002, N Engl J Med (DPP) | Ensayo | El estilo de vida bajó 58 % la diabetes. | N2 | Alto | no (PMID/DOI) |
| CO64 | Look AHEAD Research Group 2014, Obesity (Silver Spring) (Look AHEAD) | Ensayo, 8 años | −4.7 % a 8 años; las conductas clave predicen mantener. | N2 | Alto | sí |
| CO65 | Teixeira 2012, Int J Behav Nutr Phys Act | Revisión narrativa | Tipo de motivación (autónoma vs controlada) y control de peso a largo plazo; base de "mi para qué". | N5 | Bajo | sí |
| CO66 | Bischof 2021, Dtsch Arztebl Int | Revisión narrativa | Entrevista motivacional en medicina; OR 1.55 en conductas de salud (cifra de un metaanálisis no revisado aquí). | N5 | Bajo | sí |
| CO67 | Baykoca 2026, JMIR Mhealth Uhealth | Revisión de revisiones | Engagement con apps: autonomía, competencia y relación; base de los criterios de diseño digital. | N3 | Medio | sí |
| RF01 | OMS 2023, World Health Organization | Documento técnico | Vocabulario estándar para describir componentes digitales del programa. | REF | — | sí |

---

## Parte 4. Medicina: el fármaco, sus efectos en el cuerpo y su seguridad

> **Para el equipo médico.** Esta parte incluye dosis estudiadas en ensayos porque Carlo las pidió como referencia clínica. **No se usan en contenido para pacientes** (regla 1 de `CLAUDE.md`): Lunes no indica, ajusta ni compara dosis. Para fechas de aprobación, presentaciones, esquemas de inicio y qué hacer si se olvida una dosis, la fuente es la **ficha técnica autorizada por COFEPRIS**. Está resumida en la sección 4.12, con las IPP mexicanas disponibles y los documentos de COFEPRIS.

### 4.1 Principios activos

| Principio activo | Qué es | Vía y frecuencia en los ensayos | Estado | Fuente |
|---|---|---|---|---|
| Liraglutida | Agonista del receptor de GLP-1 | Subcutánea, diaria (3.0 mg en obesidad) | Aprobado; menor efecto que los nuevos | CO02, NU28 |
| Semaglutida inyectable | Agonista del receptor de GLP-1 | Subcutánea, semanal (2.4 mg; 7.2 mg en STEP UP) | Aprobada (2.4 mg); 7.2 mg en estudio | ME13, ME20 |
| Semaglutida oral | Mismo péptido con un potenciador de absorción (SNAC) | Oral, diaria (50 mg en OASIS 1) | Depende del país (s/d México) | ME11, ME18 |
| Tirzepatida | Agonista doble GIP + GLP-1 | Subcutánea, semanal (5, 10 o 15 mg, con 20 semanas de escalamiento) | Aprobada | ME15 |
| Orforglipron | Molécula pequeña no peptídica, agonista de GLP-1 | Oral, diaria (6, 12 o 36 mg) | En estudio fase 3 | ME19 |
| Cagrilintida + semaglutida | Análogo de amilina + GLP-1 | Subcutánea, semanal | En estudio fase 3 | ME22 |
| Retatrutida | Agonista triple GIP + GLP-1 + glucagón | Subcutánea, semanal (4, 9 o 12 mg) | En estudio fase 3 | ME21 |

### 4.2 Mecanismo de acción: por qué funcionan

| Pieza | Qué hace | Fuente | Evidencia |
|---|---|---|---|
| GLP-1 natural | Hormona del intestino que se libera al comer. Dura minutos porque la degrada una enzima (DPP-4). | ME02, ME04 | N5 (mecanismo) |
| Fármaco | Versión modificada que resiste esa degradación y dura días. Por eso la semaglutida se pone una vez por semana. | ME09, ME03 | N3 / N5 |
| Páncreas | Más insulina y menos glucagón **solo cuando la glucosa está alta**. Por eso, solos, casi no causan hipoglucemia. | ME02, ME04, EJ28 | N5; GB |
| Cerebro | Actúa en zonas de hambre y saciedad, y baja la respuesta a comida muy apetecible (ínsula, amígdala) en resonancia. Es la causa principal de la pérdida de peso. | ME07, NU11, NU15 | N2 (mecanismo) |
| Estómago | Hace más lento el vaciamiento. El efecto se atenúa con el tiempo y explica buena parte de la náusea. | NU10, ME64 | N2; GB |
| GIP (tirzepatida) | Segunda incretina. Activarla junto con GLP-1 da más pérdida de peso. Aumentó la oxidación de grasa, pero no cambió la adaptación metabólica (el gasto sigue bajando al adelgazar). | ME05, ME08 | N5; N2 |
| Corazón, vasos, riñón | Hay receptores fuera del páncreas y el cerebro. Se describen efectos antiinflamatorios. En un ensayo, la PCR bajó solo con liraglutida + ejercicio (EJ04). | ME02, ME04, EJ04 | N5; N2 |
| Absorción oral | La semaglutida oral necesita SNAC para absorberse. Comida y agua alteran cuánto se absorbe: tomarla como indica la ficha técnica. | ME09, ME11 | N3; N5 |
| Interacciones | La tirzepatida bajó la absorción de anticonceptivos orales. La semaglutida oral cambió la exposición a levotiroxina. **Para Lunes:** si una paciente usa anticonceptivo oral, mandarla a confirmar con su médico. | ME10, ME12 | N5; N3 |

### 4.3 Qué cambia en el cuerpo durante el tratamiento

| Cambio | Qué se observa | Fuente | Evidencia |
|---|---|---|---|
| Apetito y "ruido de comida" | Menos hambre, menos antojos, se come 16–39 % menos | NU09–NU13, NU08 | N2 |
| Composición corporal | ~75 % de lo perdido es grasa y ~25 % masa magra | NU27, NU28 | N2; N1 |
| Gasto de energía | El gasto en reposo baja al perder peso. La tirzepatida no lo evitó. | ME08 | N2 (fase 1) |
| Hormonas del hambre tras adelgazar | Un año después de perder peso (con dieta, sin fármaco) siguen alteradas: más grelina y menos leptina y PYY | ME39 | N4 |
| Glucosa | En prediabetes, a 3 años: diabetes en 1.3 % con tirzepatida vs 13.3 % con placebo | ME16 | N2 |
| Hígado | Resolución de esteatohepatitis 62.9 % vs 34.3 % | ME33 | N2 |
| Reflujo y vesícula | Más reflujo (+4 por 1,000) y más cálculos biliares (+2 por 1,000) | ME41 | N1 |
| Pelo | Caída temporal (efluvio telógeno), sobre todo con pérdida rápida y en mujeres | ME55 | N4 |
| Hueso | En diabetes tipo 2 no aumentó fracturas. Con liraglutida sola bajó la densidad frente al ejercicio (EJ03). | ME54, EJ03 | N1 (medio); N2 |

### 4.4 "Reeducación celular": qué dice la evidencia

Busqué evidencia de que el tratamiento "reprograme" o "reeduque" las células de forma duradera. **No la encontré.** Lo que hay apunta al revés:

1. **El tejido graso guarda memoria de la obesidad.** En tejido humano persisten cambios en la expresión de genes después de bajar de peso. En ratones, cambios epigenéticos aceleran el rebote (ME40). *N5, ciencia básica. No estudió GLP-1.*
2. **Las hormonas del hambre siguen empujando a recuperar peso** un año después de adelgazar (ME39). *N4.*
3. **Al suspender el fármaco se recupera el peso** (ver 4.6). Si hubiera una reprogramación duradera, no se vería este patrón. *N1–N2.*
4. **Algo del beneficio dura poco tiempo**: 17 semanas después de suspender tirzepatida, la diabetes era menor que con placebo (2.4 % vs 13.7 %; ME16). *N2.*
5. **El efecto en el cerebro ocurre mientras hay fármaco** (ME07). *N2, mecanismo agudo.*

**Conclusión para el programa:** decir "reeducación celular" o "reprogramar el cerebro" no tiene respaldo. Coincide con lo que `lo-determinante.md` ya pide dejar fuera. El mensaje honesto: *la obesidad es crónica, el cuerpo defiende su peso, y lo que se construye durante el tratamiento (hábitos, fuerza, forma de comer) es lo que ayuda después.* Esto último sí tiene respaldo (EJ02, CO52, CO59). El nombre que usa la literatura es **defensa del peso corporal** (*defense of body weight*, *feedback control*). Ver 4.6b.

### 4.5 Tasas de efectividad

| Estudio | Fármaco | Pérdida media vs placebo | Proporción que pierde ≥5 % | Evidencia |
|---|---|---|---|---|
| STEP 1 (ME13), 68 semanas | Semaglutida 2.4 mg | −14.9 % vs −2.4 % | 86 % vs 32 % | N2 Alto |
| STEP 5 (ME14), 2 años | Semaglutida 2.4 mg | −15.2 % vs −2.6 % | — | N2 Alto |
| STEP UP (ME20), 72 semanas | Semaglutida 7.2 mg | −18.7 % (2.4 mg: −15.6 %) vs −3.9 % | — | N2 Alto |
| OASIS 1 (ME18), 68 semanas | Semaglutida oral 50 mg | −15.1 % vs −2.4 % | 85 % vs 26 % | N2 Alto |
| SURMOUNT-1 (ME15), 72 semanas | Tirzepatida 5/10/15 mg | −15.0 / −19.5 / −20.9 % vs −3.1 % | 85–91 % | N2 Alto |
| SURMOUNT-1 (ME16), 3 años | Tirzepatida | −12.3 / −18.7 / −19.7 % vs −1.3 % | — | N2 Alto |
| SURMOUNT-5 (ME17), comparación directa | Tirzepatida vs semaglutida | −20.2 % vs −13.7 % | Más metas alcanzadas con tirzepatida | N2 Alto (abierto) |
| Orforglipron (ME19), 72 semanas | Oral 36 mg | −11.2 % vs −2.1 % | — | N2 Alto (en estudio) |
| CagriSema (ME22), 68 semanas | Cagrilintida + semaglutida | −20.4 % vs −3.0 % | — | N2 Alto (en estudio) |
| Retatrutida (ME21) | 12 mg | −25.0 % vs −3.9 % | — | N2 Alto (en estudio) |
| Metaanálisis en red (ME23), a 1 año vs estilo de vida solo | Tirzepatida −14.9 %; semaglutida inyectable −9.8 %; oral −10.9 % | — | — | N1 Alto |
| Vida real (CO11) | Semaglutida o tirzepatida, hasta suspender | −8.4 % (en obesidad) | — | N3 |

- **En la práctica los resultados son menores que en ensayos** (NU01, CO11), sobre todo por abandono y dosis más bajas. *GB; N3.*
- **No todos responden igual.** Una pérdida ≤5 % a las 12 semanas puede llevar a replantear el tratamiento (NU02). Eso lo decide el médico. *GB.*
- Para pacientes: **nunca prometer kilos** (regla 1). Se puede decir que en estudios la mayoría pierde peso y que la respuesta varía.

### 4.6 Rebote al suspender

| Hallazgo | Fuente | Evidencia |
|---|---|---|
| Con semaglutida o tirzepatida se recuperan en promedio 9.7 kg tras suspender | ME36 | N1 Alto |
| La recuperación es significativa desde la semana 8 después de suspender | ME37 | N1 Alto |
| Proyección: la mitad de lo perdido regresa en ~7.5 meses y se llega al peso inicial en ~15 meses | ME38 | N1 Medio (datos reconstruidos) |
| Ensayos de retirada: +6.9 % (STEP 4) y +14 % (SURMOUNT-4) al pasar a placebo; 2/3 recuperados a 1 año (STEP 1) | CO04, CO06, CO05 | N2 |
| Vida real: el cambio a 1 año de suspender varía mucho entre personas; muchos reinician o cambian de tratamiento | CO11 | N3 |
| El ejercicio supervisado ayudó a conservar más peso un año después de terminar | EJ02 | N2 Medio |

**Por qué ocurre:** hormonas que empujan a recuperar peso (ME39), memoria del tejido graso (ME40, básica) y se va el efecto del fármaco sobre el apetito. **Para Lunes:** cualquier suspensión o pausa se planea con el médico. El programa prepara los hábitos para ese momento sin prometer que evitarán el rebote.


### 4.6b Mesetas durante el tratamiento: por qué el peso deja de bajar

**Evidencia disponible:** casi toda es de peso medio o bajo. Hay modelos matemáticos ajustados a datos de ensayos, análisis post hoc y estudios de un solo grupo. No hay un ensayo diseñado para explicar la meseta con GLP-1. Sirve para explicar el fenómeno, no para prometer nada.

| Hallazgo | Fuente | Evidencia |
|---|---|---|
| **Toda intervención termina en una meseta.** Con dieta suele llegar antes de los 12 meses; con semaglutida o tirzepatida, después de los 12 meses. | ME65 | N5 (modelo) |
| **El apetito empuja de regreso:** por cada kilo perdido se tiende a comer ~95–100 kcal/día más que al inicio. Es más de 3 veces lo que baja el gasto de energía. | ME66, ME65 | N2 Medio; N5 |
| **El fármaco debilita ese empuje ~40–70 %** (la dieta sola no). Por eso se baja durante más tiempo antes de la meseta. Es un modelo preliminar. | ME65 | N5 |
| El efecto de los fármacos para obesidad sobre lo que se come "decae" con el tiempo por ese mismo sistema de control, no necesariamente porque dejen de funcionar | ME67 | N5 (modelo, fármacos anteriores) |
| **Cuándo llega con tirzepatida:** mediana de 24–36 semanas; ~88–90 % llega a la meseta antes de la semana 72. Llega más tarde con IMC alto, dosis altas, menor edad y en mujeres. | ME68 | N2 Medio (post hoc) |
| **Después de la meseta, la mayoría se mantiene con el fármaco:** a 3 años, 70 % recuperó <5 % desde su peso más bajo | ME69 | N2 Medio (post hoc) |
| **El gasto de energía baja**, sobre todo porque el cuerpo es más chico. La adaptación "extra" (termogénesis adaptativa) es pequeña (~40–100 kcal/día), se reduce al estabilizarse el peso y no predijo el rebote | ME71–ME74, ME76 | N4; N3 |
| Una adaptación mayor se asocia con más hambre y tarda más en llegar a la meta | ME73, ME71 | N4 |
| En personas que mantienen el peso perdido por más de 1 año, el gasto sigue más bajo de lo esperado | ME75 | N4 (muy pequeño) |
| La tirzepatida no evitó la adaptación metabólica, pero aumentó la oxidación de grasa | ME08 | N2 Medio |
| En vida real, con semaglutida la masa muscular relativa y la fuerza mejoraron aunque bajó la masa magra absoluta | ME77, NU31 | N3 Bajo; N4 |
| **¿El cuerpo se "acostumbra" al fármaco (taquifilaxia)?** Hipótesis no demostrada; los ensayos no estaban diseñados para medirla | ME70 | N5 |
| Marcos teóricos: punto de ajuste, punto de equilibrio y control por retroalimentación. Faltan experimentos que decidan entre ellos. | ME78, ME79, ME80 | N5 |

**Qué nombre usar.** "Reeducación celular" no aparece en la literatura y sugiere un cambio que no está probado. "Defensa celular" tampoco es preciso: el mecanismo principal pasa por el cerebro (apetito) y por el gasto de energía. Los términos usados son *defensa del peso corporal*, *control por retroalimentación del apetito*, *adaptación metabólica* y *punto de equilibrio*. Para el programa se propone **"tu cuerpo defiende su peso"** y **"llegaste a un nuevo equilibrio"**. *Pendiente de que Carlo decida.*

**Para Lunes:**
1. **Avisar antes de que llegue** (herramienta 4.9, expectativas realistas): la meseta es esperada y no es un fracaso.
2. **El empuje del apetito sigue ahí** al estabilizarse el peso, y crece si se suspende el fármaco. Es el mismo mecanismo del rebote (4.6). Por eso conviene instalar hábitos, proteína y fuerza durante el tratamiento.
3. **Ante una meseta, cualquier decisión de dosis o de cambio de fármaco es del médico.** Lunes registra y deriva; no sugiere ajustes (regla 1).

### 4.7 Beneficios por aparato y sistema (y por qué)

| Aparato o sistema | Resultado | Fuente | Evidencia | Por qué (mecanismo propuesto) |
|---|---|---|---|---|
| Cardiovascular | −20 % de infarto, EVC y muerte cardiovascular en obesidad sin diabetes con enfermedad cardiovascular previa | ME27 | N2 Alto | Peso, presión, inflamación y efecto directo en vasos (ME02) |
| Cardiovascular (clase) | −14 % de eventos mayores, −14 % de hospitalización por insuficiencia cardiaca, −12 % de mortalidad total | ME34 | N1 Alto | Igual |
| Insuficiencia cardiaca con FE preservada | Menos síntomas y mejor caminata (semaglutida); −38 % de muerte cardiovascular o empeoramiento (tirzepatida) | ME29, ME30 | N2 Alto | Menos grasa alrededor del corazón, menos sobrecarga de volumen |
| Riñón | −24 % de eventos renales en diabetes con enfermedad renal; −22 % de desenlace renal en SELECT | ME31, ME28 | N2 Alto | Presión, glucosa, inflamación; efecto renal directo |
| Metabolismo | Previene diabetes (1.3 % vs 13.3 % a 3 años) | ME16 | N2 Alto | Insulina dependiente de glucosa + peso |
| Hígado | Resolución de esteatohepatitis y menos fibrosis | ME33 | N2 Alto | Menos grasa en el hígado |
| Respiratorio | Apnea del sueño: −20 eventos/hora más que placebo (ensayo 1) | ME32 | N2 Alto | Menos grasa en cuello y vía aérea |
| Articulaciones | Menos dolor en artrosis de rodilla | EJ07, ME21 | N2 Alto | Menos carga e inflamación |
| Cáncer | Metaanálisis de ensayos: sin aumento ni disminución clara de cáncer (certeza moderada). Cohorte: −17 % en 14 tipos de cáncer. | ME44, ME45 | N1 Alto; N3 | Peso e insulina (hipótesis) |
| Cerebro y salud mental | Asociación con menos consumo de sustancias, demencia y convulsiones en una gran cohorte; menos alcohol en ensayo pequeño | ME35, NU40 | N3; N2 Medio | Sistema de recompensa (hipótesis) |

Nota: los beneficios duros (eventos cardiovasculares, renales) se demostraron en **poblaciones específicas** (enfermedad cardiovascular, diabetes con enfermedad renal). No se pueden prometer a cualquier paciente.

### 4.8 Efectos adversos y complicaciones a largo plazo

| Efecto | Frecuencia o riesgo | Fuente | Evidencia | Lectura |
|---|---|---|---|---|
| Náusea, vómito, diarrea, estreñimiento | Los más comunes; leves a moderados, sobre todo al subir de dosis | ME13, ME17, ME64 | N2; GB | Esperables; se manejan (Parte 1 y 4.9) |
| Abandono por efectos digestivos | 4.5 % vs 0.8 % (STEP 1); 10 % vs 2 % (SELECT) | ME13, NU36 | N2 | Prevenible en parte con educación |
| Semaglutida vs tirzepatida, efectos digestivos | Parecidos en vida real | ME42 | N3 | — |
| Cálculos en la vesícula | +2 casos por 1,000 | ME41 | N1 Alto | Real, poco frecuente |
| Reflujo | +4 por 1,000 | ME41 | N1 Alto | — |
| Pancreatitis | RR 1.44 global; deja de ser significativo al estratificar | ME43, NU35 | N1 | Rara; foco rojo |
| Cáncer de páncreas | Sin asociación | ME43, ME44 | N1 | Tranquilizador |
| Cáncer de tiroides | Ensayos sin aumento (ME47, ME44). Un estudio francés de casos y controles sí lo asoció (ME46). | ME44, ME46, ME47 | N1 vs N3 | Incierto; la evidencia más alta no lo muestra |
| Neuropatía óptica isquémica (pérdida de visión súbita, NAION) | Metaanálisis de cohortes en diabetes: riesgo ~2.4 veces, con heterogeneidad muy alta. Cohorte de 37 millones: sin diferencia. Tasa 14.5 por 100 mil personas-año. | ME48, ME49 | N3 | Muy rara e incierta; foco rojo |
| Retinopatía diabética | Empeoramiento temprano cuando la glucosa baja rápido en quien ya tiene retinopatía | ME52, ME53 | N2 Medio; N3 | En diabéticos con retinopatía, vigilancia oftalmológica |
| Ideas suicidas y autolesión | Sin aumento en ensayos ni en cohortes | ME50, ME51, CO07 | N1; N3; N2 | Tranquilizador, pero se vigila la salud mental |
| Riñón | Lesión renal casi siempre por deshidratación (vómito o diarrea) | NU01, ME59, ME64 | GB; N5 | Hidratación; foco rojo |
| Hipoglucemia | Solo si se combina con insulina o sulfonilureas | EJ28, ME59 | GB; N5 | Foco rojo en diabéticos |
| Otros asociados en cohorte | Hipotensión, síncope, cálculos renales, nefritis intersticial | ME35 | N3 | Hipótesis; vigilar mareo |
| Caída de pelo | Más con dosis altas y pérdida rápida | ME55 | N4 | Suele ser temporal |
| Músculo y hueso | Ver 1.6 y 4.3 | — | — | Proteína + fuerza |
| Embarazo | Exposición temprana sin señal consistente de malformaciones; datos limitados | ME56, ME57 | N3 | Planear embarazo con el médico; no se usa durante el embarazo según fichas técnicas (no revisadas aquí) |
| Cirugía y sedación | Riesgo de aspiración por vaciamiento lento | NU37 | GB | Avisar siempre al equipo quirúrgico |
| Productos no regulados (compuestos, falsificados, en línea sin receta) | Más reportes de errores de preparación, contaminación e hipoglucemia; farmacias ilegales en línea con gran tráfico | ME60, ME61, ME62 | N4 | Foco rojo de seguridad; tema relevante en México |

**Seguridad a largo plazo:** los ensayos más largos llegan a ~3–4 años (SELECT, SURMOUNT-1 a 3 años). Más allá no hay datos aleatorizados (s/d).

### 4.9 Titulación y manejo de efectos digestivos (referencia para el médico)

Según el consenso multidisciplinario ME64 (GB) y las recomendaciones de expertos ME63 (N5):
- Subir la dosis de forma gradual. Si aparecen efectos, alargar el escalón 2–4 semanas o no subir hasta que cedan.
- Si los efectos aparecen al subir, regresar a la dosis anterior y volver a intentar. Se puede quedar en una dosis de mantenimiento menor si no se tolera la máxima.
- Suspender temporalmente si los síntomas son intensos. Si se cambia de un fármaco a otro, empezar por la dosis más baja del nuevo.
- Educar al paciente para reconocer pancreatitis y deshidratación. Vómito intenso con mareo o confusión requiere atención médica.

**Todo esto lo decide el médico.** Lunes solo refuerza la parte de comida (Parte 1) y reconoce cuándo derivar.

### 4.10 Datos de alarma: siempre a una persona (y a urgencias cuando se indica)

| Señal que la persona reporta | Posible causa | Acción de Lunes | Fuente |
|---|---|---|---|
| Dolor abdominal intenso y persistente, con o sin vómito, que puede irradiar a la espalda | Pancreatitis | **Urgencias** | ME43, ME59, ME64 |
| Dolor en la parte alta derecha del abdomen, fiebre, piel u ojos amarillos | Vesícula o vías biliares | Médico el mismo día; urgencias si hay fiebre o ictericia | ME41, NU35 |
| Vómito o diarrea que no ceden, no tolera líquidos, orina poca u oscura, mareo | Deshidratación y riesgo renal | Médico el mismo día; urgencias si hay confusión o desmayo | NU01, ME64 |
| Confusión, alteración de la vista o al caminar tras vómito o comer muy poco | Deficiencia de tiamina (Wernicke, raro) | **Urgencias** | NU26 |
| Pérdida de visión súbita, sin dolor, en un ojo | NAION u otra causa ocular | **Urgencias / oftalmología** | ME48, ME49 |
| En diabéticos: sudor, temblor, confusión (con insulina o sulfonilureas) | Hipoglucemia | Protocolo de hipoglucemia y médico | EJ28, ME59 |
| Hinchazón de cara o garganta, dificultad para respirar, ronchas extensas | Alergia o anafilaxia | **Urgencias** | ME59 |
| Tristeza intensa, ideas de hacerse daño | Salud mental (no se ha demostrado que lo cause el fármaco) | Ruta de crisis con psicología o urgencias | CO07, ME50 |
| Atracones, comer casi nada por miedo a engordar, vomitar a propósito | Conducta alimentaria alterada | Psicología y médico | NU01, NU14 |
| Bulto en el cuello, ronquera persistente, dificultad para tragar | Tiroides (asociación incierta) | Médico | ME46, ME47 |
| Embarazo o búsqueda de embarazo | Seguridad fetal con datos limitados | Médico antes de seguir | ME56, ME57 |
| Va a tener cirugía o sedación | Riesgo de aspiración | Avisar al equipo quirúrgico | NU37 |
| Compra el fármaco sin receta, en línea o "compuesto" | Producto de calidad incierta | Explicar el riesgo y mandar con el médico | ME60–ME62 |

Esta tabla es una **propuesta para validar con el médico**. Define la ruta de escalamiento que pide la regla 4 de `CLAUDE.md`.

### 4.11 Fichas de medicina

| ID | Estudio | Tipo | Qué aporta | Nivel | Peso | PDF |
|---|---|---|---|---|---|---|
| ME01 | Rubino 2025, Lancet Diabetes Endocrinol | Comisión Lancet | Obesidad clínica (con daño de órganos) vs preclínica; el IMC solo no basta para diagnosticar. | GB | Medio | no (PMID/DOI) |
| ME02 | Drucker 2018, Cell Metab | Revisión | Mecanismos del GLP-1 en islotes, apetito, inflamación y corazón. | N5 | Bajo | no (PMID/DOI) |
| ME03 | Drucker 2022, Mol Metab | Revisión | La fisiología del GLP-1 explica su uso en obesidad; base de seguridad amplia. | N5 | Bajo | sí |
| ME04 | Müller 2019, Mol Metab | Revisión | Panorama del GLP-1: efectos fuera del páncreas, recompensa. | N5 | Bajo | sí |
| ME05 | Müller 2025, Mol Metab | Revisión | Biología del GIP y la paradoja agonismo/antagonismo. | N5 | Bajo | sí |
| ME06 | Drucker 2025, Nat Rev Drug Discov | Revisión | Fármacos actuales y emergentes; impacto en músculo y hueso. | N5 | Bajo | no (PMID/DOI) |
| ME07 | van Bloemendaal 2014, Diabetes | Ensayo de mecanismo | GLP-1 baja la respuesta cerebral a la comida (ínsula, amígdala). | N2 | Medio | no (PMID/DOI) |
| ME08 | Ravussin 2025, Cell Metab | Ensayo fase 1 | Tirzepatida: más oxidación de grasa; no cambia la adaptación metabólica. | N2 | Medio | no (PMID/DOI) |
| ME09 | Yang 2024, Drug Des Devel Ther | Revisión sistemática | Farmacocinética de semaglutida: vida media larga; pocos ajustes. | N3 | Medio | sí |
| ME10 | Min 2025, Drug Des Devel Ther | Revisión | Interacciones: anticonceptivos orales con tirzepatida, levotiroxina con semaglutida oral. | N5 | Bajo | sí |
| ME11 | Aroda 2022, Rev Endocr Metab Disord | Revisión | Cómo se absorbe la semaglutida oral (SNAC). | N5 | Bajo | sí |
| ME12 | Skelley 2024, J Am Pharm Assoc (2003) | Revisión sistemática | Tirzepatida reduce la absorción de anticonceptivos orales. | N3 | Medio | no (PMID/DOI) |
| ME13 | Wilding 2021, N Engl J Med | Ensayo fase 3 | STEP 1: −14.9 % a 68 semanas. | N2 | Alto | no (PMID/DOI) |
| ME14 | Garvey 2022, Nat Med | Ensayo | STEP 5: −15.2 % a 2 años. | N2 | Alto | sí |
| ME15 | Jastreboff 2022, N Engl J Med | Ensayo fase 3 | SURMOUNT-1: hasta −20.9 %. | N2 | Alto | no (PMID/DOI) |
| ME16 | Jastreboff 2025, N Engl J Med | Ensayo fase 3 | Tirzepatida a 3 años en prediabetes: diabetes 1.3 % vs 13.3 % (HR 0.07). | N2 | Alto | no (PMID/DOI) |
| ME17 | Aronne 2025, N Engl J Med | Ensayo fase 3 | SURMOUNT-5: tirzepatida > semaglutida. | N2 | Alto | no (PMID/DOI) |
| ME18 | Knop 2023, Lancet | Ensayo fase 3 | OASIS 1: semaglutida oral −15.1 %. | N2 | Alto | no (PMID/DOI) |
| ME19 | Wharton 2025, N Engl J Med | Ensayo fase 3 | Orforglipron oral: −11.2 %. | N2 | Alto | no (PMID/DOI) |
| ME20 | Wharton 2025, Lancet Diabetes Endocrinol | Ensayo fase 3b | Semaglutida 7.2 mg: −18.7 %. | N2 | Alto | no (PMID/DOI) |
| ME21 | Jastreboff 2026, N Engl J Med | Ensayo fase 3 | Retatrutida: hasta −25 %. | N2 | Alto | no (PMID/DOI) |
| ME22 | Garvey 2025, N Engl J Med | Ensayo fase 3 | CagriSema: −20.4 %. | N2 | Alto | no (PMID/DOI) |
| ME23 | Nong 2026, BMJ | Metaanálisis en red | 19 fármacos comparados con certeza GRADE. | N1 | Alto | no (PMID/DOI) |
| ME24 | McGowan 2025, Nat Med | Metaanálisis | Base de la guía EASO de fármacos. | N1 | Alto | sí |
| ME25 | McGowan 2026, Obes Facts | Marco de guía | Guía EASO de tratamiento farmacológico (GRADE), individualizada. | GA | Alto | sí |
| ME26 | Tan 2022, J ASEAN Fed Endocr Soc | Metaanálisis | Semaglutida sin diabetes: −11.9 %; más abandono por efectos. | N1 | Alto | sí |
| ME27 | Lincoff 2023, N Engl J Med | Ensayo | SELECT: −20 % de eventos cardiovasculares. | N2 | Alto | no (PMID/DOI) |
| ME28 | Colhoun 2024, Nat Med | Ensayo | SELECT: −22 % de desenlace renal. | N2 | Alto | sí |
| ME29 | Kosiborod 2024, N Engl J Med | Ensayo | Insuficiencia cardiaca con FE preservada y diabetes: mejores síntomas. | N2 | Alto | no (PMID/DOI) |
| ME30 | Packer 2025, N Engl J Med | Ensayo | SUMMIT: tirzepatida reduce muerte cardiovascular o empeoramiento de insuficiencia cardiaca. | N2 | Alto | no (PMID/DOI) |
| ME31 | Perkovic 2024, N Engl J Med | Ensayo | FLOW: −24 % de eventos renales. | N2 | Alto | no (PMID/DOI) |
| ME32 | Malhotra 2024, N Engl J Med | Ensayo | Apnea del sueño mejora con tirzepatida. | N2 | Alto | no (PMID/DOI) |
| ME33 | Sanyal 2025, N Engl J Med | Ensayo | ESSENCE: resuelve esteatohepatitis. | N2 | Alto | no (PMID/DOI) |
| ME34 | Lee 2025, Diabetes Care | Metaanálisis | Clase GLP-1: menos eventos cardiovasculares y renales, y menor mortalidad. | N1 | Alto | no (PMID/DOI) |
| ME35 | Xie 2025, Nat Med | Cohorte | Mapa de 175 desenlaces: beneficios y riesgos asociados. | N3 | Medio | no (PMID/DOI) |
| ME36 | Berg 2025, Obes Rev | Metaanálisis | Rebote tras suspender: 9.7 kg con semaglutida o tirzepatida. | N1 | Alto | no (PMID/DOI) |
| ME37 | Wu 2025, BMC Med | Metaanálisis | Rebote desde la semana 8. | N1 | Alto | sí |
| ME38 | Kow 2026, Endocrinol Diabetes Metab | Metaanálisis bayesiano | Mitad del peso de vuelta en ~7.5 meses. | N1 | Medio | sí |
| ME39 | Sumithran 2011, N Engl J Med | Estudio de un grupo | Las hormonas del hambre siguen alteradas a 1 año de adelgazar. | N4 | Bajo | no (PMID/DOI) |
| ME40 | Hinte 2024, Nature | Ciencia básica | Memoria epigenética del tejido graso. | N5 | Bajo | sí |
| ME41 | Chiang 2025, Gastroenterology | Metaanálisis | Vesícula y reflujo: riesgo pequeño y real. | N1 | Alto | no (PMID/DOI) |
| ME42 | Crisafulli 2026, Ann Intern Med | Cohorte | Efectos digestivos parecidos entre fármacos. | N3 | Medio | no (PMID/DOI) |
| ME43 | Wen 2025, Endocrinol Diabetes Metab | Metaanálisis | Pancreatitis y cáncer de páncreas. | N1 | Alto | sí |
| ME44 | Ko 2026, Ann Intern Med | Metaanálisis | Cáncer: sin efecto claro (certeza moderada). | N1 | Alto | no (PMID/DOI) |
| ME45 | Dai 2025, JAMA Oncol | Cohorte | Menos cáncer en 14 tipos estudiados (asociación). | N3 | Medio | no (PMID/DOI) |
| ME46 | Bezin 2023, Diabetes Care | Casos y controles | Asociación con cáncer de tiroides en Francia. | N3 | Medio | no (PMID/DOI) |
| ME47 | Hu 2022, Front Endocrinol (Lausanne) | Metaanálisis | Ensayos: sin aumento de cáncer de tiroides. | N1 | Alto | sí |
| ME48 | Lampsas 2026, Graefes Arch Clin Exp Ophthalmol | Metaanálisis de cohortes | NAION en diabetes: señal incierta. | N3 | Medio | no (PMID/DOI) |
| ME49 | Cai 2025, JAMA Ophthalmol | Cohorte | NAION: sin diferencia frente a otros fármacos. | N3 | Medio | sí |
| ME50 | Ebrahimi 2025, JAMA Psychiatry | Metaanálisis | Suicidio y autolesión: sin aumento. | N1 | Alto | no (PMID/DOI) |
| ME51 | Ueda 2024, JAMA Intern Med | Cohorte | Muerte por suicidio: sin aumento. | N3 | Medio | sí |
| ME52 | Vilsbøll 2018, Diabetes Obes Metab | Análisis post hoc | Retinopatía: empeoramiento temprano ligado a la baja rápida de glucosa. | N2 | Medio | sí |
| ME53 | Buckley 2025, Diabetologia | Cohorte | Tirzepatida y retinopatía proliferativa nueva. | N3 | Medio | sí |
| ME54 | Tan 2025, Acta Diabetol | Metaanálisis | Hueso en diabetes: sin aumento de fracturas. | N1 | Medio | no (PMID/DOI) |
| ME55 | Gupta 2026, Sci Prog | Revisión sistemática | Caída de pelo. | N4 | Bajo | sí |
| ME56 | Cesta 2024, JAMA Intern Med | Cohorte | Embarazo temprano: sin señal clara de malformaciones. | N3 | Medio | sí |
| ME57 | Ozbek 2026, Diabetes Obes Metab | Revisión sistemática | Embarazo y lactancia: datos limitados. | N3 | Medio | no (PMID/DOI) |
| ME58 | Kunutsor 2026, Drugs | Revisión | Seguridad general y monitoreo. | N5 | Bajo | no (PMID/DOI) |
| ME59 | Long 2024, Am J Emerg Med | Revisión | Lo que urgencias necesita saber; productos no regulados. | N5 | Bajo | no (PMID/DOI) |
| ME60 | McCall 2026, Expert Opin Drug Saf | Farmacovigilancia | Productos compuestos: más errores y contaminación. | N4 | Bajo | no (PMID/DOI) |
| ME61 | Ashraf 2024, J Med Internet Res | Compras de prueba | Semaglutida vendida sin receta en línea. | N4 | Bajo | sí |
| ME62 | Zinzi 2026, Front Pharmacol | Farmacovigilancia | Semaglutida falsificada. | N4 | Bajo | sí |
| ME63 | Wharton 2022, Postgrad Med | Recomendaciones de expertos | Manejo de efectos digestivos en obesidad. | N5 | Bajo | no (PMID/DOI) |
| ME64 | Gorgojo-Martínez 2022, J Clin Med | Consenso | Escalamiento de dosis y manejo de efectos digestivos. | GB | Medio | sí |
| ME65 | Hall 2024, Obesity (Silver Spring) | Modelo matemático | Fisiología de la meseta: el GLP-1 debilita ~40–70 % el empuje del apetito. | N5 | Bajo | no (PMID/DOI) |
| ME66 | Polidori 2016, Obesity (Silver Spring) | Ensayo + modelo | El apetito sube ~100 kcal/día por kilo perdido; pesa más que la baja del gasto. | N2 | Medio | no (PMID/DOI) |
| ME67 | Hall 2017, Obesity (Silver Spring) | Modelo matemático | El efecto de los fármacos sobre la ingesta parece decaer por la retroalimentación del cuerpo. | N5 | Bajo | sí |
| ME68 | Horn 2025, Clin Obes | Análisis post hoc | Tiempo a la meseta con tirzepatida: 24–36 semanas en mediana. | N2 | Medio | sí |
| ME69 | Aronne 2026, Obes Pillars | Análisis post hoc | Tras la meseta, 70 % recupera <5 % a 3 años con el fármaco. | N2 | Medio | sí |
| ME70 | Roslin 2026, J Clin Med | Revisión | Techo terapéutico y posible adaptación del receptor: hipótesis. | N5 | Bajo | sí |
| ME71 | Martins 2022, Obesity (Silver Spring) | Un solo grupo | La adaptación metabólica retrasa llegar a la meta. | N4 | Bajo | no (PMID/DOI) |
| ME72 | Martins 2020, Am J Clin Nutr | Un solo grupo | La adaptación metabólica es mínima y no predice el rebote a 2 años. | N4 | Bajo | sí |
| ME73 | Martins 2023, Am J Clin Nutr | Un solo grupo | Más adaptación se asocia con más hambre. | N4 | Bajo | no (PMID/DOI) |
| ME74 | Martins 2020, Am J Clin Nutr | Un solo grupo | La adaptación baja a la mitad al estabilizarse el peso. | N4 | Bajo | sí |
| ME75 | Rosenbaum 2008, Am J Clin Nutr | Estudio pequeño | El gasto sigue bajo en quien mantiene el peso perdido. | N4 | Bajo | no (PMID/DOI) |
| ME76 | Nunes 2022, Br J Nutr | Revisión sistemática | La termogénesis adaptativa es pequeña o nula en los estudios mejor diseñados. | N3 | Medio | no (PMID/DOI) |
| ME77 | Filippi-Arriaga 2026, Obes Facts | Cohorte retrospectiva | Semaglutida: mejora la calidad muscular relativa aunque baje la masa magra. | N3 | Bajo | sí |
| ME78 | Speakman 2023, Philos Trans R Soc Lond B Biol Sci | Revisión | Modelos de regulación del peso: punto de ajuste, equilibrio, retroalimentación. | N5 | Bajo | no (PMID/DOI) |
| ME79 | Garvey 2022, Endocr Pract | Revisión | Punto de ajuste y obesidad como enfermedad crónica. | N5 | Bajo | no (PMID/DOI) |
| ME80 | van Baak 2023, Nat Rev Endocrinol | Revisión | Mecanismos fisiológicos del rebote. | N5 | Bajo | no (PMID/DOI) |

### 4.12 México: qué está aprobado, presentaciones y cómo se aplica (COFEPRIS e IPP)

> **Para el médico y el equipo.** Aquí la autoridad es la **ficha autorizada en México** (IPP, información para prescribir), no la pirámide de evidencia: la forma correcta de aplicar un medicamento la fija su registro. Por eso estos documentos tienen nivel `REG`. Lunes **no** da dosis, ajustes, conversiones ni "clics" (regla 1). A la persona solo le llega lo de la tabla 4.12.6, después de revisión médica.

**De dónde salió.** Las listas oficiales de registros otorgados por COFEPRIS (RG05–RG10), sus alertas (RG01–RG04) y la parte pública de las IPP mexicanas que reproduce PLM (RG11–RG15). Las IPP de Lilly (Mounjaro, Foundayz) y de Wegovy tabletas no son públicas en México. Para esos productos se usaron la ficha europea (RG16), las etiquetas de EE. UU. (RG17, RG18) y la información médica de Lilly (RG19), con la advertencia de que pueden diferir de la mexicana.

#### 4.12.1 Qué está aprobado en México (al 20-nov-2026)

| Producto | Principio activo | Forma | Registro COFEPRIS | Indicación autorizada en México | Fuente |
|---|---|---|---|---|---|
| Victoza | Liraglutida | Pluma, diaria | 225M2009 SSA IV | Diabetes tipo 2 (adultos y desde 10 años) | RG14 |
| Saxenda | Liraglutida 3.0 mg | Pluma, diaria | 333M2015 SSA IV | Control de peso: adultos con IMC ≥30, o ≥27 con comorbilidad; adolescentes ≥12 años | RG05, RG13 |
| Trulicity | Dulaglutida | Pluma, semanal | 173M2015 SSA IV | Diabetes tipo 2 (IPP no revisada: s/d) | RG05 |
| Ozempic | Semaglutida | Pluma, semanal | 096M2019 SSA IV | **Solo diabetes tipo 2** (y riesgo cardiovascular en DM2). COFEPRIS aclara que **bajar de peso no es indicación autorizada** | RG06, RG12, RG04 |
| Rybelsus | Semaglutida oral | Tableta, diaria | 135M2021 SSA IV | Diabetes tipo 2 | RG07, RG15 |
| Wegovy inyectable | Semaglutida 2.4 mg | Pluma, semanal | 006M2023 SSA IV | Control de peso: adultos con IMC ≥30, o ≥27 con comorbilidad; adolescentes ≥12 años con más de 60 kg | RG08, RG11 |
| Mounjaro | Tirzepatida | Pluma, semanal | 313M2024 SSA IV | IPP mexicana no pública. La prensa reporta diabetes tipo 2 y obesidad, sin verificar (s/d) | RG09 |
| Foundayz | Orforglipron | Tableta, diaria | 264M2026 SSA IV (vigencia al 20-jul-2031) | IPP mexicana no pública. La prensa reporta obesidad, sobrepeso con comorbilidad y DM2 (s/d) | RG10 |
| Wegovy tabletas | Semaglutida oral 25 mg | Tableta, diaria | 283M2026 SSA IV (vigencia al 03-ago-2031) | Según el fabricante: obesidad o sobrepeso con comorbilidad, y reducción de eventos cardiovasculares | RG10, RG20 |

Notas:
- La fecha de la lista es la vigencia original (5 años). Las prórrogas no aparecen en estas listas, así que la vigencia actual de los registros más viejos es s/d. Que se vendan hoy sugiere que se renovaron.
- **Combinaciones con insulina** registradas: Xultophy (degludec + liraglutida, 043M2018) y Soliqua (glargina + lixisenatida, 103M2018). Son para diabetes tipo 2, no para peso. **Ya no vigentes**: Bydureon (cancelado en 2025) y Lyxumia (revocado en 2021).
- **Genéricos**: en las listas de 2026 (archivo consultado el 20-nov-2026) no aparece ningún registro otorgado de semaglutida o tirzepatida que no sea de Novo Nordisk o Lilly.
- **Semaglutida 7.2 mg**: la prensa reporta que se aprobó en México, pero la IPP pública de Wegovy (RG11) dice que no se recomiendan dosis semanales mayores de 2.4 mg. Es s/d hasta ver la IPP vigente. En EE. UU. existe (RG17).
- **No aprobados**: productos "compuestos", viales de tirzepatida vendidos en internet, "péptidos de investigación", gotas o parches. COFEPRIS alertó por tres marcas de tirzepatida sin registro. En una se encontró semaglutida en lugar de tirzepatida, además de crecimiento bacteriano (RG01). En Ozempic falsificado, COFEPRIS encontró plumas reetiquetadas, sin principio activo y con textos en otro idioma (RG02–RG04).

#### 4.12.2 Presentaciones en México: cómo viene cada una

**Diferencia clave con EE. UU.:** en México los inyectables semanales vienen en **plumas multidosis**: una pluma alcanza para varias semanas. En EE. UU. Wegovy se vende sobre todo en plumas de una sola dosis (RG17). Por eso aquí aparecen dudas sobre clics, "dosis que sobran" y la "dosis dorada" (4.12.5).

| Producto | Presentación en México | Cuántas aplicaciones trae | Después de abrir | Fuente |
|---|---|---|---|---|
| Wegovy | Pluma FlexTouch en 5 concentraciones: 1 mg/1.5 mL, 2 mg/1.5 mL, 4 mg/3 mL, 6.8 mg/3 mL y 9.6 mg/3 mL. Trae 4 agujas | **4 dosis** por pluma (una por semana); cada concentración corresponde a un escalón | 6 semanas, por debajo de 30 °C o en refrigerador | RG11 |
| Ozempic | Pluma de 1.5 mL (0.25 o 0.5 mg por dosis) y pluma de 3 mL (1 mg por dosis) | Varias semanas por pluma | 6 semanas, a no más de 30 °C o en refrigerador | RG12 |
| Saxenda | Pluma de 3 mL (18 mg). Cajas de 1, 3 o 5. Agujas no incluidas | Dosis diaria que se marca en la pluma según el escalón | 1 mes | RG13 |
| Victoza | Pluma de 3 mL. Cajas de 1, 2, 3 o 10 | 30 dosis de 0.6 mg, 15 de 1.2 mg o 10 de 1.8 mg | 1 mes | RG14 |
| Rybelsus | Tabletas de 3, 7 y 14 mg. Cajas de 10, 30, 60 o 90 | Una al día. No se recomienda tomar dos de 7 mg para hacer 14 mg | Blíster original, a no más de 30 °C | RG15 |
| Mounjaro | KwikPen multidosis (según EMA y Lilly; la presentación mexicana es s/d) | **4 dosis fijas** de 0.6 mL; trae líquido extra para purgar | 30 días (Lilly Canadá) | RG16, RG19 |
| Foundayz / Wegovy tabletas | Concentraciones mexicanas s/d | Una al día | s/d | RG18, RG17 |

#### 4.12.3 Qué hacer si se olvida una dosis (según la ficha)

| Producto | Regla de la ficha | Fuente |
|---|---|---|
| Wegovy inyectable (México) | Aplicarla lo antes posible **dentro de los 5 días** siguientes. Si pasaron más de 5 días, saltarla y aplicar la siguiente en su día. Si se olvidan más dosis, valorar reiniciar en la dosis inicial | RG11 |
| Ozempic (México) | Igual: dentro de los 5 días; si pasaron más, saltarla | RG12 |
| Saxenda (México) | Si no han pasado 12 horas de la hora habitual, aplicarla. Si faltan menos de 12 horas para la siguiente, no aplicarla. Nunca doble dosis | RG13 |
| Victoza (México) | Dentro de 12 horas; si pasaron más, aplicar al día siguiente como estaba previsto. Nunca doble dosis | RG14 |
| Rybelsus (México) | Saltar la dosis olvidada y tomar la siguiente al día siguiente | RG15 |
| Mounjaro | Dentro de los **4 días** (96 horas); si pasaron más, saltarla. Se puede cambiar el día de la semana si quedan al menos 3 días entre dosis (EMA y Lilly; la IPP mexicana es s/d) | RG16, RG19 |
| Wegovy tabletas | Saltarla y tomar la siguiente al día siguiente (etiqueta de EE. UU.) | RG17 |
| Foundayz | Tomarla lo antes posible, sin duplicar la siguiente. Si se olvidan 7 o más seguidas, reiniciar el escalamiento (etiqueta de EE. UU.) | RG18 |

**Ojo:** la etiqueta de EE. UU. de Wegovy inyectable usa otra regla (aplicar solo si faltan más de 2 días para la siguiente; reiniciar si se olvidan 2 o más seguidas) (RG17). Es distinta de la mexicana. **Para México se usa la IPP mexicana.** Muchos videos y artículos en internet traen la regla de EE. UU.

**Peso de la evidencia:** estas reglas vienen de la ficha (REG). No encontré ensayos que comparen reglas de dosis olvidada. Salen de la farmacocinética: la semaglutida tiene una vida media de alrededor de una semana (RG11).

#### 4.12.4 "Cómo ajustar para aplicar la dosis indicada"

**Lo que dice la ficha.** La dosis la decide el médico según la tabla de escalamiento. En las plumas semanales de México, **cada pluma corresponde a un escalón**: Wegovy usa una concentración distinta para cada dosis (RG11) y Mounjaro tiene dosis fijas (RG16). El paso correcto es elegir la presentación que indicó el médico. Con pluma nueva se revisa el flujo o se purga según el instructivo. Después se gira el selector hasta el símbolo de dosis (en Mounjaro, hasta que aparece "1": RG19). "Ajustar" la dosis es **cambiar de presentación por indicación médica**, no modificar la pluma.

**Lo que se hace fuera de la ficha (off-label).** Hay tres prácticas:
- "Contar clics" del selector para aplicar una fracción de la dosis.
- "Microdosis": menos que la dosis inicial.
- Dividir la dosis semanal en varias aplicaciones.

Ningún fabricante, autoridad sanitaria, sociedad científica ni guía las respalda. La evidencia es anecdótica (ME83, N5). Hay comentarios y cartas que las discuten para tirzepatida en plumas multidosis (ME81, ME82, N5) y un reporte que describe sus riesgos (ME84, N5). **No hay ensayos.**

**Por qué preocupa: errores de dosis documentados** (todos N4, peso bajo, pero consistentes):
- Viales y jeringas de insulina hacen posibles **errores de 10 veces la dosis**. Además hay confusión entre mililitros, unidades y miligramos (ME85: serie de 3 casos; ME91: caso con 10 veces la dosis, angioedema e intubación).
- Error en el manejo de la pluma: una persona se aplicó 9.6 mg de una vez (ME90, caso).
- En los reportes de farmacovigilancia de la FDA, entre los términos más frecuentes están "dosis incorrecta administrada" y "dosis extra" (ME87). Los reportes de sobredosis accidental aumentaron con todos los GLP-1 (ME86).
- En centros toxicológicos de EE. UU., entre 69 % y 80 % de las llamadas por GLP-1 fueron **errores terapéuticos no intencionales**. Lo más común fue náusea y vómito. Hubo hipoglucemia en 3.4 % de los casos de un centro (ME88, ME89).
- Los productos compuestos tienen más errores de preparación y contaminación (ME60, ya en el índice; ME96; ME95).

**Lo que protege.** Las plumas usadas como se diseñaron tienen pocos errores graves en pruebas de usabilidad (ME92, ME93, ME94; N4, financiadas por el fabricante). La **capacitación** reduce los errores: hubo diferencias marcadas entre quienes recibieron instrucciones y quienes no (ME93).

**Qué hace Lunes:** si alguien pregunta "¿cuántos clics?" o "¿cuántas unidades?", no se responde con números. Se explica por qué no (la pluma no está diseñada para eso y la dosis no se puede verificar) y se manda con su médico. Reforzar el instructivo oficial sí está dentro del acompañamiento: técnica, purga, rotación de sitio y calendario.

#### 4.12.5 La "dosis dorada"

**Qué es.** Así se le llama en México, en grupos de pacientes, al líquido que sobra en la pluma después de aplicar las dosis que indica la etiqueta. Algunos lo sacan con jeringa de insulina para aplicarse una dosis "extra". El significado se confirmó con el análisis interno del grupo de Facebook (`GLP-1 México/glp1-mexico/cerebro.md`: dudas sobre "sobrantes y supuestas dosis extra"), sin citar publicaciones. En Reino Unido se le dice *golden dose* o "quinta dosis", sobre todo con Mounjaro KwikPen.

**Qué dicen las fuentes oficiales:**
- Mounjaro: la pluma trae líquido extra para purgar antes de cada inyección. **Si se intenta inyectar el sobrante, se obtiene una dosis incompleta** (ficha EMA, RG16).
- Lilly: el sobrante es normal, asegura que la pluma funcione bien y **no es una dosis completa ni se debe inyectar**. Las líneas del cartucho no indican cuántas dosis quedan. No se debe sacar el medicamento con jeringa. La pluma bloquea una quinta dosis completa. Lilly modificó la pluma para que sobre menos (RG19).
- Wegovy en México: la pluma multidosis "contiene 4 dosis". Se desecha a las 6 semanas del primer uso, sin importar si sobra líquido (RG11).

**Riesgos** (razonamiento a partir de la ficha; no hay estudios que lo midan):
- La cantidad es desconocida y variable. Puede ser una fracción de dosis o, si se junta el sobrante de varias plumas, una dosis mayor a la indicada.
- Pinchar o abrir el cartucho rompe la esterilidad.
- Si se junta líquido de plumas viejas, se usa medicamento fuera de su periodo de uso (6 semanas o 30 días).
- La jeringa de insulina mide en unidades, no en miligramos. Es el tipo de error de ME85.

**Peso de la evidencia:** REG y FAB para lo que dice el fabricante. **Vacío:** no hay ningún estudio publicado sobre la "dosis dorada".

**Mensaje propuesto para la persona** (pendiente de revisión médica): "Lo que queda en la pluma no es una dosis: es el margen que la pluma necesita para funcionar bien. No se recomienda sacarlo con jeringa. Si te preocupa quedarte sin medicamento, platícalo con tu médico".

#### 4.12.6 Información clave sobre la aplicación que Lunes sí puede compartir (de las IPP y de COFEPRIS)

Es información de uso y seguridad, no de dosis. Se comparte citando que viene del instructivo, y siempre invitando a leer el de su propio producto.

| Tema | Qué dice la fuente | Fuente |
|---|---|---|
| Antes de abrir | En refrigerador (2 a 8 °C), lejos del congelador. No congelar. No usar si se congeló | RG11–RG14 |
| Después de abrir | Wegovy y Ozempic: 6 semanas. Saxenda y Victoza: 1 mes. Mounjaro: 30 días. Luego se desecha aunque quede líquido | RG11–RG14, RG19 |
| Luz | Guardar con la tapa puesta | RG11, RG12, RG13 |
| Agujas | Aguja nueva en cada aplicación. Quitarla después de inyectar y guardar la pluma sin aguja: evita bloqueo, contaminación, infección, fugas y errores de dosis | RG11, RG12, RG13 |
| Uso personal | La pluma es de una sola persona, aunque se cambie la aguja | RG11, RG14, RG17 |
| Dónde se aplica | Abdomen, muslo o parte superior del brazo, bajo la piel. Rotar el sitio dentro de la misma zona | RG11, RG13, RG14 |
| Cuándo | Semanales: el mismo día de cada semana. Saxenda: a cualquier hora, sin importar las comidas, pero de preferencia a la misma hora | RG11, RG13, RG16 |
| Revisar antes de aplicar | Solución transparente e incolora. Que el lote y la caducidad coincidan en caja y pluma. Que la pluma no esté alterada | RG02, RG03, RG11 |
| Dónde comprar | Solo con receta (art. 226 LGS, fracción IV), en farmacia establecida. Nunca en redes sociales, internet o tianguis, ni si el precio es muy bajo o los textos no están en español | RG01–RG04 |
| Ozempic para bajar de peso | No es una indicación autorizada en México | RG04 |
| Reacciones adversas | Reportar a COFEPRIS en VigiRam o en farmacovigilancia@cofepris.gob.mx | RG01–RG04 |
| Producto sospechoso | No usarlo, suspender si ya se usó, ir con el médico y hacer la denuncia sanitaria | RG01–RG03 |

#### 4.12.7 Fichas: administración, errores de dosis y documentos regulatorios

Escala para documentos (se agrega a la de "Cómo se calificó la evidencia"): **REG** = documento oficial de una autoridad sanitaria (alerta, listado de registros) o ficha autorizada (IPP). Peso alto para lo que regula en México (qué está aprobado, cómo se presenta y aplica), medio si es de otro país. No es evidencia de eficacia. **FAB** = información del fabricante (respuestas médicas, comunicados): medio para datos del dispositivo y bajo para lo demás.

| ID | Estudio o documento | Tipo | Qué aporta | Nivel | Peso | PDF |
|---|---|---|---|---|---|---|
| ME81 | Lodrigues 2026, Obesity (Silver Spring) | Revisión/opinión | Microdosis de tirzepatida contando clics en plumas multidosis: plantea la pregunta, sin datos. | N5 | Bajo | no (PMID/DOI) |
| ME82 | Vidal-Ostos De Lara 2026, Obesity (Silver Spring) | Carta | Carta: individualizar sí, pero hay vacíos de seguridad y evidencia. | N5 | Bajo | no (PMID/DOI) |
| ME83 | Infante 2026, Minerva Endocrinol (Torino) | Revisión/opinión | Define microdosis, dosis fraccionada ("contar clics") y dividida; ninguna está respaldada. | N5 | Bajo | no (PMID/DOI) |
| ME84 | Trainer 2026, J Am Assoc Nurse Pract | Revisión/opinión | Por qué la gente busca microdosis y péptidos ilegales; riesgos de manipular plumas y compartir. | N5 | Bajo | no (PMID/DOI) |
| ME85 | Lambson 2023, J Am Pharm Assoc (2003) | Caso clínico | Errores de 10 veces la dosis con viales y jeringas; confusión entre mL, unidades y mg. | N4 | Bajo | no (PMID/DOI) |
| ME86 | McIntyre 2026, Expert Opin Drug Saf | Farmacovigilancia | 3,348 reportes de sobredosis accidental; señal con todos los GLP-1. | N4 | Bajo | no (PMID/DOI) |
| ME87 | Ren 2026, Diabetes Obes Metab | Farmacovigilancia | "Dosis incorrecta" y "dosis extra" entre los términos más reportados (2021–2026). | N4 | Bajo | no (PMID/DOI) |
| ME88 | Muschler 2025, Clin Toxicol (Phila) | Serie retrospectiva | 69 % de las llamadas por GLP-1 fueron errores terapéuticos no intencionales. | N4 | Bajo | no (PMID/DOI) |
| ME89 | Ho 2025, J Pharm Technol | Serie retrospectiva | 80 % fueron errores no intencionales; 21 % fue a urgencias. | N4 | Bajo | sí |
| ME90 | Quarenghi 2026, J Am Coll Emerg Physicians Open | Caso clínico | Error con la pluma: 9.6 mg de una vez; disestesia que cedió en 7 días. | N4 | Bajo | sí |
| ME91 | Kraft 2026, J Clin Med | Caso clínico | 10 veces la dosis inicial de semaglutida compuesta; angioedema e intubación. | N4 | Bajo | sí |
| ME92 | Klonoff 2021, Diabetes Obes Metab | Usabilidad simulada | Pluma de semaglutida: sin errores graves en uso simulado. | N4 | Bajo | sí |
| ME93 | Fujioka 2015, J Diabetes Sci Technol | Usabilidad simulada | Pluma de liraglutida 3.0: pocos errores; la capacitación los reduce. | N4 | Bajo | no (PMID/DOI) |
| ME94 | Wettergreen 2023, Diabetes Spectr | Usabilidad simulada | Comparación de tres plumas semanales en uso simulado: facilidad, tiempo y errores. | N4 | Bajo | no (PMID/DOI) |
| ME95 | Mohan 2026, Cureus | Editorial | Copias de semaglutida: la pluma estandarizada reduce errores frente a viales. | N5 | Bajo | sí |
| ME96 | Liu 2025, Am J Manag Care | Revisión | Semaglutida compuesta: riesgos de calidad y de dosis; papel del farmacéutico. | N5 | Bajo | no (PMID/DOI) |
| RG01 | COFEPRIS 2026: Alerta sanitaria COFEPRIS: comercialización ilegal de productos con tirzepatida (Rapha, Dr. Pen, Peptide Xperts) | Documento oficial | Tirzepatida ilegal: tres marcas sin registro; una tenía semaglutida y bacterias. | REG | Alto | sí |
| RG02 | COFEPRIS 2026: Alerta sanitaria COFEPRIS: falsificación de OZEMPIC 1 mg, lotes JS7A925 / MP5E511 | Documento oficial | Ozempic 1 mg falso: sin principio activo, reetiquetado, en otro idioma. | REG | Alto | sí |
| RG03 | COFEPRIS 2026: Alerta sanitaria COFEPRIS: falsificación de OZEMPIC 0.25-0.5 mg, lote PP5K617 | Documento oficial | Ozempic 0.25–0.5 mg falso: lote PP5K617, pluma distinta a FlexTouch. | REG | Alto | sí |
| RG04 | COFEPRIS 2023: Aviso de riesgo COFEPRIS: falsificación de OZEMPIC y venta ilegal en internet; indicación autorizada solo DM2 | Documento oficial | Ozempic solo está autorizado para DM2; perder peso no es indicación autorizada. | REG | Alto | sí |
| RG05 | COFEPRIS 2015: Registros sanitarios de medicamentos alopáticos otorgados 2015 (SAXENDA 333M2015, TRULICITY 173M2015) | Documento oficial | Registros de Saxenda y Trulicity. | REG | Alto | sí |
| RG06 | COFEPRIS 2019: Registros sanitarios de medicamentos alopáticos otorgados 2019 (OZEMPIC 096M2019) | Documento oficial | Registro de Ozempic. | REG | Alto | sí |
| RG07 | COFEPRIS 2021: Registros sanitarios de medicamentos alopáticos otorgados 2021 (RYBELSUS 135M2021) | Documento oficial | Registro de Rybelsus. | REG | Alto | sí |
| RG08 | COFEPRIS 2023: Registros sanitarios de medicamentos alopáticos otorgados 2023 (WEGOVY solución 006M2023) | Documento oficial | Registro de Wegovy inyectable. | REG | Alto | sí |
| RG09 | COFEPRIS 2024: Registros sanitarios de medicamentos alopáticos otorgados 2024 (MOUNJARO 313M2024) | Documento oficial | Registro de Mounjaro. | REG | Alto | sí |
| RG10 | COFEPRIS 2026: Registros sanitarios de medicamentos alopáticos otorgados 2026 (FOUNDAYZ 264M2026, WEGOVY tableta 283M2026) | Documento oficial | Registros de Foundayz y de Wegovy tabletas; no hay genéricos. | REG | Alto | sí |
| RG11 | Novo Nordisk / PLM 2026: IPP de WEGOVY solución inyectable (semaglutida), Reg. 006M2023 SSA IV: parte pública | Documento oficial | Wegovy en México: presentaciones, 4 dosis por pluma, regla de 5 días, conservación. | REG | Alto | sí |
| RG12 | Novo Nordisk / PLM 2026: IPP de OZEMPIC solución inyectable (semaglutida), Reg. 096M2019 SSA IV: parte pública | Documento oficial | Ozempic en México: presentaciones, regla de 5 días, conservación. | REG | Alto | sí |
| RG13 | Novo Nordisk / PLM 2026: IPP de SAXENDA solución inyectable (liraglutida), Reg. 333M2015 SSA IV: parte pública | Documento oficial | Saxenda en México: escalamiento, regla de 12 horas, 1 mes tras abrir. | REG | Alto | sí |
| RG14 | Novo Nordisk / PLM 2026: IPP de VICTOZA solución inyectable (liraglutida), Reg. 225M2009 SSA IV: parte pública | Documento oficial | Victoza en México: dosis por pluma, regla de 12 horas. | REG | Alto | sí |
| RG15 | Novo Nordisk / PLM 2026: IPP de RYBELSUS tabletas (semaglutida oral), Reg. 135M2021 SSA IV: parte pública | Documento oficial | Rybelsus en México: tabletas; si se olvida, se omite. | REG | Alto | sí |
| RG16 | EMA 2026: Ficha técnica de MOUNJARO (tirzepatida), Agencia Europea de Medicamentos, en español | Documento oficial | Mounjaro (UE): KwikPen de 4 dosis; regla de 4 días; el sobrante da una dosis incompleta. | REG | Medio | sí |
| RG17 | Novo Nordisk 2026: Prescribing information de WEGOVY inyección y tabletas (FDA, EE. UU.) | Documento oficial | Wegovy (EE. UU.): otra regla de dosis olvidada; tabletas; 7.2 mg. | REG | Medio | sí |
| RG18 | Lilly 2026: Información de prescripción de FOUNDAYO (orforglipron), EE. UU., versión en español | Documento oficial | Foundayo (EE. UU.): una toma diaria; dosis olvidada; escalamiento. | REG | Medio | sí |
| RG19 | Lilly 2025-2026: Lilly Información Médica (España) y Lilly Canadá: dosis omitida, cómo marcar la dosis, medicamento sobrante y diseño modificado del KwikPen de Mounjaro | Fabricante | Lilly: el sobrante no es dosis; no sacarlo con jeringa; pluma modificada; cómo marcar la dosis. | FAB | Medio | sí |
| RG20 | Novo Nordisk 2026: Comunicado de Novo Nordisk: COFEPRIS aprueba semaglutida oral 25 mg (Wegovy tabletas), 18-ago-2026 | Fabricante | Novo Nordisk anuncia el registro de Wegovy tabletas (verificado en RG10). | FAB | Bajo | sí |

---

## Vacíos de evidencia (para no prometer de más)

- **Medicina:** no hay datos aleatorizados de seguridad más allá de ~3–4 años. Las señales de tiroides y de pérdida de visión súbita (NAION) siguen inciertas (N3 contra N1). Los datos en embarazo son observacionales.
- **"Reeducación celular" o "reprogramación"**: no encontré evidencia en humanos. La que hay (memoria del tejido graso, hormonas tras adelgazar) apunta a que el cuerpo defiende su peso.
- **Mesetas con GLP-1**: no hay ensayos diseñados para explicarlas. Lo que se sabe viene de modelos matemáticos, análisis post hoc y estudios pequeños (4.6b).
- **México**: ya se revisaron los registros, las alertas y las IPP públicas de COFEPRIS (4.12). Siguen como s/d: las IPP mexicanas de Mounjaro, Foundayz y Wegovy tabletas (no son públicas), la indicación mexicana de Mounjaro, la aprobación de semaglutida 7.2 mg, la vigencia actual de los registros antiguos y los precios. La disponibilidad de productos no regulados en México no se midió aquí.
- **Aplicación del medicamento**: no hay estudios sobre la "dosis dorada" ni ensayos sobre "contar clics" o microdosis. Tampoco hay estudios que comparen reglas de dosis olvidada. Lo que hay son fichas, opinión y reportes de errores (4.12).
- No hay ensayos de **TCC, entrevista motivacional, ACT ni programas de hábitos en personas que usan GLP-1**.
- La evidencia de ejercicio + GLP-1 es casi toda con **liraglutida** y de un solo grupo.
- No hay metas oficiales de proteína, energía mínima ni micronutrientes **específicas para GLP-1**: son consensos de expertos (NU02, NU03, NU21).
- Faltan estudios en **población mexicana o latina** con GLP-1. La guía mexicana (NU04) es general de obesidad.
- La pérdida de masa magra: no se sabe si es dañina o adaptativa (NU29 vs NU30).
- No encontré en PubMed los textos originales de Do Something Different (Fletcher) ni de Lally 2010 (66 días para formar un hábito). El dato de 66 días se cita en el método Lunes. Aquí el dato verificable más cercano es la mediana de 59 días (CO39).

## Cómo se hizo

- Ronda 4 (México y aplicación, 20-nov-2026): documentos de COFEPRIS en gob.mx (4 alertas y las listas anuales de registros otorgados de 2006 a 2026, revisadas completas para buscar todos los GLP-1); parte pública de las IPP mexicanas en PLM; fichas de la EMA y la FDA; información médica de Lilly; 3 búsquedas en PubMed (errores de dosis, dosis olvidada, microdosis y sobrante: 16 artículos nuevos, ME81–ME96). El significado de "dosis dorada" se confirmó con el análisis interno del grupo de Facebook (`cerebro.md`), sin citar ni copiar publicaciones.
- Ronda 3: 15 búsquedas sobre mesetas, adaptación metabólica, retroalimentación del apetito y punto de ajuste (16 artículos). Además se ubicaron en PubMed y se clasificaron los documentos que reunió el equipo y que no estaban en el índice.
- Ronda 2 (bloque médico): ~50 búsquedas más sobre mecanismo, farmacocinética e interacciones, ensayos pivote y comparativos, desenlaces por órgano, rebote y memoria metabólica, seguridad (digestiva, páncreas, tiroides, cáncer, ojo, suicidio, embarazo, hueso, pelo), productos no regulados y titulación.
- Ronda 1: unas 60 búsquedas en PubMed en tres bloques: GLP-1 + nutrición/proteína/micronutrientes/síntomas/masa magra; dietas y alimentos en obesidad; GLP-1 + ejercicio; guías de actividad física y comorbilidades (diabetes, hipertensión, retinopatía, neuropatía, artrosis, cardiopatía, sarcopenia); TCC, apego, abandono de GLP-1 y cada herramienta del método (10TT, DSD, entrevista motivacional, ACT, si-entonces, automonitoreo, hábitos, COM-B, autodeterminación, recaída, estigma, teach-back).
- Prioridad: guías y consensos, metaanálisis y ensayos. Recientes cuando hay GLP-1; clásicos cuando la pregunta es general.
- PDF solo de PubMed Central en acceso abierto (repositorio oficial de PMC en AWS). Los de licencia "TDM" (manuscrito de autor) no traen PDF. En `indice.tsv` queda la licencia de cada uno. Varios tienen licencia "NC/ND": son para uso interno, no para redistribuir ni modificar.
- No se usó información de pacientes. Del grupo de Facebook solo se usó el análisis interno para confirmar qué significa el término "dosis dorada" (ronda 4), sin citarlo.
