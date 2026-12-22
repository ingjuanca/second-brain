
---

**Cómo un tokenizador decide dónde cortar**

La lección empieza recordando que el tokenizador corta tu texto en tokens tomados de una lista fija, llamada vocabulario. El objetivo es entender cómo se construye ese vocabulario para poder predecir qué palabras quedan enteras y cuáles se parten.

Como ejemplo, un cliente escribe "I never got a receipt for my refund". La palabra "receipt" es un solo token. Si cambia la e por una i en la palabra, el término mal escrito se corta en tres tokens. El tokenizador no sabe de ortografía; solo sabe qué fragmentos de texto son comunes.

El vocabulario se construye una sola vez, antes de entrenar el modelo, analizando una enorme cantidad de texto. Se empieza con caracteres sueltos. Luego se cuentan qué dos piezas aparecen juntas con más frecuencia (por ejemplo, "t" seguida de "h") y se unen en una nueva pieza ("th"). Después se vuelve a contar y se une el siguiente par más común ("th" y "e" forman "the"). Se repite miles de veces, y cada unión agrega un token al vocabulario. A este método se le llama _byte-pair encoding_. El nombre viene de un viejo truco de compresión, y los tokenizadores de GPT en realidad parten de bytes, no de letras. Así, **lo que es común en el texto termina como un solo token: palabras como "the", "receipt" o "refund". Las palabras raras no llegaron a unirse por completo, así que quedan divididas en varias piezas.**

La lección propone un reto: "serendipitous" es una palabra real pero poco frecuente. Se divide en cuatro tokens: "ser", "end", "ipit" y "ous".

Los nombres también se parten. El apellido "Nakamura" se convierte en dos tokens: "Nakam" y "ura". Cortes como "ser", "end" o "ipit" no tienen significado por sí solos; el tokenizador solo conoce qué fragmentos fueron comunes en el texto que analizó.

Los espacios importan. En la frase "the app crashed and the export broke", el primer "the" y el segundo " the", que va precedido de un espacio, son tokens distintos con IDs distintos. Por eso la misma palabra puede cortarse de forma diferente según dónde aparezca. Por ejemplo, "strawberry" suelta son tres tokens, pero dentro de una oración, con un espacio delante, es lo bastante común como para ser uno solo.

Los números también se cortan en fragmentos de hasta tres dígitos. En "invoice number 4471", el número se divide en dos tokens: "447" y "1". Esto ayuda a explicar por qué las operaciones aritméticas son poco confiables para un modelo, y por qué los totales de facturas deberían calcularse con código.

En resumen: el vocabulario de un tokenizador se construye uniendo repetidamente los pares más comunes. Las palabras frecuentes son un solo token, mientras que las raras, los nombres, las faltas de ortografía y los números largos se parten en piezas. Los espacios cambian los cortes, y los números se dividen en bloques de hasta tres dígitos.

La siguiente lección explica por qué estos cortes determinan cuánto pagas.