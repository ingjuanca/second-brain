
---

La IA puede hacer trabajo dentro de un producto que antes necesitaba a una persona. Una aplicación de soporte puede clasificar los correos entrantes y redactar una respuesta para cada uno. Una aplicación de notas puede convertir una reunión de una hora en un resumen corto. La búsqueda de una tienda puede encontrar zapatillas para correr cuando alguien escribe "trainers for jogging".

Cada una de estas funciones necesita algún tipo de modelo de IA para funcionar. Hasta hace unos años, eso normalmente significaba entrenar tus propios modelos especializados para distintas tareas. Entrenar estos modelos era el trabajo de un ingeniero de aprendizaje automático.

Veamos cómo funcionaba una de estas funciones. Tomemos la aplicación de soporte. El equipo quiere un software que ordene sus correos en tres grupos: facturación, errores y reembolsos.

Primero, el equipo recopila miles de correos de soporte antiguos. Luego, alguien tiene que leer cada correo y etiquetarlo: por ejemplo, facturación, error o reembolso. Estos correos etiquetados son de los que aprende el modelo.

Todo este proceso es lento y propenso a errores. Por ejemplo, si leer y etiquetar un correo lleva treinta segundos, etiquetar diez mil de ellos supone más de ochenta horas.

Después, un ingeniero de aprendizaje automático necesita entrenar un modelo con esos datos. Entrenar significa mostrarle al modelo un correo, dejar que adivine la etiqueta, comparar la adivinanza con la etiqueta real y ajustarlo para que su siguiente predicción se acerque más y cometa menos errores.

Tomemos un correo de ejemplo: "¿Dónde está mi reembolso?". Supongamos que el modelo adivina facturación, mientras que la etiqueta correcta debería ser reembolso. La adivinanza es incorrecta, así que el modelo debe ajustarse para corregirlo. Ahora imagina hacer eso con miles de correos. Así es como se obtiene un modelo sólido que es bueno en un solo trabajo.

Ahora supongamos que también quieres que el modelo redacte una respuesta breve para cada correo. Pero este modelo solo sabe ordenar correos, así que no puede escribir una respuesta. Un redactor de respuestas necesita su propio conjunto de datos, sus propias etiquetas y su propio modelo.

Así que las empresas terminaban con un modelo por trabajo. Por ejemplo: uno para ordenar correos, otro para detectar spam, uno para distinguir clientes contentos de clientes enojados y otro para enrutar tickets. Cada uno necesitaba sus propios datos, su propio entrenamiento y su propio mantenimiento. Y cuando cambiaban los requisitos del negocio, los modelos tenían que volver a entrenarse. Por ejemplo, si cambia la política de reembolsos, algunos correos que antes eran de facturación ahora cuentan como reembolsos. Entonces las etiquetas están mal y el modelo necesita reentrenarse.

Así que añadir IA a un producto significaba mucho trabajo. Primero había que construir el modelo, lo que implicaba recopilar y etiquetar muchísimos datos y entrenarlo, y se necesitaban personas que supieran cómo funciona el entrenamiento.

En resumen: cada función de IA empezaba con la recopilación y el etiquetado de datos. Cada modelo hacía un solo trabajo. Y cada nuevo trabajo, o cambio en el negocio, significaba más datos y más entrenamiento.

A continuación, hablaremos de lo que cambió y de por qué integrar la IA en los productos se ha vuelto realmente fácil.