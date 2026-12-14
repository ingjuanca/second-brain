
---

**Desde el demo hasta el producto**

Lo que se rompe cuando un demo de IA funcionando se encuentra con tráfico real, y el trabajo que hacen los ingenieros de IA para volverlo confiable.

En la lección anterior hablamos de cómo los modelos fundacionales pueden usarse para integrar IA en nuestras aplicaciones. Vimos lo fácil que puede ser construir un clasificador de correos. Pero un demo que funciona con cinco correos en tu máquina puede comportarse distinto con miles de correos en producción.

Tomemos el clasificador de correos de la lección anterior y veamos cómo maneja el tráfico real. Imagina que recibes tres mil correos al día. Ahí es cuando empiezan a aparecer los problemas. Algunos correos terminan en la categoría equivocada. Por ejemplo, alguien pide un reembolso porque la app se cayó, pero el correo se clasifica como "errores" en lugar de "reembolsos". Incluso si el modelo acierta en el noventa y ocho por ciento de los correos, siguen siendo sesenta correos mal clasificados cada día.

**Cada llamada al modelo también cuesta dinero**. **Una fracción de centavo no importa en un demo. Pero multiplicada por cada correo, cada día, se convierte en una partida real de tu presupuesto. Y de vez en cuando, el modelo inventa cosas**. Por ejemplo, podría escribir una respuesta que promete una política de reembolso que tu empresa no tiene, y lo haría con la misma seguridad que con todo lo demás.

Así que la primera versión que desarrollas localmente es la parte fácil. Volverla algo en lo que puedes confiar es la mayor parte del trabajo. Ese trabajo es parte del rol del ingeniero de IA. **A diferencia de los ingenieros de ML, que son responsables de entrenar modelos, los ingenieros de IA construyen aplicaciones sobre modelos que ya existen**. **Es tu trabajo como ingeniero de IA asegurarte de que estos modelos puedan usarse de forma confiable y eficiente en costos.**

Veamos qué significa eso para nuestro asistente de correo en producción. Primero, tienes que elegir qué modelo usar, equilibrando calidad, velocidad y precio. Por ejemplo, un modelo más grande puede ser más preciso, pero es más lento y más caro. Luego decides qué ve el modelo: las instrucciones, el historial del cliente y los artículos de ayuda correctos. El modelo sabe mucho por su entrenamiento, pero no sabe nada sobre tu empresa ni sobre este cliente a menos que lo pongas en el texto que le envías. También puedes darle al modelo algunas herramientas. Una herramienta es un fragmento de código que el modelo puede pedir que se ejecute. Por defecto, los modelos solo pueden dar texto. Con herramientas, puedes permitir que el modelo realice acciones. Por ejemplo, puedes pasarle una herramienta para buscar un pedido. Así el modelo puede actuar, no solo hablar. Y por último, tienes que demostrar que funciona. Probar cinco correos a mano no demuestra nada. Lo pruebas con cientos de correos reales, detectas cuando inventa cosas y vigilas los costos para que no suban sin que lo notes.

Para resumir: un demo que funciona con cinco correos puede fallar con miles. La mayor parte del trabajo está alrededor del modelo: qué modelo usar, qué ve, qué herramientas puede usar y la prueba de que funciona. Ese trabajo se llama ingeniería de IA.

A continuación veremos en qué se diferencia este trabajo del que más se confunde con él: el ingeniero de machine learning.