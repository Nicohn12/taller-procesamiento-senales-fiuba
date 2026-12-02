# Taller de Procesamiento de Señales — FIUBA

Repositorio con los **11 Trabajos Prácticos** desarrollados para la materia **Taller de Procesamiento de Señales** (Ingeniería Electrónica, Facultad de Ingeniería de la Universidad de Buenos Aires — FIUBA).

El recorrido abarca implementaciones desde cero (en `NumPy`) y flujos aplicados con librerías científicas a lo largo de cuatro ejes principales:

- **Machine Learning clásico:** regresión lineal y polinómica, regularización L2 (Ridge), regresión logística con calibración de umbral vía curva ROC, análisis discriminante (LDA/QDA), imputación KNN y máquinas de vectores de soporte (SVM) formuladas en su problema dual.
- **Métodos no supervisados:** análisis de componentes principales (PCA), agrupamiento con K-Means y modelos de mezcla gaussiana entrenados mediante Expectation-Maximization (EM) aplicados a señales biomédicas (ECG) y análisis espectral de audio (STFT).
- **NLP y sistemas de recomendación:** representación vectorial de texto con *embeddings* estáticos (Word2Vec), búsqueda semántica por similitud coseno, filtrado colaborativo regularizado y clasificación multiclase con Multinomial Naive Bayes.
- **Inferencia bayesiana:** inferencia variacional gaussiana (Gaussian Variational Bayes) implementada desde cero y modelado probabilístico con PyMC y muestreo MCMC (NUTS) aplicado a problemas inversos físicos.

---

## Trabajos Prácticos

| TP | Algoritmos / Modelos principales | Resumen del problema resuelto |
| :--- | :--- | :--- |
| [TP01 - Regresión Lineal](./TP01%20-%20Regresi%C3%B3n%20Lineal) | Regresión lineal matricial, gradiente descendente, modelo autorregresivo (`NumPy`) | Predicción de la concentración mensual de $\text{CO}_2$ atmosférico en Mauna Loa (NOAA) usando ventanas de 12 meses y pronóstico autorregresivo a 30 meses. |
| [TP02 - Regresión Polinómica](./TP02%20-%20Regresi%C3%B3n%20Polin%C3%B3mica) | Regresión polinómica, regularización Ridge (L2), `Pipeline` (`scikit-learn`) | Estimación del consumo de combustible (`mpg`) en el dataset *Auto MPG* (UCI) según potencia y peso, analizando sobreajuste (grados 1–7) y validación de $\alpha$. |
| [TP03 - Regresión Logística](./TP03%20-%20Regresi%C3%B3n%20Log%C3%ADstica) | Regresión logística binaria L2 propia, mapa polinómico, curva ROC / EER | Mantenimiento predictivo sobre el dataset industrial *AI4I 2020* para predecir fallas en fresadoras, ajustando el umbral según Equal Error Rate y F1-score. |
| [TP04 - LDA, QDA y KNN](./TP04%20-%20LDA%2C%20QDA%20y%20KNN) | Imputador KNN propio, LDA, QDA, muestreo condicional gaussiano | Predicción de confort térmico (*ASHRAE Global Thermal Comfort Database II*) con imputación KNN de faltantes y síntesis condicional de variables personales (MET y CLO). |
| [TP05 - SVM](./TP05%20-%20SVM) | SVM dual con programación cuadrática (`qpsolvers`/`quadprog`), kernels lineal, polinómico y RBF | Clasificación binaria para control de calidad de circuitos integrados (`ControlDeCalidad.txt` y `ControlDeCalidad2.txt`), evaluando márgenes y vectores soporte. |
| [TP06 - PCA y K-Means](./TP06%20-%20PCA%20y%20K-Means) | PCA y K-Means propios (`NumPy`) | Compresión, reconstrucción y clasificación no supervisada de latidos cardíacos normales y anómalos en señales ECG (*ECG5000*, 140 muestras), logrando ~93.9 % de accuracy en testeo. |
| [TP07 - PCA y EM](./TP07%20-%20PCA%20y%20EM) | STFT, bandas de energía en dB, PCA, Gaussian Mixture Model / EM (`scikit-learn`, `librosa`) | Agrupamiento no supervisado de 2000 audios en 50 clases (*ESC-50*) mediante espectrogramas (ventana Hann de 2048 puntos), PCA al 95 % de varianza y evaluación con FMI. |
| [TP08 - Modelo de lenguaje y Sistemas de recomendación](./TP08%20-%20Modelo%20de%20lenguaje%20y%20Sistemas%20de%20recomendaci%C3%B3n) | Embeddings `Word2Vec` (`staticvectors`), 1-NN por similitud coseno, filtrado colaborativo regularizado | Sistema de recomendación de películas en tres etapas: codificación de títulos, buscador tolerante a errores tipográficos y factorización matricial por gradiente descendente. |
| [TP09 - MNB](./TP09%20-%20MNB) | `CountVectorizer`, Multinomial Naive Bayes propio (`NumPy`) | Clasificación de noticias en español en 12 tópicos (*mteb/SpanishNewsClassification*, 89.29 % de accuracy en testeo) y extracción de términos más representativos por categoría. |
| [TP10 - GVB](./TP10%20-%20GVB) | K-Means, Expectation-Maximization (EM), Gaussian Variational Bayes (implementación propia) | Modelado de puntualidad mediante mezclas de gaussianas univariadas, comparando estimaciones puntuales frente a distribución a posteriori y predictiva (Student-t) en Variational Bayes. |
| [TP11 - PYMC](./TP11%20-%20PYMC) | Inferencia bayesiana con `PyMC`, NUTS (`numpyro`), `ArviZ`, análisis espectral FFT | Calibración de un radar FMCW sobre placas metálicas y estimación del espesor e índice de refracción de un cristal mediante marginalización analítica y muestreo MCMC. |

