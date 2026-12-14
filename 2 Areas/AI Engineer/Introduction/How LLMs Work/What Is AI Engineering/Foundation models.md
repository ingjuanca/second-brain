
---

How foundation models trained on huge amounts of text let you build an AI feature with instructions instead of training.

---

**Modelos de base (Foundation models)** Cómo los modelos de base entrenados con enormes cantidades de texto te permiten crear una función de IA con instrucciones, en lugar de entrenar un modelo.

En la lección anterior vimos cuánto trabajo costaba agregar IA a un producto. Había que recopilar y etiquetar datos, entrenar un modelo y contar con personas que supieran cómo funciona el entrenamiento. Hoy, puedes tener una primera versión del mismo clasificador de correos funcionando en una tarde.

La razón son los modelos de base: un solo modelo entrenado para realizar muchísimos trabajos distintos. En los últimos años, empresas como OpenAI, Anthropic, Google y Meta comenzaron a entrenar modelos muy grandes con enormes cantidades de texto, como páginas web, libros, artículos y código. Por ejemplo, Llama 3 de Meta se entrenó con más de quince billones de tokens. Un token es un pequeño fragmento de texto, aproximadamente tres cuartas partes de una palabra. Por ejemplo, la oración "I was overcharged" son cuatro tokens: I, was, over y charged.

Veremos los tokens en detalle en el próximo capítulo. **Un modelo entrenado con tanto texto no está hecho para una sola tarea.** **Ha leído tanta escritura que puede hacer muchas cosas**: clasificar correos, redactar respuestas, resumir reuniones y potenciar el buscador de una tienda. Solo se lo pides con palabras sencillas. **Estos modelos se llaman modelos de base y, como están entrenados con texto, también se llaman modelos de lenguaje grandes, o LLMs**. En este curso, los llamaremos sobre todo "modelos".

**Alguien más ya hizo el entrenamiento costoso, incluyendo enseñarles a seguir instrucciones. Tú solo usas el modelo terminado. Normalmente hablas con estos modelos a través de una API: una dirección remota a la que tu código envía solicitudes y de la que recibe respuestas. Tu código envía texto al modelo, y la respuesta del modelo vuelve como texto.**

Volvamos a los correos de soporte. Antes de seguir, piensa un momento: para clasificar estos correos con un modelo de base, ¿cuánto entrenamiento necesitas hacer?

Ninguno. Solo escribes instrucciones. Por ejemplo, tu solicitud podría incluir algo como: "Clasifica este correo como facturación, error o reembolso. Responde con una sola palabra." Envías el correo junto con estas instrucciones y recibes una respuesta de una palabra. El mismo modelo también puede escribir la respuesta: solo le das otras instrucciones. Con el método anterior necesitabas un modelo nuevo para eso. Ahora es solo una oración más en las instrucciones.

Así, una función que antes requería muchos datos y entrenamiento ahora funciona en una tarde, porque alguien más ya hizo el entrenamiento.

Para resumir: **los modelos de base, o LLMs, se entrenan una vez, con enormes cantidades de texto.** **Un solo modelo puede hacer muchos trabajos a partir de instrucciones sencillas. Y tu código se comunica con él mediante una API: entra texto y sale texto.**

A continuación veremos por qué esta primera versión es solo el comienzo del trabajo, y cuál es tu papel como ingeniero de IA.