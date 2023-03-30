# Te doy la Bienvenida a la Wiki de Visual Search con Python y Streamlit!

## Construyendo sistemas de Visual Search con Python y Streamlit
¿Alguna vez te ha pasado que buscas un producto de Fashion en Amazon o Mercadolibre y no lo encuentras, que a pesar de buscar "Camiseta de Flores amarillas, manga larga, Adidas", o "Vestido largo, sin mangas, negro, con puntos blancos" los resultados de búsqueda son decepcionantes? 
En esta wiki exploraremos como solucionar esos y otros problemas relacionados a la búsqueda, en algunos casos descartando completamente todo lo relacionado al texto, y en otros utilizando las descripciones escritas a nuestro favor. 
Para esto, primero debemos definir el concepto de Visual Search.

## Visual Search
Visual Search es como se conocen a los sistemas basados en Búsqueda Visual, no es necesario que utilice descripciones textuales de las imágenes, y normalmente consiste en 2 sistemas, un extractor de características que convierte las imágenes a un vector, y un algoritmo de calculo de similitudes, juntos reciben una imagen, y devuelven las imágenes más similares a la recibida. 

Los sistemas de búsqueda clásicos pueden usar algoritmos pesados para hacer match entre unos puntos clave de una imagen y recorrer una a una las imágenes del dataset, calculando los puntos clave, y analizando si corresponden a los de la imagen original. [En OpenCV](https://docs.opencv.org/4.x/db/d27/tutorial_py_table_of_contents_feature2d.html) podemos ver varios de estos algoritmos, sus extractores de características, sus algoritmos de matching(correspondencia), y aprender de cómo funcionan, sin embargo, en esta Wiki nos centraremos en extractores de características estadísticos o mejor dicho, basados en Redes Neuronales Profundas.

La ventaja de los extractores de características basados en redes neuronales, es que a diferencia de los clásicos requieren datos para entrenarse y funcionar correctamente, con pocos datos de entrenamiento tendremos extractores deficientes que tienden a confundir imágenes ya que no saben qué es lo más importante de ellas, pero con muchos datos podemos tener extractores muy precisos, incluso mucho más que los clásicos. Ejemplos de extractores de características basados en redes neuronales son la MobileNet, la EfficientNet, CLIP, o casi cualquier clasificador de imágenes entrenado en bases de datos suficientemente grandes, de los antes mencionados, comenzaremos por implementar la MobileNet para extraer las características, evaluaremos los resultados, y veremos si podemos mejorarlos utilizando CLIP.

Los extractores mencionados ya fueron entrenados previamente, por esta razón nos ahorramos la parte más complicada de su uso, y podremos pasar directamente a su implementación.

### Implementación de la MobileNet
Para implementar este extractor utilizaremos una librería de modelos Pytorch llamada Timm

