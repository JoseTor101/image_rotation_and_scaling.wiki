# Reto: Procesamiento de Imágenes con Buddy System

## Contexto
El procesamiento de imágenes es una tarea que consume grandes cantidades de memoria y procesamiento debido al tamaño y la complejidad de los datos. Un ingeniero de sistemas debe desarrollar soluciones eficientes para el manejo de memoria y optimización de procesos mediante estructuras avanzadas de asignación de memoria.

En este reto, se solicita implementar un programa en C++ que permita realizar operaciones básicas de procesamiento de imágenes (rotación y escalado) y que, además, gestione la memoria mediante el [[Buddy System](https://github.com/evalenciEAFIT/courses/tree/main/SistemasOperativos/LlamadaSistema/Memoria/buddySystem)](https://github.com/evalenciEAFIT/courses/tree/main/SistemasOperativos/LlamadaSistema/Memoria/buddySystem) para comparar su eficiencia con el uso convencional de new/delete.

## Objetivo
Desarrollar un programa en C++ que permita:
- Rotar una imagen en su centro en cualquier ángulo seleccionado por el usuario.
- Escalar una imagen a un tamaño definido por el usuario.
- Implementar una gestión de memoria mediante Buddy System y comparar su rendimiento frente a la asignación dinámica convencional (new/delete).
- Evaluar el consumo de memoria y el tiempo de procesamiento en ambos modos.
- Generar conclusiones sobre la eficiencia de la gestión de memoria y el impacto en el procesamiento de datos.

## Descripción Técnica

### Parte 1: Carga de la Imagen
- El programa debe permitir la carga de una imagen desde un archivo mediante línea de comandos.
- La imagen debe ser representada como una matriz tridimensional `pixeles[alto][ancho][canales]` donde:
  - `alto` = número de filas (altura de la imagen)
  - `ancho` = número de columnas (anchura de la imagen)
  - `canales` = número de canales de color (3 para RGB o 4 para RGBA)
- Mostrar información básica de la imagen cargada (dimensiones, canales).

### Parte 2: Rotación de una Imagen en el Centro
- Permitir al usuario ingresar el ángulo de rotación.
- Implementar un algoritmo de rotación utilizando interpolación bilineal para preservar la calidad de la imagen.
- La rotación debe realizarse sobre el centro de la imagen.
- Si la imagen rotada genera espacios vacíos, deben rellenarse mediante un valor constante (por ejemplo, color negro o blanco).

### Parte 3: Escalado de una Imagen
- Permitir al usuario ingresar el factor de escalado (mayor o menor que 1.0).
- Utilizar interpolación bilineal para redimensionar la imagen.
- Mantener la proporción de la imagen durante el escalado.
- Mostrar información sobre el nuevo tamaño de la imagen tras la operación.

### Parte 4: Gestión de Memoria con Buddy System
- Implementar un sistema de asignación de memoria mediante Buddy System.
- Si el usuario selecciona el modo Buddy System, la imagen debe ser almacenada en bloques administrados por el Buddy System.
- Si el usuario selecciona el modo convencional, la imagen debe ser almacenada mediante `new/delete`.
- Comparar la eficiencia de asignación de memoria en ambos casos.

### Parte 5: Comparación de Rendimiento y Consumo de Memoria
- Medir el tiempo de procesamiento para las operaciones de rotación y escalado utilizando `std::chrono`.
- Medir el consumo de memoria utilizando `mallinfo()` o `getrusage()` para determinar el tamaño de la memoria reservada.
- Mostrar en pantalla una comparación directa entre el rendimiento y el consumo de memoria en los dos modos de asignación.

### Parte 6: Salida de Datos
El programa debe presentar una salida clara con los siguientes datos:
- Dimensiones originales y finales de la imagen.
- Ángulo de rotación aplicado.
- Tiempo de procesamiento en milisegundos.
- Consumo de memoria en ambos modos (Buddy System y convencional).
- Diferencia de rendimiento entre ambos modos.

## Modo de Ejecución
El programa debe ejecutarse desde la línea de comandos con los siguientes parámetros:

```bash
./programa_imagen entrada.jpg salida.jpg -angulo 45 -escalar 1.5 -buddy
```

Parámetros:
- `entrada.jpg`: archivo de imagen de entrada
- `salida.jpg`: archivo donde se guarda la imagen procesada
- `-angulo`: define el ángulo de rotación
- `-escalar`: define el factor de escalado
- `-buddy`: activa el modo Buddy System (si se omite, se usará el modo convencional)

## Ejemplo de Salida

```bash
=== PROCESAMIENTO DE IMAGEN ===
Archivo de entrada: entrada.jpg
Archivo de salida: salida.jpg
Modo de asignación de memoria: Buddy System
------------------------
Dimensiones originales: 1920 x 1080
Dimensiones finales: 2880 x 1620
Canales: 3 (RGB)
Ángulo de rotación: 45 grados
Factor de escalado: 1.5
------------------------
[INFO] Imagen rotada correctamente.
[INFO] Imagen escalada correctamente.
------------------------
TIEMPO DE PROCESAMIENTO:
 - Sin Buddy System: 120 ms
 - Con Buddy System: 95 ms

MEMORIA UTILIZADA:
 - Sin Buddy System: 2.1 MB
 - Con Buddy System: 1.8 MB
------------------------
[INFO] Imagen guardada correctamente en salida.jpg
```

# Preguntas de Análisis
1. **¿Qué diferencia observaste en el tiempo de procesamiento entre los dos modos de asignación de memoria?**
> No hay una diferencia de tiempo importante. Entre ángulos grandes y pequeños, es prácticamente una relación 1:1. Entre escalas grandes y pequeñas también. Luego de hacer varias pruebas llegamos a la conclusión de que, en cuanto a tiempo, en el mejor de los casos, hacer uso del Buddy System es 20% más rápido, y entre 2-5% más lento en el peor.

**2. ¿Cuál fue el impacto del tamaño de la imagen en el consumo de memoria y el rendimiento?**

> Una imagen más pequeña redujo mucho el uso de memora en STB, y en algunos casos de Buddy System, la redujo casi un 100%. Teóricamente puede ser porque la imagen pudo ser procesada usando sólo una partición de Buddy System. Y ni hablar del tiempo de procesamiento. Pasar de una imagen de 700x700 a 200x200 volvió el tiempo de procesamiento casi instantaneo. Con una diferencia entre STB y Buddy System, en terminos generales, muy pequeña. Lo único seguro es que el Buddy System tiene la probabilidad de mejorar el rendimiento. En una instancia el Buddy System llegó a procesar la imagen 40% más rápido que STB.

**3. ¿Por qué el Buddy System es más eficiente o menos eficiente que el uso de new/delete en este caso?**

> Principalmente, porque la memoria que se pierde es mucho más predecible y controlable con el Buddy System que con el new/delete. Al obligar al programa a usar potencias de 2 en memoria, se sabe exactamente cuánto está sobrando. Y encima de eso, el Buddy System tiene la capacidad de combinar espacios de memoria vacíos, cosa que el new/delete no puede hacer. Desperdiciando mucha más memoria.

**4. ¿Cómo podrías optimizar el uso de memoria y tiempo de procesamiento en este programa?**

>En lugar de desocupar un espacio de memoria y recombinarlo inmediatamente, podría tenerse en cuenta para la siguiente petición de memoria. Podrían hacerse uso de hilos para procesar varias partes de la imagen al mismo tiempo y juntarlas al final en lugar de una después de la otra. Se pueden procesar imagenes grandes como pequeñas imagenes individuales, mejorando así la variedad de imagenes que puede recibir.

**5. ¿Qué implicaciones podría tener esta solución en sistemas con limitaciones de memoria o en dispositivos embebidos?**
> Se puede tener un control más riguroso sobre la memoria, al ser dispositivos que tienden a ser pequeños y con hardware limitados, la optimización de energía y capacidad de procesamiento es esencial para que operen correctamente. Un buen método de asignación de memoria puede garantizar un mejor desempeño general.

**6. ¿Cómo afectaría el aumento de canales (por ejemplo, de RGB a RGBA) en el rendimiento y consumo de memoria?**
> En estos momentos estamos operando solo con tres canales, asignando memoria con la siguiente fórmula: `newWidth * newHeight * img.getChannels() * 4;` al aumentar el número de canales debemos asignar más recursos. Además, a la hora de multiplicar las nuevas matrices de rotación y escalado por los nuevos canales, el tiempo de cálculo crece en proporción.

**7. ¿Qué ventajas y desventajas tiene el Buddy System frente a otras técnicas de gestión de memoria en proyectos de procesamiento de imágenes?**
> Su ventaja principal es que permite una gestión más ordenada y eficiente de la memoria, ya que al trabajar con bloques de potencias de 2, se reduce el riesgo de fragmentación externa. Además, al poder combinar bloques contiguos, la memoria se reutiliza mejor. En comparación con new/delete, el Buddy System es más predecible y controlado, mientras que new/delete puede provocar más fragmentación. Como desventaja, puede haber fragmentación interna si el bloque asignado es mucho mayor al necesario, cosa que no pasa tan seguido con new/delete, que asigna justo lo pedido.