# Walmart Visión

**Análisis de disponibilidad y quiebre de stock en góndolas mediante visión por computador**

Solución de software orientada a apoyar la inspección visual de góndolas en tienda a partir de fotografías. **Walmart Visión** reúne una aplicación cliente de uso operativo y una mesa técnica de revisión e inspección: ambas segmentan los niveles de la góndola, delimitan su área útil, detectan obstrucciones o problemas de captura y calculan un índice visual de disponibilidad (`0–100`) para alertar posibles quiebres de stock (**Reponer**, **Suficiente** o **Revisar**).

| 🚀 Probar la aplicación | 📖 Entender los algoritmos | 🖼️ Cálculo paso a paso | 💻 Recorrido del código | 🧪 Modelo y evaluación ciega | 🎬 Demostración MVP |
|:---:|:---:|:---:|:---:|:---:|:---:|
| [**Descargar apps (v2.3.2 ZIP)**](https://github.com/vcanio/walmart-vision/releases/download/v2.3.2/Walmart_Vision_v2.3.2.zip) | [**Guía de funcionamiento**](Documentacion/Guia_para_entender_el_proyecto.md) | [**Ejemplo visual de ocupación**](Documentacion/Ejemplo_visual_ocupacion.md) | [**Arquitectura y módulos**](Aplicacion/Documentacion/LEER_CODIGO.md) | [**Modelo oficial y métricas**](Documentacion/Modelo_V3_actual.md) | [**Video MVP (6 min)**](https://youtu.be/DKAqs9dVnV8) |
| Windows x64 · Docker · [Notas de entrega](https://github.com/vcanio/walmart-vision/releases/tag/v2.3.2) | Segmentación, índice 0–100 y límites | Grilla, 4 señales y huecos | `inferencia.py` y `ocupacion_linea_a.py` | Evaluación ciega real y stress-test | App cliente `:8098` y casos límite |

[**App cliente (:8098)**](Aplicacion_Cliente/README.md) · [**App de revisión técnica (:8095)**](Aplicacion/README.md) · [**Scripts de entrenamiento y evaluación**](Entrenamiento/README.md) · [**Documentación técnica**](Documentacion/README.md)

---

## Contenido

- [1. Descripción del proyecto y alcance](#1-descripción-del-proyecto-y-alcance)
- [2. Estructura del repositorio](#2-estructura-del-repositorio)
- [3. Algoritmos implementados y lógica de funcionamiento](#3-algoritmos-implementados-y-lógica-de-funcionamiento)
  - [Arquitectura de componentes](#arquitectura-de-componentes)
  - [Flujo de análisis de una fotografía](#flujo-de-análisis-de-una-fotografía)
  - [Detalle por etapa algorítmica](#detalle-por-etapa-algorítmica)
  - [Decisiones de diseño y justificación técnica](#decisiones-de-diseño-y-justificación-técnica)
  - [Justificación técnica del umbral 52](#justificación-técnica-del-umbral-52)
- [4. Entrenamiento, datos y evaluación cuantitativa](#4-entrenamiento-datos-y-evaluación-cuantitativa)
  - [Dataset y preparación de datos](#dataset-y-preparación-de-datos)
  - [Casos límite y mejoras futuras (`v2.4`)](#casos-límite-y-mejoras-futuras-v24)
- [5. Instalación, ejecución y verificación](#5-instalación-ejecución-y-verificación)
  - [Requisitos e instalación manual](#requisitos-e-instalación-manual)
  - [Inicio rápido en Windows y Docker](#inicio-rápido-en-windows-y-docker)
  - [Comprobación automática y pruebas](#comprobación-automática-y-pruebas)
  - [Parámetros y configuración](#parámetros-y-configuración)
- [6. Documentación técnica](#6-documentación-técnica)
- [7. Autoría y licencia](#7-autoría-y-licencia)

---

## 1. Descripción del proyecto y alcance

Inspeccionar góndolas manualmente en sala requiere tiempo y depende del encuadre, la iluminación y el tipo de envase. **Walmart Visión** automatiza la lectura visual de fotografías frontales o casi frontales de un tramo de góndola para detectar quiebres de stock visibles por repisa.

- **Alcance:** mide **disponibilidad visual frontal 2D** dentro de cada nivel detectado y señala casos que requieren reposición o inspección humana.
- **Fuera de alcance:** no realiza conteo de unidades, identificación de SKU ni estimación de profundidad de stock detrás de la primera fila visible.

| Aplicación | Uso principal | Puerto local |
|---|---|---|
| [**App cliente**](Aplicacion_Cliente/README.md) | Consulta de alertas por nivel, guía de captura móvil, vista de huecos, historial compartido en SQLite y exportación CSV, Excel (`.xlsx`) y PDF. Incluye 8 casos de ejemplo precargados. | `http://127.0.0.1:8098` |
| [**App de revisión técnica**](Aplicacion/README.md) | Inspección detallada de contornos, mapas de señal híbrida, comparación con el algoritmo experimental `Basal`, marcado de incidencias y exportación de lotes ZIP. | `http://127.0.0.1:8095` |

---

## 2. Estructura del repositorio

```text
walmart-vision/
├── Aplicacion/                     # Motor compartido de visión + app de revisión (:8095)
│   ├── app.py                      # Servidor HTTP local de revisión técnica
│   ├── inferencia.py               # Orquestador del pipeline (ModelRunner.analyze)
│   ├── calidad_foto.py             # Filtro previo de nitidez, subexposición y sobreexposición
│   ├── oclusiones.py               # Segmentación de personas (COCO) y cálculo de obstrucción
│   ├── ocupacion_paulo.py          # Extracción de señales visuales (Canny, Sobel, HSV, textura) y exclusión de rieles
│   ├── ocupacion_linea_a.py        # Estimador vigente v2.3: anclaje intra-góndola, huecos e índice 0–100
│   ├── ocupacion_basal.py          # Algoritmo experimental de frente observable (solo app de revisión)
│   ├── geometria_niveles.py        # Verificación geométrica de superiores abiertos (regla de mediana)
│   ├── vision_v3.py                # Reglas de alcance, contacto con borde (near_frame) y dibujo
│   ├── gondola_bordes.py           # Módulo auxiliar portable de procesamiento clásico de bordes
│   ├── gondola_combinacion_ponderada.py
│   ├── presentacion_niveles.py     # Formateo de estados, severidad y resúmenes
│   ├── modelos.json                # Manifiesto oficial de pesos, hashes SHA-256 y revisiones
│   ├── modelos/                    # Pesos YOLO26n-seg (niveles + auxiliar COCO personas)
│   ├── Pruebas/                    # Suite de 148 pruebas unitarias y de integración
│   └── Documentacion/              # Recorrido de código, Docker, guía de revisión y Basal
├── Aplicacion_Cliente/             # App operativa para tienda (:8098)
│   ├── app_cliente.py              # Servidor HTTP, persistencia SQLite y reportes CSV/XLSX/PDF
│   ├── interfaz_cliente.html       # Interfaz web responsiva (escritorio y captura móvil)
│   ├── ejemplos/                   # 8 imágenes de ejemplo precargadas para demostración inmediata
│   └── Pruebas/                    # Suite de 18 pruebas + prueba de sesión con Playwright
├── Entrenamiento/                  # Scripts reproducibles de preparación CVAT, entrenamiento y evaluación
│   ├── preparar_datos_cvat.py      # Conversión CVAT -> YOLO-seg, mediana en superiores y partición anti-fuga
│   ├── entrenar_yolo26n_seg.py     # Configuración exacta del ajuste fino oficial (seed=42)
│   ├── evaluar_ohiggins3.py        # Verificación de recibo congelado y evaluador IoU/ocupación
│   └── data.template.yaml          # Plantilla de dataset YOLO-seg (clase 0: Nivel)
├── Documentacion/                  # Documentación técnica, arquitectura y evidencias cuantitativas
│   └── Evidencias/                 # Reportes JSON/MD de evaluación ciega real, stress-test y Ohiggins 3
├── Distribucion/                   # Verificación de integridad, empaquetado autónomo y pruebas
├── .github/workflows/comprobar.yml # Integración continua (runtime CPU, tests y prueba HTTP end-to-end)
├── compose.apps.yaml               # Orquestación Docker Compose para ambas aplicaciones
├── LICENSE / LICENCIAS.md / NOTICE.md
└── README.md
```

---

## 3. Algoritmos implementados y lógica de funcionamiento

### Arquitectura de componentes

```mermaid
flowchart LR
    C["App cliente<br/>Navegador y servidor HTTP · 8098"]
    E["App de revisión técnica<br/>Navegador y servidor HTTP · 8095"]
    M["Motor compartido<br/>Aplicacion/inferencia.py"]
    C --> M
    E --> M
    M --> Q["Calidad de captura<br/>calidad_foto.py"]
    M --> Y["Segmentación de niveles<br/>YOLO26n-seg · V3"]
    M --> P["Oclusiones de personas<br/>oclusiones.py · COCO"]
    M --> L["Disponibilidad visual v2.3<br/>ocupacion_paulo.py + ocupacion_linea_a.py"]
    M --> G["Alcance y geometría<br/>geometria_niveles.py + vision_v3.py"]
    C --> H["Historial · IndexedDB y SQLite"]
    C --> R["Reportes · CSV, XLSX y PDF"]
    E --> B["Comparador experimental<br/>ocupacion_basal.py"]
    E --> Z["Lotes de revisión · ZIP"]
```

### Flujo de análisis de una fotografía

```mermaid
flowchart TD
    F["Foto de la góndola"] --> Q{"¿Calidad suficiente?<br/>(nitidez y exposición)"}
    Q -->|"No"| X["Foto no evaluable · solicitar nueva captura"]
    Q -->|"Sí"| Y["YOLO26n-seg delimita máscaras de clase Nivel"]
    Y --> P{"¿Persona obstruyendo?<br/>(≥ 15 % nivel o ≥ 10 % foto sin niveles)"}
    P -->|"Sí"| X
    P -->|"No"| N{"¿Hay niveles detectados?"}
    N -->|"No"| V["Sin niveles detectados · verificar encuadre"]
    N -->|"Sí"| L["Extracción de señales + anclaje P10–P90 + análisis de huecos (v2.3)"]
    L --> G["Validación geométrica (near_frame y mediana superior)"]
    G --> R["Resultado por nivel: Reponer (Crítica/Alta), Suficiente o Revisar"]
```

### Detalle por etapa algorítmica

1. **Filtro previo de calidad (`Aplicacion/calidad_foto.py`):**
   - Evalúa nitidez (varianza del Laplaciano) y exposición (subexposición o sobreexposición extrema) antes de invocar YOLO.
   - Si la toma es inutilizable, marca la foto como `no_evaluable` y evita falsas alertas de reposición.

2. **Segmentación de niveles de góndola (`Aplicacion/inferencia.py`, peso `V3-cierre-revisado-20261110.pt`):**
   - Utiliza `YOLO26n-seg` afinado sobre la clase única **`Nivel`** (el área útil completa de cada repisa, sobre el portaprecio, incluyendo tanto productos como huecos).
   - Durante el etiquetado, cuando un nivel superior abierto carece de cubierta física superior, su altura se proyecta aplicando la **mediana de las alturas verticales** de los niveles inferiores medibles del mismo tramo ([`Criterio_de_niveles.md`](Documentacion/Criterio_de_niveles.md)).
   - Confianza operativa por defecto: `0,60` en cliente (`0,25–0,95` ajustable en la app de revisión).

3. **Detección de obstrucciones por personas (`Aplicacion/oclusiones.py`):**
   - Ejecuta `yolo26n-seg.pt` preentrenado COCO restringido a la clase `0` (`person`, confianza `0,35`).
   - Si una persona cubre **≥ 15 %** del área o del ancho útil de algún nivel (o **≥ 10 %** de la imagen cuando faltan máscaras válidas de nivel), la foto se marca como `no_evaluable` y muestra una silueta ámbar.
   - Si el roce es menor (**5 % a < 15 %**), descuenta únicamente las columnas tapadas del cálculo de ocupación.

4. **Estimación de disponibilidad visual `v2.3` (`Aplicacion/ocupacion_paulo.py` + `Aplicacion/ocupacion_linea_a.py`):**
   - **Revisión vigente:** `linea_a_20261119_v2_3_productos_bajos`.
   - **Exclusión estructural y grilla (`ocupacion_paulo.py`):** excluye rieles y barandas horizontales dentro de la máscara original (`observed`) y divide el nivel en una grilla adaptativa por bandas verticales relativas (sigue estantes inclinados).
   - **Cuatro señales visuales por celda:**
     - Densidad de bordes Canny (`d`, peso `0,35`)
     - Magnitud de gradiente Sobel (`g`, peso `0,28`)
     - Saturación de color en HSV (`c`, peso `0,17`, exigiendo respaldo mínimo de borde/gradiente/textura para no confundir fondos lisos pintados con producto)
     - Textura local por desviación estándar (`t`, peso `0,20`)
   - **Anclaje intra-góndola (`P10–P90`):** normaliza las 4 características usando los límites compartidos de todos los niveles de la misma góndola (`gondola_feature_bounds()`), obteniendo `cell_score = 0,35·dn + 0,28·gn + 0,17·cn + 0,20·tn` y evidencia híbrida (`hyb_ev`).
   - **Filtros de fondo y protecciones `v2.2`/`v2.3`:**
     - Descarta **cielo abierto** en niveles superiores sin techo (`_open_ceiling_mask_v2`) y **bandeja/piso expuesto** en vistas picadas (`_exposed_floor_mask`).
     - Protege **sacos blancos apilados bajo sombra** (`_is_white_stocked_packages`), **cajas máster bicolor impresas** (`_is_bicolor_printed_box`), **producto retraído en bandeja oscura** (`_has_recessed_upper_product`) y **productos bajos** en la zona `LOW_PRODUCT_Y_RANGE = (0.55, 0.94)` (`v2.3`).
   - **Análisis horizontal de huecos (`analyze_column_gaps`):** una columna de soporte requiere `≥ 22 %` de celdas activas; puentea islas débiles aisladas (hasta `2` columnas con `< 35 %` de apoyo) y calcula `max_gap_pct`, `significant_gaps_pct` (`≥ 15 %`) y `effective_gap_pct = max(max_gap_pct, 0,85 × significant_gaps_pct)`.
   - **Índice visual y decisión:** `pct = min(fill_pct, 100 - effective_gap_pct)` (conservando `raw_pct`):
     - **`Reponer`** (`critica` si `pct ≤ 15 %` o hueco `≥ 60 %`; `alta` en el resto): cuando `pct < 52`, `max_gap_pct ≥ 35 %` con `front_hyb_pct < 68 %`, o `significant_gaps_pct ≥ 45 %`.
     - **`Revisar`** (`verificar`): recortes en borde de encuadre (`near_frame`), superior abierto truncado, señal ambigua (`UPPER_SHARE_REVIEW`) o frente oscuro continuo de bajo contraste (`low_contrast_continuous_front`).
     - **`Suficiente`** (`normal`): cuando `pct ≥ 52` sin alertas de huecos ni reglas de ambigüedad.

5. **Validación geométrica y de alcance (`Aplicacion/geometria_niveles.py`, `Aplicacion/vision_v3.py`):**
   - Comprueba si un nivel toca los bordes del encuadre (`near_frame`) o si un superior abierto quedó truncado respecto a la mediana de los niveles inferiores, derivando lecturas `Suficiente` dudosas a `Revisar`.

6. **Comparador experimental `Basal` (`Aplicacion/ocupacion_basal.py`):**
   - Disponible exclusivamente en la app de revisión (`:8095`) bajo **Ajustes de análisis → Algoritmo de ocupación**, permitiendo comparar `linea_a` contra el método experimental `basal` (umbral 30 %, sin calibrar).

### Decisiones de diseño y justificación técnica

| Decisión | Justificación técnica |
|---|---|
| **Pipeline desacoplado en dos etapas** (`YOLO26n-seg` clase única `Nivel` + estimador visual `v2.3`) | Evita depender de un catálogo cerrado de miles de SKU y permite auditar, calibrar y mejorar las reglas de quiebre de stock independientemente del detector de repisas. |
| **Segmentación poligonal en vez de cajas (`bounding boxes`)** | Las máscaras siguen la inclinación y perspectiva de cada repisa, excluyen el portaprecio y permiten medir huecos horizontales continuos con precisión. |
| **Anclaje intra-góndola (`P10–P90`) + 4 señales visuales** | Normaliza variaciones de iluminación entre pasillos y sucursales comparando los niveles de una misma góndola en una escala común, evitando amplificar ruido en estantes vacíos. |
| **Mediana en superiores abiertos y filtros previos (`calidad_foto.py`, `oclusiones.py`)** | Estandariza la delimitación cuando falta techo físico y bloquea fotos borrosas, mal expuestas u obstruidas por personas antes de emitir falsas alertas de reposición. |
| **Modelo compacto `YOLO26n-seg` + ejecución local (`Python`/`SQLite`/`Docker`)** | Permite inferencia CPU en equipos estándar (`~226 ms` YOLO / `~1,4–2,1 s` E2E por foto) sin requerir GPU dedicada, claves API ni servicios externos. |

### Justificación técnica del umbral 52

**52 es un punto de corte empírico sobre el índice de disponibilidad visual (`0–100`), no un porcentaje físico de stock ni la confianza de YOLO.** Se ajustó inicialmente mediante barrido (`30` a `66` en pasos de `2`) sobre `52` niveles de ajuste con máscaras humanas y se comprobó en `112` niveles de validación separados:

| Corte sobre el índice visual | Alertas detectadas (de 6) | Falsas alertas | Alertas omitidas | F1 en ajuste |
|---|---:|---:|---:|---:|
| `30` | 4 | 0 | 2 | 80,00 % |
| `44` | 5 | 0 | 1 | 90,91 % |
| `46`, `48`, `50`, **`52`**, `54` | 6 | 0 | 0 | **100,00 %** |
| `56` | 6 | 1 | 0 | 92,31 % |

En los `112` niveles de comprobación posteriores obtuvo `15/16` alertas, `0` falsas alertas y `F1 = 96,77 %`. Los detalles completos, el barrido ampliado (`355` niveles) y sus limitaciones se documentan en [`Documentacion/Justificacion_umbral_52.md`](Documentacion/Justificacion_umbral_52.md) y [`Documentacion/Evidencias/justificacion_umbral_52.json`](Documentacion/Evidencias/justificacion_umbral_52.json).

---

## 4. Entrenamiento, datos y evaluación cuantitativa

### Dataset y preparación de datos

- **Origen del dataset:** **dataset propio** construido por el equipo (no utiliza datasets públicos externos de retail como SKU-110K), compuesto por fotografías reales de góndolas capturadas en sala en sucursales locales (`O'Higgins`, `Marcoleta`, `Arauco Quilicura`, `Independencia` y `Santa Luisa`) más variantes sintéticas controladas generadas a partir de esas capturas para reforzar el entrenamiento y las pruebas de estrés (siempre identificadas y evaluadas por separado de las fotos reales).
- **Base preentrenada:** parte del peso **`yolo26n-seg.pt`** (Ultralytics, preentrenado en COCO), afinado para la clase única `Nivel` y reutilizado directamente para la detección auxiliar de personas (`clase 0: person`).
- **Anotación, limpieza y control anti-fuga:**
  - Etiquetado manual de polígonos `Nivel` en **CVAT** (delimitando el área útil sobre el portaprecio y proyectando por mediana los niveles superiores abiertos; [`Criterio_de_niveles.md`](Documentacion/Criterio_de_niveles.md)).
  - Deduplicación e integridad mediante huella **SHA-256**, normalización de orientación EXIF en copias de preparación y partición agrupada por escenas/familias (verificando `0` coincidencias SHA-256 entre `train`/`val` y los conjuntos de evaluación `Ohiggins 3` y el test ciego real de `171` fotos).
- **Cadena de entrenamiento y cantidades:** 3 etapas de ajuste fino acumulando **519 fuentes distintas** por SHA-256 (`299` reales y `220` sintéticas). El cierre oficial `V3-cierre-revisado-20261110` (`40` épocas, `AdamW`, `lr0=0.0001`, `batch=2`, `imgsz=640`, `seed=42`) se entrenó sobre `256` imágenes (`203` reales / `53` sintéticas, `1.298` polígonos `Nivel`) y `11` imágenes reales de validación (`55` polígonos), desactivando volteos, `Mosaic` y `MixUp`.
- **Disponibilidad de los datos:** las fotografías originales y anotaciones completas no se distribuyen en el repositorio por privacidad y condiciones de autoría ([`LICENCIAS.md`](LICENCIAS.md)). Para auditar y probar el funcionamiento se incluyen las evidencias agregadas, los scripts reproducibles en [`Entrenamiento/`](Entrenamiento/README.md) y `8` imágenes de ejemplo precargadas en [`Aplicacion_Cliente/ejemplos/`](Aplicacion_Cliente/ejemplos/README.md).

### Segmentación de niveles (`V3-cierre-revisado-20261110`)

| Conjunto | Fotos | Niveles | mAP50 | mAP50–95 (M) | Emparejamiento (`conf = 0,60`) |
|---|---:|---:|---:|---:|---|
| Validación real | 11 | 55 | 99,50 % | 90,04 % | `54 TP, 0 FP, 1 FN` |
| **`Ohiggins 3` (fuera de train/val · CVAT)** | **68** | **354** | **99,50 %** | **90,36 %** | **`354 TP, 0 FP, 0 FN`** (`68/68` exactos · `IoU` medio `93,90 %`) |
| **Test ciego real (auditoría visual · 5 sucursales)** | **171** | **856** | — | — | **`854 TP, 0 FP, 2 FN`** (`F1 99,88 %`, `169/171` exactos) |
| **Stress-test sintético ciego (auditoría visual)** | **60** | **304** | — | — | **`304 TP, 1 FP, 0 FN`** (`F1 99,84 %`, `59/60` exactos) |

Latencia media de `YOLO.predict` en muestra de 15 fotos: **77,15 ms** en GPU (`GTX 1660 SUPER`) y **225,94 ms** en CPU (`AMD Ryzen 5 3600`).

### Estimación de disponibilidad visual (`v2.3`, umbral `52`)

| Versión y conjunto | Alcance | TP / FP / FN / TN | Accuracy | Precision | Recall | Especificidad | F1 |
|---|---|---|---:|---:|---:|---:|---:|
| Línea base ciega (`20261113`) · `Ohiggins 3` | 68 fotos · 354 niveles | `30 / 2 / 6 / 316` | 97,74 % | 93,75 % | 83,33 % | 99,37 % | 88,24 % |
| `v2.2` (reevaluación posterior) · `Ohiggins 3` | 68 fotos · 354 niveles | `35 / 3 / 1 / 315` | 98,87 % | 92,11 % | 97,22 % | 99,06 % | 94,59 % |
| **`v2.3` vigente · Test ciego real** | **171 fotos reales vírgenes** (`851` decididos + `3` Revisar) | **`25 / 6 / 3 / 817`** | **98,94 %** | **80,65 %** | **89,29 %** | **99,27 %** | **84,75 %** |
| **`v2.3` · Subconjunto 100 % inédito** | **131 fotos reales vírgenes** (`658` decididos + `3` Revisar) | **`20 / 1 / 2 / 635`** | **99,54 %** | **95,24 %** | **90,91 %** | **99,84 %** | **93,02 %** |
| **`v2.3` · Stress-test sintético ciego** | **60 variantes** (`295` decididos + `9` Revisar) | **`102 / 13 / 6 / 174`** | **93,56 %** | **88,70 %** | **94,44 %** | **93,05 %** | **91,48 %** |

Latencia media end-to-end (`v2.3` en CPU sobre el test ciego de 171 fotos): **2.120,61 ms/foto**. Evidencia detallada en [`evaluacion_ciega_real_171_20261121.md`](Documentacion/Evidencias/evaluacion_ciega_real_171_20261121.md) y [`stress_test_ocupacion_60_20261121.md`](Documentacion/Evidencias/stress_test_ocupacion_60_20261121.md).

### Casos límite y mejoras futuras (`v2.4`)

- **Vitrinas con reflejos de vidrio/acrílico y bandejas perforadas:** explican los 3 FN reales del test ciego (`V001`, `V003`, `V094`); futura línea `v2.4` orientada a clasificar recortes con un modelo ligero de huecos.
- **Estantes oscuros vacíos:** la guarda `low_contrast_continuous_front` derivó a `Revisar` los 9 casos del stress-test sintético (`6` eran `Reponer` reales).
- **Obstáculos sin clase COCO `person`:** carros de reposición o cajas en el pasillo requieren inspección visual.
- **Encuadre y perspectiva:** niveles cortados por el borde (`near_frame`) o superiores abiertos truncados pasan automáticamente a `Revisar`.

---

## 5. Instalación, ejecución y verificación

### Requisitos e instalación manual

- **Requisitos:** Python `3.12` de 64 bits y Git. La ejecución en CPU no requiere GPU ni herramientas externas; los dos pesos `.pt` ya están incluidos en [`Aplicacion/modelos/`](Aplicacion/modelos.json). En Linux, OpenCV puede requerir `libgl1` y `libglib2.0-0`.

Clona el repositorio y crea un entorno virtual:

```bash
git clone https://github.com/vcanio/walmart-vision.git
cd walmart-vision
python -m venv .venv
```

Activa el entorno (`.\.venv\Scripts\Activate.ps1` en Windows PowerShell o `source .venv/bin/activate` en Linux/macOS) e instala las dependencias fijadas en [`Aplicacion/requirements.txt`](Aplicacion/requirements.txt):

```bash
python -m pip install torch==2.5.1 torchvision==0.20.1 --index-url https://download.pytorch.org/whl/cpu
python -m pip install -r Aplicacion/requirements.txt
python -m pip check
python Aplicacion/app.py --check
python Aplicacion_Cliente/app_cliente.py --check
```

Inicia cualquiera de las dos aplicaciones en CPU:

```bash
# App cliente (:8098) — incluye 8 ejemplos precargados en "Probar un pasillo de ejemplo"
python Aplicacion_Cliente/app_cliente.py --host 127.0.0.1 --port 8098 --device cpu

# App de revisión técnica (:8095) — incluye comparación con Basal y exportación de lotes ZIP
python Aplicacion/app.py --host 127.0.0.1 --port 8095 --device cpu
```

### Inicio rápido en Windows y Docker

- **Paquete listo para Windows x64 y Docker (Release `v2.3.2`):** descarga [`Walmart_Vision_v2.3.2.zip`](https://github.com/vcanio/walmart-vision/releases/download/v2.3.2/Walmart_Vision_v2.3.2.zip) ([`SHA-256`](https://github.com/vcanio/walmart-vision/releases/download/v2.3.2/Walmart_Vision_v2.3.2.sha256)), extrae la carpeta completa y abre `iniciar_cliente.cmd` (`:8098`) o `iniciar_equipo.cmd` (`:8095`) en Windows, o usa `compose.apps.yaml` en Docker. La primera ejecución en Windows descarga Python 3.12 y sus dependencias vía `uv`.
- **Desde un clon en Windows x64:** ejecuta [`Aplicacion_Cliente/iniciar_cliente.cmd`](Aplicacion_Cliente/iniciar_cliente.cmd) (`:8098`) o [`Aplicacion/iniciar.cmd`](Aplicacion/iniciar.cmd) (`:8095`).
- **Docker Compose (macOS y Linux, ambas apps):** desde la raíz del repositorio o de la carpeta `Walmart_Vision/` extraída del ZIP, ejecuta `docker compose -f compose.apps.yaml up --build -d --wait` (o añade `cliente` al final para iniciar solo la app cliente) y abre **App cliente (`http://127.0.0.1:8098`)** y **App de revisión (`http://127.0.0.1:8095`)**. [`compose.apps.yaml`](compose.apps.yaml) monta el volumen escribible `cliente_runtime` en `/app/cliente_runtime` para conservar la base SQLite del cliente (el `compose.yaml` dentro de `Aplicacion/` levanta únicamente la app de revisión `:8095`; ver [`Aplicacion/DOCKER.md`](Aplicacion/DOCKER.md)).

### Comprobación automática y pruebas

Con el entorno activo desde la raíz del repositorio:

```bash
python Distribucion/verificar.py
python -m compileall -q Aplicacion Aplicacion_Cliente Distribucion Entrenamiento
python Entrenamiento/preparar_datos_cvat.py --self-check
python Entrenamiento/entrenar_yolo26n_seg.py --dry-run
python Entrenamiento/evaluar_ohiggins3.py --verify-receipt
```

Ejecutar las suites de pruebas (`unittest`):

```bash
# Linux / macOS
PYTHONPATH=Aplicacion python -m unittest discover -s Aplicacion/Pruebas -v
PYTHONPATH=Aplicacion:Aplicacion_Cliente python -m unittest discover -s Aplicacion_Cliente/Pruebas -v
python -m unittest discover -s Distribucion/tests -v
```

```powershell
# Windows PowerShell
$env:PYTHONUTF8='1'
$env:PYTHONPATH='Aplicacion;Aplicacion_Cliente'
python -m unittest discover -s Aplicacion/Pruebas -v
python -m unittest discover -s Aplicacion_Cliente/Pruebas -v
python -m unittest discover -s Distribucion/tests -v
```

El workflow de GitHub Actions ([`.github/workflows/comprobar.yml`](.github/workflows/comprobar.yml)) ejecuta automáticamente estas comprobaciones, construye un paquete temporal y verifica inferencia HTTP en CPU para ambas apps. Guía detallada en [`Documentacion/Verificacion_funcional.md`](Documentacion/Verificacion_funcional.md).

### Parámetros y configuración

| Parámetro | Valor / Ubicación |
|---|---|
| Modelo oficial y manifiesto | [`Aplicacion/modelos.json`](Aplicacion/modelos.json) (`V3-cierre-revisado-20261110`, SHA-256 `dc679fe73a7525dcffefe0381edfc39309d2ebe3f5115387100ae53cf4550af5`) |
| Estimador vigente | `linea_a_20261119_v2_3_productos_bajos` · índice `0–100` · umbral `52.0` |
| Confianza YOLO | `0,60` fija en cliente; desde `0,25` en revisión técnica |
| Dispositivo y red | Flags `--device cpu` / `--device auto`, `--host`, `--port` (por defecto `127.0.0.1`) |
| Límites de entrada | JPG, PNG o WebP hasta `10 MB` y `24 MP` por foto |
| Persistencia cliente | `Aplicacion_Cliente/.runtime/historial_cliente.sqlite3` e `IndexedDB` del navegador (sin `.env` ni claves API) |

---

## 6. Documentación técnica

| Área | Documento |
|---|---|
| Índice general de documentación | [`Documentacion/README.md`](Documentacion/README.md) |
| Funcionamiento de algoritmos y criterios | [`Documentacion/Guia_para_entender_el_proyecto.md`](Documentacion/Guia_para_entender_el_proyecto.md) |
| Ejemplo visual paso a paso del cálculo | [`Documentacion/Ejemplo_visual_ocupacion.md`](Documentacion/Ejemplo_visual_ocupacion.md) |
| Recorrido interno del código | [`Aplicacion/Documentacion/LEER_CODIGO.md`](Aplicacion/Documentacion/LEER_CODIGO.md) |
| Justificación del umbral 52 | [`Documentacion/Justificacion_umbral_52.md`](Documentacion/Justificacion_umbral_52.md) |
| Ficha técnica del modelo oficial y métricas | [`Documentacion/Modelo_V3_actual.md`](Documentacion/Modelo_V3_actual.md) |
| Entrenamiento, datos y aumentos | [`Documentacion/Entrenamiento_y_datos.md`](Documentacion/Entrenamiento_y_datos.md) |
| Criterio de anotación de niveles | [`Documentacion/Criterio_de_niveles.md`](Documentacion/Criterio_de_niveles.md) |
| Metodología de desarrollo y revisión | [`Documentacion/Metodologia_desarrollo_y_revision.md`](Documentacion/Metodologia_desarrollo_y_revision.md) |
| Manual de uso de las aplicaciones | [`Documentacion/Usar_Walmart_Vision.md`](Documentacion/Usar_Walmart_Vision.md) |
| Verificación funcional y pruebas | [`Documentacion/Verificacion_funcional.md`](Documentacion/Verificacion_funcional.md) |
| Algoritmo experimental Basal | [`Aplicacion/Documentacion/COMPARACION_BASAL_20261112.md`](Aplicacion/Documentacion/COMPARACION_BASAL_20261112.md) |
| Evidencias cuantitativas ciegas | [`Documentacion/Evidencias/README.md`](Documentacion/Evidencias/README.md) |

---

## 7. Autoría y licencia

Desarrollo: **Vicente Canio**, **Paulo Guerra** y **Vicente Vilches**.

El código original se distribuye bajo [`AGPL-3.0-only`](LICENSE). Consulta [`LICENCIAS.md`](LICENCIAS.md) y [`NOTICE.md`](NOTICE.md) para procedencia de pesos, dependencias de terceros y condiciones de las fotografías de ejemplo.
