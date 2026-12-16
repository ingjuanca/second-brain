
---

En la lección anterior revisamos nuestra hoja de ruta frente a los cinco tipos de funciones con IA. Dos ideas no encajaban: calcular los totales de una factura y validar direcciones de correo electrónico. Ambas se resuelven mejor con código tradicional.

En esta lección veremos cuándo usar código normal en lugar de un modelo, una prueba rápida para decidir entre ambos, y cómo combinarlos en una misma función.

Empecemos con los totales de factura. **Sumar una factura tiene una sola respuesta correcta y una regla simple: el total es la suma de las líneas. El código normal lo acierta siempre, al instante y sin costo. Un modelo, en cambio, predice texto probable: suele acertar, pero a veces se equivoca. Además es más lento y cuesta dinero en cada llamada.**

**Lo mismo pasa con muchas otras tareas: validar una dirección de correo, comprobar que una contraseña tenga suficiente longitud, ordenar una lista o buscar un precio en tu base de datos. Cuando las reglas están claras y la respuesta debe ser exacta, escribe código.**

Los modelos también tienen un costo oculto. Un modelo alojado puede cambiar cuando el proveedor lo actualiza, así que una función que funcionaba el mes pasado puede comportarse distinto sin avisar. Puedes fijar una versión concreta pidiendo una instantánea con fecha, pero incluso esas versiones se retiran con el tiempo. El código que escribiste solo cambia cuando tú lo cambias.

**Aquí tienes una prueba rápida: ¿podrías escribir las reglas en una tarde? Si la respuesta es sí, usa código. Si las reglas nunca terminarían, porque la entrada es lenguaje humano desordenado, vale la pena considerar un modelo.**

**Probemos con un ejemplo. Un equipo de soporte quiere saber si cada correo entrante suena enojado. Piensa un momento: ¿modelo o código? Es un modelo. El enojo se esconde en el tono, el sarcasmo y la elección de palabras, y ninguna tarde de reglas lo cubriría todo. Clasificar correos por tono es clasificación, uno de los cinco tipos de la lección anterior.**

Al elegir un modelo, ten cuidado en los casos donde un error sería costoso y difícil de detectar, como dosis médicas, decisiones legales o movimientos de dinero. Ahí un modelo puede ayudar, pero como borrador que una persona revisa, no como la última palabra.

A menudo, el mejor diseño combina ambos. Por ejemplo, con una factura cargada en bruto, el modelo lee el correo desordenado y extrae las líneas de producto. Luego el código suma esas líneas y verifica el resultado contra el total impreso en la factura. Así, usa un modelo para juzgar lenguaje desordenado y código para todo lo que tenga reglas exactas.

En resumen: cuando hay reglas exactas y una sola respuesta correcta, usa código. Aplica la prueba de la tarde para decidir y mantén a una persona revisando donde los errores sean costosos. Los mejores diseños combinan ambos: el modelo lee y el código verifica.

Por último, veremos cómo agregar un modelo cambia la forma de construir y probar software.