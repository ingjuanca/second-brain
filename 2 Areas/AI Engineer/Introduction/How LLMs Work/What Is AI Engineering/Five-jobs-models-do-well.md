
---

En la lección anterior vimos que los ingenieros de IA construyen productos usando modelos de IA. **Pero para crear productos útiles, hay que entender en qué son buenos estos modelos y dónde tienen dificultades**.

Tomemos la aplicación de soporte en la que hemos estado trabajando. Tu equipo quiere añadir IA, y la hoja de ruta tiene cuatro ideas: un chatbot con IA, búsqueda con IA para el centro de ayuda, IA para calcular totales de facturas y IA para validar direcciones de correo electrónico. Antes de elegir una, veamos qué hacen realmente bien los modelos.

Cuando construyes funciones de IA, la mayor parte del trabajo tiene que ver con el lenguaje humano, y el lenguaje humano es desordenado. La gente escribe como habla, con errores de tipeo, detalles que faltan y sin estructura. Por ejemplo, un cliente escribe: "oye, la exportación se rompió otra vez, necesito que se arregle para el viernes".

Escribir reglas para entender eso es casi imposible. Entenderlo es trabajo del modelo. El modelo lee el texto desordenado y te devuelve algo con lo que tu código puede trabajar. En este caso, por ejemplo: un tipo, una función y una fecha límite.

La mayoría de las funciones de IA construidas sobre esto caen en cinco tipos: **chat, búsqueda, extracción, clasificación y agentes. Veámoslos uno por uno.**

El primer tipo es el chat. Un usuario hace una pregunta con sus propias palabras, y el modelo responde en lenguaje sencillo. Por ejemplo, un asistente de soporte, la ayuda para redactar textos o la explicación de un mensaje de error. Una caja de chat es relativamente fácil de añadir, pero a menudo difícil de hacer confiable, porque los usuarios pueden preguntar cualquier cosa. Cuanto más acotada es la tarea, más fácil es que el modelo sea confiable.

El segundo tipo es la búsqueda. Los usuarios rara vez escriben exactamente las palabras que aparecen en tu documentación. Por ejemplo, un cliente pregunta cómo recuperar su dinero, pero tu centro de ayuda solo habla de "reembolsos". La búsqueda sobre tu centro de ayuda encuentra el artículo correcto a partir de esa pregunta vaga, y el modelo resume la respuesta con un enlace a la fuente.

El tercer tipo es la extracción: convertir texto desordenado en campos limpios. Por ejemplo, un cliente reenvía un correo con una factura, y el modelo extrae el monto, la fecha de vencimiento y el proveedor. Lo que obtienes es un dato estructurado que tu código puede guardar y verificar.

El cuarto tipo es la clasificación: separar elementos en grupos. Este ya lo conoces: es el clasificador de correos de las primeras lecciones, que los separa en facturación, error o reembolso. Lo mismo funciona con reseñas (positivas o negativas) y con mensajes (spam o no spam). Y el modelo lo hace solo con instrucciones, sin entrenar un modelo propio.

El quinto tipo son los agentes. Un agente no solo responde: decide qué herramientas usar, paso a paso, hasta completar la tarea. Por ejemplo, un agente de soporte podría buscar el pedido, revisar el estado del envío y luego responder al cliente indicando dónde está el paquete. Los agentes son potentes, pero son los más difíciles de hacer bien, porque cada paso puede fallar. Por eso la mayoría de los productos empiezan con los tipos más simples y añaden agentes después.

Entonces, los cinco son: chat, búsqueda, extracción, clasificación y agentes. En todos ellos entra lenguaje desordenado y sale algo útil: una respuesta, un artículo, campos limpios, una etiqueta o una acción.

Volvamos a la hoja de ruta. Haz una pausa y adivina: ¿cuáles de estas cuatro ideas coinciden con uno de los cinco tipos?

El chatbot es chat, y la búsqueda en el centro de ayuda es búsqueda. Esos dos encajan. Pero los totales de facturas y la validación de correos no. Leer una factura es extracción, pero sumar los números es aritmética. Y comprobar una dirección de correo es una regla fija. En la próxima lección veremos por qué el código tradicional es mejor opción en esos casos.

Cuando mires tu propio producto, busca lugares donde las personas leen algún texto y luego toman una decisión, o copian texto de un lugar a un formulario. Esos son los puntos donde un modelo puede ahorrar tiempo de verdad.

Para resumir: los modelos son buenos entendiendo lenguaje humano desordenado y convirtiéndolo en algo útil. La mayoría de las funciones de IA caen en cinco tipos: chat, búsqueda, extracción, clasificación y agentes. Para identificarlos en tu producto, busca dónde las personas leen texto y deciden, o copian texto en formularios.

A continuación, veremos por qué los totales de facturas y la validación de correos se construyen mejor con código tradicional.