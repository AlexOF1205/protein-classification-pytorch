# Clasificación de la localización celular de proteínas

Red neuronal en PyTorch que predice en qué parte de la célula se encuentra una proteína, a partir de 8 medidas de su secuencia.

## Resultado

**62.6 % de exactitud** en datos de prueba, con 10 clases posibles.

## Datos

[Yeast, UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/110/yeast): 1,484 proteínas, 8 variables numéricas y sin valores faltantes. El cuaderno los descarga automáticamente.

## Método

- **Partición:** 70 % entrenamiento y 30 % prueba, conservando la proporción de cada clase.
- **Red:** 8 entradas, capas ocultas de 64, 32 y 16 neuronas con ReLU, y 10 salidas.
- **Entrenamiento:** 1,000 épocas con SGD (tasa de aprendizaje 0.15, momentum 0.9) y entropía cruzada.
- **Reproducibilidad:** semillas fijas.

## Limitaciones y siguientes pasos

- Las clases están desbalanceadas, así que la exactitud no basta: falta medir F1 por clase y la matriz de confusión.
- Falta comparar la red con un modelo sencillo, como regresión logística.
- El resultado viene de una sola partición; falta validación cruzada.

## Cómo ejecutarlo

```bash
pip install torch pandas numpy scikit-learn ucimlrepo notebook
jupyter notebook SuperPerceptron.ipynb
```
