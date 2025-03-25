# Sprint 1  

Durante el Sprint 1 se avanzó en la estructura de datos de las imágenes, así como en la rotación de la imagen.  

# 👐 Rotación de una Imagen usando Álgebra Matricial  

En el aspecto de la rotación, se investigó la identidad trigonométrica necesaria para calcular las nuevas dimensiones del rectángulo envolvente. Se concluyó que las nuevas dimensiones están dadas por:  

```
W' = |W cos(θ)| + |H sin(θ)|
H' = |W sin(θ)| + |H cos(θ)|
```

En la transformación de rotación, cada píxel de una imagen se puede rotar usando la siguiente ecuación:  

```
A' = (A_x cos(t) - A_y sin(t), A_x sin(t) + A_y cos(t))
```

## 🔹 Representación en Forma Matricial  
La ecuación anterior se puede escribir como una multiplicación de matrices:  

```
| x' |   =  | cos(t)  -sin(t) | * | x |
| y' |      | sin(t)   cos(t) |   | y |
```

donde la **matriz de rotación** R(t) es:  

```
R(t) =
| cos(t)  -sin(t) |
| sin(t)   cos(t) |
```

Cada píxel de la imagen se puede transformar aplicando la multiplicación:  

```
| x' | = R(t) * | x |
| y' |          | y |
```

Además, se realizó una pequeña demostración interactiva en Desmos:  
🔗 [Rotación Rectángulo](https://www.desmos.com/calculator/1esklf7ftr)


# 📖 Referencias

- https://math.stackexchange.com/questions/270194/how-to-find-the-vertices-angle-after-rotation
