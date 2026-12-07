# Predicción de la declinación de pozos de petróleo en Vaca Muerta

¿Un modelo de Machine Learning predice qué tan rápido va a caer la producción de un pozo nuevo **mejor que la curva tipo de su área**, que es lo que se usa hoy en la industria?

Con datos públicos de la Secretaría de Energía de la Nación, calculamos la tasa de declinación inicial (**Dᵢ** de la curva de Arps) de 986 pozos horizontales de Vaca Muerta y entrenamos modelos que la predicen a partir de la ubicación del pozo, su diseño de fractura, el nivel de la formación donde se perforó y su caudal en el pico.

![Pozo real con tres curvas de Arps ajustadas](docs/img/pozo_ejemplo.png)

## Resultados

El mejor modelo, **Extra Trees**, se evaluó una sola vez sobre 198 pozos que no participaron en el entrenamiento ni en la selección del modelo:

| | MAE en Dᵢ (1/mes) | R² | Error mediano en la producción de 24 meses |
|---|---|---|---|
| **Extra Trees** | **0,065** | **0,44** | **10,0%** |
| Curva tipo del área | 0,079 | 0,12 | 11,8% |
| Promedio general | 0,087 | 0,00 | — |

- El modelo se equivoca un **18% menos que la curva tipo** en test, y un 15% menos en validación cruzada (MAE 0,0725 contra 0,0853).
- La curva tipo asigna el mismo Dᵢ a todos los pozos de un área. El modelo los distingue combinando el área con el año, el nivel de navegación, la rama horizontal y el caudal en el pico.
- **Límite:** explica cerca de un tercio de la variación de Dᵢ. El resto depende de datos que no son públicos: propiedades de la roca, presiones y la forma en que se opera cada pozo.

![Comparación de modelos con validación cruzada](docs/img/comparacion.png)

## Cómo se hizo

1. **Datos:** producción mensual de pozos no convencionales, datos de fractura (Adjunto IV) y trayectorias de pozo Vaca Muerta. Auditoría de cobertura y calidad, y limpieza (los valores físicamente imposibles pasan a faltantes).
2. **Selección:** pozos de Vaca Muerta, horizontales, petrolíferos, con su inicio visible y al menos 24 meses de producción (1.216 pozos).
3. **Target:** ajuste de la curva de Arps a cada pozo, desde el mes del pico y sobre 24 meses, con **b fijo = 1,22** (la mediana de los ajustes libres válidos). Se descartan los ajustes con R² < 0,7: quedan 986 pozos.
4. **Análisis exploratorio:** el área explica cerca del 20% de la variación de Dᵢ; los pozos más nuevos y los navegados en la parte inferior de Vaca Muerta (U1) declinan más rápido.
5. **Modelado:** pipeline de scikit-learn (imputación, escalado y one-hot), división 80/20 estratificada y validación cruzada de 5 pliegues. Se compararon 8 modelos (lineal, KNN, árbol, Random Forest, Gradient Boosting, Extra Trees, HistGradientBoosting y Stacking) contra dos referencias: el promedio general y la curva tipo del área.
6. **Evaluación:** test usado una sola vez, análisis de errores, importancia por permutación y traducción del error a producción acumulada con la curva de Arps.
7. **Experimento adicional:** variables de interferencia entre pozos construidas con la geometría de las trayectorias. No mejoraron el modelo; el resultado queda documentado.

![Valores reales contra predichos](docs/img/real_vs_predicho.png)

## Contenido del repositorio

| Archivo | Qué contiene |
|---|---|
| [`Declinacion_Pozos_Vaca_Muerta.ipynb`](Declinacion_Pozos_Vaca_Muerta.ipynb) | El proyecto completo, de los datos crudos a las conclusiones |
| [`Estudio_Declinacion_Arps_Curva_Tipo.ipynb`](Estudio_Declinacion_Arps_Curva_Tipo.ipynb) | Complemento: la familia de curvas de Arps, la hiperbólica modificada con Dmin, la curva tipo P10/P50/P90 y el análisis de qué b usar |
| [`presentacion/`](presentacion/index.html) | Presentación del proyecto en HTML: 84 slides con notas del orador |
| `docs/img/` | Gráficos usados en este README |

### La presentación

Descargá el repositorio y abrí `presentacion/index.html` en el navegador. Se maneja con el teclado:

| Tecla | Acción |
|---|---|
| → / ← | Slide siguiente / anterior |
| N | Mostrar u ocultar las notas del orador |
| F | Pantalla completa |

Para pasarla a PDF, imprimí la página desde el navegador (Ctrl + P): sale una slide por hoja.

## Cómo ejecutarlo

```bash
pip install -r requirements.txt
jupyter notebook Declinacion_Pozos_Vaca_Muerta.ipynb
```

- El cuaderno busca los datos en una carpeta `datasets/`. Si no están, los **descarga automáticamente** del portal oficial (unos 250 MB).
- El portal no siempre responde a servidores fuera de Argentina, como los de Google Colab. En ese caso, descargá los archivos desde los links de abajo y guardalos en `datasets/` con el nombre que figura en la sección 2 del cuaderno.
- El cuaderno de estudio usa los archivos que genera el cuaderno principal, así que hay que correr ese primero.
- El portal se actualiza a diario: con datos más nuevos, los números pueden variar levemente respecto de los comentados. Los resultados de este repositorio usan datos descargados el 27/09/2026 (trayectorias, el 09/11/2026).

## Datos

Publicados por la Secretaría de Energía de la Nación bajo licencia [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/):

- [Producción de petróleo y gas por pozo (Capítulo IV)](http://datos.energia.gob.ar/dataset/c846e79c-026c-4040-897f-1ad3543b407c): producción no convencional, padrón, listado de pozos y serie histórica.
- [Datos de fractura de pozos de hidrocarburos (Adjunto IV)](http://datos.energia.gob.ar/dataset/71fa2e84-0316-4a1b-af68-7f35e41f58d7)
- [Trayectorias de pozo Vaca Muerta](http://datos.energia.gob.ar/dataset/f5c0b5a5-b402-44d7-8fe0-f9e4fcb78b8d)

## Referencias

- Arps, J. J. (1945). *Analysis of Decline Curves*. Transactions of the AIME, 160, 228-247.
- [scikit-learn: modelos de ensamble](https://scikit-learn.org/stable/modules/ensemble.html)

## Autores

Anibal Jose Ortega y Yessika Loyo.

## Licencia

El código y los cuadernos se publican bajo licencia [MIT](LICENSE). Los datos pertenecen a la Secretaría de Energía de la Nación (CC-BY-4.0).
