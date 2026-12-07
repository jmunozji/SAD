---
name: cuestionarios
description: Indicaciones para crear y revisar cuestionarios en formato GIFT para Moodle en el curso, garantizando rigor técnico, paralelismo estructural y ausencia de sesgos de longitud.
---

# Guía para la creación y revisión de cuestionarios (Formato GIFT)

Cuando el usuario pida crear, ampliar o revisar un cuestionario o banco de preguntas para el curso (por ejemplo, en `Fuentes/`), aplica estrictamente estas normas:

## 1. Cobertura curricular, prácticas y normativa

1. **Cobertura completa del temario y prácticas:**
   - Añade las preguntas necesarias para cubrir **todos los apartados del temario teórico y todas las prácticas** de la unidad didáctica, evitando dejar bloques sin evaluar.
2. **Enfoque conceptual en las prácticas:**
   - Las preguntas sobre las prácticas deben centrarse en **aspectos conceptuales** (objetivo del procedimiento, funcionamiento interno, interpretación de resultados, diferencias entre herramientas o criterios de elección) y **no en memorizar comandos concretos ni sintaxis exacta de parámetros**, salvo que el propio concepto dependa de una opción clave explicada en el tema.
3. **Trazabilidad con los apuntes del tema:**
   - Revisa que **todas las preguntas tengan respuesta explícita y verificable en los materiales del tema** (apuntes y guías de prácticas de la unidad). No introduzcas preguntas basadas en conocimiento externo que no se haya trabajado en el documento.
4. **Alineación con la normativa (criterios de evaluación):**
   - Revisa que las preguntas evalúen los **Resultados de Aprendizaje (RA) y Criterios de Evaluación (CE)** del módulo especificados en la normativa oficial vigente para esa unidad.

---

## 2. Formato GIFT (Moodle)

1. **Organización por categorías:**
   - Agrupa las preguntas por unidad y bloques temáticos usando directivas `$CATEGORY:` para facilitar la selección aleatoria en Moodle:
     ```gift
     $CATEGORY: $course$/UDX Título de la Unidad
     $CATEGORY: $course$/UDX Título de la Unidad/1. Subtema
     ```

2. **Identificadores y títulos únicos:**
   - Usa comentarios de cabecera y títulos descriptivos únicos con el patrón `::UDX.Y.Z::` (evita títulos duplicados):
     ```gift
     // question: 0  name: UD6.1.1
     ::UD6.1.1::Enunciado de la pregunta{
     	=Opción correcta
     	~%-25%Distractor 1
     	~%-25%Distractor 2
     	~%-25%Distractor 3
     }
     ```

3. **Tipos de pregunta y ponderación:**
   - **Opción múltiple (4 alternativas):** Una única respuesta correcta (`=`) y tres distractores penalizados (`~%-25%`).
   - **Verdadero / Falso:** Cuando la pregunta evalúe una afirmación binaria natural (por ejemplo, *"La copia de seguridad es una medida de seguridad activa"*), usa formato V/F en lugar de forzar cuatro opciones artificiales:
     ```gift
     ::UD6.1.17::Enunciado binario.{
     	~%-100%Verdadero
     	=Falso
     }
     ```
   - **No uses** opciones comodín del tipo *"Todas las respuestas son correctas"* o *"Ninguna de las anteriores"* cuando puedan sustituirse por alternativas técnicas concretas.

4. **Sintaxis y escapado GIFT:**
   - Guarda el archivo en UTF-8 con las llaves `{ ... }` correctamente balanceadas.
   - Escapa con barra invertida los caracteres reservados de GIFT cuando aparezcan dentro del enunciado o las opciones (`\:`, `\=`, `\~`, `\#`, `\{`, `\}`), especialmente los dos puntos en horas (`22\:00 h`) o al cerrar una frase introductoria (`realiza\:`).

---

## 3. Paralelismo estructural y homogeneidad

La opción correcta **nunca debe destacar visualmente** frente a los distractores por su forma o extensión. Todas las alternativas de una misma pregunta deben compartir el mismo grado de desarrollo gramatical:

1. **Término único, comando o sigla (1-2 palabras):**
   - Si la respuesta correcta es una sola palabra o un comando, todos los distractores deben ser también una sola palabra o comando de la misma categoría gramatical y campo semántico.
   - *Correcto:*
     ```gift
     ::UD6.1.1::La copia de seguridad es una medida de seguridad...{
     	=pasiva
     	~%-25%activa
     	~%-25%preventiva
     	~%-25%reactiva
     }
     ```

