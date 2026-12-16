# Práctica 22. Proyecto final: vuestro propio modelo

**Módulo:** [22. Crea tu propio modelo](../22-crear-llm.md) · [Normas comunes de las prácticas](segunda-parte.md)

!!! danger "Validación obligatoria en clase"
    El profesor tiene que ver en clase vuestro modelo funcionando **antes** de que subáis el trabajo. Un trabajo subido sin haberlo validado antes en clase no se evalúa. La validación es la demostración de la fase 8.

**Objetivo:** recorrer el ciclo completo de creación de un modelo especializado, desde la idea hasta una demostración en directo, y justificar cada decisión.

**Tema:** lo elegís vosotros, pero debe **aprobarlo el profesor** antes de empezar y no puede repetirse en la clase. Debe ser una tarea concreta y útil (no un chat general), distinta de la de la práctica 18. Además, cada grupo tiene un **requisito obligatorio** (en [vuestra tarjeta](#lo-especifico-de-cada-grupo)).

## Ejemplo resuelto (fases 1 y 2)

El proyecto completo dura varias semanas; el ejemplo muestra cómo empezar bien, que es lo más difícil.

**Fase 1. Ficha del proyecto.**

| Apartado | Ejemplo |
|---|---|
| Tarea | Convertir un párrafo de un libro de texto en 3 preguntas tipo test. |
| Público | Profesorado y alumnado de 3.º de ESO. |
| Tono | Neutro y claro, sin bromas. |
| Qué no debe hacer | Inventar datos que no estén en el texto; dar pistas en el enunciado. |
| Criterios de éxito | 1) Exactamente 3 preguntas con 4 opciones. 2) Una sola opción correcta. 3) Todo sale del texto. 4) Las soluciones **no** siguen un patrón (no siempre la misma letra). 5) Las tres preguntas son distintas entre sí. |

**Fase 2. ¿Hace falta *fine-tuning*?** Antes de entrenar, lo intentamos solo con un *system prompt*, en Gemma 4 E2B:

> Eres un generador de preguntas tipo test para alumnado de 3.º de ESO. Con el texto que te den, escribe exactamente 3 preguntas, cada una con 4 opciones (a, b, c, d) y una sola correcta. Al final, escribe una línea «Soluciones:» con las tres letras. No añadas nada más.

Dos de los veinte casos, con un texto sobre la mitosis y otro sobre el río Ebro:

??? example "Los dos textos del ejemplo"

    **Mitosis:** «La mitosis es un tipo de división celular en la que una célula madre da lugar a dos células hijas con el mismo número de cromosomas. Tiene cuatro fases: profase, metafase, anafase y telofase.»

    **Río Ebro:** «El río Ebro nace en Fontibre (Cantabria) y desemboca en el mar Mediterráneo, formando un delta en Tarragona. Es el río más caudaloso de España.»


| Criterio | Mitosis | Ebro |
|---|---|---|
| 1. Tres preguntas con 4 opciones | Sí | Sí |
| 2. Una sola correcta | Sí | Sí |
| 3. Todo sale del texto | Sí | Sí |
| 4. Soluciones sin patrón | **No**: «Soluciones: b, b, b» | Sí (c, c, b) |
| 5. Preguntas distintas | **No**: la 1.ª y la 3.ª preguntan lo mismo (el número de cromosomas) | Sí |
| **Total** | **3/5** | **5/5** |

Con el *system prompt* ya se cumple casi todo. Los fallos son justo los que un buen conjunto de datos puede corregir: **150 ejemplos con las soluciones repartidas entre a, b, c y d** y con preguntas sobre aspectos distintos del texto. Si los veinte casos hubieran salido perfectos, lo honrado sería decir que no hace falta entrenar, o justificar por qué se entrena igualmente (un modelo más pequeño, un formato más fiable…).

**Fases 3 a 8:** se hacen como en las prácticas 18 y 20, con estos datos.

## Fases y entregables

**Modelo base:** el de la práctica 18, salvo que el requisito de vuestro grupo diga otro: en el Mac, **Qwen3-1.7B** con LoRA; en el PC, **Qwen3-4B** con QLoRA. Usad ese modelo en todas las fases. Para **evaluar** (fases 2, 5 y 6), siempre con **temperatura 0** y **Think** desactivado.

