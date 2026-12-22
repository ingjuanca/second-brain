
---

Esta lección explica qué produce el modelo en un solo paso de predicción y de dónde viene la variedad en sus respuestas.

**La idea central** Un modelo de lenguaje hace una sola cosa con los tokens: dados los tokens que ya tiene, predice cuál es el siguiente. Todo lo que escribe es el resultado de repetir ese paso una y otra vez.

**Un ejemplo** Imagina que un asistente de soporte ya escribió "Your refund is" y necesita el siguiente token. Los tokens "Your", "refund" e "is" entran al modelo, que los procesa con miles de millones de números que se fijaron durante el entrenamiento.

**Lo que sale del modelo** Lo que produce no es una frase ni una palabra, sino una puntuación para cada token del vocabulario, unos doscientos mil en total. La mayoría de esas puntuaciones son muy bajas, porque tokens como "banana" o "therefore" no tienen sentido después de "Your refund is". Unos pocos puntúan alto, como "on", "being", "processed" o "approved".

**Las probabilidades** Las puntuaciones se convierten en probabilidades entre 0 y 100 %, que en conjunto suman 100 %. Por ejemplo, "on" podría tener 55 %, "being" 15 %, "processed" 12 % y "approved" 8 %. El 10 % restante se reparte entre todos los demás tokens.

**La elección** Con esas probabilidades se elige un token. Normalmente se toma el más probable ("on"), pero la elección es un sorteo ponderado por las probabilidades, así que a veces gana "being" o "processed". Parámetros como la temperatura controlan qué tan arriesgado es ese sorteo, aunque se verán en una lección posterior.

**De dónde viene la variedad** Con la misma entrada, el modelo produce siempre las mismas probabilidades. Si dos respuestas a la misma pregunta son distintas, la diferencia está en la elección final, no en que el modelo "cambió de opinión".

**Resumen** En un paso, el modelo asigna una puntuación a cada token del vocabulario, esas puntuaciones se vuelven probabilidades que suman 100 %, y luego se elige un token. Esa elección es el origen de la variedad. La próxima lección muestra cómo repetir este paso construye una respuesta completa.