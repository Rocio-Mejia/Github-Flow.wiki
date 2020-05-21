## ¿Qué es?
Es un modelo que proporciona una manera de aprovechar la clasificación binaria. En un problema de clasificación dado con N soluciones posibles, una solución de uno frente a todos consiste en N clasificadores binarios independientes, es decir, un clasificador binario para cada resultado posible.
Durante el entrenamiento, el modelo se ejecuta a través de una secuencia de clasificadores binarios, entrenando cada uno para responder una pregunta de clasificación independiente.

## Ventajas
* Este enfoque es relativamente razonable cuando la cantidad total de clases es pequeña.
* Usado comúnmente para algoritmos que predicen naturalmente la probabilidad o puntaje de membresía de clase numérica

## Desventajas
* Se vuelve cada vez más ineficiente a medida que aumenta la cantidad de clases.
* Requiere la creación de un modelo para cada clase.
* Con grandes conjuntos de datos, el modelo se vuelve lento(por ejemplo, redes neuronales) o con un gran número de clases (por ejemplo, cientos de clases).
