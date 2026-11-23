# Recorrido de la app Noom (iOS) — registro de pantallas

Fecha: 2026-11-10. Medio: Duplicación del iPhone (macOS) → app Noom ya instalada, sesión iniciada con la cuenta del usuario, sin suscripción activa (la app abre directo en el cuestionario).
Perfil ficticio usado (ICP de Lunes): mujer, 40 años, 162 cm, 84 kg (IMC 32), hipertensión, sin diabetes, sin TCA, meta 70 kg. Nombre "Na" (debía ser "Ana"; el teclado del espejo perdió la "A").
Regla: no crear cuenta nueva, no dar correo, no pagar.

Convención: **Observado** = visto en pantalla. **Inferencia** = interpretación.

## Sección 1 — "Perfil demográfico" (barra de progreso con 4 hitos)

| # | Pantalla | Tipo | Observado |
|---|---|---|---|
| 1 | ¿Cuál es tu objetivo de pérdida de peso? | opción única | 1–10 kg / 11–20 kg / >20 kg "para siempre" / mantener y ponerme en forma / aún no me decido |
| 2 | "Las hormonas influyen en la forma en que nuestros cuerpos metabolizan los alimentos." ¿Qué sexo te asignaron al nacer? | opción única | Hombre / Mujer / Intersexual — cada pregunta lleva una línea de "por qué preguntamos" |
| 3 | ¿Cuál es tu identidad de género? | opción única + Siguiente | Masculino / Femenino / No binario / Término diferente / Prefiero no decirlo |
| 4 | ¿Estás embarazada? | Sí/No | (rama por sexo) |
| 5 | ¿Qué edad tienes? | selector 18+ | |
| 6 | ¿Cuál es tu altura y peso? | numérico cm/kg | |
| 7 | ¿Cuál es el peso ideal que te gustaría alcanzar? | numérico | Muestra "Rango de peso recomendado: 53–66 kg" (IMC 20–25 calculado) y aviso: "usuarios de Noom normalmente pierden 0.5–1 kg por semana", "resultados no garantizados" |
| 8 | Interstitial: "Noom da resultados a largo plazo a través del cambio de hábitos y comportamientos, no con dietas restrictivas." | educativo/persuasivo | Gráfica Noom (curva descendente estable) vs "Dieta restrictiva" (efecto rebote), mes 1–6. Cita: Scientific Reports, 78% perdió peso en 6 meses |
| 9 | Interstitial: "Seguir un plan puede ser difícil, pero Noom lo hace fácil." | testimonio | Foto + cita de usuaria ("Siempre están ahí para mí… de día o de noche") |
| 10 | ¿Tienes alguna de las siguientes enfermedades? | multiselección | Hipertensión / Colesterol alto / Insomnio / Osteoartritis / Depresión / Otra / Ninguna |
| 11 | Interstitial de validación | empatía | "Nos da mucho gusto que nos lo hayas compartido… la misión de Noom es ayudar a las personas a estar más saludables, lo que sea que eso signifique para cada quien." |
| 12 | ¿Alguna vez te han diagnosticado diabetes? | Sí/No | "Te hacemos esta pregunta para adaptar tu programa al apoyo adecuado" (probable rama a Noom Diabetes/DPP) |
| 13 | ¿Tienes algún trastorno alimenticio diagnosticado (bulimia, anorexia…)? | Sí/No | Tamizaje de seguridad (inferencia: excluye o desvía a quien responde Sí) |
| 14 | Prueba social segmentada + carga | loader | "¡Hemos ayudado a perder peso a 801,508 mujeres en sus 40s!" (se arma con sexo+edad). Post estilo red social con likes. Barra "Analizando respuestas… / Preparando resultados" |
| 15 | "El último programa para perder peso que necesitarás en tu vida" — predicción | resultado intermedio | "70 kg para 27 abr" (14 kg en ~24 semanas ≈ 0.58 kg/sem). Curva con meta. "Cuéntanos sobre tus hábitos para determinar si puedes alcanzar tu objetivo antes." Check "Te has puesto un buen objetivo". CTA **"Pruébalo gratis"** |

