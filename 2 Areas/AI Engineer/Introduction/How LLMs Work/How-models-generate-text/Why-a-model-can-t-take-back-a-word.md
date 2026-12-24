
---


**1. Un modelo solo puede añadir.** Genera la respuesta un token a la vez: predice el siguiente, lo agrega a la entrada y vuelve a empezar. Nada regresa a corregir lo que ya escribió.

**2. Los primeros tokens condicionan lo demás.** Si la respuesta empieza con "Sí", todo lo que sigue se predice a partir de ese "Sí". Un error al principio puede arrastrar el resto de la respuesta, incluso si más adelante aparece evidencia en contra.

**3. El orden importa.** Si pides el veredicto primero, es una suposición. Si pides primero el razonamiento y el veredicto al final, la conclusión sale del trabajo ya escrito.

**4. Pedir pasos ayuda.** Cada paso se convierte en entrada para el siguiente, así que el modelo construye la respuesta como lo harías tú en papel.

**5. Los modelos de razonamiento** escriben tokens de "pensamiento" antes de responder. No pueden borrar nada, pero ese trabajo queda en la entrada cuando llegan a la respuesta final.

¿Quieres que profundice en alguno de estos puntos?

Dame más detalles de todas las partes

Con gusto amplío cada punto con mis propias palabras, sin reproducir la lección.

**1. Un modelo solo puede añadir.** Al generar texto, el modelo predice un token, lo agrega a la entrada y vuelve a predecir. Esto significa que no existe un paso que revise o borre lo ya escrito. Por eso, si una palabra salió mal, el modelo tiene que seguir construyendo sobre ella.

**2. Los primeros tokens condicionan lo demás.** Cada predicción toma en cuenta todo lo anterior. Si la respuesta arranca con "Sí", los tokens siguientes tenderán a justificar ese "Sí", porque eso es lo más probable después de una afirmación. Así, un error inicial puede arrastrar toda la respuesta, aunque el modelo llegue a tener información que la contradice.

**3. El orden importa.** Pedir el veredicto antes del razonamiento obliga al modelo a comprometerse con una respuesta sin haber hecho el trabajo. Pedir el razonamiento primero y el veredicto al final hace que la conclusión dependa de los pasos que ya están en la entrada.

**4. Pedir pasos ayuda.** Cada paso que el modelo escribe se vuelve parte del contexto para el siguiente. Como resultado, el modelo puede verificar operaciones, descomponer problemas y llegar a una conclusión más sólida, de forma parecida a resolver un problema en papel.

**5. Los modelos de razonamiento** escriben primero tokens de "pensamiento" con su proceso de trabajo: prueban enfoques, revisan y a veces detectan un error y empiezan de nuevo. No pueden borrar nada, pero todo ese trabajo queda en la entrada antes de la respuesta final.

Para terminar, la idea central es la misma en todos los puntos: un modelo solo puede avanzar hacia adelante, así que lo que escribe primero moldea lo que viene después.