1. **Ficha del proyecto** (antes de empezar): tarea, público, tono, qué no debe hacer y **cinco criterios de éxito** comprobables, como en el ejemplo.
2. **¿Hace falta fine-tuning?** Escribid primero **20 casos de prueba** en un archivo `casos-prueba.txt`: no pueden aparecer después en los datos de entrenamiento. Intentad resolver la tarea **solo con un *system prompt*** (y, si sirve, una habilidad o documentos), con **vuestro modelo base sin ajustar** en LM Studio (en el ejemplo usamos Gemma 4 E2B; vosotros, el vuestro). Puntuad cada caso con vuestros cinco criterios: **1 punto por criterio cumplido** (de 0 a 5 por caso, **sobre 100** en total). Este será vuestro **punto de partida**.
3. **Datos.** Un conjunto de **al menos 150 ejemplos** de calidad, en **formato de chat** (como en las prácticas 18 y 20), con un registro de cómo los habéis obtenido (escritos por vosotros, adaptados de fuentes que citéis, generados con IA o con un programa y revisados…) y de las correcciones. Si los generáis, revisad que no enseñen a **inventar**: que cada respuesta use solo datos que estén en la pregunta o en la entrada.
4. **Entrenamiento.** Ajuste con Unsloth Studio con **los ajustes de la práctica 18** (*Format* **auto**, *Eval split* **10 %**, *Epochs* 3, *Learning Rate* 2e-4, *LoRA Rank* 16, *Alpha* 32, *Batch Size* 4, *Context Length* 1024, *Gradient Accumulation* 1). Guardad la configuración (YAML) y las gráficas de pérdida.
5. **Evaluación.** Los **mismos 20 casos** del apartado 2 con el modelo ajustado (exportado a GGUF e importado en LM Studio) y la misma puntuación. ¿Ha mejorado respecto al *system prompt*? Si no, explicad por qué.
6. **Iteración.** Al menos **un segundo entrenamiento** después de corregir los datos a partir de los fallos. Guardad los datos de cada versión por separado (`datos-v1.jsonl` y `datos-v2.jsonl`), evaluad el segundo modelo con los **mismos 20 casos** y documentad qué cambiasteis y qué mejoró.
7. **Despliegue.** **El mejor de vuestros dos modelos** en GGUF (en **Q8_0** si es de 4 000 millones de parámetros o menos, como en la práctica 18), cargado en LM Studio con un *preset* propio que incluya el *System Prompt* y la temperatura. Capturad el *preset*.
8. **Demostración y validación** (5 minutos, en clase). Presentáis vuestro modelo y responde en directo a **entradas nuevas que os darán vuestros compañeros**.

**Cómo se entrega:** como en todas las prácticas ([Cómo se entrega](segunda-parte.md#como-se-entrega)). **En el ZIP**, además del PDF de portada: `datos-v1.jsonl` y `datos-v2.jsonl`, las configuraciones (YAML) de los entrenamientos, `casos-prueba.txt` y, si los usasteis, los programas para generar o evaluar los datos. Sin el GGUF, que pesa mucho. **En tu web**, todo lo demás: las fases 1 a 7 con sus tablas, gráficas y capturas, una tabla con la puntuación de los 20 casos en tres columnas (*system prompt*, versión 1 y versión 2) y el apartado de [uso de IA](segunda-parte.md#normas-comunes-a-todas-las-practicas).

## Lo específico de cada grupo

??? abstract "Grupo 1"
    - **Tema:** lo elegís vosotros y lo aprueba el profesor (no puede repetirse en la clase).
    - **Requisito obligatorio de vuestro grupo:** El modelo debe ser el más pequeño posible: Qwen3-0.6B.

??? abstract "Grupo 2"
    - **Tema:** lo elegís vosotros y lo aprueba el profesor (no puede repetirse en la clase).
    - **Requisito obligatorio de vuestro grupo:** Las respuestas no pueden pasar de 60 palabras.

??? abstract "Grupo 3"
    - **Tema:** lo elegís vosotros y lo aprueba el profesor (no puede repetirse en la clase).
    - **Requisito obligatorio de vuestro grupo:** El modelo debe responder siempre con el mismo formato en Markdown (encabezado y lista).

??? abstract "Grupo 4"
    - **Tema:** lo elegís vosotros y lo aprueba el profesor (no puede repetirse en la clase).
    - **Requisito obligatorio de vuestro grupo:** El modelo debe negarse educadamente a todo lo que no sea de su tarea (al menos 15 de los 150 ejemplos deben enseñarle a negarse).

??? abstract "Grupo 5"
    - **Tema:** lo elegís vosotros y lo aprueba el profesor (no puede repetirse en la clase).
    - **Requisito obligatorio de vuestro grupo:** El *preset* final debe usar temperatura 0,2 o menos, y el modelo tiene que funcionar bien con ella.

??? abstract "Grupo 6"
    - **Tema:** lo elegís vosotros y lo aprueba el profesor (no puede repetirse en la clase).
    - **Requisito obligatorio de vuestro grupo:** Al menos 30 de los ejemplos deben estar escritos por vosotros desde cero, sin ayuda de una IA.

??? abstract "Grupo 7"
    - **Tema:** lo elegís vosotros y lo aprueba el profesor (no puede repetirse en la clase).
    - **Requisito obligatorio de vuestro grupo:** El modelo debe responder siempre en un registro formal (de usted).

??? abstract "Grupo 8"
    - **Tema:** lo elegís vosotros y lo aprueba el profesor (no puede repetirse en la clase).
    - **Requisito obligatorio de vuestro grupo:** Los 20 casos de evaluación los escribe otro grupo (el profesor os dirá cuál) y no los veis hasta la fase 5.

??? abstract "Grupo 9"
    - **Tema:** lo elegís vosotros y lo aprueba el profesor (no puede repetirse en la clase).
    - **Requisito obligatorio de vuestro grupo:** El modelo debe funcionar en el Mac y en el PC: comparad la velocidad en los dos tipos de equipo.

## Evaluación

| Parte | Peso |
|---|---|
| Ficha y planteamiento | 15 % |
| Calidad y documentación de los datos | 25 % |
| Entrenamiento y evaluación | 25 % |
| Iteración | 15 % |
| Demostración | 20 % |