## Sección 2 — "Perfil de comportamientos y hábitos alimentarios"

| # | Pantalla | Tipo | Observado |
|---|---|---|---|
| 16 | ¿Cómo quieres que nos refiramos a ti? | texto | El nombre aparece en el avatar y se usa en las preguntas siguientes ("Na, ¿qué…") |
| 17 | Interstitial "Charlas honestas" | reflexión | El peso objetivo suele diferir del peso ideal del cuerpo; "Tip de un profesional": recuerda un momento en que no te preocupaba tu peso — ¿qué hacías, con quién, cómo te sentías? |
| 18 | ¿Qué sentimientos esperas tener durante tu viaje con Noom? | multiselección | Felicidad / Paz / Vitalidad / Gratitud / Empoderamiento / Otro (motivación emocional, no estética) |
| 19 | Predicción actualizada | refuerzo | "Aún predecimos… 70 kg para **22 abr**" (se adelantó 5 días solo por contestar). "Vas a perder 5 kg en ene." |
| 20 | "Ya sé qué debería hacer para perder peso, pero necesito una forma de hacerlo a mi manera." | Sí / A veces / No | |
| 21 | Interstitial "Lo cierto es que…" | reencuadre | "Cuando la dieta marca el ritmo… frustrado. Noom no sigue 'una dieta funciona para todos'. Se centra en ti." |

| 22 | "Mi peso ha afectado mi capacidad de socializar…" | Sí/A veces/No | impacto social |
| 23 | "Necesito motivación externa. Es fácil rendirme cuando me siento sobrepasado." | Sí/A veces/No | |
| 24 | Interstitial "Nadie es perfecto (excepto, tal vez, Beyoncé)" | humor + autocompasión | "motivación cuando la necesitas, comprensión cuando comienzas a autoculparte" |
| 25 | "He considerado bajar de peso… pero estoy tan ocupado que lo aplazo" | Sí/A veces/No | |
| 26 | "El truco para un hábito duradero es no tener que decidir… Los Noomers más exitosos pasan 5 min leyendo lecciones. ¿Cuándo quieres leer tu lección diaria?" | mañana / almuerzo / después de cenar / antes de dormir | **intención de implementación** antes de pagar |

## Sección 3 — "Actividad y nutrición"

