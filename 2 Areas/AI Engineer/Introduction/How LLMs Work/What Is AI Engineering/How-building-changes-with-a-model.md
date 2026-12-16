
---

**Cómo cambia la construcción de un producto al usar un modelo**

Al inicio de la lección se ve que, en la lección anterior, vimos que los mejores diseños combinan un modelo con código tradicional. **Una vez que un modelo forma parte de tu producto, también cambia la forma en que construyes ese producto.**

En esta lección veremos cuatro de esos cambios: cómo lo pruebas, cuánto cuesta, cómo diseñas lo que ven los usuarios y quién participa.

**Pruebas**

El código normal es predecible: la misma entrada da la misma salida, así que unas pocas pruebas dan buena confianza de que el código se comportará de cierta manera y nunca de otra. Un modelo, en cambio, puede responder la misma pregunta de forma distinta cada vez, y muchas respuestas diferentes pueden ser correctas. Por eso, probar unos pocos ejemplos a mano no dice mucho. En su lugar, **necesitas un conjunto de entradas reales y una forma de puntuar las respuestas. Estos conjuntos de pruebas se llaman _evaluaciones_, o _evals_, y se ejecutan cada vez que cambias las instrucciones o el modelo. Así los equipos de IA saben si un cambio mejoró o empeoró las cosas.**

**Costo y velocidad**

Cada llamada al modelo cuesta dinero y tarda entre una fracción de segundo y varios segundos. Por ejemplo, si una función llama al modelo tres mil veces por usuario, necesitas un presupuesto para ella. También necesitas un plan para los días en que el modelo esté lento o caído, y formas de reducir la factura, como guardar en caché las respuestas que ya pagaste. Estos temas se verán en detalle en cursos futuros.

**Lo que ven los usuarios**

Los modelos de IA pueden cometer errores en sus respuestas, así que los buenos productos de IA muestran de dónde viene una respuesta, permiten editar el resultado y facilitan deshacer una acción.

**Quién participa**

Los gerentes de producto y los expertos en la materia suelen escribir y revisar las instrucciones, porque saben mejor que nadie cómo se ve una buena respuesta.

**Resumen**

Las respuestas de un modelo varían, así que pruebas con evals en lugar de unos pocos intentos a mano. Cada llamada cuesta dinero y tiempo, así que presupuestas ambos. Las respuestas pueden ser incorrectas, así que los productos muestran fuentes y permiten editar y deshacer. Y los expertos ayudan a escribir las instrucciones.

Esto concluye el capítulo. En el siguiente veremos qué hace realmente el modelo con tu texto.