# Floristería algorítmica · Proyecto 7

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Davidgomez-martin/Floristeria-Algoritmica/blob/main/Floristeria_Algoritmica.ipynb)

**Autores:** David Garmendia García · David Gómez Martín
**Asignatura:** Algoritmos y Arquitecturas para Procesado de Imágenes · Grado en Ciencia de Datos e Inteligencia Artificial · Curso 2026–2027

**Pregunta:** ¿basta el color para reconocer una flor?
**Reto:** encontrar las especies que solo se distinguen por la forma y no por el color.

## Solución
1. **Datos:** se descarga Oxford Flowers 102 desde OneDrive, se eliminan duplicados y se seleccionan las **diez especies con más fotografías** (1.864 imágenes, partición estratificada 60/20/20).
2. **Segmentación:** Otsu sobre la saturación, con corrección de polaridad, supresión del follaje y componente central (IoU frente a las máscaras oficiales: 0,31 → 0,60).
3. **Descriptores:** color (histograma HSV), forma (HOG y silueta), textura (LBP) y la combinación HSV+HOG, más embeddings preentrenados de ResNet50 y CLIP ViT-B/32; visualización con t-SNE y UMAP.
4. **Índice y reto:** clasificación k-NN con FAISS (`IndexFlatL2`), comparación de color, forma y combinación, y búsqueda de las parejas de especies que solo separa la forma; tiempos frente a búsqueda exhaustiva.
5. **Anotación:** CLIP zero-shot con tres plantillas de prompt, matriz de confusión y cinco fallos comentados.

## Resultados principales (prueba, F1 macro con IC 95 % bootstrap)
| Método | F1 macro | IC 95 % |
|---|---|---|
| k-NN FAISS · CLIP | 0,988 | 0,975 – 1,000 |
| k-NN FAISS · ResNet50 | 0,919 | 0,886 – 0,945 |
| CLIP zero-shot · botanica | 0,844 | 0,821 – 0,866 |
| k-NN FAISS · HSV+HOG | 0,604 | 0,551 – 0,652 |
| k-NN FAISS · HSV | 0,539 | 0,489 – 0,584 |
| k-NN FAISS · HOG | 0,450 | 0,396 – 0,504 |
| k-NN FAISS · LBP | 0,444 | 0,390 – 0,490 |
| k-NN FAISS · Forma | 0,167 | 0,132 – 0,200 |

- **¿Basta el color? No.** HSV obtiene F1 = 0,539; al añadir la forma (HSV+HOG) sube a 0,604, y los embeddings de CLIP llegan a 0,988.
- **Reto:** la pareja que mejor responde es **rose / hibiscus**, de color casi idéntico: F1 con color = 0,733 y con forma = 0,837 (tendencia; IC del ΔF1 de -0,020 a 0,234).
- **CLIP zero-shot:** F1 = 0,844 sin ninguna imagen etiquetada; 36 de sus 45 errores se deben a la clase *watercress*, cuyas fotografías son en realidad capuchinas.

## Datos
- **Fuente:** Oxford Flowers 102 · https://www.robots.ox.ac.uk/~vgg/data/flowers/102/
  M.-E. Nilsback y A. Zisserman, *Automated Flower Classification over a Large Number of Classes*, ICVGIP 2008. Las imágenes pertenecen a sus autores y se usan con fines académicos.
- **Descarga:** [dataset_floristeria.zip en OneDrive](https://upm365-my.sharepoint.com/:u:/g/personal/david_gomezm_alumnos_upm_es/IQD5XlyHGklMTYIrS_GyRCNDAbMbNHNuEJG_QhCk5VuPC_M?e=sDW4am) (523 MB): `102flowers.tgz`, `imagelabels.mat`, `setid.mat` y `102segmentations.tgz`. El cuaderno lo descarga y lo descomprime automáticamente.

## Reproducir
1. Abrir el cuaderno con el botón **Open in Colab**.
2. Entorno de ejecución → Cambiar tipo de entorno → **GPU T4**.
3. Entorno de ejecución → **Ejecutar todas**. No hace falta ningún paso manual: la sección 0.2 descarga los datos desde OneDrive.
4. Semilla fija 42. Para ejecutar fuera de Colab: `pip install -r requirements.txt`. Los tiempos de consulta (sección 12) varían ligeramente entre ejecuciones; el resto de resultados son reproducibles.

## Contenido del repositorio
| Archivo | Descripción |
|---|---|
| `Floristeria_Algoritmica.ipynb` | Cuaderno de Colab completo, guardado con las salidas |
| `requirements.txt` | Librerías y versiones usadas |
| `Presentacion_floristeria_algoritmica.pdf` | Diapositivas de la presentación |
| Vídeo | vídeo de la demo: https://upm365-my.sharepoint.com/:v:/g/personal/david_gomezm_alumnos_upm_es/IQDL-pvjT1ujTYP-b3b2n3N_AYMR1gNoxWRFUbwABUn0Nos?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=6sgvq0 |

## Cita del dataset
```bibtex
@inproceedings{Nilsback08,
  author    = {Maria-Elena Nilsback and Andrew Zisserman},
  title     = {Automated Flower Classification over a Large Number of Classes},
  booktitle = {Indian Conference on Computer Vision, Graphics and Image Processing (ICVGIP)},
  year      = {2008}
}
```