| # | Pantalla | Tipo | Observado |
|---|---|---|---|
| 27 | ¿En qué área quieres centrarte primero? | única | Nutrición / Buenos hábitos / Actividad física / Otro |
| 28 | ¿Limitación física? | Sí/No | |
| 29 | ¿Restricción o alergia alimentaria? | Sí/No | |
| 30 | Predicción actualizada | refuerzo | "70 kg para 15 abr" (luego 14 abr). Checklist: "No tienes limitaciones físicas / Ya planeaste cuándo leerás tu lección / Buscas un plan que se adapte a tu vida" |
| 31 | Carrusel auto-avance (tipo stories) | marca | "Nuestro programa se basa en el cambio de comportamiento" (cerebro al centro: sueño, ejercicio, estrés, comida, dinero) → "No hay alimentos buenos ni malos" |
| 32 | "Na, estás en manos de confianza… 3,627,436 personas" | prueba social | *definición: perdieron ≥2% desde oct-2021* |
| 33 | ¿Ha cambiado tu motivación con el tiempo? | estable / fluctúa / descubriéndolo | |
| 34 | ¿Qué tan motivado estás? | listo / esperanzado / precavido / con calma | (etapa de cambio) |
| 35 | ¿Qué te motiva? | necesidad específica / cuidar de mí / algo nuevo | |
| 36 | "La comida suele darme consuelo emocional" | Likert 1–5 | comer emocional |
| 37 | "Llevo una dieta sana 1–2 semanas y luego vuelvo a lo de siempre" | No/Sí con ilustración (dona infinita) | ciclo de recaída |
| 38 | Interstitial "Un paso a la vez… efecto yoyo" | reencuadre | |
| 39 | "Las personas a mi alrededor dificultan mantener hábitos" | Likert | entorno social |
| 40 | "Hago varias cosas mientras como (TV, teléfono)" | No/Sí ilustrado | comer distraído |
| 41 | Interstitial "Tú y tu entorno: CÓMO comemos importa tanto como QUÉ" | | |
| 42 | "Termino todo lo del plato aunque esté satisfecho" | No/Sí ilustrado | señales de saciedad |
| 43 | "Me siento un fracaso por una mala decisión y eso me lleva a otras" | Likert | pensamiento todo-o-nada / efecto "ya qué" |
| 44 | Interstitial "Esto es autosabotaje… una decisión poco saludable NUNCA significa que eres un fracaso" | TCC | |
| 45 | ¿Qué más te gustaría explorar? | multi | envejecimiento, metabolismo, digestión, sueño, estrés, energía, bienestar emocional… (venta cruzada de módulos) |
| 46 | "¿Por qué fallan las dietas restrictivas (efecto yoyo)?" | gráfica 4 dietas | |
| 47 | ¿A qué ritmo prefieres ir? | rápido / sin prisa / punto medio | |
| 48 | "Un objetivo sin un plan es solo un deseo… objetivos pequeños = triunfos frecuentes" | CTA "Establecer mi primer objetivo" | |
| 49 | Además del peso, ¿qué otro objetivo? | correr 5 km / aire libre / cómodo con mi cuerpo / más saludable | meta no-peso |
| 50 | Interstitial "La psicología de Noom: identificar patrones aprendidos" | | |
| 51 | Quiz: ¿uvas o pasas? → "¡Estás en lo cierto!" | microlección | densidad calórica (uvas 81% agua) |
| 52 | Quiz: ¿cómo ayuda la alimentación consciente? → Ambas | microlección | Intención + Atención |
| 53 | Quiz: mejor hora para pesarte → al despertar | microlección | pesaje diario, cita IJBNPA |
| 54 | "¡Buen trabajo, Na! Tienes bases sólidas" | refuerzo | |
| 55 | ¿Qué comiste la semana pasada? huevos/aguacate/arroz/pollo | multi | → "comidas amarillas" + fórmula densidad calórica = kcal / peso |
| 56 | ¿Se te antojan? tocino/miel/vino/queso | multi | → "alimentos **naranjas**" (antes "rojos"): no prohibidos, solo conscientes |
| 57 | ¿Cuál comerías? plátano/ensalada/tomate/pepino | multi | → "alimentos verdes" + "no somos conejos" |
| 58 | Pastel verde/amarillo/rojo | | "manejar la cantidad de cada grupo" |
| 59 | ¿Dónde escuchaste de nosotros? | atribución | TikTok, FB/IG, amigo, buscador, **mi doctor**, radio, TV, influencers, Pinterest, YouTube |

## Sección 4 — Carga final y oferta

| # | Pantalla | Observado |
|---|---|---|
| 60 | "Analizando respuestas demográficas…" barras por sección (56% → 100%) | Mientras carga lanza **preguntas emergentes**: antecedentes familiares cardiacos/diabetes; ¿comes a la misma hora?; ¿de pie o sentado? |
| 61 | Splash "Bienvenido a NOOM WEIGHT" → "hemos desarrollado un plan personalizado" | |
| 62 | Predicción final "70 kg para 14 abr" | |
| 63 | "Plan personalizado de Na" | "Pierde 14 kg para **6 de marzo**" (≠ 14 abr de la pantalla anterior: inconsistencia). Mantener el peso; sentirte más saludable |
| 64 | "Plan personalizado reservado… expira en 15:00" | **temporizador de urgencia**; barra fija "Plan personalizado guardado 14:42" |
| 65 | Destacados | buenos hábitos; mantener la pérdida; **soporte personalizado 24/7** |
| 66 | Precio | **Prueba gratuita de 7 días**, luego **Plan Noom Weight 6 meses USD 159.99** (USD 26.67/mes, IVA incl.). "Se te cobrará el 18 nov a menos que canceles". CTA Continuar → paso 2 "Revisar e iniciar prueba" (no se tocó) |

Conteo: ~66 pantallas, ~45 preguntas reales + ~20 interstitials educativos/persuasivos; ~20 minutos. Capturas en `capturas/` (orden cronológico, incluye intermedias).
