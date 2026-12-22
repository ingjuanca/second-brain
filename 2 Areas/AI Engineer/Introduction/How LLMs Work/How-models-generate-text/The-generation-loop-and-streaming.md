
---

Esta lección trata de cómo un modelo construye una respuesta completa, un token a la vez.

El modelo genera texto repitiendo un mismo paso una y otra vez. En cada paso lee los tokens que ya tiene, asigna una probabilidad a cada posible siguiente token y elige uno. Ese token elegido se añade al final de la entrada, y el modelo vuelve a ejecutarse para predecir el siguiente. Cada pasada produce exactamente un token, así que una respuesta de quinientos tokens requiere quinientas pasadas, una tras otra. Este proceso se llama generación autorregresiva: cada token nuevo depende de todos los anteriores, incluidos los que el propio modelo escribió.

Para saber cuándo parar, el vocabulario del modelo incluye tokens especiales llamados tokens de parada. Estos no aparecen en el texto que ve el usuario, pero el modelo aprende a predecirlos cuando una respuesta está completa. Al elegir uno, el bucle termina. Además, tu código puede fijar un máximo de tokens de salida; si se alcanza ese límite, el bucle se detiene aunque sea a mitad de una frase.

Sobre el streaming: como cada token está listo en cuanto termina su pasada, la aplicación no necesita esperar a la respuesta completa y puede mostrar cada token al instante. Sin streaming, una respuesta larga podría tardar unos veinte segundos con la pantalla en blanco. Con streaming, las primeras palabras aparecen en menos de un segundo, aunque el tiempo total sea el mismo. Las APIs de modelos permiten pedir respuestas en streaming, entregándolas en trozos pequeños, normalmente uno o dos tokens, que el servidor reenvía al navegador.

En resumen: cada token elegido se añade a la entrada y el paso se repite; el bucle termina con un token de parada o con el límite de salida; y el streaming permite mostrar la respuesta mientras se escribe.