2. **Sintagma nominal corto (2-5 palabras):**
   - Si la respuesta es un sintagma breve, los distractores deben mantener exactamente esa misma estructura y extensión, sin añadir explicaciones ni subordinadas solo en algunas opciones.
   - *Correcto:*
     ```gift
     ::UD6.1.2::¿Cuál de estas NO es una causa fortuita de pérdida de datos?{
     	=Sabotaje interno deliberado.
     	~%-25%Degradación física del soporte.
     	~%-25%Borrado accidental de archivos.
     	~%-25%Corrupción del sistema de ficheros.
     }
     ```

3. **Frases explicativas o de justificación técnica:**
   - Todas las alternativas deben tener una construcción sintáctica paralela, un ritmo similar y un nivel de detalle técnico equivalente.
   - *Correcto:*
     ```gift
     ::UD6.1.3::¿Cuál es la diferencia conceptual básica entre las medidas de seguridad activa y las de seguridad pasiva?{
     	=La activa previene y detecta incidentes; la pasiva mitiga daños y restaura la operatividad.
     	~%-25%La activa protege la infraestructura física; la pasiva custodia los datos lógicos en la nube.
     	~%-25%La activa actúa tras producirse el desastre; la pasiva evita que ocurra cualquier tipo de ataque.
     	~%-25%La activa gestiona las copias de seguridad; la pasiva configura los cortafuegos perimetrales.
     }
     ```

4. **Secuencias y resolución de escenarios:**
   - Usa exactamente la misma notación y nivel de desglose en las cuatro opciones (por ejemplo, `Total (30 sep) → Diferencial (28 oct) → Incremental (29 oct)`).

---

## 4. Control del sesgo de longitud

1. **Ni siempre la más larga ni siempre la más corta:**
   - Evita el sesgo habitual de redactar la respuesta correcta con más detalle y extensión que las incorrectas (lo que permite acertar sin estudiar).
   - Evita también la sobrecorrección inversa (acortar la correcta e inflar artificialmente los distractores), ya que convierte la opción más corta en un patrón predecible.
2. **Distribución equilibrada:**
   - La posición de la longitud de la respuesta correcta debe repartirse de forma natural entre las cuatro posiciones (1.ª, 2.ª, 3.ª y 4.ª en longitud).
   - El ratio medio de palabras entre la opción correcta y la media de sus distractores en el banco completo debe situarse próximo a `1,0` (entre `0,85` y `1,15`), sin casos extremos (ninguna pregunta con ratio `< 0,5` ni `> 2,0`).

---

## 5. Calidad técnica de los distractores

1. **Verosimilitud y contexto del temario:**
   - Todas las opciones incorrectas deben ser **plausibles** para un alumno que no domine el tema y emplear terminología real de la unidad didáctica (herramientas, protocolos, métricas, comandos o normativas vistas en clase y prácticas).
   - **Prohibido** incluir distractores absurdos, humorísticos o pertenecientes a ámbitos ajenos al tema que puedan descartarse por puro sentido común.
2. **Matices conceptuales:**
   - Construye los distractores a partir de errores frecuentes reales: intercambio de métricas cercanas (p. ej., RPO vs. RTO), confusión entre tipos de copia (incremental vs. diferencial), comportamiento de sistemas de ficheros (ext4 vs. FAT32), efectos de hardware (HDD vs. SSD con TRIM/Wear-Leveling) o parámetros de comandos reales.

---

## 6. Validación previa a la entrega

Antes de dar por terminado un cuestionario, verifica tanto el contenido curricular como la estructura técnica (mediante revisión documental y script de comprobación sobre el archivo generado):

1. **Revisión curricular y normativa:**
   - Todos los puntos del temario y las prácticas están cubiertos (con enfoque conceptual en las prácticas).
   - Todas las preguntas tienen respuesta justificada en los apuntes/prácticas del tema.
   - Las preguntas evalúan los criterios de evaluación del módulo recogidos en la normativa.
2. **Integridad GIFT:** número exacto de preguntas, llaves balanceadas, ausencia de títulos `::...::` duplicados, una única respuesta `=` por pregunta y pesos `~%-25%` (o `~%-100%` en V/F).
3. **Balance de longitud y simetría:**
   - Porcentaje de preguntas donde la correcta es la más larga y porcentaje donde es la más corta (ninguno debe dominar el cuestionario).
   - Ratio medio de palabras cercano a `1,0` y **0 asimetrías extremas** (ratio `< 0,5` o `> 2,0`).

## 7. Control de activación

- Al finalizar tu respuesta en el chat tras crear o revisar un cuestionario con estas pautas, añade la línea: `[Skill aplicada: cuestionarios]`.
