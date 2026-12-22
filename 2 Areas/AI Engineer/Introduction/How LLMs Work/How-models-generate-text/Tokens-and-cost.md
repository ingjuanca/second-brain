
---

**Introducción:** la lección anterior mostró que el texto común se convierte en pocos tokens y el texto poco frecuente en muchos. Como los tokens determinan el costo, esta lección explica cómo se cobra, cómo estimar la cantidad de tokens de un texto y por qué un mismo significado puede costar cantidades muy distintas.

**Cómo se cobra:** cuando tu aplicación llama a un modelo mediante su API, la factura se calcula en tokens. **Pagas por cada token que envías, llamados tokens de entrada, y por cada token que el modelo devuelve, llamados tokens de salida. Los precios se publican por millón de tokens**.

**Cómo estimar tokens en inglés:** un token equivale aproximadamente a tres cuartos de palabra. Mil tokens son unas 750 palabras, una página de unas 500 palabras son unos 700 tokens y un mensaje de chat de una línea son unos 10 a 20 tokens. Esta regla solo funciona para el inglés.

**Ejemplo con clientes en español:** en una aplicación de atención al cliente, el saludo "Good morning, how are you?" son 7 tokens con el tokenizador anterior de GPT-4. El mismo saludo en español, "Buenos días, ¿cómo estás?", son 11 tokens, más de un 50 % extra.

**Por qué ocurre:** el vocabulario del tokenizador se construyó uniendo los fragmentos que más aparecían en un enorme corpus, que era mayormente inglés. Las palabras en inglés quedaron como tokens completos, mientras que las españolas se dividen en piezas. Por ejemplo, "buenos" son tres tokens y "cómo" son dos.

**Tokenizadores más nuevos:** GPT-4o y GPT-5 usan un tokenizador más reciente con un vocabulario más grande que incluye más texto no inglés. Con él, el mismo saludo en español necesita 7 tokens, igual que el inglés. Los idiomas con otros alfabetos aún necesitan más tokens.

**Por qué importa:** más tokens para el mismo significado implican tres costos: una factura más alta, respuestas más lentas (el modelo escribe un token a la vez) y menos espacio disponible, porque cada solicitud tiene un límite de tokens.

**Código:** el código también tiene su propio patrón. Envolver el saludo en inglés en una instrucción `print` lo convierte en unos 10 tokens, porque los corchetes, las comillas y la palabra `print` suman tokens. Incluso la indentación cuesta: una línea indentada con cuatro espacios agrega un token extra solo por la sangría.

**Resumen:** pagas por cada token que envías y cada token que recibes. En inglés un token es unas tres cuartas partes de una palabra. Otros idiomas y el código suelen necesitar más tokens para el mismo significado, lo que aumenta el costo, ralentiza las respuestas y reduce el espacio disponible.

La siguiente lección trata de contar tokens antes de enviar nada y de qué pasa cuando se agota el espacio.