---

## Trabajo Destacado: TP11 — Calibración de Radar FMCW e Inferencia Bayesiana con PyMC

El [TP11](./TP11%20-%20PYMC) aborda un problema inverso físico completo utilizando radar de onda continua modulada en frecuencia (**FMCW**) en banda base ($f_s = 243.5\text{ kHz}$). Al emitir una señal *chirp* lineal ($f_i = m \cdot t$), el retardo de propagación hasta cada interfaz reflectante se traduce directamente en un pico en el espectro de frecuencias obtenido por FFT (8192 puntos).

1. **Calibración sobre metales (problema inverso):** a partir de 17 placas metálicas de espesor conocido ($1.0\text{ mm}$ a $10.0\text{ mm}$) barridas en mapas de $41 \times 41$ píxeles (28 577 observaciones de $f_1$), se modela en `PyMC` la relación física $\mu_{f_1} = \frac{2m(d_{\text{pixel}} - e)}{c}$ incorporando incertidumbre espectral modulada por el ancho y la prominencia de cada pico ($\sigma_{f_1} = K \cdot \frac{\text{ancho}}{\text{prominencia}}$) y errores de posicionamiento por píxel $\varepsilon_d \sim \mathcal{N}(0, 1)$ ($d_{\text{pixel}} = d + 0.001\ . \varepsilon_d$).
2. **Marginalización analítica y NUTS:** para evitar muestrear un espacio de ~1684 dimensiones con alta correlación, se integra analíticamente la variable latente $\varepsilon_d$ en forma cerrada dentro de la log-verosimilitud marginal (`pm.Potential`), reduciendo la inferencia MCMC a únicamente $(m, d, K)$. El muestreo con **NUTS** (backend `numpyro`, 4 cadenas, `target_accept=0.95`) alcanza convergencia sin divergencias ($\text{ESS}_{\text{bulk}} \ge 1000$ y $\hat{R} \le 1.01$), permitiendo luego reconstruir analíticamente la posterior gaussiana de $\varepsilon_d$ por píxel y validar el modelo directo mediante muestreo predictivo.
3. **Estimación sobre cristal:** aplicando las muestras a posteriori calibradas de $(m, d)$ a una medición de $121 \times 121$ píxeles que exhibe dos picos espectrales ($f_1$ en la cara frontal y $f_2$ tras atravesar el material a velocidad $c/n$), se infieren los mapas espaciales de espesor ($e = 12.7039 \pm 0.0901\text{ mm}$) e índice de refracción ($n = 1.9596 \pm 0.0196$).

---

## Tecnologías y librerías

- **Lenguaje:** Python 3
- **Cálculo numérico y científico:** `NumPy`, `SciPy`, `Pandas`
- **Visualización:** `Matplotlib`, `Seaborn`
- **Machine Learning y optimización:** `scikit-learn`, `qpsolvers`, `quadprog`
- **Audio, NLP y datasets:** `librosa`, `staticvectors`, `datasets`, `ucimlrepo`
- **Inferencia bayesiana:** `PyMC`, `PyTensor`, `ArviZ`, `NumPyro`

---

## Instalación

1. Clonar el repositorio y ubicarse en la raíz del proyecto:

```bash
git clone [https://github.com/Nicohn12/taller-procesamiento-senales-fiuba.git](https://github.com/Nicohn12/taller-procesamiento-senales-fiuba.git)
cd taller-procesamiento-senales-fiuba
```

2. Crear y activar un entorno virtual (opcional, recomendado) e instalar las dependencias:

```bash
python -m venv .venv
# En Windows:
.venv\Scripts\activate
# En Linux / macOS:
source .venv/bin/activate

pip install -r requirements.txt
```
