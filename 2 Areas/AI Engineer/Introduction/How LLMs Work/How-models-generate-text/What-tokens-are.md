
---

Hoy vamos a ver qué son los tokens. Cómo un tokenizador divide el texto en tokens numerados, y por qué eso explica errores como contar mal las letras de la palabra "strawberry".

En la lección anterior, usamos una aplicación de atención al cliente que envía el correo de un cliente a un modelo y recibe texto como respuesta. Tratamos al modelo como una caja: entra texto y sale una respuesta. En esta lección vamos a abrir esa caja y ver qué lee realmente el modelo cuando le envías texto.

Podrías pensar que el modelo lee tu texto como lo haces tú, letra por letra y palabra por palabra. No es así. **Antes de que tu texto llegue al modelo, un programa aparte lo divide en piezas. Ese programa se llama tokenizador, y cada pieza se llama token.**

Un token es un fragmento de texto que aparece con frecuencia en la escritura. Por ejemplo, tomemos el correo del cliente "¡I was overcharged!". El tokenizador de GPT-5 lo divide en cinco tokens. El primero, "I", es una palabra completa. El siguiente es " was", con el espacio delante. Muy a menudo, un token es una palabra con su espacio. "Overcharged" se divide en dos partes, "over" y "charged". Y el signo de exclamación "!" es un token de puntuación.

**El tokenizador tiene una lista fija de todos los tokens que conoce. Esa lista se llama vocabulario.** El vocabulario de GPT-5 tiene unos doscientos mil tokens. **La posición de cada token en esa lista es su número, llamado ID. Así, el correo llega al modelo como cinco IDs. Esos números son todo lo que el modelo recibe. Nunca ve tus letras.**

Esto explica un error muy conocido. Durante mucho tiempo, los chatbots populares decían que la palabra "strawberry" tiene dos R. Tiene tres. Y al mismo tiempo, esos mismos modelos escriben código que funciona y aprueban exámenes difíciles.

Piensa un segundo: cuando preguntas cuántas R tiene "strawberry", ¿en cuántos tokens se divide la palabra? En uno solo. En medio de una oración, " strawberry" va después de un espacio, y el tokenizador de GPT-5 tiene toda la palabra, con el espacio incluido, como un único token. Entran diez letras y sale un número: el 101 830. Por eso, cuando preguntas cuántas R tiene, el modelo no puede mirar las letras, porque nunca estuvieron en su entrada. Tiene que recordar cómo se escribe ese token, y ahí es donde se equivoca.

La misma falta de visibilidad causa otros errores: invertir una palabra, contar los caracteres de un número de factura o encontrar la tercera letra del nombre de un cliente. Las operaciones aritméticas con números largos también fallan, porque los números también se dividen en fragmentos. Los modelos más nuevos aciertan más en muchas de estas tareas, porque han visto más ejemplos o porque resuelven el problema paso a paso. Pero la entrada sigue siendo tokens, así que las tareas sobre caracteres individuales siguen siendo poco fiables.

**Por eso, en una aplicación real, dejas que el código haga el conteo. La mayoría de las APIs de modelos te permiten darle herramientas al modelo. Una herramienta es una función en tu código que el modelo puede pedirte que ejecutes cuando sea necesario.** Por ejemplo, le das al modelo una pequeña función que cuenta una letra en una palabra. Cuando alguien pregunta cuántas R tiene "strawberry", el modelo nota que le piden contar algo, así que pide a tu código que ejecute esa función. Tu código ve cada carácter, así que devuelve tres, siempre.

Para resumir: un tokenizador divide tu texto en tokens, y el modelo solo recibe sus IDs. Las letras quedan ocultas dentro de los tokens, así que el modelo falla en tareas sobre caracteres individuales. Esas tareas se delegan al código, mediante una herramienta que el modelo puede pedir a tu código que ejecute.

A continuación veremos cómo el tokenizador decide dónde cortar.